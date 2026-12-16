# M1.11 — ارزیابی فنی Provider SMS — Phase 0

نوع مأموریت: **Research/Design only**  
وضعیت پیاده‌سازی: **شروع نشده؛ منتظر تصمیم Product Owner**

این گزارش فقط Research و Design است. هیچ فایل پروژه‌ای ایجاد یا تغییر داده نشد، هیچ تستی اجرا نشد، هیچ درخواست واقعی SMS ارسال نشد و هیچ Credential یا Secretی استفاده یا نمایش داده نشد.

---

## 1. Executive Summary

زیرساخت فعلی SMS از نظر **صندوق خروجی، Outbox، BullMQ، Idempotency، Consent، RBAC و Rate Limit داخلی** نسبتاً کامل است، اما از نظر **اتصال واقعی به ارائه‌دهنده، خط فرستنده، تحویل، اعتبار و گزارش هزینه** آماده Production نیست.

نتیجه ارزیابی:

- تنها Provider پیاده‌سازی‌شده `MockSmsProvider` است و `SMS_PROVIDER` هر مقداری جز `mock` را در Startup رد می‌کند.
- قرارداد `SmsProvider` فقط `send` دارد و **sender line، purpose، delivery status، balance و template pattern** را پوشش نمی‌دهد.
- `SmsModule` علاوه بر Worker، توسط API نیز بارگذاری می‌شود و Provider را در API Process می‌سازد؛ با Provider واقعی این کار باعث می‌شود API نیز به Credential پنل نیاز داشته باشد.
- مدل `SmsMessage` فیلدهای لازم برای خط فرستنده، purpose، segments، credit units و زمان‌های تحویل را ندارد.
- هیچ Credit Ledger، Reservation یا مانده اعتبار Tenant وجود ندارد؛ فیلد `SmsMessage.cost` استفاده نمی‌شود و UI اعتبار را صریحاً «ناموجود» نشان می‌دهد.
- هیچ Delivery Polling یا Callback وجود ندارد؛ وضعیت `delivered` در Enum هست ولی هیچ مسیری آن را نمی‌نویسد.
- Marketing Consent Record در API نوشته نمی‌شود؛ بنابراین ارسال Marketing از مسیر عادی عملاً fail-closed است.
- ملی‌پیامک برای ارسال، OTP، Delivery Status، Credit و شماره‌های خط، API رسمی REST دارد؛ ولی **DLR Callback رسمی، Idempotency Key Provider و قیمت واقعی هر پیامک به‌صورت مستند** در منابع عمومی تأیید نشد.
- پیشنهاد نسخه اول: **REST کلاسیک ملی‌پیامک با username + API Key**، فقط در Worker، با Adapter جداگانه؛ کنسول Auth Token و SOAP برای نسخه اول انتخاب نمی‌شوند مگر تصمیم جداگانه Product Owner.
- معماری پیشنهادی: Provider Registry و Sender-Line Registry در Control Plane، انتخاب خط بر اساس `purpose`، عدم Fallback خودکار، Ledger مستقل Tenant، و Polling وضعیت تحویل.

---

## 2. Current Architecture Assessment

### 2.1 SMS Module و Provider Interface

- `apps/api/src/tenant/sms/sms.module.ts`
  - توکن `SMS_PROVIDER`
  - تابع `createSmsProvider()`
  - فقط `MockSmsProvider` پشتیبانی می‌شود؛ مقدار ناشناخته `SmsProviderConfigError` می‌دهد.
  - Provider با `useFactory` ساخته می‌شود.

- `apps/api/src/tenant/sms/sms-provider.ts`
  - Interface `SmsProvider`
  - فقط متد `send(request: SmsSendRequest): Promise<SmsProviderResult>`
  - `SmsSendRequest` شامل `to`, `body`, `category`, `idempotencyKey?` است.
  - هیچ فیلد `sender`, `purpose`, `country`, `lineId` ندارد.
  - نتیجه فقط `accepted`, `retryable`, `permanent` است.

**نکته مهم:** `apps/api/src/app.module.ts` نیز `SmsModule` را Import می‌کند. در نتیجه API Process هم Provider را می‌سازد، هرچند `SmsService` آن را Inject نمی‌کند. با Provider واقعی، Credential پنل در API Process نیز بارگذاری می‌شود.

### 2.2 Mock SMS Provider

- `apps/api/src/tenant/sms/mock-sms.provider.ts`
  - `MockSmsProvider.name = "mock"`
  - درخواست `POST {baseUrl}/send` با `{to, text}`
  - Timeout پیش‌فرض: `DEFAULT_SMS_TIMEOUT_MS = 5_000`
  - HTTP 5xx: `retryable` با `provider_5xx`
  - HTTP 4xx: `permanent` با `provider_4xx`
  - `id` عددی یا رشته‌ای را `providerMessageId` می‌کند.
  - `category` و `idempotencyKey` را به Provider نمی‌فرستد.
  - هیچ Vendor Error Body را Log یا Persist نمی‌کند.

### 2.3 SMS Service و مسیر ارسال

- `apps/api/src/tenant/sms/sms.controller.ts`
  - `POST /api/v1/sms/send`
  - Permission: `sms:send`
  - پاسخ `202`
  - هدر `Idempotency-Key` الزامی است.
  - `GET /api/v1/sms/messages`، `GET /api/v1/sms/messages/:id` و `GET /api/v1/sms/templates` با `sms:read`.

- `apps/api/src/tenant/sms/sms.service.ts`
  - کلاس `SmsService`
  - `sendSms()`:
    1. اعتبارسنجی `Idempotency-Key`
    2. Parse و اعتبارسنجی Body
    3. ساخت Request Hash
    4. Claim Idempotency در Transaction
    5. خواندن Customer
    6. بررسی Consent
    7. خواندن Template
    8. اعمال Rate Limitهای SMS
    9. ایجاد `SmsMessage` با وضعیت `queued`
    10. ایجاد `OutboxEvent` با event `sms.send_requested`
    11. نوشتن Audit با Phone Masked
    12. ذخیره پاسخ Idempotent
  - API هیچ ارسال همزمان به Provider انجام نمی‌دهد.

- UI:
  - `apps/web/components/sms/sms-send-form.tsx`
    - فقط Customer را انتخاب می‌کند؛ انتخاب Sender Line ندارد.
  - `apps/web/lib/api/sms.ts`
    - Credit Endpoint ندارد و صریحاً می‌گوید `/sms/credits` وجود ندارد.
  - `apps/web/components/sms/sms-view.tsx`
    - Panel اعتبار را با وضعیت «در حال حاضر از سرویس دریافت نمی‌شود» نمایش می‌دهد.

### 2.4 Outbox و BullMQ Worker

- `apps/api/src/worker/outbox-relay.ts`
  - `OutboxRelay`
  - هر 2 ثانیه اجرا می‌شود.
  - هر بار حداکثر 50 Event برای هر Tenant.
  - Claim با `FOR UPDATE SKIP LOCKED`.
  - BullMQ job id = Outbox Event ID.
  - Queue: `sms-send`
  - Job name: `sms.send`

- `apps/api/src/worker/job-contract.ts`
  - Payload فقط شامل شناسه‌هاست: `tenantId`, `messageId`, `eventId`, `source`, `v`.
  - `attempts: 5`
  - `backoff: exponential` با Delay اولیه 1 ثانیه.
  - Job IDهای Deterministic برای Relay و Reconciliation.

- `apps/api/src/worker/sms-processor.ts`
  - کلاس `SmsProcessor`
  - ترتیب تصمیم:
    1. اعتبارسنجی Payload
    2. Resolve Tenant از Control Plane
    3. Advisory Lock روی Message
    4. خواندن پیام از Tenant DB
    5. فقط وضعیت `queued` قابل ارسال است.
    6. بررسی مجدد Consent
    7. فراخوانی Provider بیرون از Transaction
    8. Persist وضعیت `sent`, `failed` یا `blocked`

- `apps/api/src/worker/reconciler.ts`
  - هر 5 دقیقه.
  - حداکثر 50 پیام `queued` قدیمی‌تر از 10 دقیقه برای هر Tenant.
  - Job ID: `reconcile-<messageId>`.

- `apps/api/src/worker/main.ts`
  - Worker Concurrency پیش‌فرض: 2
  - Heartbeat هر 15 ثانیه.
  - Retry از طریق BullMQ.

### 2.5 مدل‌های دیتابیس SMS

- `packages/db-tenant/prisma/schema.prisma`
  - Enum `SmsCategory`: `transactional`, `marketing`
  - Enum `SmsStatus`: `queued`, `sent`, `delivered`, `failed`, `blocked`
  - مدل `SmsTemplate`
  - مدل `SmsMessage`
  - مدل `ConsentRecord`
  - فیلدهای `Customer`:
    - `smsOptOut`
    - `marketingOptIn`

- `SmsMessage` فعلی شامل:
  - `customerId`, `templateId`, `campaignId`
  - `category`, `toPhone`, `body`, `status`
  - `provider`, `providerMessageId`, `errorCode`
  - `cost` — عملاً استفاده نشده
  - `sentAt`, `deliveredAt`
  - `createdBy`, `createdAt`
  - `updatedAt` ندارد.
  - `purpose`, `senderLineId`, `senderPhone`, `segments`, `creditUnits` ندارد.

### 2.6 وضعیت پیام و انتقال وضعیت

- Worker فقط این وضعیت‌ها را می‌نویسد:
  - `sent` بعد از پذیرش Provider
  - `failed` در خطای دائمی یا اتمام Retry
  - `blocked` در Consent منقضی یا Customer حذف‌شده
