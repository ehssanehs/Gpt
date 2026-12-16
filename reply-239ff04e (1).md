# M1.11 — National SMS Integration  
## Phase 0.1 — Design Corrections (Final)

وضعیت: **Design Corrections Only / Documentation Only**  
هیچ کد، Migration، Configuration، Test، Dependency، Branch، Commit، Push، PR یا Merge انجام نشده است. هیچ SMS واقعی ارسال نشده و هیچ Credential یا Secretی در گزارش نیست.

**مبنای تصمیم‌های ثبت‌شده:** معماری کلی تأیید شده است؛ اصلاحات این نسخه روی Idempotency/Ambiguous، Credit Saga، Delivery Mapping، جداسازی OTP، Credential Security و ترتیب PRها اعمال شده است. تأیید این گزارش مجوز شروع پیاده‌سازی نیست.

---

## 1. Executive Summary

- زیرساخت داخلی SMS شامل Outbox، BullMQ، Idempotency، Consent، RBAC، Rate Limit و Worker جدا از API است؛ اما هنوز فقط `MockSmsProvider` وجود دارد.
- Provider فعلی فقط `send` دارد و Sender Line، Purpose، Delivery Status، Balance و Template Pattern را پوشش نمی‌دهد.
- `SmsModule` Provider را در API Process نیز می‌سازد؛ در نسخه Pilot فقط Worker باید به Credential واقعی دسترسی داشته باشد.
- هیچ Sender-Line Registry، Credit Ledger، Delivery Polling، Unknown State یا OTP Platform Path وجود ندارد.
- مدل جدید ارسال بر سه دسته استوار است:
  1. **Definitely Not Dispatched** → Retry محدود و امن.
  2. **Definitive Rejection** → Fail یا Defer طبق نوع خطا.
  3. **Ambiguous Dispatch** → وضعیت `unknown`، بدون Retry خودکار، با Reconciliation و تصمیم دستی/خودکار.
- هیچ Exactly-once ادعا نمی‌شود. Provider Idempotency برای ملی‌پیامک مستند نیست.
- Ledger دو بخش دارد: **Tenant Credit مستقل** و **Provider Account Credit مستقل**. تراکنش مشترک بین Control DB و Tenant DB وجود ندارد؛ بنابراین طراحی بر Saga/Workflow قابل‌بازیابی و Compensation Idempotent استوار است.
- Delivery فقط با کد تأییدشده `1` به `delivered` تبدیل می‌شود. کدهای میانی `delivered` نیستند؛ خطای Query وضعیت پیام را تغییر نمی‌دهد و Unknown بدون دلیل `failed` نمی‌شود.
- OTP مسیر مستقل Platform Auth است؛ Marketing تا تکمیل Consent Capture و Opt-out Management غیرفعال می‌ماند.
- Provider پیشنهادی نسخه اول: **ملی‌پیامک، REST کلاسیک**، مشروط به تأیید دسترسی واقعی؛ چند خط در یک پنل؛ Routing مرکزی؛ Fallback غیرفعال.
- هیچ قیمت، نرخ پیامک یا سیاست تجاری شارژ در این گزارش فرض نشده است.

---

## 2. Current Architecture Assessment

### 2.1 SMS Module و Provider Interface

- `apps/api/src/tenant/sms/sms.module.ts`
  - توکن `SMS_PROVIDER`
  - `createSmsProvider()`
  - فقط `MockSmsProvider` را می‌سازد.
  - مقدار ناشناخته `SMS_PROVIDER` باعث `SmsProviderConfigError` می‌شود.
  - Provider در API Process هم ساخته می‌شود، چون `SmsModule` توسط `apps/api/src/app.module.ts` Import شده است.

- `apps/api/src/tenant/sms/sms-provider.ts`
  - `SmsProvider` فقط `send()` دارد.
  - `SmsSendRequest` شامل `to`, `body`, `category`, `idempotencyKey?` است.
  - `sender`, `purpose`, `country`, `senderLineId` ندارد.
  - نتیجه فقط `accepted`, `retryable`, `permanent` است.

### 2.2 Mock Provider

- `apps/api/src/tenant/sms/mock-sms.provider.ts`
  - `POST {baseUrl}/send` با `{to, text}`
  - Timeout 5 ثانیه
  - HTTP 5xx → `retryable` با `provider_5xx`
  - HTTP 4xx → `permanent` با `provider_4xx`
  - `id` را `providerMessageId` می‌کند.
  - Category و Idempotency Key را به Provider نمی‌فرستد.
  - Raw Error Body را Log یا Persist نمی‌کند.

### 2.3 SMS Service و Send Route

- `apps/api/src/tenant/sms/sms.controller.ts`
  - `POST /api/v1/sms/send`
  - `sms:send`
  - پاسخ `202`
  - `Idempotency-Key` الزامی
  - Read Routes: `GET /sms/messages`, `GET /sms/messages/:id`, `GET /sms/templates`

- `apps/api/src/tenant/sms/sms.service.ts`
  - `SmsService.sendSms()`
  - ترتیب فعلی: Idempotency Claim → Customer → Consent → Template → Rate Limit → Message → Outbox → Audit → Stored Response
  - API هیچ ارسال Synchronous به Provider ندارد.

- UI:
  - `apps/web/components/sms/sms-send-form.tsx`: انتخاب Sender Line ندارد.
  - `apps/web/lib/api/sms.ts`: `/sms/credits` را پیاده‌سازی نمی‌کند.
  - `apps/web/components/sms/sms-view.tsx`: اعتبار را «در حال حاضر از سرویس دریافت نمی‌شود» نشان می‌دهد.

### 2.4 Outbox و BullMQ Worker

- `apps/api/src/worker/outbox-relay.ts`
  - Relay هر 2 ثانیه
  - حداکثر 50 Event در هر Tenant
  - `FOR UPDATE SKIP LOCKED`
  - Job ID = Outbox Event ID
  - Queue: `sms-send`
  - Job: `sms.send`

- `apps/api/src/worker/job-contract.ts`
  - Payload فقط شناسه‌ها
  - `attempts: 5`
  - Exponential Backoff با Delay اولیه 1 ثانیه

- `apps/api/src/worker/sms-processor.ts`
  - Tenant Resolve → Advisory Lock → Load Message → Status Check → Consent Recheck → Provider Call → Persist

- `apps/api/src/worker/reconciler.ts`
  - هر 5 دقیقه
  - حداکثر 50 پیام `queued` قدیمی‌تر از 10 دقیقه برای هر Tenant
  - Job ID: `reconcile-<messageId>`

### 2.5 Database Models

- `packages/db-tenant/prisma/schema.prisma`
  - `SmsCategory`: `transactional`, `marketing`
  - `SmsStatus`: `queued`, `sent`, `delivered`, `failed`, `blocked`
  - `SmsMessage`: `provider`, `providerMessageId`, `errorCode`, `cost`, `sentAt`, `deliveredAt`
  - `SmsMessage.updatedAt` ندارد.
  - `purpose`, `senderLineId`, `senderPhone`, `segments`, `creditUnits`, `dispatchState`, `creditState` ندارد.
  - `SmsTemplate` Pattern Binding ندارد.
  - `ConsentRecord` وجود دارد، اما Application Write Path برای آن وجود ندارد.
  - `Customer.smsOptOut` و `Customer.marketingOptIn` وجود دارد.

### 2.6 Status و انتقال وضعیت

- Worker فقط `sent`, `failed`, `blocked` می‌نویسد.
- `delivered` هرگز نوشته نمی‌شود.
- `deliveredAt` در UI نمایش داده می‌شود ولی عملاً خالی می‌ماند.
- ETag جزئیات پیام از `createdAt` ساخته می‌شود؛ با تغییر وضعیت تحویل تغییر نمی‌کند.
- هیچ Query وضعیت تحویل یا Callback وجود ندارد.

### 2.7 Rate Limiting و Retry

- Policyهای موجود:
  - `sms.tenant`: 60 در 60 ثانیه
  - `sms.user`: 20 در 60 ثانیه
  - `sms.recipient`: 5 در 10 دقیقه
  - `sms.daily-tenant`: 500 در 24 ساعت
  - Failure Mode: Fail-closed
- این Daily Cap داخلی Redis است؛ با Restart/Flush شدن Redis ریست می‌شود.
- Retry فعلی: 5 Attempt، Exponential 1s → 2s → 4s → 8s
- Retryable فعلی: Timeout، Network، HTTP 5xx
- Permanent فعلی: HTTP 4xx، Malformed Response، Invalid Recipient

**مغایرت با طراحی اصلاحی:** HTTP 5xx، Timeout و Malformed Response بعد از Dispatch نباید به‌صورت خودکار Retry شوند، چون ممکن است Provider درخواست را پذیرفته باشد.

### 2.8 Idempotency و Duplicate

- Idempotency محلی خوب است:
  - Claim در Tenant DB
  - Request Hash
  - Stored Response
  - Advisory Lock
  - Deterministic Job IDs
- اما Provider API ملی‌پیامک Idempotency Key مستند ندارد.
- `idempotencyKey` فعلی به Provider Hint داده می‌شود، ولی Provider آن را تضمین نمی‌کند.
- Crash پس از پذیرش Provider و پیش از Persist می‌تواند منجر به ارسال دوباره شود.
- **Exactly-once وجود ندارد.**

