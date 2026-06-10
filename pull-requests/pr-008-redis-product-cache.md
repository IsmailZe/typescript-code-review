# PR-008 — Add Redis cache layer for product catalog reads

**Description:** Introduces a cache-aside pattern using Redis to reduce database load on product catalog reads. Cached entries are keyed by product ID with a fixed TTL.

---

## Files changed

### `src/products/products.service.ts`

```typescript
@Injectable()
export class ProductsService {
  constructor(
    @InjectRepository(ProductEntity)
    private readonly productRepo: Repository<ProductEntity>,
    private readonly redis: Redis,
  ) {}

  async findById(id: string): Promise<ProductEntity> {
    const cacheKey = `product:${id}`;
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    const product = await this.productRepo.findOneOrFail({ where: { id } });
    await this.redis.set(cacheKey, JSON.stringify(product), 'EX', 60 * 60 * 24 * 30);
    return product;
  }

  async updateProduct(id: string, dto: UpdateProductDto): Promise<ProductEntity> {
    const product = await this.productRepo.findOneOrFail({ where: { id } });
    Object.assign(product, dto);
    return this.productRepo.save(product);
  }

  async findByCategory(categoryId: string): Promise<ProductEntity[]> {
    const cacheKey = `products:category:${categoryId}`;
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    const products = await this.productRepo.find({ where: { categoryId } });
    await this.redis.set(cacheKey, JSON.stringify(products), 'EX', 60 * 60 * 24 * 30);
    return products;
  }
}
```

---

### `src/products/products.controller.ts`

```typescript
@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  @Get(':id')
  async getProduct(@Param('id') id: string) {
    return this.productsService.findById(id);
  }

  @Put(':id')
  async updateProduct(@Param('id') id: string, @Body() dto: UpdateProductDto) {
    return this.productsService.updateProduct(id, dto);
  }

  @Get('category/:categoryId')
  async getByCategory(@Param('categoryId') categoryId: string) {
    return this.productsService.findByCategory(categoryId);
  }
}
```

---

### `src/cache/cache.module.ts`

```typescript
@Module({
  imports: [
    RedisModule.forRootAsync({
      useFactory: (config: ConfigService) => ({
        host: config.get('REDIS_HOST'),
        port: config.get<number>('REDIS_PORT'),
        password: config.get('REDIS_PASSWORD'),
      }),
      inject: [ConfigService],
    }),
  ],
  exports: [RedisModule],
})
export class CacheModule {}
```

---

### `src/products/products.module.ts`

```typescript
@Module({
  imports: [
    TypeOrmModule.forFeature([ProductEntity]),
    CacheModule,
  ],
  controllers: [ProductsController],
  providers: [ProductsService],
})
export class ProductsModule {}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Correctness

- **Stale cache after write** (`products.service.ts`, `updateProduct`): `updateProduct` saves to the database but never invalidates `product:<id>` in Redis. Subsequent reads return the pre-update value for up to 30 days. Add `await this.redis.del(`product:${id}`)` after `productRepo.save`.
- **Category cache never invalidated** (`products.service.ts`, `findByCategory`): The `products:category:<categoryId>` key is also never busted on product updates. Any product belonging to a category will appear stale in category listings after an update. Delete both keys in `updateProduct`.

### Performance

- **Cache stampede on cold start** (`products.service.ts`, `findById` and `findByCategory`): Multiple concurrent requests for the same uncached key will all miss, all query the database, and all write to Redis simultaneously. To prevent this, use a *separate lock key* as a mutex before issuing the DB query — e.g. `SET lock:product:<id> 1 NX PX <timeout>`. Only the request that acquires the lock fetches from the DB and populates the cache; other concurrent requests either wait and retry the cache `GET`, or fall through to the DB as a safety net. Alternatively, use in-process promise coalescing (single-flight pattern) so that concurrent requests for the same key share a single in-flight DB promise. Note that calling `SET NX` on the cache value key itself does not solve the problem: all callers still issue a `GET` first, all miss, and all proceed to the DB before any writer has stored the result — `SET NX` only controls which writer wins, not how many DB reads occur.
- **TTL of 30 days is too long** (`products.service.ts`, lines with `60 * 60 * 24 * 30`): A 30-day TTL for mutable product data means stale entries can persist for weeks if invalidation is missed (e.g. due to a bug or direct DB update). A TTL of minutes-to-hours is more appropriate for product catalog data; use a named constant (e.g. `PRODUCT_CACHE_TTL_SECONDS`) rather than an inline magic number.
- **Over-broad category cache key** (`products.service.ts`, `findByCategory`): The key `products:category:<categoryId>` caches the entire category result set, which could be hundreds or thousands of product objects. There is no size guard — a large category serializes to megabytes and occupies a single Redis key. Consider caching only product IDs and fetching full objects individually, or limiting the cached result set.

### Security

- **No size limit on cached values** (`products.service.ts`): `JSON.stringify(products)` for a large category is stored unconditionally. An attacker or bad data that produces an unusually large `ProductEntity` (e.g. a product with a multi-MB embedded description or metadata blob) can cause unbounded Redis memory consumption. Validate or cap the serialized size before calling `redis.set`.

### Observability

- **No cache hit/miss instrumentation** (`products.service.ts`): There is no logging or metrics emission distinguishing cache hits from misses. Without this, it is impossible to tell whether the cache is effective or warming correctly. Emit a counter/metric (or at minimum a structured log line) on both paths.
- **Silent Redis failures** (`products.service.ts`): Redis errors during `get` or `set` will propagate and throw a 500 to the caller, taking down reads entirely if Redis is unavailable. Wrap cache operations in try/catch, log the error, and fall through to the database so the service degrades gracefully.

### Maintainability

- **Magic number TTL repeated in two places** (`products.service.ts`): `60 * 60 * 24 * 30` appears on both `findById` and `findByCategory`. Extract to a module-level constant so a TTL change is made in one place.
- **No `tls` option in cache config** (`cache.module.ts`): The Redis connection does not set `tls` based on environment. If the staging/production Redis requires TLS, missing this option will silently connect in plaintext or fail to connect. Make TLS configurable via `REDIS_TLS_ENABLED`.

### Tests

- No tests were added. At minimum: unit tests for `findById` covering cache hit, cache miss, and Redis error fallback; and a test confirming that `updateProduct` invalidates the cache entry.

### Revised Code

```typescript
// src/products/products.constants.ts
export const PRODUCT_CACHE_TTL_SECONDS = 60 * 60; // 1 hour — short enough to limit stale exposure
export const PRODUCT_CACHE_MAX_BYTES = 512 * 1024; // 512 KB hard cap per cached value
```

```typescript
// src/products/products.service.ts
import { PRODUCT_CACHE_TTL_SECONDS, PRODUCT_CACHE_MAX_BYTES } from './products.constants';