- `delivered` هرگز نوشته نمی‌شود؛ نه Polling دارد، نه Callback.
- `SmsMessage.deliveredAt` فقط خوانده می‌شود و در UI نمایش داده می‌شود.
- ETag جزئیات پیام از `createdAt` ساخته می‌شود:
  - `sms.service.ts` حدود خط 447
  - با تغییر وضعیت تحویل، ETag تغییر نمی‌کند. این مورد پس از افزودن Delivery Polling باید اصلاح شود.

### 2.7 Rate Limiting و Retry

- `packages/config/src/rate-limit.ts`
  - Policyهای SMS:
    - `sms.tenant`: 60 درخواست در 60 ثانیه
    - `sms.user`: 20 درخواست در 60 ثانیه
    - `sms.recipient`: 5 درخواست در 10 دقیقه
    - `sms.daily-tenant`: 500 درخواست در 24 ساعت
  - Failure Mode: `fail-closed`
  - `POST /sms/send` از Rate Limit عمومی Exempt است، ولی سرویس Policyهای SMS را اجرا می‌کند.
  - این Daily Cap یک Policy داخلی Redis است، نه محدودیت Provider.
  - با Restart یا Flush شدن Redis، پنجره Daily Reset می‌شود؛ در Comment کد نیز ذکر شده است.

- Retry فعلی:
  - 5 Attempt
  - Exponential 1s → 2s → 4s → 8s
  - Retryable: Timeout، Network، HTTP 5xx
  - Permanent: HTTP 4xx، Malformed Response، Invalid Recipient
  - Retry بعد از آخرین Attempt: `failed` با `RETRIES_EXHAUSTED`

**محدودیت مهم:** Melipayamak خطاهای Business را اغلب با HTTP 200 و فیلدهای `RetStatus`/`Value` برمی‌گرداند. Adapter باید این‌ها را Parse و دسته‌بندی کند؛ صرفاً HTTP Status کافی نیست.

### 2.8 Idempotency و جلوگیری از ارسال تکراری

- در API:
  - `Idempotency-Key` الزامی
  - Request Hash
  - Claim در Tenant DB
  - Replay پاسخ ذخیره‌شده
  - در `apps/api/src/tenant/common/idempotency.ts`: `claimIdempotency`, `storeIdempotencyResponse`, `requireIdempotencyKey`

- در Worker:
  - Advisory Lock روی Message
  - Job ID Deterministic Relay
  - `status = 'queued'` شرط تمام Writeها
  - Reconciler برای پیام‌های Leftover

- محدودیت واقعی:
  - Provider API ملی‌پیامک Idempotency Key مستند ندارد.
  - `idempotencyKey` فعلی فقط به Provider Hint داده می‌شود و Mock آن را استفاده نمی‌کند.
  - در Crash پس از پذیرش Provider و پیش از Persist، ارسال دوباره ممکن است.
  - سیستم فعلی **At-least-once** است، نه Exactly-once.
  - این محدودیت در `docs/implementation/m1.6-decision-record.md` نیز ثبت شده است.

### 2.9 ثبت خطا و گزارش وضعیت ارسال

- `error_code` فقط کدهای نمادین داخلی دارد:
  - `PROVIDER_REJECTED`
  - `INVALID_RECIPIENT`
  - `MALFORMED_PROVIDER_RESPONSE`
  - `RETRIES_EXHAUSTED`
  - `OPTED_OUT`
  - `MARKETING_CONSENT_REQUIRED`
  - `CUSTOMER_NOT_FOUND`
- Raw Provider Body یا Error Text ذخیره یا Log نمی‌شود.
- API خروجی Provider Message ID را افشا نمی‌کند.
- History فقط شماره Masked دارد؛ Body فقط در Detail برگردانده می‌شود.
- هیچ Delivery Report Polling یا Callback وجود ندارد.
- UI Status detail را از DB می‌خواند، اما `delivered` همیشه عملاً خالی است.

### 2.10 تنظیمات فعلی SMS و Environment Variables

- `packages/config/src/sms.ts`
  - `SMS_PROVIDER` — پیش‌فرض `mock`
  - `SMS_PROVIDER_URL` — پیش‌فرض `http://127.0.0.1:4010`
  - `SMS_PROVIDER_TIMEOUT_MS` — پیش‌فرض 5000

- Worker:
  - `SMS_WORKER_CONCURRENCY` — پیش‌فرض 2
  - `SMS_RELAY_INTERVAL_MS` — پیش‌فرض 2000
  - `SMS_RECONCILE_INTERVAL_MS` — پیش‌فرض 300000
  - `SMS_WORKER_HEARTBEAT_FILE` — پیش‌فرض `/tmp/sms-worker-heartbeat`

- هیچ متغیر Credential Provider فعلی وجود ندارد.
- Provider Configuration فقط Environment است؛ Database یا Admin UI ندارد.
- `docker-compose.yml` در API و Worker هر دو `SMS_PROVIDER_URL` را به Mock Gateway اشاره می‌دهد.

### 2.11 RBAC مرتبط با SMS

- `packages/shared/src/permissions.ts`
  - Permissionهای Canonical:
    - `sms:read`
    - `sms:send`
    - `sms:manage`
  - نقش‌ها:
    - `owner`: هر سه Granted
    - `manager`: `sms:send` و `sms:read` Granted؛ `sms:manage` Denied
    - `employee`: هر سه Denied
    - `custom`: Configurable

- Routeهای موجود:
  - `GET /sms/messages` → `sms:read`
  - `GET /sms/messages/:id` → `sms:read`
  - `GET /sms/templates` → `sms:read`
  - `POST /sms/send` → `sms:send`

- `sms:manage` در Permission Matrix وجود دارد، اما Route یا Controller برای Template Write/Provider Management فعلاً وجود ندارد.

- Platform RBAC جداگانه است:
  - `apps/api/src/platform/platform-permissions.ts`
  - 11 Permission پلتفرمی
  - هیچ Permission برای مدیریت Provider یا Sender Line وجود ندارد.
  - نقش‌ها: `platform_admin`, `platform_support`, `platform_billing`

### 2.12 Consent، Opt-out و Marketing Opt-in

- `Customer.smsOptOut`
- `Customer.marketingOptIn`
- `ConsentRecord` با نوع `marketing_sms`
- در `SmsService`:
  - Transactional: فقط `smsOptOut` را چک می‌کند.
  - Marketing:
    - Customer باید وجود داشته باشد.
    - `smsOptOut` نباید true باشد.
    - `marketingOptIn` باید true باشد.
    - آخرین `ConsentRecord` از نوع `marketing_sms` باید `granted = true` باشد.
    - عدم وجود Consent Record = عدم رضایت؛ Fail-closed.

- Worker بلافاصله قبل از Provider دوباره Consent را می‌خواند.
- ارسال Marketing به شماره بدون Customer ممنوع است.
- **شکاف مهم:** در کل Source Code، مسیر Application برای ایجاد `ConsentRecord` وجود ندارد. تست‌ها آن را مستقیم در DB Insert می‌کنند. بنابراین در مسیر عادی، Marketing SMS عملاً نمی‌تواند انجام شود، حتی اگر `marketingOptIn` در Customer تنظیم شود.

---

## 3. Official Provider API Findings

منابع بررسی‌شده:

- https://github.com/Melipayamak/Webservices
- https://github.com/Melipayamak/melipayamak-node
- https://docs.melipayamak.com/webservice-rest/rest-start/rest-introduction?lang=fa
- https://docs.melipayamak.com/webservice-rest/rest-sending/rest-send-sms?lang=fa
- https://docs.melipayamak.com/webservice-rest/rest-sending/rest-send-otp?lang=fa
- https://docs.melipayamak.com/webservice-rest/rest-reports/rest-get-deliveries?lang=fa
- https://www.melipayamak.com/api/getcredit/
- https://www.melipayamak.com/api/getnumbers/
- https://www.melipayamak.com/api/getdeliveries2/
- https://www.melipayamak.com/line/
- https://www.melipayamak.com/rules/
- https://www.melipayamak.com/help/sharedwebserviceguide/

### 3.1 احراز هویت

- REST کلاسیک:
  - Base URL: `https://rest.payamak-panel.com`
  - اکثر متدها `POST` با JSON.
  - فیلدهای `username` و `password`
  - در مستندات رسمی، `password` همان **API Key** پنل است، نه رمز ورود اصلی پنل.
  - توصیه: Credential Store فقط `username` و `apiKey` را نگه دارد.

- SOAP:
  - Base: `https://api.payamak-panel.com/post/Send.asmx`
  - WSDL در دسترس است.
  - SOAP متدهای بیشتری دارد، اما برای ارسال، OTP، وضعیت، اعتبار و شماره‌ها REST کافی است.
  - توصیه نسخه اول: REST JSON؛ افزودن Dependency SOAP لازم نیست.

- کنسول ملی‌پیامک:
  - REST + Auth Token
  - Sample رسمی blog: `https://console.melipayamak.com/api/send/simple/{token}`
  - توکن در Path URL قرار می‌گیرد.
  - مستندات کامل متدهای کنسول نیازمند ورود به پنل/کنسول است و از منابع عمومی کامل تأیید نشد.
  - **UNVERIFIED:** کامل بودن قرارداد REST کنسول، Delivery Status، Credit، Sender Numbers و Rate Limitهای آن.
  - توصیه نسخه اول: استفاده از REST کلاسیک با API Key؛ مگر Product Owner استفاده از کنسول را انتخاب کند.

### 3.2 Endpointهای ارسال

