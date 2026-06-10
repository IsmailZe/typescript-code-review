# PR-010 — Add profile picture upload endpoint

**Description:** Adds a `POST /users/:id/avatar` endpoint that accepts a multipart image upload, stores it in S3, and updates the user record with the resulting URL.

---

## Files changed

### `src/users/upload.controller.ts`

```typescript
@Post(':id/avatar')
@UseInterceptors(FileInterceptor('file'))
async uploadAvatar(
  @Param('id') id: string,
  @UploadedFile() file: Express.Multer.File,
) {
  const url = await this.storageService.upload(file, id);
  await this.usersService.setAvatarUrl(id, url);
  return { url };
}
```

---

### `src/storage/storage.service.ts`

```typescript
@Injectable()
export class StorageService {
  private readonly s3 = new S3Client({ region: process.env.AWS_REGION });

  async upload(file: Express.Multer.File, userId: string): Promise<string> {
    const key = `avatars/${file.originalname}`;

    await this.s3.send(
      new PutObjectCommand({
        Bucket: process.env.S3_BUCKET,
        Key: key,
        Body: file.buffer,
        ContentType: file.mimetype,
      }),
    );

    return `https://${process.env.S3_BUCKET}.s3.amazonaws.com/${key}`;
  }
}
```

---

### `src/users/users.service.ts` (updated method)

```typescript
async setAvatarUrl(userId: string, url: string): Promise<void> {
  await this.userRepository.update({ id: userId }, { avatarUrl: url });
}
```

---

### `src/users/users.module.ts`

```typescript
@Module({
  imports: [
    TypeOrmModule.forFeature([UserEntity]),
    MulterModule.register({ storage: memoryStorage() }),
  ],
  controllers: [UploadController],
  providers: [UsersService, StorageService],
})
export class UsersModule {}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Security

- **No file type validation** (`upload.controller.ts`): `FileInterceptor('file')` accepts any file. An attacker can upload a `.html`, `.svg`, or executable disguised as an image. Add a `fileFilter` to `FileInterceptor` that rejects anything whose `mimetype` is not in an explicit allowlist (`image/jpeg`, `image/png`, `image/webp`), and also validate the magic bytes server-side — `mimetype` comes from the client and is trivially spoofed.
- **Raw client-controlled S3 key** (`storage.service.ts`): `key = \`avatars/${file.originalname}\`` uses the raw client-supplied filename as the S3 key. S3 object keys are not filesystem paths — S3 does not interpret `../` sequences as directory traversal, so path traversal is not the risk here. The actual risks are: (a) key collisions — two users uploading `photo.jpg` will overwrite each other's objects; (b) URL-unsafe characters (spaces, `#`, `?`, unicode) in the filename break URL construction; (c) allowing the client to control the key name is poor practice in general. Replace `file.originalname` with a server-generated name such as `\`${userId}-${randomUUID()}\`` and append an extension derived from the validated mimetype only.
- **No file size limit** (`users.module.ts`): `MulterModule.register({ storage: memoryStorage() })` imposes no `limits.fileSize`. An attacker can upload a multi-gigabyte file that exhausts process memory before NestJS can reject it. Set `limits: { fileSize: 5 * 1024 * 1024 }` (e.g. 5 MB) in the `MulterModule` registration.
- **Missing authorization check** (`upload.controller.ts`): There is no guard verifying that the authenticated user matches the `:id` param. Any authenticated user can overwrite another user's avatar. Add an authorization check: compare `req.user.id` to `id` and throw `ForbiddenException` if they differ.

### Correctness

- **No rollback on partial failure** (`upload.controller.ts` / `storage.service.ts`): S3 upload succeeds first; if `usersService.setAvatarUrl` then throws (DB error, constraint violation), the object is orphaned in S3 and the user record is never updated — leaving the system in an inconsistent state with no error surfaced to the caller. Either delete the S3 object in a `catch` block before re-throwing, or invert the order (write the DB row first with a pending state, then upload, then confirm).
- **`userRepository.update` silently no-ops on missing user** (`users.service.ts`): TypeORM's `update` does not throw when no rows match the `WHERE` clause. If `userId` does not exist, the method returns successfully and the caller has no indication the update was a no-op. Check the `affected` count on the result and throw `NotFoundException` if it is `0`.

