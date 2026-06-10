# PR-007 — Add Stripe webhook handler for subscription lifecycle events

**Description:** Adds a `POST /webhooks/stripe` endpoint that receives Stripe payment events and updates subscription status in the database. Handles `invoice.payment_succeeded`, `customer.subscription.deleted`, and related events.

---

## Files changed

### `src/billing/webhooks/stripe-webhook.controller.ts`

```typescript
@Controller('webhooks')
export class StripeWebhookController {
  constructor(private readonly paymentService: PaymentService) {}

  @Post('stripe')
  async handleStripeWebhook(
    @Headers('stripe-signature') signature: string,
    @Body() body: any,
  ): Promise<void> {
    const event = stripe.webhooks.constructEvent(
      JSON.stringify(body),
      signature,
      process.env.STRIPE_WEBHOOK_SECRET,
    );

    await this.paymentService.processEvent(event);
  }
}
```

---

### `src/billing/payment.service.ts`

```typescript
@Injectable()
export class PaymentService {
  private readonly logger = new Logger(PaymentService.name);

  constructor(
    @InjectRepository(SubscriptionEntity)
    private readonly subscriptionRepo: Repository<SubscriptionEntity>,
  ) {}

  async processEvent(event: Stripe.Event): Promise<void> {
    const subscription = event.data.object as Stripe.Subscription;

    await this.subscriptionRepo.update(
      { stripeSubscriptionId: subscription.id },
      {
        status: subscription.status,
        currentPeriodEnd: new Date(subscription.current_period_end * 1000),
      },
    );

    this.logger.log(
      `Processed Stripe event ${event.id} for subscription ${subscription.id}, customer: ${subscription.customer}`,
    );
  }
}
```

---

### `src/billing/dto/stripe-webhook.dto.ts`

```typescript
export class StripeWebhookDto {
  @IsString()
  @IsNotEmpty()
  type: string;

  @IsObject()
  data: {
    object: Record<string, any>;
  };

  id: string;
}
```

---

### `src/billing/billing.module.ts`

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([SubscriptionEntity])],
  controllers: [StripeWebhookController],
  providers: [PaymentService],
})
export class BillingModule {}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Security

- **Raw body not used for signature verification** (`stripe-webhook.controller.ts`): `stripe.webhooks.constructEvent` requires the **raw** request body buffer, not `JSON.stringify(body)`. NestJS parses the body before the handler receives it, so `JSON.stringify(body)` produces a re-serialized string that won't match the original bytes Stripe signed. The signature check will fail or — if the secret is wrong and the error is swallowed — be bypassed. To access the raw body in NestJS, pass `rawBody: true` to `NestFactory.create()` options and access `req.rawBody` (a `Buffer`), or exclude the webhook route from the global JSON body-parser and apply `express.raw({ type: 'application/json' })` specifically to that path.
- **`process.env.STRIPE_WEBHOOK_SECRET` used directly** (`stripe-webhook.controller.ts`): The secret is read inline without a null check. If the env var is missing, `constructEvent` receives `undefined` as the secret — passing `undefined` as the webhook secret causes the SDK to throw an uninformative error at runtime rather than a clear startup failure. Inject a `ConfigService`, assert the env var is present at module initialization, and fail fast if it is missing.
- **No idempotency key check** (`payment.service.ts`): Stripe delivers webhooks at least once. `processEvent` applies a blind `UPDATE` on every delivery — if the same event arrives twice, the second write is redundant at best and, if the subscription state on Stripe has changed between deliveries, harmful. Persist `event.id` in a `processed_webhook_events` table and skip or short-circuit duplicate `event.id` values.

### Correctness

- **Missing event type guard** (`payment.service.ts`): `processEvent` casts `event.data.object` to `Stripe.Subscription` unconditionally. Not every Stripe event carries a subscription object — `invoice.payment_succeeded` carries an `Invoice`, `payment_intent.succeeded` carries a `PaymentIntent`. For `invoice.payment_succeeded`, `event.data.object` is an `Invoice`, not a `Subscription`. Accessing `.status` on an `Invoice` returns the invoice status (e.g. `'paid'`), which gets silently written into the subscription's status column. Similarly, calling `.id` on an `Invoice` returns the invoice ID, not the subscription ID, so the `UPDATE` will match nothing or the wrong row. Add a `switch (event.type)` and handle each event type explicitly, or at minimum assert the object type before casting.
- **`current_period_end` arithmetic applied without type guard** (`payment.service.ts`): When `event.data.object` is not a `Subscription` (e.g. for `invoice.payment_succeeded`), `current_period_end` will be from the wrong object type. The root fix is the event type guard above; once each event type is handled explicitly, apply `new Date(subscription.current_period_end * 1000)` only in the subscription-typed branches where the field is guaranteed to be present.

### Observability