- ارسال ساده/تکی:
  - `POST /api/SendSMS/SendSMS`
  - ورودی: `username`, `password`, `to`, `from`, `text`, `isflash`
  - خروجی: `Value` (recId در موفقیت)، `RetStatus`, `StrRetStatus`

- ارسال OTP:
  - `POST /api/SendSMS/SendOTP`
  - ورودی: `username`, `password`, `to`, `from`, `code`
  - خروجی: `Value`, `RetStatus`, `StrRetStatus`
  - مستندات رسمی می‌گویند OTP از خط مجاز و بدون تأیید متن انجام می‌شود.
  - مناسب برای `purpose = otp`؛ نباید با پیام متنی معمولی مخلوط شود.

- ارسال گروهی:
  - `POST /api/SendSMS/SendMultipleSMS`
  - آرایه `to` و `text`
  - حداکثر 100 ردیف در هر درخواست
  - خروجی `Result[]` با `Mobile`, `ReqID`, `ReqStatus`, `Status`, `Message`
  - برای Pipeline فعلی که هر Message یک گیرنده دارد لازم نیست؛ می‌توان در آینده برای Bulk استفاده کرد.

- ارسال خدماتی با الگو:
  - `POST /api/SendSMS/BaseServiceNumber`
  - ورودی شامل `text`, `to`, `bodyId`
  - برای خطوط خدماتی با متن تأییدشده کاربرد دارد.
  - **UNVERIFIED:** اینکه برای هر خط خدماتی، ارسال Free Text مجاز است یا الزاماً باید Pattern استفاده شود؛ باید با پنل واقعی تأیید شود.

### 3.3 دریافت شناسه Provider

- در `SendSMS` و `SendOTP`، مقدار `Value` در موفقیت شناسه Record یا لیست شناسه‌هاست.
- این مقدار باید در `sms_messages.provider_message_id` ذخیره شود.
- شناسه، **پذیرش درخواست** را نشان می‌دهد؛ تحویل به گوشی را تأیید نمی‌کند.

### 3.4 وضعیت ارسال و تحویل

- `POST /api/SendSMS/GetDeliveries`
  - برای یک `recID`
  - با `username` و `password`
- `POST /api/SendSMS/GetNewDeliveries`
  - برای آرایه `recID`
  - با `username` و `password`
  - ترتیب خروجی مطابق ورودی.
- `POST /api/SendSMS/GetDeliveries2`
  - برای یک `recID`
  - در مستندات رسمی، فقط `recID` می‌گیرد و عمومی است.
  - توصیه: استفاده نکنیم؛ Query احراز‌شده `GetDeliveries`/`GetNewDeliveries` از نظر امنیتی مناسب‌تر است.

کدهای وضعیت تحویل:

- `0`: ارسال‌شده به مخابرات
- `1`: رسیده به گوشی
- `2`: نرسیده به گوشی
- `3`: خطای مخابراتی
- `5`: خطای نامشخص
- `8`: رسیده به مخابرات
- `16`: نرسیده به مخابرات
- `35`: شماره در لیست سیاه
- `100`: وضعیت نامشخص
- `200`: ارسال‌شده
- `300`: فیلترشده
- `400`: در صف ارسال
- `500`: توسط اپراتور پذیرفته نشده

فقط کد `1` می‌تواند مبنای `delivered` باشد. کدهای `0`, `8`, `200`, `400` وضعیت‌های میانی/پذیرفته‌شده هستند و نباید `delivered` تلقی شوند.

### 3.5 Delivery Report / Callback

- در مستندات رسمی عمومی، **Callback یا Webhook برای تحویل پیامک پیدا نشد**.
- آنچه مستند است، Polling با `GetDeliveries`/`GetNewDeliveries` است.
- `GetDeliveries2` یک Query عمومی است، نه Callback.
- **UNVERIFIED:** وجود DLR Callback در پنل کنسول یا قرارداد قراردادی با پشتیبانی ملی‌پیامک.
- توصیه نسخه اول: Polling؛ هیچ Endpoint عمومی Callback در نسخه اول ایجاد نشود.

### 3.6 موجودی اعتبار پنل

- `GetCredit`:
  - موجودی پنل بر حسب تعداد پیامک (Message Units)
- `GetCredit2`:
  - موجودی ریالی
- این‌ها اعتبار **حساب پنل ملی‌پیامک** هستند، نه اعتبار Tenantها.
- **UNVERIFIED:** دقت واحدها در پنل فعلی و رفتار مالیات/تعرفه.

### 3.7 شماره‌های فرستنده

- `GetUserNumbers`:
  - لیست شماره‌های اختصاصی پنل
  - REST و SOAP نمونه دارند.
  - **UNVERIFIED:** ساختار دقیق JSON و اینکه آیا نوع خط یا قابلیت خط را برمی‌گرداند.
  - به نظر می‌رسد API فقط شماره را برمی‌گرداند؛ نوع و کاربرد خط باید توسط اپراتور/پنل تأیید و در سیستم ثبت شود.

### 3.8 Rate Limit و محدودیت‌های IP

- خطاهای مرتبط:
  - `-108`: IP به دلیل تلاش‌های ناموفق مسدود شده
  - `-109`: تنظیم IP مجاز برای API الزامی است
  - `-110`: استفاده از API Key به جای رمز الزامی است
  - `-111`: IP درخواست‌کننده مجاز نیست
  - `-112`: دسترسی Web Service حساب غیرفعال است
- IP Allowlist در پنل قابل تنظیم است.
- محدودیت‌های روزانه/حجمی:
  - `3`: محدودیت ارسال روزانه
  - `4`: محدودیت حجم ارسال
  - `19`: سقف ارسال روزانه API
- **UNVERIFIED:** عدد دقیق این محدودیت‌ها در مستندات عمومی منتشر نشده؛ باید بر اساس پنل واقعی و قرارداد حساب تعیین شود.
- توصیه: IP خروجی Worker/Pilot ثابت و در پنل Allowlist شود؛ برای Staging و Production مقادیر جداگانه.

### 3.9 خطوط خدماتی و تبلیغاتی

از قوانین و صفحات رسمی:

- خطوط عمومی/تبلیغاتی:
  - برای ارسال تبلیغاتی
  - ارسال از خطوط عمومی از طریق Web Service ممکن نیست؛ خطای `9`.
- خطوط تبلیغاتی:
  - ارسال فقط در بازه `08:00` تا `22:00` مجاز است.
  - ارسال در بازه `22:00` تا `08:00` ممنوع است.
  - به لیست سیاه مخابرات ارسال نمی‌شود.
- خطوط خدماتی:
  - برای اطلاع‌رسانی، OTP و تراکنشی
  - امکان ارسال به لیست سیاه دارد.
  - شرایط خدماتی‌شدن و تأیید مدارک باید از پنل/پشتیبانی تأیید شود.
  - وب‌سرویس خدماتی اشتراکی معمولاً با الگوی تأییدشده کار می‌کند.
- **UNVERIFIED:** رفتار دقیق هر خط در حساب واقعی، امکان Free Text، الزام Pattern، محدودیت محتوا و لینک.

### 3.10 خطاهای بازگشتی

خطاهای کلیدی در گروه‌ها:

- احراز هویت/پیکربندی:
  - `0`, `10`, `12`, `-110`, `-111`, `-112`, `-109`, `-108`
- اعتبار/محدودیت:
  - `2`, `3`, `4`, `19`
- خط فرستنده:
  - `5`, `6`, `9`
- گیرنده/محتوا:
  - `7`, `11`, `14`, `15`, `16`, `17`, `18`, `35`
- خطای داخلی/پارامتر:
  - `-100`, `-1`

نکته مهم: مستندات نشان می‌دهند بعضی خطاها با HTTP 200 و `RetStatus`/`Value` غیرموفق برمی‌گردند. Adapter باید هم `RetStatus` و هم `Value` را بررسی کند و تنها HTTP Status را مبنا قرار ندهد.

---

## 4. Current Gaps

### Critical / Production Blocking

- فقط Provider Mock وجود دارد؛ Adapter واقعی ملی‌پیامک نیست.
- Provider در API Process نیز ساخته می‌شود؛ Credential واقعی باید فقط در Worker باشد.
- هیچ Sender Line Registry و Routing بر اساس `purpose` وجود ندارد.
- هیچ Credit Ledger و Reservation وجود ندارد؛ `cost` استفاده نمی‌شود.
- هیچ Delivery Polling یا Callback وجود ندارد؛ `delivered` هرگز نوشته نمی‌شود.
- هیچ Provider Rate Limiter یا مدیریت محدودیت روزانه Provider وجود ندارد.
- Marketing Consent Record در API نوشته نمی‌شود؛ Marketing عملاً fail-closed است.
- هیچ Provider Account Management با Permission پلتفرمی و Audit وجود ندارد.
- هیچ Template Pattern Binding برای خطوط خدماتی/الزامی وجود ندارد.
- هیچ Provider Balance Snapshot یا هشدار کمبود اعتبار وجود ندارد.

### High / Reliability and Data

- قرارداد `SmsProvider` فقط `send` است و Delivery/Balance/Sender Line را ندارد.
- Business Errorهای HTTP 200 باید Parse شوند؛ Adapter فعلی فقط Mock است.
- Retry فعلی برای محدودیت‌های Provider (روزانه/حجم/نرخ) مناسب نیست؛ 5 Attempt با Backoff کوتاه برای سقف روزانه کافی نیست.
- زمان‌بندی قطعی Timeout/Network می‌تواند منجر به ارسال دوباره شود؛ Provider Idempotency ندارد.
- `smsSegments` فعلی برای پیام‌های Multi-part دقیق نیست:
  - GSM-7: 160/70 بر اساس ASCII/غیر ASCII
  - در واقع برای Multi-part، اندازه هر Segment 153/67 است.
  - این موضوع بر Reservation و هزینه اثر می‌گذارد.
