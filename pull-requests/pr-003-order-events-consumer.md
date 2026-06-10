# PR-003 — Add Kafka consumer for order events to update inventory

**Description:** Introduces a Kafka consumer that listens to `order.created` and `order.cancelled` events and adjusts inventory stock levels in the database accordingly.

---

## Files changed

### `src/inventory/consumers/order-events.consumer.ts`

```typescript
import { Controller } from '@nestjs/common';
import { EventPattern, Payload } from '@nestjs/microservices';
import { InventoryService } from '../inventory.service';

@Controller()
export class OrderEventsConsumer {
  constructor(private readonly inventoryService: InventoryService) {}

  @EventPattern('order.created')
  async handleOrderCreated(@Payload() payload: any) {
    console.log('Received order.created event', payload);
    for (const item of payload.items) {
      await this.inventoryService.decrementStock(item.productId, item.quantity);
    }
  }

  @EventPattern('order.cancelled')
  async handleOrderCancelled(@Payload() payload: any) {
    console.log('Received order.cancelled event', payload);
    for (const item of payload.items) {
      await this.inventoryService.incrementStock(item.productId, item.quantity);
    }
  }
}
```

---

### `src/inventory/inventory.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { InventoryEntity } from './entities/inventory.entity';

@Injectable()
export class InventoryService {
  constructor(
    @InjectRepository(InventoryEntity)
    private readonly inventoryRepo: Repository<InventoryEntity>,
  ) {}

  async decrementStock(productId: string, quantity: number): Promise<void> {
    const item = await this.inventoryRepo.findOne({ where: { productId } });
    if (!item) {
      throw new Error(`Product ${productId} not found in inventory`);
    }
    item.stock -= quantity;
    await this.inventoryRepo.save(item);
  }

  async incrementStock(productId: string, quantity: number): Promise<void> {
    const item = await this.inventoryRepo.findOne({ where: { productId } });
    if (!item) {
      throw new Error(`Product ${productId} not found in inventory`);
    }
    item.stock += quantity;
    await this.inventoryRepo.save(item);
  }
}
```

---

### `src/inventory/dto/order-event.dto.ts`

```typescript
export class OrderItemDto {
  productId: string;
  quantity: number;
}

export class OrderEventDto {
  orderId: string;
  userId: string;
  items: OrderItemDto[];
}
```

---

### `src/inventory/inventory.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { InventoryEntity } from './entities/inventory.entity';
import { InventoryService } from './inventory.service';
import { OrderEventsConsumer } from './consumers/order-events.consumer';

@Module({
  imports: [TypeOrmModule.forFeature([InventoryEntity])],
  controllers: [OrderEventsConsumer],
  providers: [InventoryService],
})
export class InventoryModule {}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Correctness

- **Race condition / lost update** (`inventory.service.ts` — `decrementStock` / `incrementStock`): The read-modify-write pattern (`findOne` → mutate `item.stock` → `save`) is not atomic. Two concurrent messages for the same `productId` can both read the same stock value, both decrement independently, and one update overwrites the other. Replace with an atomic SQL update: `UPDATE inventory SET stock = stock - $qty WHERE product_id = $id`, or use a `SELECT ... FOR UPDATE` pessimistic lock inside a transaction.

- **No idempotency guard** (`order-events.consumer.ts`): If Kafka redelivers a message (consumer restart, rebalance, or at-least-once delivery), `handleOrderCreated` will decrement stock a second time for the same order. Track processed `orderId` values (e.g., in a `processed_events` table or Redis set) and skip events already handled.

- **Stock can go negative** (`inventory.service.ts`): `item.stock -= quantity` has no lower-bound check. A race or duplicate message can drive stock below zero. Add a `WHERE stock >= quantity` condition to the atomic update and surface a meaningful error when the constraint fails.

### Observability