### 2.9 Error و Delivery Reporting

- Error Codeهای فعلی محدود و نرمال‌شده‌اند.
- Raw Provider Error، Phone کامل یا Body در Log/Error Code ذخیره نمی‌شود.
- `providerMessageId` در API عمومی افشا نمی‌شود.
- Delivery Report Polling وجود ندارد.

### 2.10 Configuration

- `packages/config/src/sms.ts`
  - `SMS_PROVIDER` پیش‌فرض `mock`
  - `SMS_PROVIDER_URL`
  - `SMS_PROVIDER_TIMEOUT_MS`
- Worker:
  - `SMS_WORKER_CONCURRENCY`
  - `SMS_RELAY_INTERVAL_MS`
  - `SMS_RECONCILE_INTERVAL_MS`
  - `SMS_WORKER_HEARTBEAT_FILE`
- هیچ Credential Provider واقعی فعلاً وجود ندارد.

### 2.11 RBAC

- `packages/shared/src/permissions.ts`
  - `sms:read`, `sms:send`, `sms:manage`
  - Owner: هر سه Granted
  - Manager: `sms:send`, `sms:read`؛ `sms:manage` Denied
  - Employee: هر سه Denied
  - Custom: Configurable
- `sms:manage` Route ندارد.
- Platform RBAC جداگانه است:
  - `apps/api/src/platform/platform-permissions.ts`
  - 11 Permission
  - Permission مدیریت Provider/Sender Line ندارد.

### 2.12 Consent

- Transactional: فقط `smsOptOut` را چک می‌کند.
- Marketing:
  - Customer باید وجود داشته باشد.
  - `marketingOptIn = true`
  - `smsOptOut = false`
  - آخرین `ConsentRecord` از نوع `marketing_sms` باید `granted = true` باشد.
  - عدم وجود Record = عدم Consent؛ Fail-closed.
- Worker دوباره Consent را قبل از ارسال چک می‌کند.
- **شکاف:** هیچ Application Route برای ایجاد یا تغییر `ConsentRecord` وجود ندارد؛ تست‌ها آن را مستقیم در DB Insert می‌کنند. بنابراین Marketing در مسیر عادی عملاً غیرقابل استفاده است.

### 2.13 OTP

- مسیر OTP برای احراز هویت پلتفرم در Source فعلی وجود ندارد.
- SMS فعلی فقط `POST /api/v1/sms/send` در مسیر Tenant است.
- OTP باید از این مسیر جدا شود.

---

## 3. Official Provider API Findings

### 3.1 Authentication و Transport

**REST کلاسیک:**

- Base: `https://rest.payamak-panel.com`
- `POST` با JSON
- فیلدهای `username` و `password`
- `password` در مستندات رسمی همان **API Key** پنل است.
- Credential Store باید `username` و `apiKey` را جدا نگه دارد؛ رمز ورود پنل استفاده نشود.

**SOAP:**

- `https://api.payamak-panel.com/post/Send.asmx`
- WSDL موجود است.
- متدهای بیشتری دارد، اما برای نیازهای نسخه اول REST کافی است.
- توصیه: REST JSON؛ SOAP در نسخه اول استفاده نشود.

**کنسول ملی‌پیامک:**

- REST + Auth Token
- نمونه رسمی: `https://console.melipayamak.com/api/send/simple/{token}`
- Token در URL Path قرار می‌گیرد.
- مستندات کامل متدهای کنسول از منابع عمومی تأیید نشد.
- **UNVERIFIED:** قرارداد کامل کنسول، Delivery Status، Credit، Sender Numbers و Rate Limitهای آن.
- تصمیم ثبت‌شده: REST کلاسیک، مشروط به تأیید دسترسی واقعی.

### 3.2 Endpointها

- ارسال ساده:
  - `POST /api/SendSMS/SendSMS`
  - `username`, `password`, `to`, `from`, `text`, `isflash`
  - خروجی: `Value`, `RetStatus`, `StrRetStatus`

- OTP:
  - `POST /api/SendSMS/SendOTP`
  - `username`, `password`, `to`, `from`, `code`
  - ارسال از خط مجاز و بدون تأیید متن
  - برای OTP مسیر Platform Auth استفاده شود؛ نه Tenant SMS.

- گروهی:
  - `POST /api/SendSMS/SendMultipleSMS`
  - آرایه `to` و `text`
  - حداکثر 100 ردیف
  - برای Pipeline فعلی که هر Message یک گیرنده دارد لازم نیست.

- ارسال خدماتی/Pattern:
  - `POST /api/SendSMS/BaseServiceNumber`
  - `text`, `to`, `bodyId`
  - **UNVERIFIED:** الزام Pattern برای هر خط خدماتی و امکان Free Text.

### 3.3 Provider Idempotency

- در مستندات رسمی عمومی، Header یا Fieldی برای Idempotency Key پیدا نشد.
- Provider تضمینی برای جلوگیری از ارسال دوباره ندارد.
- `idempotencyKey` داخلی فقط برای Correlation/Logging است و باید فرض شود Provider آن را نادیده می‌گیرد.
- **نتیجه:** جلوگیری از Duplicate در سطح Provider ممکن نیست؛ هیچ Exactly-once ادعا نمی‌شود.

### 3.4 Delivery Status

- `POST /api/SendSMS/GetDeliveries` — یک `recID`، با Credential
- `POST /api/SendSMS/GetNewDeliveries` — آرایه `recID`، با Credential
- `POST /api/SendSMS/GetDeliveries2` — عمومی، فقط `recID`
- توصیه: استفاده از Queryهای احرازشده؛ `GetDeliveries2` استفاده نشود.

کدهای تحویل:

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

**فقط کد `1` تحویل به گوشی را تأیید می‌کند.**

**UNVERIFIED:** Terminality و Retryability کدهای `2`, `3`, `5`, `16`, `35`, `300`, `500` و معنای دقیق `100` از منابع رسمی عمومی به‌طور قطعی تأیید نشده است؛ این کدها تا تأیید عملی نباید به `failed` یا Resend خودکار نگاشت شوند.

### 3.5 Callback

- در مستندات رسمی عمومی، DLR Callback یا Webhook تحویل پیدا نشد.
- `GetDeliveries2` Query است، نه Callback.
- **UNVERIFIED:** وجود Callback در کنسول یا قرارداد پنل.
- تصمیم ثبت‌شده: Polling.

### 3.6 Credit و Sender Numbers

- `GetCredit`: موجودی پنل بر حسب Message Units
- `GetCredit2`: موجودی ریالی
- `GetUserNumbers`: لیست شماره‌های اختصاصی
- این‌ها مربوط به **Provider Account** هستند، نه Tenant Credit.
- **UNVERIFIED:** ساختار دقیق JSON `GetUserNumbers`، وجود نوع/قابلیت خط در خروجی، و واحد دقیق `GetCredit`.

### 3.7 Rate Limit و IP

- خطاهای امنیتی:
  - `-108`: IP مسدود به دلیل تلاش ناموفق
  - `-109`: تنظیم IP مجاز الزامی
  - `-110`: استفاده از API Key الزامی
  - `-111`: IP مجاز نیست
  - `-112`: دسترسی Web Service غیرفعال
- محدودیت‌ها:
  - `3`: محدودیت روزانه
  - `4`: محدودیت حجم
  - `19`: سقف روزانه API
- **UNVERIFIED:** عدد دقیق Rate Limitها؛ باید از پنل واقعی/پشتیبانی تأیید شود.
- IP خروجی Worker باید ثابت و در IP Allowlist پنل ثبت شود.

### 3.8 خطوط خدماتی و تبلیغاتی

- خط عمومی/تبلیغاتی:
  - ارسال از Web Service ممکن نیست؛ خطای `9`
- خط تبلیغاتی:
  - پنجره ارسال `08:00` تا `22:00`؛ خارج از آن ممنوع
  - ارسال به لیست سیاه مخابرات ندارد
- خط خدماتی:
  - برای OTP، اطلاع‌رسانی و Transactional
  - امکان ارسال به لیست سیاه دارد
  - شرایط خدماتی‌شدن و تأیید مدارک توسط پنل/پشتیبانی
- **UNVERIFIED:** رفتار واقعی هر خط، قابلیت OTP، الزام Pattern و محدودیت محتوا.

---

## 4. Current Gaps

### Production Blockers

- فقط Mock Provider وجود دارد.
- Provider در API Process ساخته می‌شود؛ باید فقط Worker به Credential دسترسی داشته باشد.
- Sender Line Registry و Routing بر اساس Purpose وجود ندارد.
- Credit Ledger و Reservation وجود ندارد.
- Delivery Polling و `unknown` State وجود ندارد.
- OTP Platform Auth Path وجود ندارد.
- Marketing Consent Capture وجود ندارد و Marketing باید غیرفعال بماند.
- Provider Rate Limiter و مدیریت محدودیت‌های Provider وجود ندارد.
- Credential Management برای Pilot و Rotation وجود ندارد.
- Template Pattern Binding وجود ندارد.

### Reliability / Data