- `SmsMessage.updatedAt` ندارد؛ ETag بر اساس `createdAt` است و با تغییر وضعیت تحویل تغییر نمی‌کند.
- `SmsMessage.cost` معنای مشخص و استفاده‌ای ندارد.
- `business_settings.sms_sender` وجود دارد اما در Pipeline استفاده نمی‌شود؛ نباید به‌عنوان منبع اعتماد Routing استفاده شود.
- **Potential Reliability Risk:** Reconciler از Job ID ثابت `reconcile-<messageId>` استفاده می‌کند. رفتار BullMQ در صورت وجود Job قبلی Failed/Completed با همان ID باید در Runtime تأیید شود؛ ممکن است Add مجدد Dedup شود و Attempt جدید نسازد.

### Medium / Compatibility

- `SmsMessage` فیلدهای Purpose/Line/Segments/Credit ندارد.
- `SmsTemplate` فیلد Provider Pattern ندارد.
- `sms:manage` وجود دارد ولی Route ندارد.
- Platform Permissionهای SMS Provider وجود ندارد.
- پیام خطای Phone در `sms.service.ts` فقط «Iranian mobile number» است؛ هرچند `normalizePhone` در `packages/shared/src/phone.ts` E.164 بین‌المللی را پشتیبانی می‌کند.
- Provider Configuration فقط Environment است؛ چرخش Credential و Hot Reload ندارد.

---

## 5. Proposed Adapter Architecture

### 5.1 جریان پیشنهادی

```text
POST /api/v1/sms/send
  → SmsService
  → Idempotency Claim (tenant DB)
  → Consent/Template Validation
  → SMS Routing Service
      → انتخاب Sender Line بر اساس purpose
  → Credit Ledger Reserve (central DB)
  → SmsMessage + OutboxEvent (tenant DB)
  → 202

OutboxRelay
  → BullMQ `sms-send`

SmsWorker
  → Tenant Resolve
  → Advisory Lock
  → Load Message
  → Consent Recheck
  → Sender Line Revalidate
  → Provider Rate Limit / Quiet Hours
  → Provider Adapter.send()
  → Persist sent/failed/blocked/unknown
  → Credit Ledger Settle/Release (central DB)

Delivery Poller
  → GetNewDeliveries
  → Update delivered/failed
  → Update delivered_at / updated_at

Balance Poller
  → GetCredit / GetCredit2
  → Provider Balance Snapshot
  → Low Balance Alert
```

### 5.2 فایل‌ها و ماژول‌های پیشنهادی

- `apps/api/src/tenant/sms/sms-provider.ts` — گسترش Interface
- `apps/api/src/tenant/sms/sms-provider.factory.ts` — ساخت Provider فقط برای Worker
- `apps/api/src/tenant/sms/sms-provider.registry.ts` — انتخاب Adapter بر اساس Provider Code
- `apps/api/src/tenant/sms/melipayamak/melipayamak-rest.client.ts` — Transport و HTTP
- `apps/api/src/tenant/sms/melipayamak/melipayamak.provider.ts` — Adapter و Error Mapping
- `apps/api/src/tenant/sms/sms-routing.service.ts` — انتخاب Sender Line
- `apps/api/src/tenant/sms/sms-segments.ts` — محاسبه دقیق Segment
- `apps/api/src/worker/sms-processor.ts` — استفاده از نتیجه جدید Provider
- `apps/api/src/worker/sms-delivery-poller.ts` — Polling وضعیت تحویل
- `apps/api/src/worker/sms-balance-poller.ts` — Snapshot اعتبار پنل
- `apps/api/src/platform/sms/...` — مدیریت Provider/Line در آینده، فقط با Permission پلتفرمی

**مهم:** `apps/api/src/tenant/sms/sms.module.ts` نباید `SMS_PROVIDER` را در API Process بسازد. API فقط `SmsService` را می‌گیرد؛ Worker Factory را از ماژول جدا فراخوانی می‌کند.

### 5.3 قرارداد پیشنهادی Provider

```ts
interface SmsProvider {
  readonly code: string;
  readonly capabilities: SmsProviderCapabilities;

  send(request: SmsSendRequest): Promise<SmsProviderResult>;
  getDeliveries(
    providerMessageIds: string[]
  ): Promise<SmsDeliveryResult[]>;

  getAccountBalance?(): Promise<SmsAccountBalance>;
  listSenderLines?(): Promise<SmsProviderLine[]>;
}
```

`SmsSendRequest` پیشنهادی:

- `to`
- `body`
- `category`
- `purpose`: `otp | transactional | marketing`
- `senderLine`: شماره خط انتخاب‌شده
- `providerBodyId?`: برای Pattern
- `idempotencyKey?`: فقط برای Logging/Hint داخلی؛ **نباید فرض شود Provider آن را تضمین می‌کند.**

`SmsProviderResult` پیشنهادی:

- `accepted` + `providerMessageId`
- `retryable` + `code` + `retryAfterSeconds?`
- `permanent` + `code`
- `config_error` + `code`
- `ambiguous` + `code`

نمونه کدهای نرمال‌شده:

- `PROVIDER_TIMEOUT`
- `PROVIDER_NETWORK_ERROR`
- `PROVIDER_5XX`
- `PROVIDER_AUTH_FAILED`
- `PROVIDER_IP_NOT_ALLOWED`
- `PROVIDER_ACCOUNT_INACTIVE`
- `PROVIDER_SENDER_INVALID`
- `PROVIDER_SENDER_NOT_ALLOWED`
- `PROVIDER_CREDIT_EXHAUSTED`
- `PROVIDER_DAILY_LIMIT`
- `PROVIDER_VOLUME_LIMIT`
- `PROVIDER_RATE_LIMIT`
- `PROVIDER_MESSAGE_FILTERED`
- `PROVIDER_RECIPIENT_BLACKLISTED`
- `PROVIDER_INVALID_RECIPIENT`
- `PROVIDER_MALFORMED_RESPONSE`
- `PROVIDER_CONFIG_ERROR`

### 5.4 مسئولیت Adapter در مقابل Service/Worker

**در Provider Adapter:**

- احراز هویت
- HTTPS و Timeout
- ساخت Request مخصوص Provider
- Parse کردن Envelope مخصوص Provider
- استخراج `providerMessageId`
- تبدیل Errorهای Provider به Codeهای داخلی
- Query وضعیت تحویل
- Query اعتبار پنل
- Query شماره‌های خط، در صورت وجود
- عدم افشای Raw Response

**در SMS Service / API:**

- اعتبارسنجی ورودی
- Idempotency
- Consent و Opt-out
- Template Rendering
- انتخاب `purpose`
- انتخاب Sender Line بر اساس Policy
- Reservation اعتبار
- ایجاد Message و Outbox
- Audit

**در Worker:**

- Resolve Tenant
- Advisory Lock
- خواندن Message
- Recheck Consent
- Revalidate Sender Line
- اعمال Rate Limit Provider
- فراخوانی Adapter
- Persist نتیجه
- Retry/Defer/Fail
- Settle/Release اعتبار
- Polling تحویل

Adapter نباید Tenant DB، Ledger، Queue یا Policy را بشناسد. Worker نباید مستقیماً نام Endpoint یا ساختار JSON ملی‌پیامک را بداند.

---

## 6. Multi-Sender Design

### 6.1 اصل طراحی

- یک پنل ملی‌پیامک می‌تواند چند خط داشته باشد.
- هر خط其特征های متفاوت دارد: نوع خط، کاربرد مجاز، قابلیت OTP، قابلیت Delivery Report، محدودیت ساعتی، محدودیت روزانه.
- سیستم باید **بر اساس Purpose پیام** خط را انتخاب کند، نه بر اساس ورودی آزاد کاربر.
- هیچ Fallback خودکار به خط دیگر مجاز نیست، مگر خط جایگزین برای همان Purpose صریحاً مجاز باشد.

### 6.2 مدل Sender Line پیشنهادی

فیلدهای هر خط:

- `id`: UUID داخلی
- `providerId`: ارجاع به Provider Account
- `lineNumber`: شماره خط نرمال‌شده
- `lineType`: نوع خط، مثلاً:
  - `service_dedicated`
  - `service_shared`
  - `advertising_dedicated`
  - `general_public`
  - `unknown`
- `allowedPurposes`: مجموعه‌ای از `otp`, `transactional`, `marketing`
- `supportsOtp`
- `supportsTemplatePattern`
- `supportsFreeText`
- `supportsDeliveryReport`
- `supportsMultipleRecipients`
- `active`
- `priority`
- `allowFailover`
- `countryCodes`: برای آینده، مثلاً `["IR"]`
- `sendWindow`: پنجره مجاز ارسال، در صورت وجود
- `dailyLimit` / `hourlyLimit` / `rateLimit`: مقادیر قابل تنظیم؛ مقدار عددی توسط Product Owner/Provider تعیین شود.
- `metadata`: اطلاعات عملیاتی غیرحساس
- `createdAt`, `updatedAt`

**نکته:** `GetUserNumbers` فقط شماره را می‌دهد؛ نوع خط، قابلیت OTP و مجاز بودن Marketing باید از پنل واقعی تأیید و دستی ثبت شود.

### 6.3 گروه‌های پیام

- `otp`: کد یک‌بارمصرف و احراز هویت
- `transactional`: اطلاع‌رسانی، یادآوری نوبت، وضعیت سفارش
- `marketing`: تبلیغات و بازاریابی