@Injectable()
export class ProductsService {
  constructor(
    @InjectRepository(ProductEntity)
    private readonly productRepo: Repository<ProductEntity>,
    private readonly redis: Redis,
    private readonly logger: Logger,
  ) {}

  async findById(id: string): Promise<ProductEntity> {
    const cacheKey = `product:${id}`;
    const lockKey  = `lock:product:${id}`;

    // 1. Try cache first (graceful degradation on Redis error)
    try {
      const cached = await this.redis.get(cacheKey);
      if (cached) {
        this.logger.log({ event: 'cache_hit', key: cacheKey });
        return JSON.parse(cached);
      }
      this.logger.log({ event: 'cache_miss', key: cacheKey });
    } catch (err) {
      this.logger.error({ event: 'cache_read_error', key: cacheKey, err });
      // Fall through to DB
    }

    // 2. Acquire a short-lived lock to prevent stampede
    const acquired = await this.redis.set(lockKey, '1', 'NX', 'PX', 5_000).catch(() => null);

    if (acquired) {
      try {
        const product = await this.productRepo.findOneOrFail({ where: { id } });
        const serialized = JSON.stringify(product);
        if (Buffer.byteLength(serialized) <= PRODUCT_CACHE_MAX_BYTES) {
          try {
            await this.redis.set(cacheKey, serialized, 'EX', PRODUCT_CACHE_TTL_SECONDS);
          } catch (err) {
            this.logger.error({ event: 'cache_write_error', key: cacheKey, err });
            // Fall through — DB result is still returned below
          }
        } else {
          this.logger.warn({ event: 'cache_value_too_large', key: cacheKey });
        }
        return product;
      } finally {
        await this.redis.del(lockKey).catch(() => undefined);
      }
    }

    // Lock not acquired — another request is populating the cache; go straight to DB
    return this.productRepo.findOneOrFail({ where: { id } });
  }

  async updateProduct(id: string, dto: UpdateProductDto): Promise<ProductEntity> {
    const product = await this.productRepo.findOneOrFail({ where: { id } });
    Object.assign(product, dto);
    const saved = await this.productRepo.save(product);

    // Invalidate both the per-product key and the category listing key
    try {
      await this.redis.del(`product:${id}`, `products:category:${saved.categoryId}`);
    } catch (err) {
      this.logger.error({ event: 'cache_invalidation_error', id, err });
    }

    return saved;
  }

  async findByCategory(categoryId: string): Promise<ProductEntity[]> {
    const cacheKey = `products:category:${categoryId}`;
    const lockKey  = `lock:products:category:${categoryId}`;

    try {
      const cached = await this.redis.get(cacheKey);
      if (cached) {
        this.logger.log({ event: 'cache_hit', key: cacheKey });
        return JSON.parse(cached);
      }
      this.logger.log({ event: 'cache_miss', key: cacheKey });
    } catch (err) {
      this.logger.error({ event: 'cache_read_error', key: cacheKey, err });
    }

    const acquired = await this.redis.set(lockKey, '1', 'NX', 'PX', 5_000).catch(() => null);

    if (acquired) {
      try {
        const products = await this.productRepo.find({ where: { categoryId } });
        const serialized = JSON.stringify(products);
        if (Buffer.byteLength(serialized) <= PRODUCT_CACHE_MAX_BYTES) {
          try {
            await this.redis.set(cacheKey, serialized, 'EX', PRODUCT_CACHE_TTL_SECONDS);
          } catch (err) {
            this.logger.error({ event: 'cache_write_error', key: cacheKey, err });
            // Fall through — DB result is still returned below
          }
        } else {
          this.logger.warn({ event: 'cache_value_too_large', key: cacheKey });
        }
        return products;
      } finally {
        await this.redis.del(lockKey).catch(() => undefined);
      }
    }

    return this.productRepo.find({ where: { categoryId } });
  }
}
```

```typescript
// src/cache/cache.module.ts
@Module({
  imports: [
    RedisModule.forRootAsync({
      useFactory: (config: ConfigService) => ({
        host: config.get('REDIS_HOST'),
        port: config.get<number>('REDIS_PORT'),
        password: config.get('REDIS_PASSWORD'),
        // TLS configurable per environment
        tls: config.get<boolean>('REDIS_TLS_ENABLED') ? {} : undefined,
      }),
      inject: [ConfigService],
    }),
  ],
  exports: [RedisModule],
})
export class CacheModule {}
```

</details>