- Timeout/Network/5xx بعد از Dispatch در کد فعلی Retry می‌شوند؛ ممکن است Duplicate ایجاد کنند.
- Malformed Response بعد از Dispatch Permanent فرض می‌شود؛ ممکن است Provider پذیرفته باشد.
- Retry فعلی برای محدودیت‌های روزانه Provider مناسب نیست.
- `smsSegments` تقریبی است و برای Multi-part دقیق نیست.
- `SmsMessage` فیلدهای Saga/Line/Purpose/Segments/Credit ندارد.
- `updatedAt` ندارد؛ ETag با تغییر Delivery Status اصلاح نمی‌شود.
- `cost` استفاده نمی‌شود.
- `business_settings.sms_sender` قابل ویرایش توسط Tenant است و نباید منبع Routing باشد.
- هیچ Saga/Reconciliation برای Reservation رهاشده یا Message بدون Reservation وجود ندارد.
- Reconciler با Job ID ثابت ممکن است با Job قبلی Failed/Completed برخورد کند؛ رفتار BullMQ باید تأیید شود.

---

## 5. Proposed Adapter Architecture

### 5.1 سه دسته Dispatch

خطاهای Service Prenetwork مانند Validation، Consent یا Credit پیش از Adapter رخ می‌دهند و `SmsProviderResult` نیستند. مدل زیر فقط نتیجه Adapter/فراخوانی Provider را توصیف می‌کند.

#### Definitely Not Dispatched

`not_dispatched` فقط زمانی مجاز است که عدم ارسال درخواست به Provider با اطمینان قابل اثبات باشد:

- DNS Failure پیش از باز کردن Connection
- TCP Connection Refused پیش از نوشتن Request
- TLS Handshake Failure پیش از نوشتن HTTP Body
- هر خطای Transport دیگری که Transport Layer ثابت کند Body ارسال نشده است
- توقف پیش از Dispatch که با وضعیت Durable و Evidence قابل اثبات است

→ Retry محدود مجاز است، مشروط به `retryable: true`؛ چون ارسال Body قطعاً انجام نشده است.

#### Definitive Rejection

`rejected` فقط برای پاسخ معتبر و قابل‌انتساب به Provider استفاده می‌شود:

- `RetStatus != 1` با Error Code شناخته‌شده
- `Value` خطای شناخته‌شده
- HTTP 4xx با Envelope قابل‌اعتبارسنجی Provider و خطای شناخته‌شده
- خطاهای Auth/IP/Line/Credit/Limit/Content/Recipient که Provider صریحاً اعلام کرده است

**HTTP Error Rules:**

- HTTP 4xx یا 5xx به‌تنهایی اثبات نمی‌کند Provider درخواست را دریافت یا رد کرده است.
- HTTP 4xx فقط با Envelope معتبر Provider و خطای شناخته‌شده → `rejected`.
- HTTP 5xx پس از احتمال Dispatch → `ambiguous`.
- Timeout یا Connection Reset پس از احتمال ارسال Body → `ambiguous`.
- خطای Proxy، Gateway یا واسط شبکه بدون شواهد قطعی از وضعیت Provider → `ambiguous`.
- DNS/TCP/TLS Failure قبل از Dispatch → `not_dispatched`، فقط اگر عدم ارسال Body قابل اثبات باشد.
- اگر شواهد کافی برای رد یا عدم ارسال وجود ندارد، تصمیم محافظه‌کارانه **`ambiguous`** است.

→ Fail یا Defer بر اساس نوع خطا. Retry فقط برای Operational Limitهای صریحاً قابل‌Retry و پس از زمان مشخص/رفع مشکل مجاز است.

#### Ambiguous Dispatch

`ambiguous` هرگاه مشخص نباشد Provider درخواست را پذیرفته است یا خیر:

- Timeout پس از احتمال ارسال Body
- Connection Reset پس از احتمال ارسال Body
- HTTP 5xx پس از احتمال Dispatch
- Proxy/Gateway Error بدون Envelope معتبر Provider
- Malformed/Unparseable Response
- پاسخ بدون `RetStatus`/`Value` معتبر
- Crash Worker پس از ثبت `dispatching` و پیش از دریافت نتیجه

→ وضعیت داخلی `unknown`؛ Retry خودکار ممنوع؛ Reconciliation/تصمیم دستی.

### 5.2 Internal Dispatch State

پیشنهاد:

- `not_dispatched`
- `dispatching`
- `accepted`
- `rejected`
- `ambiguous` → Message Status `unknown`
- `config_error` → قبل از Dispatch؛ پیام ارسال نمی‌شود

Worker باید `dispatching` را **قبل از Network Call** به‌صورت Durable ذخیره کند. اگر Crash پس از این نقطه رخ دهد، Recovery باید `unknown` ثبت کند؛ حتی اگر ممکن است درخواست واقعاً ارسال نشده باشد. این تصمیم برای جلوگیری از Duplicate است، نه برای تضمین تحویل.

### 5.3 Provider Contract پیشنهادی

```ts
interface SmsProvider {
  readonly code: string;
  readonly capabilities: SmsProviderCapabilities;

  send(request: SmsSendRequest): Promise<SmsProviderResult>;
  getDeliveries(ids: string[]): Promise<SmsDeliveryResult[]>;
  getAccountBalance?(): Promise<SmsAccountBalance>;
  listSenderLines?(): Promise<SmsProviderLine[]>;
}
```

`SmsSendRequest`:

- `to`, `body`
- `category`
- `purpose`: `otp | transactional | marketing`
- `senderLine`
- `providerBodyId?`
- `idempotencyKey?` — فقط Correlation داخلی؛ نه تضمین Provider

`SmsProviderResult`:

```ts
type SmsProviderResult =
  | {
      kind: 'accepted';
      providerMessageId: string;
    }
  | {
      kind: 'not_dispatched';
      code: string;
      retryable: boolean;
    }
  | {
      kind: 'rejected';
      code: string;
      retryAfterSeconds?: number;
    }
  | {
      kind: 'ambiguous';
      code: string;
    }
  | {
      kind: 'config_error';
      code: string;
    };
```

**قواعد Result Model:**

- `not_dispatched` فقط زمانی مجاز است که عدم ارسال درخواست به Provider با اطمینان قابل اثبات باشد.
- `rejected` فقط برای پاسخ معتبر و قابل‌انتساب به Provider استفاده شود.
- `ambiguous` هرگاه مشخص نباشد Provider درخواست را پذیرفته است یا خیر.
- `config_error` فقط برای خطاهای پیکربندی قابل‌تشخیص پیش از Dispatch استفاده شود.
- `retryable` فقط برای `not_dispatched` با شواهد قطعی یا خطاهای عملیاتی صریحاً قابل‌Retry معنا دارد؛ در `rejected` فقط با `retryAfterSeconds` و Policy عملیاتی می‌توان Defer کرد.
- هیچ خطای `ambiguous` نباید به‌صورت خودکار Retry شود.
- `config_error` نباید Retry شود؛ ابتدا پیکربندی اصلاح و سپس درخواست جدید ثبت می‌شود.
- Provider Idempotency Key مستند نیست؛ `idempotencyKey` داخلی هیچ تضمین Exactly-once ایجاد نمی‌کند.

### 5.4 مسئولیت‌ها

**Adapter:**

- REST/HTTP، Authentication، TLS، Timeout
- ساخت Payload مخصوص ملی‌پیامک
- Parse کردن Envelope
- استخراج Provider Message ID
- نگاشت Error به Code داخلی
- Delivery Status و Balance Query
- عدم Log کردن Secret/Raw Body
- عدم شناخت Tenant DB، Ledger، Queue یا Consent

**SMS Service / API:**

- Validation، Idempotency، Consent، Template
- Routing بر اساس Purpose
- Reservation و Saga
- ایجاد Message/Outbox
- Audit

**Worker:**

- Tenant Resolve، Lock، Load Message
- Consent Recheck
- Sender Line Revalidate
- Ledger Reservation Check
- Dispatch State Machine
- Provider Call
- Persist، Retry، Defer، Unknown
- Settle/Release
- Delivery Polling، Balance Snapshot

### 5.5 جداسازی Provider از API

- API Module نباید Provider را بسازد یا Credential را بارگذاری کند.
- Provider Factory فقط در Worker Runtime.
- `SmsService` فقط Gate/RateLimit/DB و Ledger را می‌بیند.
- Worker تنها Processی است که Secret Provider را می‌خواند.
- Delivery Poller و Balance Poller نیز در Worker Boundary هستند، نه API.

### 5.6 مسیر مستقل OTP

- OTP در `Platform Auth`/`OTP Service` مستقل است.
- OTP از `POST /api/v1/sms/send` و `SmsMessage` Tenant استفاده نمی‌کند.
- Adapter مشترک است، اما Queue، Policy، Authorization، Rate Limit، Lifecycle و ذخیره‌سازی Challenge مستقل است.
- OTP از Tenant Credit کسر نمی‌شود؛ بودجه/سقف Platform جدا است.
- کد OTP نباید Plaintext در `sms_messages` یا Log ذخیره شود.
- خط OTP باید `allowedPurposes` شامل `otp` داشته باشد؛ Fallback به خط دیگر ممنوع.
- جریان کامل احراز هویت OTP یک Workstream جداگانه است و در 11 PR زیر Unless Approved ادغام نمی‌شود.

---

## 6. Multi-Sender Design

### 6.1 ثبت خطوط

فیلدهای پیشنهادی:

- `id`
- `providerId`
- `lineNumber`
- `lineType`: `service_dedicated`, `service_shared`, `advertising_dedicated`, `general_public`, `unknown`
- `allowedPurposes`: `otp`, `transactional`, `marketing`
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

`GetUserNumbers` فقط شماره را برمی‌گرداند؛ نوع و قابلیت خط باید دستی تأیید و ثبت شود.

### 6.2 Routing

1. `purpose` سمت سرور
2. Provider Account فعال
3. Line فعال
4. `allowedPurposes` شامل Purpose
5. `countryCode` مقصد
6. قابلیت‌های لازم مانند `supportsOtp`
7. Tenant Assignment در صورت وجود
8. مرتب‌سازی بر اساس `priority` و سپس `id`
9. هیچ کاندیدایی → `503 SMS_SENDER_LINE_UNAVAILABLE`
10. ذخیره Snapshot خط در Message:
    - `senderLineId`
    - `senderPhone`

### 6.3 Fallback

- `allowFailover` پیش‌فرض `false`.
- Fallback فقط اگر:
  - همان Purpose
  - همان Country
  - خط جایگزین صریحاً مجاز
  - Policy Product Owner
- `SmartSMS` ملی‌پیامک برای Fallback خودکار استفاده نمی‌شود.
- `business_settings.sms_sender` منبع Routing نیست و باید Deprecate شود.

### 6.4 Marketing

- Marketing در نسخه اول غیرفعال است.
- `SMS_MARKETING_ENABLED=false` یا معادل آن.
- درخواست Marketing باید پیش از Provider رد شود.
- علت: عدم وجود Consent Capture و Opt-out Management کامل.

---

## 7. Delivery Status and Error Handling

### 7.1 Mapping دقیق — پنج دسته

#### 1) Confirmed Delivered

- `1` → `delivered` — تنها کد تأیید تحویل به گوشی.
- `deliveredAt` فقط در این حالت نوشته می‌شود.
- `status` داخلی `delivered`.

#### 2) Confirmed Provider/Telecom Failure

- در منابع رسمی عمومی بررسی‌شده، هیچ‌یک از کدهای تحویل به‌صورت مستند به‌عنوان «Terminal Failure قطعی» تأیید نشده است.
- کدهای `2`, `3`, `5`, `16`, `35`, `300`, `500` در مستندات به‌عنوان Failure Description آمده‌اند، اما **معنای نهایی، Terminal بودن و Retryability آن‌ها UNVERIFIED است**.
- تا زمان تأیید از مستندات معتبر یا آزمایش واقعی حساب، این کدها نباید به‌صورت خودکار به `failed` نگاشت شوند.
- در صورت نیاز به نمایش، باید به‌عنوان `failure_indication` یا `unknown` ثبت شوند و وضعیت قبلی حفظ شود.

#### 3) Intermediate/Pending

- `0` → ارسال‌شده به مخابرات؛ `sent`، نه `delivered`.
- `8` → رسیده به مخابرات؛ `sent`.
- `200` → ارسال‌شده؛ `sent`.
- `400` → در صف ارسال؛ `sent`.
- این کدها هرگز `delivered` یا `failed` نیستند.

#### 4) Unknown/Unverified

- `100` → وضعیت نامشخص؛ نباید به‌صورت خودکار `failed` شود؛ وضعیت قبلی یا `unknown` حفظ می‌شود.
- `2`, `3`, `5`, `16`, `35`, `300`, `500` تا زمان تأیید Terminality در این دسته/UNVERIFIED باقی می‌مانند؛ هیچ Failed خودکار یا Resend خودکار مجاز نیست.
- عدم تأیید Provider، عدم وجود Record یا پاسخ مبهم نباید به Success یا Failure قطعی تبدیل شود.

#### 5) Query Error

- `-2`, `-3`, `-10` → خطای Query؛ هیچ تغییری در وضعیت قبلی پیام ایجاد نمی‌کند.
- `-1` (در صورت استفاده از `GetDeliveries2`) → Record پیدا نشد؛ عدم تأیید وضعیت؛ وضعیت قبلی تغییر نکند.
- خطای Query فقط باعث Retry خود Query می‌شود، نه Resend پیام.

**قواعد عمومی:**

- هیچ Delivery Status به‌تنهایی مجوز Resend خودکار نیست.
- کد `2` در پاسخ ارسال (اعتبار ناکافی) با کد `2` در گزارش تحویل (نرسیده به گوشی) یکی نیست؛ باید Context فراخوانی تفکیک شود.
- `UNVERIFIED` صریح: Terminality و معنای نهایی `2`, `3`, `5`, `16`, `35`, `300`, `500`; معنای دقیق `100`; رفتار Queryهای تکمیلی.

### 7.2 سه لایه وضعیت

- **Provider Accepted:** `RetStatus=1` و دریافت `providerMessageId`; داخلی `sent`.
- **Operator/Telecom Submission:** `0`, `8`, `200`, `400`; هنوز تحویل نهایی نیست.
- **Handset Delivered:** فقط `1`; داخلی `delivered`.

پیشنهاد: برای وضوح، `deliveryStage` یا فیلد معادل ذخیره شود؛ `sent` به‌تنهایی به معنی تحویل به گوشی نیست.

### 7.3 Error Mapping

- Definitely Not Dispatched:
  - Local Validation/Consent/Credit (outside Provider Result)
  - DNS/TCP/TLS before Dispatch، فقط با شواهد عدم ارسال Body
  - No Sender Line / Provider Config پیش از Dispatch → `config_error`
  - Retry محدود فقط برای Transport Failure با `retryable: true`
- Definitive Rejection:
  - Auth/IP/Line/Credit/Limit/Content/Recipient که Provider در Envelope معتبر اعلام کرده است.
  - Fail، Defer یا Alert طبق نوع.
  - HTTP 4xx/5xx به‌تنهایی Definitive نیست.
- Operational Limits:
  - `2`, `3`, `4`, `19` در پاسخ ارسال Provider
  - Provider صریحاً پذیرش را رد کرده است.
  - Retry فقط پس از Top-up/Reset/Defer Time.
  - نباید با 5 Attempt کوتاه فعلی مصرف شود.
  - این کدها با کدهای Delivery Status اشتباه گرفته نشوند.
- Ambiguous:
  - Timeout/Reset/5xx/Malformed Response after Dispatch
  - Proxy/Gateway Error بدون Envelope معتبر Provider
  - `unknown`
  - Retry خودکار ممنوع

### 7.4 Unknown Reconciliation

- پیام `unknown` با Reservation فعال نگه داشته می‌شود.
- Worker/Job نباید به‌صورت خودکار Resend کند.
- مسیر پیشنهادی:
  1. ثبت `dispatchState=ambiguous`
  2. ثبت `unknownReason`
  3. ایجاد Case در صف Reconciliation
  4. بررسی دستی یا API Provider در صورت وجود
  5. اگر Provider پذیرش را تأیید کرد: `sent`/`delivered` بر اساس Status، و Settle
  6. اگر Provider صریحاً عدم پذیرش را تأیید کرد: `failed` و Release
  7. اگر قابل تعیین نبود: `unknown` بماند؛ هیچ Fail خودکار
- **UNVERIFIED:** امکان Query پیام با `GetMessages` بر اساس زمان/گیرنده برای تشخیص Unknown؛ این قابلیت باید با پنل واقعی تأیید شود.

### 7.5 Delivery Polling

- `GetNewDeliveries` با Batch
- فقط کد `1` → `delivered` و `deliveredAt`
- کدهای میانی `0`, `8`, `200`, `400` هرگز `delivered` نمی‌شوند.
- خطای Query وضعیت قبلی را تغییر نمی‌دهد.
- `100` نباید به `failed` تبدیل شود.
- کدهای `2`, `3`, `5`, `16`, `35`, `300`, `500` تا تأیید Terminality نباید به `failed` نگاشت شوند؛ وضعیت قبلی یا `unknown` حفظ شود.
- هیچ Delivery Status به‌تنهایی مجوز Resend خودکار نیست.
- `deliveryCheckedAt` و `updatedAt` ذخیره شود.
- ETag باید پس از تغییر وضعیت عوض شود.
- Callback در نسخه اول ندارد.

---

## 8. Credit Ledger Design

### 8.1 تفکیک دو اعتبار

- **Tenant Credit Ledger:** اعتبار داخلی هر کسب‌وکار؛ مستقل.
- **Provider Account Credit:** موجودی پنل مرکزی ملی‌پیامک؛ مستقل.
- هیچ‌کدام جای دیگری را نمی‌گیرند.
- یک حساب مرکزی ملی‌پیامک متعلق به پلتفرم.
- هر Tenant Ledger مستقل دارد.
- قیمت‌گذاری و تخصیص نهایی باز است.

### 8.2 فیلدهای Account

- `availableUnits`: قابل رزرو
- `reservedUnits`: رزرو‌شده در انتظار Settle
- `consumedUnits`: مصرف خالص تسویه‌شده
- `version`
- `updatedAt`

Invariants:

- `availableUnits >= 0`
- `reservedUnits >= 0`
- `consumedUnits >= 0`
- مجموع `available + reserved + consumed` با Grant/Refund/Reversal تغییر می‌کند، اما Reserve/Settle/Release آن را ناپدید نمی‌کند.

### 8.3 Ledger