پیشنهاد: `SmsCategory` فعلی (`transactional`/`marketing`) برای Consent/Billing حفظ شود، اما فیلد جداگانه `purpose` اضافه شود تا OTP از Transactional معمولی جدا شود.

### 6.4 الگوریتم انتخاب خط

1. `purpose` را سمت سرور تعیین کن؛ از ورودی Client به‌عنوان منبع اعتماد استفاده نکن.
2. Provider Account فعال را پیدا کن.
3. خطوط فعال با `allowedPurposes` شامل `purpose` را فیلتر کن.
4. `countryCode` مقصد را با `countryCodes` خط تطبیق بده.
5. قابلیت‌های لازم را چک کن؛ مثال:
   - OTP: `supportsOtp`
   - Marketing: `supportsMarketing` و پنجره ارسال
6. اگر Tenant Assignment وجود دارد، فقط خطوط مجاز همان Tenant را در نظر بگیر.
7. بر اساس `priority` مرتب کن؛ در تساوی، `id` به‌عنوان Tie-breaker.
8. اگر هیچ خطی نبود:
   - `503 SMS_SENDER_LINE_UNAVAILABLE` یا خطای Configuration
   - هیچ حدس یا Fallback خودکاری انجام نشود.
9. خط انتخاب‌شده را در `sms_messages` به‌صورت Snapshot ذخیره کن:
   - `sender_line_id`
   - `sender_phone`
10. در Worker، خط را دوباره Validate کن. اگر غیرفعال شده باشد، بدون رجوع خودکار به خط دیگر Fail شود.

### 6.5 Fallback

- `allowFailover` پیش‌فرض `false`.
- Fallback فقط در صورتی مجاز است که:
  - هر دو خط برای همان Purpose مجاز باشند.
  - خط جایگزین برای همان Country/Type مجاز باشد.
  - Policy صریح Product Owner وجود داشته باشد.
- استفاده از `SmartSMS` ملی‌پیامک که خط پشتیبان خودکار دارد، در نسخه اول توصیه نمی‌شود؛ چون رفتار Fallback آن با Policy داخلی ما شفاف نیست.
- `business_settings.sms_sender` نباید مستقیماً به Provider فرستاده شود؛ این فیلد Tenant-editable است و منبع مناسبی برای Routing امن نیست. پیشنهاد: Deprecate یا فقط به‌عنوان Preference نمایشی، بدون اثر ارسال.

### 6.6 تخصیص خط به Tenant

- نسخه اول: Routing پلتفرمی بر اساس Purpose کافی است.
- در صورت نیاز Product Owner به انتخاب خط توسط هر کسب‌وکار:
  - جدول `sms_tenant_line_policies` یا Assignment ایجاد شود.
  - فقط خطوطی که پلتفرم به Tenant اختصاص داده قابل انتخاب باشند.
  - Tenant حق ایجاد یا تغییر Line Number ندارد.

---

## 7. Delivery Status and Error Handling

### 7.1 نگاشت وضعیت Provider به وضعیت داخلی

- `1` → `delivered`
- `2`, `3`, `5`, `16`, `35`, `300`, `500` → `failed`
- `0`, `8`, `200`, `400` → هنوز در حال پردازش؛ وضعیت `sent` باقی می‌ماند.
- `100` → Unknown؛ نباید `delivered` شود.
- `-2`, `-3`, `-10` → خطای Query؛ وضعیت پیام تغییر نکند، Alert شود.

### 7.2 Error Mapping پیشنهادی

- **Transient / قابل Retry:**
  - Timeout
  - Network Error
  - HTTP 5xx
  - Malformed Response موقت
- **Operational / Defer:**
  - `2`: اعتبار پنل کم است
  - `3`: محدودیت روزانه
  - `4`: محدودیت حجم
  - `19`: سقف روزانه API
  - این‌ها نباید با Backoff 1-8 ثانیه‌ای پنج بار تلاش شوند. باید Job با `retryAfter`/زمان بعدی Defer شود و Alert پنل ارسال شود.
- **Configuration / Permanent:**
  - `-112`, `-111`, `-110`, `-109`, `-108`
  - `0`, `10`, `12`
  - `5`, `6`, `9`
  - این خطاها Retry ندارند؛ خط/حساب باید اصلاح شود.
- **Message / Recipient / Permanent:**
  - `7`: محتوای فیلترشده
  - `11`: ارسال نشد
  - `14`: لینک
  - `15`: عبارت «لغو 11» نبودن
  - `16`, `18`: شماره نامعتبر
  - `17`: متن خالی
  - `35`: لیست سیاه
  - این‌ها `failed` می‌شوند و Retry ندارند.

### 7.3 Keep Retry Policy، ولی اصلاحش کن

- Retry فعلی Worker برای Errorهای Transient مناسب است.
- برای Errorهای Operational، باید مسیر جدید `deferred` با زمان Retry و Alert اضافه شود.
- برای Errorهای Provider که HTTP 200 هستند، Adapter باید `RetStatus`/`Value` را Parse کند؛ در غیر این صورت پیام به اشتباه `sent` می‌شود.
- `SmsProcessor` فعلی `permanentCode()` فقط چند کد محدود دارد؛ باید Error Codeهای جدید را نگاشت کند.

### 7.4 جلوگیری از ارسال تکراری

وضعیت فعلی:

- Idempotency محلی خوب است.
- Provider Idempotency ندارد.
- Timeout/Network بعد از ارسال ممکن است پاسخ Provider از دست برود؛ Retry می‌تواند ارسال دوم ایجاد کند.

پیشنهاد:

- نتیجه `ambiguous` را از `retryable` جدا کن.
- برای Timeout/Network بعد از Dispatch، به‌صورت خودکار Retry نکن؛ وضعیت را `unknown`/`dispatching` ثبت کن و به Reconciliation/Operator بسپار.
- اگر Product Owner ترجیح می‌دهد ارسال دوباره ممکن اما پیام گم نشود، این تصمیم باید صریح ثبت شود؛ هیچ‌کدام از دو گزینه را نمی‌توان «Exactly-once» نامید.
- افزودن وضعیت `unknown` یا `dispatching` به Enum و UI نیاز به تصمیم Product Owner دارد.
- `provider_message_id` را برای Polling ذخیره کن، اما در API عمومی افشا نکن.

### 7.5 Delivery Polling

- Worker/Job زمان‌بندی‌شده هر N ثانیه/دقیقه:
  - پیام‌های `sent` با `provider_message_id` غیرخالی
  - `delivered_at IS NULL`
  - `updated_at`/`delivery_checked_at` قدیمی
  - به‌صورت Batch از `GetNewDeliveries`
- فقط کد `1` → `delivered`, `delivered_at = now()`.
- کدهای خطای قطعی → `failed` با Error Code نرمال‌شده.
- `GetDeliveries2` عمومی استفاده نشود.
- نیاز به `updated_at` و `delivery_checked_at` برای ETag و جلوگیری از Polling تکراری.

### 7.6 Callback آینده

- در نسخه اول Callback وجود ندارد؛ چون قرارداد رسمی DLR Callback تأیید نشد.
- اگر بعداً ارائه‌دهنده Callback تأیید کرد:
  - Endpoint عمومی فقط با Signature تأییدشده
  - IP Allowlist در صورت پشتیبانی
  - Replay Protection
  - Idempotent Update
  - هرگز Raw Payload را مهم تلقی نکن؛ فقط Identifier و Status معتبر
  - پاسخ مناسب برای جلوگیری از Retry Storm
- تا زمانی که قرارداد رسمی وجود ندارد، این بخش **UNVERIFIED** است.

---

## 8. Credit Ledger Design

### 8.1 وضعیت فعلی

- هیچ جدول Credit یا Ledger پیاده‌سازی نشده است.
- `sms_messages.cost` وجود دارد اما نوشته نمی‌شود.
- `business_settings.allowCredit` مربوط به اعتبار مشتریان در پرداخت است، نه اعتبار SMS.
- UI اعتبار را ناموجود نشان می‌دهد.
- Endpoint `/sms/credits` در `api-design.md` طراحی شده ولی پیاده‌سازی نشده است.

### 8.2 دو مفهوم جدا

1. **اعتبار حساب پنل ملی‌پیامک**
   - متعلق به پلتفرم
   - واحد: تعداد پیامک یا ریال
   - از `GetCredit`/`GetCredit2`
   - در `sms_provider_balance_snapshots` نگهداری می‌شود.

2. **اعتبار اختصاص‌یافته به Tenant**
   - متعلق به هر کسب‌وکار
   - در Ledger مرکزی نگهداری می‌شود
   - نباید مستقیماً از مانده پنل مشتق شود.

### 8.3 مدل پیشنهادی

- `sms_credit_accounts`
  - `tenantId`
  - `unit`: `message_segment` یا `rial` — تصمیم Product Owner
  - `balanceUnits`
  - `reservedUnits`
  - `version`
  - `updatedAt`
  - Constraint: `balance_units >= 0`, `reserved_units >= 0`, `reserved_units <= balance_units`

- `sms_credit_reservations`
  - `id`
  - `tenantId`
  - `messageId`
  - `reservedUnits`
  - `settledUnits`
  - `status`: `reserved | settled | released | expired`
  - `providerAccountId`
  - `expiresAt`
  - `createdAt`, `updatedAt`
  - Unique روی `messageId`/Reservation Idempotency Key