### Performance

- **Full file buffered in memory** (`users.module.ts` / `storage.service.ts`): `memoryStorage()` loads the entire upload into `file.buffer` before the route handler runs. For a service under load, many concurrent uploads will spike heap usage proportionally to file sizes. To avoid buffering entirely, you must bypass Multer's `memoryStorage` and stream the multipart body directly to S3 — switching to `@aws-sdk/lib-storage` `Upload` alone does not help, because with `memoryStorage` the file is already fully in memory before the handler runs and `lib-storage` cannot undo that. The fix is either `diskStorage` (Multer writes to disk first, then you stream from disk to S3 via `@aws-sdk/lib-storage` `Upload`), or a custom streaming parser that pipes the incoming multipart body directly to S3 without any intermediate buffering.

### Observability

- **No logging on upload success or failure** (`storage.service.ts`): The S3 call and URL construction have no structured log output. If an upload fails in production the only signal is an unhandled exception stack trace. Inject NestJS `Logger`, log the S3 key and `userId` on success, and log the error with context before re-throwing on failure.
- **S3 errors are not caught or wrapped** (`storage.service.ts`): A `S3ServiceException` (wrong bucket name, missing credentials, network timeout) will propagate as an unhandled 500 with an AWS SDK stack trace exposed to the client. Wrap the `s3.send` call in a try/catch, log the AWS error code, and throw an `InternalServerErrorException` with a safe message.

### Maintainability

- **Hardcoded S3 URL template** (`storage.service.ts`): The URL is assembled with a string template that assumes virtual-hosted-style addressing against the global endpoint. `https://<bucket>.s3.amazonaws.com/<key>` is the global/us-east-1 endpoint and works correctly for `us-east-1` buckets, but breaks for buckets in other regions (which require region-specific endpoints like `https://<bucket>.s3.<region>.amazonaws.com/<key>`), for bucket names containing dots (SSL certificate mismatch with virtual-hosted style), and for custom or non-AWS S3-compatible endpoints. Rather than constructing the URL manually, derive it from a config-driven base URL: `${configService.get('S3_PUBLIC_BASE_URL')}/${key}`. Do not use `getSignedUrl` for a URL stored persistently in the database — pre-signed URLs carry an expiry and will break once they expire. Pre-signed URLs are only appropriate for private objects that require temporary access.
- **`process.env` accessed directly** (`storage.service.ts`): `process.env.AWS_REGION`, `process.env.S3_BUCKET` are read inline without a typed config module. If the variable is undefined the S3 client is misconfigured silently. Move these into a validated `ConfigService` injection so missing values are caught at startup.

### Tests

- No tests were added. At minimum: a unit test for `StorageService.upload` mocking `S3Client` to cover the happy path and S3 error propagation; a unit test for the rollback behavior in `uploadAvatar`; and an integration test verifying that an unauthenticated or unauthorized request is rejected before any upload is attempted.

### Revised Code

```typescript
// src/users/users.module.ts
import { diskStorage } from 'multer';
import { extname, join } from 'path';
import { randomUUID } from 'crypto';

@Module({
  imports: [
    TypeOrmModule.forFeature([UserEntity]),
    MulterModule.register({
      storage: diskStorage({
        destination: join(process.cwd(), 'tmp', 'uploads'),
        filename: (_req, _file, cb) => cb(null, randomUUID()),
      }),
      limits: { fileSize: 5 * 1024 * 1024 }, // 5 MB
      fileFilter: (_req, file, cb) => {
        const allowed = ['image/jpeg', 'image/png', 'image/webp'];
        if (allowed.includes(file.mimetype)) {
          cb(null, true);
        } else {
          cb(new BadRequestException(`Unsupported file type: ${file.mimetype}`), false);
        }
      },
    }),
  ],
  controllers: [UploadController],
  providers: [UsersService, StorageService],
})
export class UsersModule {}
```