- Append-only / Immutable
- `entryType`:
  - `grant`
  - `reserve`
  - `settle`
  - `release`
  - `refund`
  - `reversal`
  - `adjustment`
- `idempotencyKey` Unique
- `deltaAvailableUnits`
- `deltaReservedUnits`
- `deltaConsumedUnits`
- `availableAfter`
- `reservedAfter`
- `consumedAfter`
- `reason`
- `refType`, `refId`
- `createdBy`, `createdAt`

### 8.4 عملیات و Idempotency

- **Grant:** `available +n`
- **Reserve:** `available -n`, `reserved +n`
- **Confirm:** تغییر Reservation از `reserved_pending_message` به `reserved`؛ بدون تغییر موجودی
- **Settle:** `reserved -n`, `consumed +n`
- **Release:** `reserved -n`, `available +n`
- **Refund:** `available +n`, `consumed -n`
- **Reversal:** اصلاح Append-only با Entry جدید و دلیل؛ هرگز Update/Delete
- **Adjustment:** فقط Platform Admin با Audit

**Idempotency Rules:**

- عملیات `Reserve`, `Confirm`, `Settle`, `Release`, `Refund`, `Reversal` همگی Idempotent هستند.
- هر عملیات Idempotency Key پایدار و یکتا دارد؛ نمونه:
  - `reserve:<tenantId>:<messageId>`
  - `confirm:<reservationId>`
  - `settle:<reservationId>`
  - `release:<reservationId>`
  - `refund:<refundOperationId>`
  - `reversal:<reversalOperationId>`
- تکرار همان کلید نباید موجودی یا Ledger را دوباره تغییر دهد؛ باید نتیجه قبلی را بازگرداند.
- Unique Constraint روی Idempotency Key در Ledger/Operation Store وجود دارد.
- هر تغییر Account و Ledger Entry در **یک Transaction محلی** روی Control DB انجام می‌شود.
- عملیات Account با Transaction و Row Lock (`SELECT ... FOR UPDATE`) یا کنترل Optimistic Version انجام می‌شود.

**Concurrency Rules:**

- دو Reserve هم‌زمان نباید `availableUnits` را منفی کنند.
- بررسی موجودی و کاهش Available باید در یک Transaction با Lock باشد.
- هر Transition وضعیت Reservation باید شرط وضعیت قبلی داشته باشد:
  - `Confirm`: فقط از `reserved_pending_message`
  - `Settle`: فقط از `reserved` یا `unknown_hold` پس از تأیید Provider
  - `Release`: فقط از `reserved_pending_message`, `reserved` یا `unknown_hold` پس از عدم پذیرش
  - `Refund`/`Reversal`: فقط بعد از `settled`
- Repeat عملیات قبلی باید No-op باشد، نه Trigger دوباره Debit/Credit.

### 8.5 Saga قابل‌بازیابی

هیچ Distributed Transaction فرض نمی‌شود.

**Reservation States:**

- `reserved_pending_message`
- `reserved`
- `settled`
- `released`
- `refunded`
- `unknown_hold`

**ترتیب:**

1. API اعتبارسنجی و Idempotency را انجام می‌دهد.
2. Central Ledger `Reserve` با `messageId` و Idempotency Key:
   - `available -= n`
   - `reserved += n`
   - State: `reserved_pending_message`
   - تکرار همان Key -> همان Reservation؛ بدون تغییر موجودی
3. Tenant Transaction:
   - `SmsMessage` با `creditReservationId`
   - `OutboxEvent`
   - در صورت خطا: API `Release` را Idempotent Attempt می‌کند.
4. بعد از Commit، Central Reservation با `Confirm` از `reserved_pending_message` به `reserved` منتقل می‌شود.
5. Worker قبل از Provider:
   - Reservation فعال را بررسی می‌کند.
   - اگر Message وجود دارد و Reservation State `reserved_pending_message` است، Confirm/Resume می‌کند.
   - Message بدون Reservation ارسال نمی‌شود.
6. Provider Result:
   - `accepted` → `Settle`
   - `rejected` → `Release` یا `Defer` طبق نوع خطا
   - `ambiguous` → `unknown_hold`؛ نه Settle نه Release
   - `config_error` → `Release`؛ پیام ارسال نمی‌شود
   - `not_dispatched` با `retryable: true` → Reservation حفظ می‌شود؛ Retry محدود
   - `not_dispatched` با `retryable: false` → `Release`
7. Unknown Resolution:
   - Provider accepted → `Settle`
   - Provider صریحاً rejected/not accepted → `Release`
   - نامشخص → `unknown_hold` بماند.

### 8.6 Crash Points

- **Crash بعد از Reserve، قبل از Tenant Message:**
  - Reservation یتیم است.
  - Sweeper فقط پس از بررسی Tenant Message، Outbox، Dispatch State و نبود Provider Call احتمالی می‌تواند Release کند.
  - اگر شواهد کافی نبود → `unknown_hold` و Reconciliation Case.
- **Crash بعد از Tenant Commit، قبل از Confirm:**
  - Message وجود دارد.
  - Sweeper/Worker Message را می‌بیند → Confirm/Resume؛ Release نمی‌شود.
- **Crash بعد از Outbox، قبل از Relay:**
  - Relay/Reconciler Message را پردازش می‌کند؛ Reservation فعال است.
- **Crash قبل از Dispatch Marker:**
  - از دید Worker ارسال شروع نشده است؛ Retry/Recovery محدود مجاز.
- **Crash بعد از Dispatch Marker و قبل از Provider Response:**
  - Recovery باید `unknown` ثبت کند.
  - Retry خودکار ممنوع.
  - Reservation `unknown_hold`.
- **Crash بعد از Provider Accepted و قبل از Persist:**
  - همان Unknown؛ Retry خودکار ممنوع؛ Reconciliation.
- **Crash بعد از Provider Accepted و قبل از Settle:**
  - Message `sent`؛ Reservation فعال.
  - Settlement Idempotent دوباره اجرا می‌شود.
- **Crash بعد از Definitive Rejection و قبل از Release:**
  - Release دوباره Idempotent اجرا می‌شود.
- **Crash حین Local Ledger Transaction:**
  - Transaction Rollback می‌شود؛ Idempotency Key و Ledger Entry ناقص باقی نمی‌ماند.
- **Message بدون Reservation:**
  - Worker ارسال نمی‌کند.
  - Reconciliation آن را به `blocked`/Case مدیریتی می‌برد؛ هرگز Send خودکار.
- **Reservation پیام `unknown`:**
  - هرگز به‌صورت خودکار Release نمی‌شود.
  - تا تصمیم Reconciliation در `unknown_hold` می‌ماند.

### 8.7 Orphan Sweeper و Reconciliation

Sweeper نباید صرفاً با گذشت TTL یک Reservation را Release کند. پیش از Release باید:

1. Tenant Message را بررسی کند.
2. وجود Outbox و وضعیت آن را بررسی کند.
3. وضعیت Dispatch را بررسی کند.
4. مطمئن شود Message وارد `dispatching` یا `ambiguous` نشده است.
5. مطمئن شود هیچ Provider Call احتمالی در جریان نیست.

**اگر احتمال Dispatch وجود دارد:**

- Reservation نباید آزاد شود.
- وضعیت به `unknown_hold` منتقل شود یا در همان وضعیت امن باقی بماند.
- Reconciliation Case ایجاد شود.
- هیچ Fail/Success قطعی از روی TTL یا حدس ساخته نشود.

**اگر Message وجود ندارد و عدم Dispatch قطعی است:**

- Release می‌تواند به‌صورت Idempotent انجام شود.

**سایر قواعد:**

- پیام بدون Reservation: Block/Alert؛ بدون Send.
- Outbox/Worker Failure: Reconciler با Job ID و Reservation Check.
- Settlement/Release Failure: Retry داخلی Idempotent.
- Unknown: Case دستی/خودکار؛ نه Fail خودکار.
- Sweeper نباید یک وضعیت مبهم را به‌اشتباه به موفقیت یا شکست قطعی تبدیل کند.
- Sweeper نباید Reservation مربوط به Message در `unknown` را آزاد کند.

### 8.8 هزینه چندبخشی

- Segment Calculator دقیق برای GSM-7/UCS-2 و Multi-part.
- Reserve بر اساس Segment تخمینی.
- Settle بر اساس Segment واقعی.
- ذخیره `segments` و `creditUnits`.
- هزینه واقعی Provider در `provider_cost_amount`/`provider_cost_currency` مرکزی.
- **UNVERIFIED:** API هزینه واقعی هر پیامک چندبخشی؛ `GetSmsPrice` تخمینی است و به اپراتور/خط/متن وابسته است.
- Reconciliation دوره‌ای بین Tenant Consumption و Provider Statement/Balance Snapshot.

---

## 9. Security Assessment

### نقاط قوت فعلی

- Consent Fail-closed
- Phone Masked در API و Audit
- Body فقط در Detail
- Raw Provider Error ذخیره نمی‌شود
- Idempotency محلی
- Tenant Context از Token
- Worker جدا از API
- Payload حاوی PII نیست
- Rate Limit Fail-closed

### کنترل‌های اصلاحی