- **`console.log` instead of NestJS Logger** (`order-events.consumer.ts`): Both handlers use raw `console.log`. Inject `Logger` from `@nestjs/common` so output is structured, includes context, and respects the configured log level.

- **Errors swallowed silently** (`order-events.consumer.ts`): Neither handler has a `try/catch`. With the default NestJS Kafka transport (`autoCommit: true`), the Kafka client commits offsets on a timer independently of handler outcome. An exception that propagates out of the handler may be logged by NestJS, but the offset can still be committed before or after the crash, causing the message to be silently lost. Wrap each handler in try/catch and log failures with context (`orderId`, `productId`). To get reliable retry-on-failure semantics, set `autoCommit: false` and manage offset commits manually — commit only after successful processing — or use a custom exception filter with `KafkaContext` to seek the offset back on failure.

### Performance

- **N sequential DB writes per event** (`order-events.consumer.ts`): `payload.items` is iterated with `await` inside a `for` loop, issuing one query per item. For orders with many line items this is an N-round-trip bottleneck. The sequential `await` is inefficient, but naively replacing it with `Promise.all` would worsen the race condition already identified above — concurrent reads of the same row all see the same stock level before any write, increasing the chance of a lost update. The correct fix is a single atomic SQL `UPDATE inventory SET stock = stock - $1 WHERE product_id = $2` (no prior `SELECT`), which eliminates both the performance problem and the race condition in one step.

### Maintainability

- **Untyped `@Payload() payload: any`** (`order-events.consumer.ts`): Both handlers accept `any`. The `OrderEventDto` was created but never used here, so there is no schema validation and typos in field names (e.g., `payload.items` being `undefined`) will silently produce wrong behavior at runtime. Use `@Payload() payload: OrderEventDto` and add `class-validator` decorators to `OrderEventDto` / `OrderItemDto` to enforce shape at the boundary.

### Security

- **No validation on `quantity`** (`dto/order-event.dto.ts`): `quantity` is typed as `number` but has no constraint. A malicious or malformed event with `quantity: -1000` on `order.cancelled` would silently inflate stock. Add `@IsInt()` and `@Min(1)` via `class-validator` to reject invalid values at ingress.

### Tests

- No tests were added. The absence of tests is especially risky here because the handlers touch financial data (stock levels). At minimum: unit tests for `decrementStock` and `incrementStock` covering the not-found case, the stock-going-negative case, and a duplicate-event scenario; plus an integration test verifying that offset commits only happen when the handler succeeds.

### Revised Code

```typescript
// dto/order-event.dto.ts
import { IsInt, IsString, Min } from 'class-validator';
import { Type } from 'class-transformer';
import { ValidateNested } from 'class-validator';

export class OrderItemDto {
  @IsString()
  productId: string;

  @IsInt()
  @Min(1)
  quantity: number;
}

export class OrderEventDto {
  @IsString()
  orderId: string;

  @IsString()
  userId: string;

  @ValidateNested({ each: true })
  @Type(() => OrderItemDto)
  items: OrderItemDto[];
}
```

```typescript
// main.ts (bootstrap)
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.KAFKA,
  options: {
    consumer: { groupId: 'inventory-consumer' },
    run: { autoCommit: false },
  },
});
```