- `sms_credit_ledger`
  - Append-only
  - `entryType`: `grant | reserve | settle | release | refund | reversal | adjustment`
  - `deltaBalance`
  - `deltaReserved`
  - `balanceAfter`
  - `reservedAfter`
  - `unit`
  - `idempotencyKey` Unique
  - `reason`
  - `refType`, `refId`
  - `createdBy`
  - `createdAt`
  - هیچ Update/Delete مجاز نیست.

### 8.4 عملیات

- **Grant:** افزایش `balanceUnits`
- **Reserve:** افزایش `reservedUnits`؛ بدون کاهش `balanceUnits`
- **Settle:** کاهش `reservedUnits` و `balanceUnits` به میزان مصرف واقعی
- **Release:** کاهش `reservedUnits`
- **Refund/Reversal:** افزایش `balanceUnits` با مجوز مدیریتی و دلیل
- **Adjustment:** فقط Operator/Admin با Audit

Invariants:

- `balance >= 0`
- `reserved >= 0`
- `balance - reserved >= 0`
- هر Message حداکثر یک Reservation و یک Settle دارد.
- Idempotency Key در Ledger Unique است.
- همه عملیات روی Account Row با `SELECT ... FOR UPDATE` انجام می‌شود.

### 8.5 Reserve / Settle / Release در Pipeline

- در Enqueue:
  - محاسبه Segment
  - Reserve به میزان Segment
  - در صورت کمبود: `402 INSUFFICIENT_SMS_CREDITS`
- در Worker:
  - پیش از Provider: وجود Reservation فعال را بررسی کن.
  - در `accepted`: Settle
  - در `blocked` یا `permanent` قبل از Provider: Release
  - در `failed` پس از Provider: بر اساس سیاست Product Owner Settle یا Refund
- در Crash:
  - اگر Reservation ساخته شد ولی Message Commit نشد: TTL/Reconciliation آن را Release کند.
  - اگر Message ساخته شد ولی Worker آن را پردازش نکرد: Reconciler با بررسی Reservation ادامه دهد.
  - Worker نباید بدون Reservation فعال ارسال کند.

### 8.6 تراکنش بین دو دیتابیس

- `bp_control` و Tenant DB تراکنش مشترک ندارند.
- پیشنهاد:
  1. Idempotency Claim در Tenant DB
  2. Reserve در Central Ledger با کلید `messageId`
  3. ایجاد Message/Outbox در Tenant DB
  4. در صورت Rollback، Release تلاش شود؛ در غیر این صورت TTL Worker آن را آزاد کند.
- این الگو باید در تست‌ها برای Failure Between Steps تست شود.

### 8.7 هزینه پیام چندبخشی

- `smsSegments` فعلی باید با محاسبه دقیق جایگزین شود:
  - GSM-7
  - GSM-7 Extended
  - UCS-2
  - اندازه Segment اول و Segmentهای بعدی
- Reserve بر اساس Segment تخمینی
- Settle بر اساس Segment 실제
- ذخیره `segments` و `creditUnits` در Message
- هزینه واقعی Provider در `provider_cost_amount`/`provider_cost_currency` مرکزی ثبت شود.
- **UNVERIFIED:** API ملی‌پیامک برای هزینه واقعی هر پیامک چه اطلاعاتی می‌دهد. `GetSmsPrice` تخمینی است و به تعداد Irancell/MCI وابسته است؛ نمی‌توان آن را جای هزینه واقعی هر پیامک گذاشت.
- Reconciliation دوره‌ای:
  - مقایسه Ledger Tenant با گزارش Provider/Panel
  - ثبت Adjustment با دلیل
  - هشدار Low Balance پنل
  - عدم تساوی را با تعدیل مالیاتی/تعرفه‌ای توضیح بده

### 8.8 قیمت‌گذاری

هیچ قیمت، نرخ هر پیامک یا سیاست شارژ در این گزارش تعیین نشده است. همه این موارد در بخش 16 به Product Owner ارجاع داده شده‌اند.

---

## 9. Security Assessment

### 9.1 نقاط قوت فعلی

- Consent در Enqueue و Worker دوباره بررسی می‌شود.
- Marketing بدون Consent fail-closed است.
- Phone در Audit و API Masked است.
- Body فقط در Detail API برگردانده می‌شود.
- Raw Provider Error یا Body ذخیره/Log نمی‌شود.
- Idempotency و Outbox وجود دارد.
- Worker از Tenant DB جدا است و Payload حاوی PII نیست.
- API هیچ‌گاه Provider را Synchronous صدا نمی‌زند.
- Rate Limitهای SMS fail-closed هستند.
- Tenant Context از Token است؛ Header Tenant انتخاب نمی‌شود.

### 9.2 شکاف‌ها و کنترل‌های پیشنهادی

- **Provider در API Process:**
  - `SmsModule` Provider را می‌سازد، در حالی که API ارسال نمی‌کند.
  - راه‌حل: Factory Provider فقط در Worker Runtime؛ API فقط SmsService.
- **API Credentials:**
  - فعلاً هیچ Credentialی وجود ندارد؛ در نسخه واقعی فقط Worker باید آن را Load کند.
  - ترجیح: Secret Manager/Encrypted Config؛ یا Secret Reference در DB.
  - هرگز در Tenant DB، Frontend، Log یا Stack Trace نباشد.
- **مدیریت خطوط:**
  - Line Registry در Control Plane.
  - فقط Platform Admin با MFA و Permission صریح.
  - Tenant Owner نباید Provider Account یا Line Number دلخواه تنظیم کند.
- **IP Allowlist:**
  - IP ثابت Worker در پنل ثبت شود.
  - خطاهای `-109`, `-111`, `-108` Alert شود.
  - از HTTP استفاده نشود؛ TLS Verification فعال باشد.
- **Callback:**
  - نسخه اول Callback ندارد.
  - در آینده: Signature Verification، IP Allowlist در صورت پشتیبانی، Replay Protection، Idempotent Update.
- **Logging:**
  - هرگز API Key، Token، Username، Body کامل یا شماره کامل در Log ننویس.
  - فقط `tenantId`, `messageId`, `provider`, `senderLineId`, `outcome`, `code`, `durationMs`.
- **Data Protection:**
  - Body پیام در DB ذخیره می‌شود؛ Retention Policy باید تصمیم Product Owner داشته باشد.
  - Provider Message ID در API عمومی افشا نشود.
  - Provider Balance پنل به Tenant نمایش داده نشود.
- **RBAC:**
  - Permission پلتفرمی جدید برای Sender Line/Provider Management لازم است.
  - فعلاً `platform.sms.read/manage` در واژگان 11تایی وجود ندارد.
  - افزودن آن نیازمند تصمیم و به‌روزرسانی Security Architecture است.
- **Rotation:**
  - Credential Rotation و Revoke باید بدون نیاز به Deploy کامل قابل انجام باشد.
  - Worker باید Config را از Secret Store بخواند و در صورت Rotation Reload/Restart کنترل‌شده داشته باشد.

---

## 10. International Expansion Compatibility

- Interface `SmsProvider` باید Provider-agnostic باشد.
- هیچ منطق Melipayamak در `SmsService` یا `SmsProcessor` قرار نگیرد.
- Provider Selection باید بر اساس:
  - `countryCode` مقصد
  - `purpose`
  - Provider Policy
  - Line Policy
- Provider Account/Line Registry باید `countryCodes` داشته باشد.
- `packages/shared/src/phone.ts` از E.164 بین‌المللی پشتیبانی می‌کند؛ اما:
  - بعضی پیام‌های خطای SMS فقط «Iranian mobile number» هستند و باید عمومی‌سازی شوند.
- نسخه اول فقط `IR` و `melipayamak`؛ اما Schema باید فیلد کشور/Provider Code را از ابتدا داشته باشد تا Migration بعدی لازم نباشد.
- در آینده:
  - Providerهای دیگر با Adapterهای جدا
  - انتخاب Provider بر اساس کشور/قیمت/ظرفیت
  - Ledger واحد Tenant حفظ شود؛ فقط Provider Account و Unit می‌تواند متفاوت باشد.
- `SmartSMS` و fallbackهای Provider-specific در نسخه اول استفاده نشوند.
- Retention/Compliance و Quiet Hours هر کشور باید جدا از Policy Provider مدل شود.

---

## 11. Database Changes Proposed

> این بخش فقط طراحی است. هیچ Migration ایجاد نشده است.

### 11.1 Control Plane — `bp_control`

- `sms_providers` — Provider Account Config
  - `id`
  - `code` (unique)
  - `name`
  - `adapter`
  - `providerType` / `countryCodes`
  - `status`
  - `priority`
  - `unit`
  - `configEnc` (AES-256-GCM/KMS) یا `secretRef`
  - `createdAt`, `updatedAt`
  - Credential هرگز در Plaintext ذخیره نشود.

- `sms_sender_lines`
  - `id`
  - `providerId`
  - `lineNumber`
  - `lineType`
  - `allowedPurposes`
  - `supportsOtp`
  - `supportsTemplatePattern`
  - `supportsFreeText`
  - `supportsDeliveryReport`
  - `supportsMultipleRecipients`
  - `active`
  - `priority`
  - `allowFailover`
  - `countryCodes`
  - `sendWindow`
  - `dailyLimit`, `hourlyLimit`, `rateLimit`
  - `metadata`
  - `createdAt`, `updatedAt`
  - Unique `(providerId, lineNumber)`

- `sms_credit_accounts`
  - `tenantId` PK
  - `unit`
  - `balanceUnits`
  - `reservedUnits`
  - `version`
  - `updatedAt`