- **Credential:**
  - Pilot: Environment Variables/Secret Injection کافی است.
  - فقط Worker Process به Credential دسترسی دارد.
  - API Process و Tenant DB به Credential دسترسی ندارند.
  - Secret در DB، Log، Stack Trace، Report یا Frontend نیست.
  - Secret Manager/KMS برای Production بعدی برنامه‌ریزی می‌شود؛ برای Pilot Blocker نیست.
- **API/Worker:**
  - Provider Factory از API Module جدا شود.
  - Delivery/Balance Pollerها در Worker Boundary باشند.
- **Sender Line:**
  - Registry مرکزی، تحت کنترل پلتفرم.
  - Tenant Owner نمی‌تواند خط دلخواه یا Provider Config را تغییر دهد.
  - `business_settings.sms_sender` منبع ارسال نیست.
- **IP و TLS:**
  - IP ثابت Worker در IP Allowlist.
  - TLS Verification فعال؛ HTTP ممنوع.
  - خطاهای `-108`, `-109`, `-111` Alert.
- **OTP:**
  - OTP Code در DB به‌صورت Hash.
  - Expiry، Attempt Limit، Rate Limit مستقل.
  - Code در Log گزارش نشود.
  - OTP در `sms_messages` Tenant ذخیره نشود.
- **Marketing:**
  - تا تکمیل Consent Capture و Opt-out Management غیرفعال.
  - `ConsentRecord` باید Write Path و Audit داشته باشد.
- **Callback:**
  - نسخه اول ندارد.
  - آینده: Signature Verification، IP Allowlist در صورت پشتیبانی، Replay Protection، Idempotent Update.
- **Platform Admin:**
  - فقط Platform Admin با MFA و Permission صریح.
  - Permission فعلی 11تایی SMS Provider ندارد؛ افزودن `platform.sms.read/manage` نیازمند تصمیم و به‌روزرسانی Security Architecture است.
  - Credential در پاسخ Admin API نمایش داده نشود.

---

## 10. International Expansion Compatibility

- `SmsProvider` Provider-agnostic.
- منطق ملی‌پیامک فقط در Adapter.
- Provider/Lin Registry دارای `countryCodes`.
- Routing بر اساس کشور مقصد و Purpose.
- `packages/shared/src/phone.ts` از E.164 بین‌المللی پشتیبانی می‌کند؛ پیام خطای SMS فعلی ایران‌محور است و باید عمومی شود.
- نسخه اول فقط `IR` و `melipayamak`.
- OTP در آینده Provider/Locale مستقل دارد؛ Policy احراز هویت هر کشور جدا.
- Marketing Compliance و Quiet Hours هر کشور جدا.
- Tenant Ledger واحد باقی می‌ماند؛ Provider Account/Unit می‌تواند متفاوت باشد.

---

## 11. Database Changes Proposed

### Control Plane — `bp_control`

- `sms_providers` / Provider Account:
  - `id`, `code`, `name`, `adapter`
  - `providerType`, `countryCodes`
  - `status`, `priority`, `unit`
  - `secretRef` یا Metadata غیرحساس
  - **Pilot:** API Key در Environment/Secret Injection؛ در DB ذخیره نمی‌شود.
  - **Production آینده:** `configEnc` با KMS/Secret Manager.
  - `createdAt`, `updatedAt`

- `sms_sender_lines`
  - `id`, `providerId`, `lineNumber`, `lineType`
  - `allowedPurposes`, `supportsOtp`, `supportsTemplatePattern`, `supportsFreeText`, `supportsDeliveryReport`, `supportsMultipleRecipients`
  - `active`, `priority`, `allowFailover`
  - `countryCodes`, `sendWindow`
  - `dailyLimit`, `hourlyLimit`, `rateLimit`
  - `metadata`, timestamps

- `sms_credit_accounts`
  - `tenantId` PK
  - `unit`
  - `availableUnits`
  - `reservedUnits`
  - `consumedUnits`
  - `version`, `updatedAt`

- `sms_credit_reservations`
  - `id`, `tenantId`, `messageId`
  - `reservedUnits`, `settledUnits`
  - `status`: `reserved_pending_message | reserved | settled | released | refunded | unknown_hold`
  - `providerAccountId`
  - `expiresAt`, `confirmedAt`
  - `unknownReason?`
  - Unique `messageId`

- `sms_credit_ledger`
  - Append-only
  - `entryType`, `deltaAvailableUnits`, `deltaReservedUnits`, `deltaConsumedUnits`
  - `availableAfter`, `reservedAfter`, `consumedAfter`
  - `unit`, `idempotencyKey` Unique
  - `reason`, `refType`, `refId`, `createdBy`, `createdAt`

- `sms_provider_balance_snapshots`
  - `providerId`, `fetchedAt`, `balance`, `unit`, `expiresAt`

- `sms_provider_reconciliation_cases` — اختیاری برای Unknown/Orphan مدیریت‌شده.

- `platform_otp_challenges`
  - `id`, `phoneHash/phone` طبق سیاست PII
  - `codeHash`
  - `expiresAt`, `attempts`, `maxAttempts`
  - `consumedAt`, `status`
  - `providerMessageId`
  - `createdAt`
  - Code Plaintext ذخیره نشود.

### Tenant Plane

- `SmsStatus`: افزودن `unknown`
- `SmsPurpose`: `otp | transactional | marketing` — OTP فقط Platform؛ Tenant API برای Transactional/Marketing.
- `SmsMessage`:
  - `purpose`
  - `senderLineId`, `senderPhone`
  - `segments`, `creditUnits`
  - `creditReservationId`, `creditState`
  - `dispatchState`, `dispatchAttemptedAt`
  - `deliveryStage?`, `deliveryCheckedAt`
  - `updatedAt`
  - `nextAttemptAt`
  - `unknownReason?`
- `SmsMessage.status`:
  - `queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`
  - Unknown با `dispatchState=ambiguous`.
- `SmsTemplate`:
  - `purpose`
  - Pattern Binding جدول `SmsTemplateProviderBinding`:
    - `templateId`, `providerCode`, `providerAccountId`, `bodyId`, `variableOrder`
- `BusinessSetting.smsSender`: Deprecate به‌عنوان Routing Authority.
- `ConsentRecord`: در آینده Write Path + Audit برای Marketing؛ تا آن زمان Marketing غیرفعال.

**Cross-DB:** FK بین `sms_messages.senderLineId`/`creditReservationId` و جدول‌های Control وجود ندارد؛ Logical Reference + Snapshot + Reconciliation.

---

## 12. API Changes Proposed

### Tenant

- `POST /api/v1/sms/send`
  - همچنان `202`
  - فقط Transactional (Marketing تا فعال‌سازی Consent غیرفعال)
  - OTP در این Route پذیرفته نمی‌شود.
  - پاسخ:
    - `messageId`
    - `status: queued`
    - `category`
    - `estimatedSegments`
    - `creditsReserved`
  - Errorها:
    - `402 INSUFFICIENT_SMS_CREDITS`
    - `409 SMS_MARKETING_DISABLED`
    - `503 SMS_SENDER_LINE_UNAVAILABLE`
    - `503 SMS_PROVIDER_NOT_CONFIGURED`

- `GET /api/v1/sms/credits`
  - `sms:read`
  - `unit`, `availableUnits`, `reservedUnits`, `consumedUnits`, `lowBalance`

- `GET /api/v1/sms/credits/ledger`
  - `sms:read`
  - Paginated، فقط Tenant خودش

- `GET /api/v1/sms/messages/:id`
  - افزودن `purpose`, `senderLine`, `segments`, `creditUnits`, `status`, `deliveryStage?`
  - `providerMessageId` افشا نشود.
  - ETag با `updatedAt` یا وضعیت جدید.

- `GET /api/v1/sms/messages`
  - فیلتر `filter[purpose]` اختیاری

### Platform Auth / OTP

- OTP Endpointها در Namespace مستقل Platform Auth:
  - Request OTP
  - Verify OTP
  - Resend/Throttle
- OTP از Permission `sms:send` Tenant استفاده نمی‌کند.
- OTP از Tenant Credit استفاده نمی‌کند.
- OTP Challenge Lifecycle مستقل است.
- مسیر دقیق Endpointها باید در Specification امنیت احراز هویت تعیین شود.

### Platform Admin

- `/platform/sms/providers`
- `/platform/sms/sender-lines`
- `/platform/sms/provider-balance`
- `/platform/sms/reconciliation-cases`
- Permission پیشنهادی: `platform.sms.read`, `platform.sms.manage`
- فقط Platform Admin؛ Credential هرگز در Response نیست.

### Callback

- نسخه اول ندارد.
- آینده: `POST /api/v1/sms/webhooks/:provider` فقط با Signature و Security Design مستقل.

---

## 13. Implementation Roadmap

- **Stage 0:** تصمیم‌های باز و تأیید دسترسی واقعی.
- **Stage 1:** Provider Isolation، Contract، Adapter، Contract/Error Tests — PR-1 تا PR-4.
- **Stage 2:** Sender Line و Routing، Ledger، Saga — PR-5 تا PR-7.
- **Stage 3:** Timeout/Retry/Unknown، Delivery/Balance — PR-8 و PR-9.
- **Stage 4:** Template Pattern و Line Settings، Runbook/Canary — PR-10 و PR-11.
- **JOTP Auth Flow:** Workstream مستقل Platform Auth؛ Provider Adapter و Line Policy مشترک است، اما Lifecycle و Authorization جداست.
- **Marketing:** تا تکمیل Consent Capture و Opt-out غیرفعال.
- **Pilot:** فقط بعد از Canary واقعی و تأیید Product Owner.