```typescript
// src/users/upload.controller.ts
import { createReadStream } from 'fs';
import { open, unlink } from 'fs/promises';

const ALLOWED_MIME_MAGIC: Record<string, Buffer> = {
  'image/jpeg': Buffer.from([0xff, 0xd8, 0xff]),
  'image/png':  Buffer.from([0x89, 0x50, 0x4e, 0x47]),
  'image/webp': Buffer.from([0x52, 0x49, 0x46, 0x46]),
};

@Post(':id/avatar')
@UseGuards(JwtAuthGuard)
@UseInterceptors(FileInterceptor('file'))
async uploadAvatar(
  @Param('id') id: string,
  @UploadedFile() file: Express.Multer.File,
  @Req() req: RequestWithUser,
) {
  if (req.user.id !== id) {
    await unlink(file.path);
    throw new ForbiddenException('Cannot update another user\'s avatar');
  }

  // Magic-byte validation (mimetype header is client-controlled and untrustworthy)
  const fd = await open(file.path, 'r');
  const header = Buffer.alloc(4);
  await fd.read(header, 0, 4, 0);
  await fd.close();
  const expectedMagic = ALLOWED_MIME_MAGIC[file.mimetype];
  if (!expectedMagic || !header.subarray(0, expectedMagic.length).equals(expectedMagic)) {
    await unlink(file.path);
    throw new BadRequestException('File content does not match declared type');
  }

  let url: string;
  try {
    url = await this.storageService.upload(createReadStream(file.path), file.mimetype, id);
  } finally {
    await unlink(file.path).catch(() => undefined);
  }

  try {
    await this.usersService.setAvatarUrl(id, url);
  } catch (err) {
    await this.storageService.delete(url).catch(() => undefined); // rollback S3 object
    throw err;
  }

  return { url };
}
```

```typescript
// src/storage/storage.service.ts
import { randomUUID } from 'crypto';
import { Readable } from 'stream';
import { Upload } from '@aws-sdk/lib-storage';
import { S3Client, DeleteObjectCommand, S3ServiceException } from '@aws-sdk/client-s3';
import { ConfigService } from '@nestjs/config';

const MIME_TO_EXT: Record<string, string> = {
  'image/jpeg': 'jpg',
  'image/png':  'png',
  'image/webp': 'webp',
};

@Injectable()
export class StorageService {
  private readonly logger = new Logger(StorageService.name);
  private readonly s3: S3Client;
  private readonly bucket: string;
  private readonly publicBaseUrl: string;

  constructor(private readonly config: ConfigService) {
    this.s3 = new S3Client({ region: this.config.getOrThrow<string>('AWS_REGION') });
    this.bucket = this.config.getOrThrow<string>('S3_BUCKET');
    this.publicBaseUrl = this.config.getOrThrow<string>('S3_PUBLIC_BASE_URL');
  }

  async upload(stream: Readable, mimeType: string, userId: string): Promise<string> {
    const ext = MIME_TO_EXT[mimeType] ?? 'bin';
    const key = `avatars/${userId}-${randomUUID()}.${ext}`;

    try {
      await new Upload({
        client: this.s3,
        params: { Bucket: this.bucket, Key: key, Body: stream, ContentType: mimeType },
      }).done();
    } catch (err) {
      this.logger.error({ userId, key, code: (err as S3ServiceException).Code }, 'S3 upload failed');
      throw new InternalServerErrorException('Failed to store file');
    }

    const url = `${this.publicBaseUrl}/${key}`;
    this.logger.log({ userId, key }, 'Avatar uploaded');
    return url;
  }

  async delete(url: string): Promise<void> {
    const key = url.replace(`${this.publicBaseUrl}/`, '');
    try {
      await this.s3.send(new DeleteObjectCommand({ Bucket: this.bucket, Key: key }));
    } catch (err) {
      this.logger.error({ key, code: (err as S3ServiceException).Code }, 'S3 delete failed');
    }
  }
}
```

```typescript
// src/users/users.service.ts
async setAvatarUrl(userId: string, url: string): Promise<void> {
  const result = await this.userRepository.update({ id: userId }, { avatarUrl: url });
  if (result.affected === 0) {
    throw new NotFoundException(`User ${userId} not found`);
  }
}
```

</details>