- `sms_credit_reservations`
  - `id`
  - `tenantId`
  - `messageId`
  - `reservedUnits`
  - `settledUnits`
  - `status`
  - `providerAccountId`
  - `expiresAt`
  - `createdAt`, `updatedAt`
  - Unique `messageId`

- `sms_credit_ledger`
  - گسترش جدول طراحی‌شده در `database-design.md`
  - اضافه کردن `entryType`, `deltaBalance`, `deltaReserved`, `reservedAfter`, `unit`, `idempotencyKey`, `createdAt`
  - Append-only

- `sms_provider_balance_snapshots`
  - `providerId`
  - `fetchedAt`
  - `balance`
  - `unit`
  - `expiresAt`
  - Optional Low Balance Metadata

- `sms_tenant_line_policies` — اختیاری، فقط اگر Product Owner انتخاب خط توسط Tenant را بخواهد.

### 11.2 Tenant Plane

- Enum `SmsPurpose`: `otp | transactional | marketing`
- `SmsMessage`:
  - `purpose`
  - `senderLineId` — Logical ID؛ چون Cross-DB FK نداریم
  - `senderPhone` — Snapshot شماره خط
  - `segments`
  - `creditUnits`
  - `updatedAt`
  - `deliveryCheckedAt`
  - `deliveryAttempts`
  - `nextAttemptAt` — برای Defer
  - Optional `dispatchAttemptedAt` یا وضعیت `unknown`/`dispatching`

- `SmsTemplate`:
  - `purpose` — یا حفظ Category و افزودن Purpose
  - `providerBodyId` / Pattern Binding در صورت نیاز
  - یا جدول `SmsTemplateProviderBinding`:
    - `templateId`
    - `providerCode`
    - `providerAccountId`
    - `bodyId`
    - `variableOrder`
    - `createdAt`

- `BusinessSetting.smsSender`
  - پیشنهاد: از Routing کنار گذاشته شود؛ در آینده Deprecate.
  - Tenant نمی‌تواند خط دلخواه را مستقیم به Provider بفرستد.

- `ConsentRecord`
  - نیاز به مسیر Application برای ثبت/ابطال Marketing Consent؛ فعلاً فقط Read/Check دارد.

**نکته مهم:** چون `bp_control` و Tenant DB جدا هستند، FK بین `sms_messages.sender_line_id` و `sms_sender_lines.id` ممکن نیست. باید Logical Reference + Snapshot نگه‌داری شود.

---

## 12. API Changes Proposed

### 12.1 Tenant API

- `POST /api/v1/sms/send`
  - Payload فعلی حفظ شود.
  - `purpose` از سمت سرور تعیین شود؛ Client فقط `category` را برای Transactional/Marketing انتخاب کند.
  - پاسخ:
    - `messageId`
    - `status: queued`
    - `category`
    - `estimatedSegments`
    - `creditsReserved`
  - خطاهای جدید:
    - `402 INSUFFICIENT_SMS_CREDITS`
    - `429 SMS_DAILY_CAP_REACHED`
    - `503 SMS_SENDER_LINE_UNAVAILABLE`
    - `503 SMS_PROVIDER_NOT_CONFIGURED`
  - همچنان `202`؛ API هیچ Provider Call همزمان ندارد.

- `GET /api/v1/sms/credits`
  - Permission: `sms:read`
  - پاسخ:
    - `unit`
    - `balance`
    - `reserved`
    - `available`
    - `lowBalance`
  - این Endpoint باید Ledger Tenant را برگرداند، نه مانده پنل Provider را.

- `GET /api/v1/sms/credits/ledger` — پیشنهادی، `sms:read`
  - Paginated
  - فقط Tenant خودش

- `GET /api/v1/sms/messages/:id`
  - افزودن `purpose`, `senderLine` (شماره یا شناسه خط), `segments`, `creditUnits`
  - `providerMessageId` افشا نشود.
  - ETag با `updatedAt` یا تغییر وضعیت به‌روز شود.

- `GET /api/v1/sms/messages`
  - فیلتر اختیاری `filter[purpose]` در صورت نیاز.

### 12.2 Platform Admin API — آینده/تصمیم Product Owner

- `/platform/sms/providers`
- `/platform/sms/providers/:id`
- `/platform/sms/sender-lines`
- `/platform/sms/sender-lines/:id`
- `/platform/sms/provider-balance`
- Permission پیشنهادی:
  - `platform.sms.read`
  - `platform.sms.manage`
- فقط `platform_admin`، با MFA و Audit.
- Tenant Owner/Manager هیچ دسترسی‌ای نداشته باشند.
- Credential در پاسخ API هرگز نمایش داده نشود.

### 12.3 Callback

- نسخه اول: Endpoint عمومی Delivery Callback ندارد.
- تا زمانی که قرارداد رسمی ملی‌پیامک برای DLR Callback تأیید نشود، پیاده‌سازی نشود.
- در آینده: `POST /api/v1/sms/webhooks/:provider` فقط با Signature و Security Design مستقل.

---

## 13. Implementation Roadmap

### Stage 0 — تصمیمات و دسترسی واقعی

- دریافت اطلاعات واقعی پنل: خطوط، نوع خط، قابلیت OTP، محدودیت‌ها، سقف روزانه، IP Allowlist.
- تصمیم Product Owner درباره واحد اعتبار، قیمت، Fallback، سیاست Duplicate، Marketing.
- تأیید دسترسی Network از دیتاسنتر ایران به `rest.payamak-panel.com` و HTTPS.
- تأیید اینکه REST کلاسیک یا کنسول Token استفاده می‌شود.

### Stage 1 — Provider Isolation و قرارداد

- جداسازی Provider Factory از API.
- گسترش Interface و Error Model.
- به‌روزرسانی Mock Adapter.
- تست‌های Contract بدون Network.

### Stage 2 — Melipayamak REST Adapter

- Client مخصوص REST.
- `SendSMS` / `SendOTP`.
- Parse پاسخ، Error Mapping، Timeout.
- تست‌ها با Fixture و HTTP Mock؛ هیچ SMS واقعی در CI.

### Stage 3 — Multi-Sender Registry و Routing

- جدول Provider Account و Sender Line در Control Plane.
- Selection بر اساس Purpose.
- ذخیره Sender Snapshot در Message.
- عدم Fallback خودکار.

### Stage 4 — Credit Ledger

- Account، Reservation، Ledger.
- Reserve/Settle/Release/Refund.
- Idempotency و تست‌های Concurrency.
- Endpoint `/sms/credits`.

### Stage 5 — Worker Integration

- اتصال Ledger به ارسال.
- Error Classification.
- Retry/Defer برای Operational Error.
- Provider Rate Limiter.
- سیاست Duplicate/Ambiguous.

### Stage 6 — Delivery و Balance

- Delivery Poller با `GetNewDeliveries`.
- Update `delivered_at` و `updated_at`.
- Balance Snapshot با `GetCredit`/`GetCredit2`.
- Low Balance Alert.
- گزارش Reconciliation.

### Stage 7 — Management UI / Pilot

- Platform Admin UI یا CLI برای Sender Line.
- Credential Management و Rotation.
- Runbook و Canary.
- محدودکردن Pilot به یک خط/یک Tenant/یک نوع پیام.
- پس از موفقیت Canary، گسترش تدریجی.

### Stage 8 — Between-Provider Expansion

- Providerهای دیگر.
- انتخاب Provider بر اساس Country.
- Policyهای بین‌المللی.
- این Stage جزو M1.11 نسخه اول نیست.

---

## 14. Small PR Breakdown

### PR-1 — Provider Isolation

- انتقال `createSmsProvider()` از `sms.module.ts` به Worker-only Factory.
- حذف Provider Construction از API Module.
- تست: API بدون Provider Credential Boot شود؛ Worker Mock همچنان کار کند.
- بدون تغییر رفتار ارسال.

### PR-2 — Provider Contract Expansion

- افزودن `purpose`, `senderLine`, `getDeliveries`, `getAccountBalance`, `listSenderLines`.
- گسترش `SmsProviderResult`.
- به‌روزرسانی `MockSmsProvider`.
- تست‌های Contract.

### PR-3 — Melipayamak REST Adapter

- `melipayamak-rest.client.ts`
- `melipayamak.provider.ts`
- Auth، HTTPS، Timeout، JSON Envelope.
- Error Mapping و Redaction.
- تست با Fixture؛ بدون Network.
- Feature Flag؛ پیش‌فرض همچنان Mock.

### PR-4 — Provider Account و Sender Line Schema

- Migration کنترل‌پلن برای Provider Account و Sender Line.
- Credential Storage/C encrypted/Secret Reference.
- Seed اولیه فقط با داده‌های غیرحساس.
- تست Migration و Permission.

### PR-5 — Sender Routing و Message Fields

- افزودن `purpose`, `senderLineId`, `senderPhone`, `segments`, `updatedAt` به `SmsMessage`.
- سرویس Routing.
- عدم Fallback.
- تست‌های Routing.

### PR-6 — Credit Ledger Schema و Service

- `sms_credit_accounts`, `sms_credit_reservations`, `sms_credit_ledger`.
- Reserve/Settle/Release/Refund.
- Idempotency و Constraint.
- تست Concurrency و Double Debit.

### PR-7 — اتصال Ledger به API/Worker

- Reserve در Enqueue.
- `402` در کمبود اعتبار.
- Settle/Release در Worker.
- تست‌های End-to-End با Mock Provider.

### PR-8 — Error Mapping و Retry/Defer

- دسته‌بندی Errorهای Melipayamak.
- Operational Defer.
- Ambiguous/Unknown Policy.
- Provider Rate Limiter و Quiet Hours.
- تست‌های Retry بدون Provider واقعی.