---

## 14. Small PR Breakdown

### PR-1 — جداسازی Provider از API و Worker

- **Scope:** استخراج Provider Contract/Factory/Registry از `sms.module.ts`؛ حذف Provider از API DI graph؛ Worker-only factory.
- **Acceptance:** API بدون Credential/Provider Config Boot شود؛ Provider Token در API DI نباشد؛ Worker Mock کار کند.
- **Tests:** Architecture/DI Test؛ Worker Mock Test.
- **Depends:** ندارد.
- **Avoid:** تغییر Queue، Retry، UI یا Ledger.

### PR-2 — Provider Contract و Error Model

- **Scope:** `purpose`, `senderLine`, `SmsProviderResult` با `kind`های `accepted | not_dispatched | rejected | ambiguous | config_error`، Delivery/Balance Methods، Error Codeهای نرمال‌شده.
- **Acceptance:** مدل `not_dispatched/rejected/ambiguous/config_error` دقیقاً طبق قواعد Dispatch؛ Mock Contract را پیاده کند؛ `retryable` فقط برای `not_dispatched` قابل‌اثبات یا Operational Rejection صریح؛ API/Worker با Typeهای جدید Compile شوند.
- **Tests:** Contract Unit Tests؛ نگاشت سه دسته؛ Error Envelope Validation.
- **Depends:** PR-1.
- **Avoid:** Migration و Provider Network Call.

### PR-3 — Adapter واقعی ملی‌پیامک

- **Scope:** REST Client، Auth با API Key، HTTPS، Timeout، `SendSMS`، `SendOTP`، Parse Envelope، Error Mapping، Redaction.
- **Acceptance:** Endpoint و Payload درست؛ Secret در Log نباشد؛ Business Error با HTTP 200 به‌درستی رد شود؛ Default همچنان Mock.
- **Tests:** Fixture-based Tests؛ Timeout/Auth/HTTP 200 Business Error.
- **Depends:** PR-2.
- **Avoid:** DB/Line Registry/Credit Ledger.

### PR-4 — Contract Tests و Provider Error Tests

- **Scope:** Test Suite برای Mock و ملی‌پیامک؛ Error Catalog؛ Table-driven Tests برای سه دسته Dispatch و HTTP Error Rules.
- **Acceptance:** همه خطاهای Provider دسته‌بندی شوند؛ Timeout/5xx/Malformed بعد از Dispatch Ambiguous؛ فقط Envelope معتبر Provider → rejected؛ Proxy/Gateway/Network بدون شواهد → ambiguous؛ Pre-Dispatch Failure → not_dispatched با condition اثبات‌شده.
- **Tests:** Contract Tests؛ Provider Error Matrix؛ بدون Network و SMS واقعی.
- **Depends:** PR-3.
- **Avoid:** تغییرات غیرضروری Production.

### PR-5 — چند Sender Line و Routing

- **Scope:** Provider Account/Line Schema؛ Routing بر اساس Purpose/Country؛ خط OTP جدا؛ Marketing Disabled؛ Fallback غیرفعال؛ Snapshot در Message.
- **Acceptance:** انتخاب Deterministic؛ نبود کاندید → Fail Closed؛ OTP/Transactional/Marketing جدا؛ `smsSender` استفاده نشود.
- **Tests:** Routing Matrix؛ No-Fallback؛ Marketing Disabled؛ Tenant Isolation.
- **Depends:** PR-4.
- **Avoid:** OTP Auth Flow؛ UI گسترده.

### PR-6 — Credit Ledger

- **Scope:** `sms_credit_accounts`, `sms_credit_reservations`, `sms_credit_ledger`؛ available/reserved/consumed؛ Immutable؛ Idempotency؛ Reserve/Settle/Release/Refund/Reversal.
- **Acceptance:** Invariants؛ Idempotent Operations؛ Concurrency بدون Negative؛ هیچ فرض Distributed Transaction.
- **Tests:** Concurrency، Duplicate Key، Refund/Reversal.
- **Depends:** PR-5.
- **Avoid:** اتصال به API/Worker در این PR.

### PR-7 — اتصال Ledger با Saga قابل‌بازیابی

- **Scope:** Reserve قبل از Message؛ Tenant Transaction؛ Outbox؛ Confirm؛ Worker Settle/Release؛ Orphan Sweeper؛ Crash Recovery.
- **Acceptance:** 402 در کمبود؛ بدون Reservation ارسال نشود؛ Crash در هر نقطه قابل‌بازیابی؛ Settle/Release Idempotent؛ Message بدون Reservation Block شود.
- **Tests:** Failure Injection بین دو DB؛ Crash Points؛ Orphan؛ Outbox Failure.
- **Depends:** PR-6.
- **Avoid:** Provider واقعی؛ Delivery Polling.

### PR-8 — Timeout، Retry و Unknown

- **Scope:** Dispatch State Machine؛ Durable `dispatching`؛ `unknown`؛ عدم Retry خودکار برای Ambiguous؛ Operational Defer؛ Manual Reconciliation.
- **Acceptance:** Timeout/5xx/Malformed after Dispatch → unknown؛ Retry ممنوع؛ Pre-Dispatch Safe Retry؛ Definitive Rejection طبق نوع؛ `unknown` بدون تأیید به Failed تبدیل نشود.
- **Tests:** State Transition؛ Crash Injection؛ No-Duplicate Policy؛ Manual Resolution.
- **Depends:** PR-7 و PR-4.
- **Avoid:** Delivery Polling.

### PR-9 — Delivery Polling و Balance Snapshot

- **Scope:** `GetNewDeliveries`؛ Mapping پنج‌دسته؛ `updatedAt`/ETag؛ `GetCredit`/`GetCredit2`؛ Snapshot؛ Low Balance Alert.
- **Acceptance:** فقط `1` → delivered؛ کدهای میانی `sent`؛ Query Error بدون تغییر؛ `100` و `2/3/5/16/35/300/500` تا تأیید Terminality خودکار Failed نشوند؛ Balance Snapshot جدا از Tenant Ledger.
- **Tests:** Status Matrix؛ Query Error؛ ETag؛ Balance Snapshot؛ Unverified-Code Preservation.
- **Depends:** PR-8.
- **Avoid:** Callback و Refund Policy.

### PR-10 — Template Pattern و تنظیمات خطوط

- **Scope:** Pattern Binding (`bodyId`, variable order)؛ Line Capabilities/Limits؛ Minimal Platform Config/Admin.
- **Acceptance:** Pattern Mapping Validate؛ Line Limits اعمال؛ Marketing Disabled؛ Credential Display نشود؛ Tenant Access نداشته باشد.
- **Tests:** Pattern Validation؛ Authorization؛ Limit Enforcement.
- **Depends:** PR-5 و PR-9.
- **Avoid:** Refactor بزرگ UI.

### PR-11 — Runbook و Canary واقعی قبل از Pilot

- **Scope:** Runbook؛ IP Allowlist؛ Secret Injection؛ Disable/Rollback؛ Canary یک خط/یک Tenant/گیرنده تأییدشده.
- **Acceptance:** Canary Delivery/Status/Credit را ثابت کند؛ Logs بدون Secret؛ Rollback کار کند؛ تأیید Product Owner.
- **Tests/Evidence:** Canary Evidence؛ No Real SMS in CI؛ Manual Verification.
- **Depends:** PR-1 تا PR-10.
- **Avoid:** Production Traffic گسترده.

**OTP Auth Flow** یک Workstream مستقل است و در این 11 PR ادغام نمی‌شود؛ PR-3/PR-5/PR-8 زیرساخت Adapter/Line/Policy آن را فراهم می‌کنند.

---

## 15. Acceptance Criteria

- API Process هیچ Provider Credential یا Provider Instance ندارد.
- فقط Worker به Credential دسترسی دارد؛ Secret در Log/Report/DB Tenant نیست.
- `SMS_PROVIDER` پیش‌فرض `mock` است.
- سه دسته Dispatch Exact با `kind`های `not_dispatched | rejected | ambiguous | config_error` و شواهد تعریف شده و تست شده‌اند.
- `not_dispatched` فقط با اثبات عدم Dispatch؛ `rejected` فقط با Envelope معتبر؛ `ambiguous` در نبود شواهد کافی؛ HTTP 4xx/5xx به‌تنهایی Definitive نیست.
- Ambiguous Dispatch → `unknown`؛ Retry خودکار ممنوع.
- هیچ Exactly-once ادعا نشود.
- Ledger با available/reserved/consumed، Immutable، Idempotent برای Reserve/Confirm/Settle/Release/Refund/Reversal و بدون Negative است.
- Account و Ledger Entry در یک Transaction محلی؛ Unique Constraint Idempotency؛ دو Reserve هم‌زمان Available را منفی نمی‌کنند.
- Saga در Crashهای تعریف‌شده قابل‌بازیابی است.
- Sweeper فقط با بررسی Message/Outbox/Dispatch/Provider Call و اثبات عدم Dispatch Release می‌کند؛ Reservation unknown آزاد نمی‌شود.
- Delivery فقط با کد `1` به `delivered` تبدیل می‌شود.
- کدهای میانی `delivered` نمی‌شوند؛ `100` و `2/3/5/16/35/300/500` تا تأیید Terminality خودکار `failed` نمی‌شوند.
- خطای Query وضعیت پیام را تغییر نمی‌دهد.
- هیچ Delivery Status به‌تنهایی مجوز Resend خودکار نیست.
- Marketing تا Consent Capture غیرفعال است.
- OTP مسیر، Permission، Queue و Lifecycle مستقل دارد و از Tenant Credit استفاده نمی‌کند.
- Fallback غیرفعال است و Routing بر اساس Purpose/Country انجام می‌شود.
- IP Allowlist و TLS فعال است.
- هیچ Secret یا PII کامل در Log نیست.
- CI هیچ SMS واقعی ارسال نمی‌کند.
- Canary قبل از Pilot انجام و مستند می‌شود.