```typescript
// order-events.consumer.ts
import { Controller, Logger } from '@nestjs/common';
import { EventPattern, Payload, Ctx, KafkaContext } from '@nestjs/microservices';
import { InventoryService } from '../inventory.service';
import { OrderEventDto } from '../dto/order-event.dto';
import { ProcessedEventsService } from '../processed-events.service';

@Controller()
export class OrderEventsConsumer {
  private readonly logger = new Logger(OrderEventsConsumer.name);

  constructor(
    private readonly inventoryService: InventoryService,
    private readonly processedEventsService: ProcessedEventsService,
  ) {}

  @EventPattern('order.created')
  async handleOrderCreated(
    @Payload() payload: OrderEventDto,
    @Ctx() context: KafkaContext,
  ) {
    try {
      const alreadyProcessed = await this.processedEventsService.hasBeenProcessed(
        payload.orderId,
        'order.created',
      );
      if (alreadyProcessed) {
        this.logger.warn(`Duplicate order.created event skipped`, { orderId: payload.orderId });
        const { offset } = context.getMessage();
        context.getConsumer().commitOffsets([
          { topic: context.getTopic(), partition: context.getPartition(), offset: String(Number(offset) + 1) },
        ]);
        return;
      }

      await this.inventoryService.decrementStockBatch(payload.items);
      await this.processedEventsService.markProcessed(payload.orderId, 'order.created');

      const { offset } = context.getMessage();
      context.getConsumer().commitOffsets([
        { topic: context.getTopic(), partition: context.getPartition(), offset: String(Number(offset) + 1) },
      ]);
    } catch (error) {
      this.logger.error('Failed to process order.created event', {
        orderId: payload.orderId,
        error: (error as Error).message,
      });
      throw error;
    }
  }

  @EventPattern('order.cancelled')
  async handleOrderCancelled(
    @Payload() payload: OrderEventDto,
    @Ctx() context: KafkaContext,
  ) {
    try {
      const alreadyProcessed = await this.processedEventsService.hasBeenProcessed(
        payload.orderId,
        'order.cancelled',
      );
      if (alreadyProcessed) {
        this.logger.warn(`Duplicate order.cancelled event skipped`, { orderId: payload.orderId });
        const { offset } = context.getMessage();
        context.getConsumer().commitOffsets([
          { topic: context.getTopic(), partition: context.getPartition(), offset: String(Number(offset) + 1) },
        ]);
        return;
      }

      await this.inventoryService.incrementStockBatch(payload.items);
      await this.processedEventsService.markProcessed(payload.orderId, 'order.cancelled');

      const { offset } = context.getMessage();
      context.getConsumer().commitOffsets([
        { topic: context.getTopic(), partition: context.getPartition(), offset: String(Number(offset) + 1) },
      ]);
    } catch (error) {
      this.logger.error('Failed to process order.cancelled event', {
        orderId: payload.orderId,
        error: (error as Error).message,
      });
      throw error;
    }
  }
}
```

```typescript
// inventory.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { DataSource, Repository } from 'typeorm';
import { InventoryEntity } from './entities/inventory.entity';
import { OrderItemDto } from './dto/order-event.dto';

@Injectable()
export class InventoryService {
  private readonly logger = new Logger(InventoryService.name);

  constructor(
    @InjectRepository(InventoryEntity)
    private readonly inventoryRepo: Repository<InventoryEntity>,
    private readonly dataSource: DataSource,
  ) {}

  // Atomic batch decrement — one UPDATE per item, no SELECT, no lost-update race.
  // Fails if stock would go negative (WHERE stock >= quantity).
  async decrementStockBatch(items: OrderItemDto[]): Promise<void> {
    await this.dataSource.transaction(async (manager) => {
      for (const item of items) {
        const result = await manager
          .createQueryBuilder()
          .update(InventoryEntity)
          .set({ stock: () => 'stock - :qty' })
          .where('productId = :id AND stock >= :qty', { id: item.productId, qty: item.quantity })
          .execute();

        if (result.affected === 0) {
          throw new Error(
            `Insufficient stock or product not found: productId=${item.productId}`,
          );
        }
      }
    });
  }

  async incrementStockBatch(items: OrderItemDto[]): Promise<void> {
    await this.dataSource.transaction(async (manager) => {
      for (const item of items) {
        const result = await manager
          .createQueryBuilder()
          .update(InventoryEntity)
          .set({ stock: () => 'stock + :qty' })
          .where('productId = :id', { id: item.productId, qty: item.quantity })
          .execute();

        if (result.affected === 0) {
          throw new Error(`Product not found in inventory: productId=${item.productId}`);
        }
      }
    });
  }
}
```

</details>