### PR-9 — Delivery Poller و Balance Snapshot

- Poller وضعیت تحویل.
- Update `delivered_at`/`updated_at`.
- Balance Snapshot.
- Low Balance Alert.
- تست‌های Mapping و Idempotency.

### PR-10 — Template Pattern Binding و Admin Surface

- Binding Template به Pattern در صورت نیاز.
- Platform Permission و Endpointهای مدیریت.
- Credential Rotation.
- تست‌های Authorization.

### PR-11 — Runbook و Canary

- Runbook بهره‌برداری.
- IP Allowlist Checklist.
- Rollback/Disable Procedure.
- Canary Plan.
- تست واقعی فقط با مجوز Product Owner.

---

## 15. Acceptance Criteria

- هیچ Provider Credentialی در API Process، Frontend، Log یا Tenant DB بارگذاری/ذخیره نشود.
- `SMS_PROVIDER` پیش‌فرض `mock` باشد؛ Adapter واقعی فقط با Config صریح فعال شود.
- همه فراخوانی‌های Provider از Adapter عبور کنند؛ هیچ Endpoint یا Provider Payload در Service/Worker پخش نشود.
- Errorهای Business با HTTP 200 به‌درستی Parse شوند و هیچ‌کدام به اشتباه `sent` نشوند.
- Sender Line فقط بر اساس `purpose` و Policy انتخاب شود؛ Fallback خودکار وجود نداشته باشد.
- هر پیام `purpose`, `senderLineId`, `senderPhone` Snapshot, `segments` و `creditUnits` داشته باشد.
- Ledger هیچ‌گاه منفی نشود؛ هر Message حداکثر یک Reservation و Settle داشته باشد؛ Double Debit ممکن نباشد.
- Delivery فقط با کد `1` به `delivered` تبدیل شود؛ هیچ Statusی حدس زده نشود.
- `delivered_at` و ETag پس از تغییر وضعیت به‌روز شوند.
- Marketing فقط با Consent معتبر و در پنجره مجاز خط ارسال شود.
- Opt-out در Enqueue و Worker دوباره بررسی شود.
- IP Allowlist و TLS Verification فعال باشد؛ هیچ درخواست HTTP به Provider ارسال نشود.
- Rate Limit داخلی fail-closed باقی بماند؛ محدودیت Provider نیز در Worker اعمال شود.
- هیچ Secret یا PII کامل در Log ثبت نشود.
- CI هیچ SMS واقعی ارسال نکند.
- Migration/Disable/Rollback مستند باشد.
- Pilot فقط پس از Canary موفق و تأیید Product Owner آغاز شود.

---

## 16. Product Owner Decisions Required

هیچ قیمت، نرخ پیامک یا سیاست شارژ در این گزارش تعیین نشده است. تصمیم‌های لازم:

1. **نسخه API ملی‌پیامک:**
   - REST کلاسیک با username + API Key
   - یا کنسول REST + Auth Token
   - توصیه فنی: REST کلاسیک برای نسخه اول.

2. **اختیار انتخاب خط:**
   - Routing پلتفرمی بر اساس Purpose
   - یا انتخاب خط توسط هر Tenant از میان خطوط تخصیص‌یافته
   - توصیه: Routing پلتفرمی در نسخه اول.

3. **لیست خطوط واقعی و کاربرد هر خط:**
   - خط OTP
   - خط خدماتی/تراکنشی
   - خط تبلیغاتی
   - نوع خط، قابلیت Pattern، قابلیت Delivery Report و محدودیت‌ها.

4. **واحد اعتبار Tenant:**
   - Message Segment
   - ریال
   - یا واحد داخلی دیگر
   - این تصمیم بر Ledger، قیمت‌گذاری و Reconciliation اثر دارد.

5. **قیمت و سیاست شارژ:**
   - نرخ هر Segment/خط/اپراتور
   - مالیات
   - اعتبار هدیه/خرید/انقضا
   - هیچ عددی در این گزارش تعیین نشده است.

6. **سیاست پرداخت Provider:**
   - تأمین اعتبار پنل با پلتفرم است یا Tenant؟
   - Low Balance Threshold
   - مسئول Top-up
   - نحوه تسویه مالیاتی.

7. **سیاست هزینه پیام ناموفق:**
   - For Blocked
   - For Permanent Failure قبل از Provider
   - For Failed پس از پذیرش Provider
   - For Undelivered
   - Refund/Reversal دستی یا خودکار

8. **سیاست Duplicate در Timeout/Network:**
   - Retry ممکن است ارسال دوباره ایجاد کند
   - یا Mark as Unknown و عدم Retry خودکار
   - این تصمیم باید صریح ثبت شود.

9. **الزام Pattern برای خطوط خدماتی:**
   - Free Text مجاز است یا باید Pattern تأییدشده استفاده شود؟
   - منبع و مدیریت Body ID
   - مسئول ثبت Patternها

10. **Marketing SMS در نسخه اول:**
    - فعال باشد یا نباشد؟
    - مسیر ثبت Marketing Consent
    - سیاست Quiet Hours داخلی در کنار پنجره Provider
    - خط تبلیغاتی واقعی

11. **Delivery SLA:**
    - چه مدت `sent` بماند؟
    - چه زمانی `failed` شود؟
    - Polling Interval
    - رفتار برای `unknown`

12. **Retention و Privacy:**
    - مدل ذخیره Body پیام
    - مدت نگهداری
    - Retention Policy
    - Data Residency و Hosting تصمیم ADR-007

13. **مدیریت Provider در Platform:**
    - Permission جدید Platform؟
    - Platform Admin UI یا CLI؟
    - MFA و Audit
    - Secret Store/KMS

14. **محدودیت‌های واقعی Provider:**
    - سقف روزانه
    - سقف حجم
    - محدودیت نرخ
    - نیاز به تأیید پشتیبانی ملی‌پیامک

---

## 17. Risks and Unverified Assumptions

### UNVERIFIED

- عدد دقیق Rate Limitها و سقف‌های ملی‌پیامک در مستندات عمومی مشخص نیست.
- ساختار دقیق JSON خروجی `GetUserNumbers` و وجود نوع/قابلیت خط در آن.
- قرارداد کامل REST کنسول و پایداری Auth Token.
- وجود Delivery Report یا Callback در کنسول/قرارداد پنل.
- وجود Idempotency Key در Provider API.
- رفتار Provider در Timeout بعد از پذیرش درخواست.
- دسترسی واقعی شبکه از دیتاسنتر ایران به `rest.payamak-panel.com`.
- IP Allowlist واقعی و اثر `-108`.
- قیمت واقعی هر پیامک چندبخشی و API گزارش هزینه.
- امکان ارسال Free Text روی هر خط خدماتی/اشتراکی.
- تأثیر فیلتر محتوا و لینک روی Templateهای واقعی.
- رفتار مالیاتی و واحد `GetCredit`/`GetCredit2`.
- رفتار BullMQ در Reconciler با Job ID ثابت پس از Failed/Completed بودن Job قبلی.

### Risks

- **At-least-once delivery:** Idempotency محلی از ارسال دوباره در Crash جلوگیری قطعی نمی‌کند.
- **Cross-DB Consistency:** Ledger مرکزی و Tenant DB تراکنش مشترک ندارند؛ Orphan Reservation ممکن است.
- **Credit Mismatch:** اعتبار Tenant و اعتبار پنل Provider دو مفهوم جدا هستند؛ مدل ساده می‌تواند مغایرت ایجاد کند.
- **Cost Accuracy:** Segment فعلی دقیق نیست؛ هزینه واقعی Provider ممکن است با تخمین داخلی فرق کند.
- **Marketing Compliance:** Marketing Consent Record در API نوشته نمی‌شود؛ خطوط تبلیغاتی پنجره ساعتی و محدودیت Blacklist دارند.
- **Security:** اگر Provider Factory در API بماند، Credential Provider در API Process قرار می‌گیرد.
- **Line Misconfiguration:** `business_settings.sms_sender` نباید به‌عنوان خط مجاز Provider تلقی شود.
- **Provider Limitation:** خطوط عمومی از Web Service قابل استفاده نیستند؛ نباید در Registry به‌عنوان خط ارسال ثبت شوند.
- **No Callback:** Polling برای وضعیت تحویل باید اضافه شود؛ `delivered` بدونReceipt هرگز نوشته نشود.
- **Current State:** پیاده‌سازی واقعی Provider، Ledger، Line Registry یا Delivery Poller وجود ندارد؛ این گزارش فقط طراحی است.

---

## Repository Verification

- Branch: `feat/m1.10.1-step3.7-a-sms-ui`
- HEAD: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`
- `origin/main`: `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`
- Tree Head و Origin/Main یکسان است: `fbd9eb4de92499777eadde032f729074685089b8`
- هیچ فایل جدیدی در Repository ایجاد نشد.
- هیچ Source Code، Migration، Config، Test، CI، Dependency، Branch، Commit، Push یا PR تغییر نکرد.
- فایل‌های محافظت‌شده دست‌نخورده‌اند:
  - `results-audit-correlation.json`: SHA256 `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
  - `results-enforce-correlation.json`: SHA256 `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`
- فایل untracked موجود از قبل (`docs/audits/m1.10.2-a-mvp-gap-audit.md`) توسط این مأموریت ایجاد یا تغییر داده نشد.
- هیچ تستی اجرا نشد و هیچ ادعای Test Pass وجود ندارد.

**وضعیت نهایی:** Research و Design تکمیل شد؛ هیچ پیاده‌سازی آغاز نشد. منتظر بررسی و تأیید Product Owner هستم.