---

## 16. Product Owner Decisions

### تصمیم‌های ثبت‌شده

- بازار اولیه: **ایران**
- توسعه بعدی: **بین‌المللی و بدون تمرکز منطقه‌ای اولیه**
- SMS Provider نسخه اول: **ملی‌پیامک**
- حساب Provider: **یک پنل**
- Sender Lines: **چند خط در همان پنل**
- API: **REST کلاسیک، مشروط به تأیید دسترسی واقعی**
- Routing: **مرکزی و تحت کنترل پلتفرم**
- Fallback: **غیرفعال**
- OTP: **مسیر مستقل**
- Marketing: **تا تکمیل Consent غیرفعال**
- Delivery: **Polling**
- Timeout مبهم: **Unknown، بدون Retry خودکار**
- Credential: **فقط در Worker**
- Tenant Credit: **Ledger مستقل**
- Provider Credit: **موجودی مستقل پنل**

### مدل تجاری پیشنهادی نسخه اول

- یک حساب مرکزی ملی‌پیامک متعلق به پلتفرم.
- اعتبار داخلی مستقل برای هر Tenant.
- تخصیص اعتبار و قیمت‌گذاری نهایی همچنان نیازمند تصمیم تجاری Product Owner است.
- هیچ قیمت یا نرخ پیامکی فرض نشده است.

### تصمیم‌های باز

1. قیمت نهایی، نرخ هر Segment/خط/اپراتور و مالیات.
2. واحد اعتبار Tenant: Message Segment یا واحد دیگر.
3. سیاست شارژ/Refund/Reversal برای Failed/Undelivered/Unknown.
4. تخصیص اعتبار و مسئولیت Top-up پنل Provider.
5. سیاست دقیق حل Unknown و SLA آن.
6. Consent Capture و Opt-out Management برای Marketing.
7. Scope و Timeline جریان احراز هویت OTP.
8. الزام Pattern در خطوط خدماتی و مدیریت Body ID.
9. Retention داده‌های پیام و Logهای Provider.
10. Permission/UI مدیریت Provider در Platform.
11. تأیید دسترسی واقعی شبکه/API و محدودیت‌های واقعی پنل.

---

## 17. Risks and Unverified Assumptions

### UNVERIFIED Provider Capabilities

- عدد دقیق Rate Limit و سقف‌های روزانه/حجمی.
- ساختار دقیق `GetUserNumbers` و وجود نوع/قابلیت خط.
- کامل بودن قرارداد کنسول.
- وجود DLR Callback.
- Provider Idempotency.
- رفتار Provider در Timeout/5xx پس از پذیرش.
- تفکیک پاسخ معتبر Provider از Proxy/Gateway/Network Error برای HTTP 4xx/5xx.
- امکان Query پیام برای حل Unknown (`GetMessages`).
- قیمت واقعی هر پیامک چندبخشی.
- امکان Free Text روی هر خط خدماتی/اشتراکی.
- terminal بودن دقیق کدهای `2`, `3`, `5`, `16`, `35`, `300`, `500`.
- معنای دقیق `100` و رفتار Queryهای تکمیلی.
- دسترسی واقعی از دیتاسنتر ایران.
- IP Allowlist واقعی و اثر `-108`.
- واحد دقیق `GetCredit`/`GetCredit2`.
- تأثیر فیلتر محتوا و لینک روی Templateها.

### Risks Before Pilot

- هیچ Canary واقعی انجام نشده است.
- Provider Account واقعی و خطوط تأیید نشده‌اند.
- Ambiguous Dispatch ممکن است پیام‌های Unknown ایجاد کند که نیاز به Operator/Reconciliation دارند.
- Ledger Saga بین دو دیتابیس پیچیده است؛ باید Crash/Failure Injection کامل شود.
- Exactly-once وجود ندارد.
- Marketing هنوز Consent Capture/Opt-out ندارد.
- OTP Platform Auth Flow هنوز پیاده‌سازی نشده است.
- Credential فقط در Worker باید در Deployment واقعی ثابت شود.
- Pattern/خطوط خدماتی ممکن است الزامات محتوایی داشته باشند.
- Polling تحویل ممکن است تأخیر داشته باشد؛ Callback تأیید نشده است.
- رفتار Reconciler با Job ID ثابت باید Runtime تأیید شود.
- هیچ تستی در این مأموریت اجرا نشده و هیچ تغییر Source انجام نشده است.

---

## 18. Final Correction Summary

**بخش‌های اصلاح‌شده در این نسخه:**

- Provider Contract با Union دقیق `accepted | not_dispatched | rejected | ambiguous | config_error` و قواعد سه‌دسته Dispatch هماهنگ شد.
- قواعد تشخیص HTTP 4xx/5xx، Proxy/Gateway Error، Timeout/Reset و DNS/TCP/TLS پیش از Dispatch تفکیک شد.
- Delivery Mapping به پنج دسته `Confirmed Delivered`, `Confirmed Provider/Telecom Failure`, `Intermediate/Pending`, `Unknown/Unverified`, `Query Error` اصلاح شد.
- کدهای `2`, `3`, `5`, `16`, `35`, `300`, `500` تا تأیید Terminality صریحاً `UNVERIFIED` شدند و نگاشت خودکار به `failed` ممنوع شد.
- Ledger Idempotency برای `Reserve`, `Confirm`, `Settle`, `Release`, `Refund`, `Reversal` تکمیل شد.
- Concurrency Rules شامل Transaction/Row Lock/Unique Constraint/Transition شرطی و عدم منفی‌شدن `availableUnits` اضافه شد.
- Orphan Sweeper از Release صرفاً بر اساس TTL جدا شد و به بررسی Message/Outbox/Dispatch/Provider Call و ایجاد Reconciliation Case وابسته شد.
- Recovery در Crashهای بحرانی تکمیل شد؛ Reservation پیام `unknown` خودکار آزاد نمی‌شود.
- بخش Repository Verification برای مخزن گزارش و وضعیت Beauty Platform اصلاح شد.

**تصمیم‌های باز:** قیمت/نرخ/تخصیص اعتبار، واحد Ledger، Refund/Failed Policy، SLA حل Unknown، Consent Capture Marketing، Scope/زمان OTP Auth، Pattern خطوط خدماتی، Retention، Permissionهای Platform و تأیید دسترسی واقعی Provider.

**قابلیت‌های تأییدنشده Provider:** Rate Limit عددی، `GetUserNumbers` Structure، Callback، Provider Idempotency، Timeout Semantics، HTTP 4xx/5xx Attribution، Query Unknown، هزینه واقعی هر پیامک، Free Text/Pattern، Terminality دقیق `2/3/5/16/35/300/500`، معنا/رفتار `100`، دسترسی شبکه و IP.

**ریسک‌های باقی‌مانده قبل از Pilot:** نبود Canary، نبود تأیید حساب/خطوط، Unknownهای ناشی از Timeout، پیچیدگی Saga دو‌دیتابیسی، نبود Exactly-once، نبود Consent Capture برای Marketing، نبود OTP Auth Flow، الزامات Pattern و تأخیر Polling.

**ترتیب نهایی PRها:**

1. جداسازی Provider از API و Worker
2. Provider Contract و Error Model
3. Adapter واقعی ملی‌پیامک
4. Contract Tests و Provider Error Tests
5. چند Sender Line و Routing
6. Credit Ledger
7. اتصال Ledger به API و Worker با Saga
8. Timeout، Retry و Unknown
9. Delivery Polling و Balance Snapshot
10. Template Pattern و تنظیمات خطوط
11. Runbook و Canary واقعی قبل از Pilot

**تأیید این گزارش به معنی مجوز شروع پیاده‌سازی نیست.** منتظر بررسی و تأیید Product Owner هستم.

---

### Repository Verification

- Report repository: `ehssanehs/Gpt`
- Branch: `main`
- Changed report file: `reply-239ff04e.md`
- تنها فایل تغییر‌یافته در این مأموریت همان فایل گزارش است.
- Beauty Platform repository untouched:
  - Branch: `feat/m1.10.1-step3.7-a-sms-ui`
  - HEAD tree = `origin/main` tree: `fbd9eb4de92499777eadde032f729074685089b8`
  - هیچ تغییر Source، Migration، Config، Test، CI، Dependency، Branch، Commit، Push یا PR انجام نشد.
  - فایل‌های محافظت‌شده بدون تغییر:
    - `results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
    - `results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`