- **Sensitive identifier in structured log** (`payment.service.ts`): `subscription.customer` is a Stripe customer ID (e.g. `cus_XXXX`) — an opaque internal identifier rather than PII in the classical sense, but one that could be used to look up a customer in Stripe if logs are compromised. A more precise framing is "sensitive internal identifier" rather than PII. The more actionable concern is that production logs should not contain identifiers that could be used to correlate payment data. Either drop `customer` from the log line or log it only at `debug` level.
- **No error logging on failure** (`stripe-webhook.controller.ts`): If `constructEvent` throws (bad signature, wrong secret), the exception propagates to the default NestJS exception filter and returns a 400/500 with no contextual log. Wrap in try/catch, log the error with the event type from the raw headers, and return a structured error response so Stripe's dashboard shows a meaningful failure reason.

### Tests

- No tests were added. Required coverage: (1) a unit test for `processEvent` verifying each handled event type and the idempotency short-circuit; (2) a unit test asserting that a missing/invalid signature causes `constructEvent` to throw before `processEvent` is called; (3) an integration test for the endpoint confirming that a request without the `stripe-signature` header returns 400.

### Revised Code

```typescript
// main.ts  — rawBody: true is required so that req.rawBody is populated

async function bootstrap() {
  const app = await NestFactory.create<NestExpressApplication>(AppModule, {
    rawBody: true,  // exposes the raw Buffer on req.rawBody for webhook signature verification
  });
  await app.listen(3000);
}
bootstrap();
```

```typescript
// stripe-webhook.controller.ts

@Controller('webhooks')
export class StripeWebhookController {
  private readonly webhookSecret: string;
  private readonly logger = new Logger(StripeWebhookController.name);

  constructor(
    private readonly paymentService: PaymentService,
    private readonly configService: ConfigService,
  ) {
    const secret = this.configService.get<string>('STRIPE_WEBHOOK_SECRET');
    if (!secret) {
      throw new Error('STRIPE_WEBHOOK_SECRET is not configured');
    }
    this.webhookSecret = secret;
  }

  @Post('stripe')
  async handleStripeWebhook(
    @Headers('stripe-signature') signature: string,
    @Req() req: RawBodyRequest<Request>,
  ): Promise<void> {
    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.rawBody,          // raw Buffer, not JSON.stringify(body)
        signature,
        this.webhookSecret,
      );
    } catch (err) {
      this.logger.error('Stripe signature verification failed', { error: err.message });
      throw new BadRequestException('Invalid Stripe signature');
    }

    await this.paymentService.processEvent(event);
  }
}
```

```typescript
// processed-webhook-event.entity.ts
// The @Unique constraint turns a duplicate eventId INSERT into a DB-level
// constraint violation, making the idempotency check race-safe: a concurrent
// second delivery loses the INSERT rather than silently double-processing.

@Entity('processed_webhook_events')
@Unique(['eventId'])          // unique constraint on eventId
export class ProcessedWebhookEventEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  eventId: string;

  @Column()
  processedAt: Date;
}
```

```typescript
// payment.service.ts

@Injectable()
export class PaymentService {
  private readonly logger = new Logger(PaymentService.name);

  constructor(
    @InjectRepository(SubscriptionEntity)
    private readonly subscriptionRepo: Repository<SubscriptionEntity>,
    @InjectRepository(ProcessedWebhookEventEntity)
    private readonly processedEventRepo: Repository<ProcessedWebhookEventEntity>,
  ) {}

  async processEvent(event: Stripe.Event): Promise<void> {
    // Idempotency: skip events that have already been processed.
    // The unique constraint on eventId means a concurrent duplicate delivery
    // will fail with a constraint violation on save() rather than slipping through.
    const alreadyProcessed = await this.processedEventRepo.findOneBy({ eventId: event.id });
    if (alreadyProcessed) {
      this.logger.debug(`Skipping duplicate Stripe event ${event.id}`);
      return;
    }

    switch (event.type) {
      case 'customer.subscription.updated':
      case 'customer.subscription.deleted': {
        const subscription = event.data.object as Stripe.Subscription;
        await this.subscriptionRepo.update(
          { stripeSubscriptionId: subscription.id },
          {
            status: subscription.status,
            currentPeriodEnd: new Date(subscription.current_period_end * 1000),
          },
        );
        this.logger.log(`Processed Stripe event ${event.id} for subscription ${subscription.id}`);
        // subscription.customer logged only at debug to avoid leaking internal payment identifiers
        this.logger.debug(`Stripe event ${event.id} customer: ${subscription.customer}`);
        break;
      }

      case 'invoice.payment_succeeded': {
        const invoice = event.data.object as Stripe.Invoice;
        // Resolve the subscription linked to the invoice before updating
        if (invoice.subscription) {
          await this.subscriptionRepo.update(
            { stripeSubscriptionId: invoice.subscription as string },
            { status: 'active' },
          );
        }
        this.logger.log(`Processed Stripe event ${event.id} for invoice ${invoice.id}`);
        break;
      }

      default:
        this.logger.debug(`Unhandled Stripe event type: ${event.type}`);
    }

    await this.processedEventRepo.save({ eventId: event.id, processedAt: new Date() });
  }
}
```

</details>
