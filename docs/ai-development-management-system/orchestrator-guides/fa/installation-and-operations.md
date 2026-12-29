# راهنمای نصب، ارتقا و پیکربندی ارکسترتر توسعهٔ هوش مصنوعی

این راهنما نصب محلی برای توسعه، نصب عملیاتی با systemd و پستگرس، پیکربندی لازم پیش از نخستین اجرا و
کارهای روزمره (ارتقا، پشتیبان‌گیری، بازیابی و چرخش کلید) را توضیح می‌دهد. فرمان‌ها برای لینوکس و پوستهٔ Bash نوشته شده‌اند.

## ۱. پیش‌نیازها

- نسخهٔ Node.js برابر ۲۲ یا تازه‌تر (نسخهٔ ۲۶ روی میزبان مرجع آزموده شده است).
- پستگرس ۱۶، چه بستهٔ محلی و چه با داکر.
- ابزار npm که همراه Node می‌آید؛ ابزار ساخت دیگری لازم نیست چون esbuild سرور و کارگر را بسته‌بندی
  می‌کند.
- موارد اختیاری: داکر و Docker Compose، systemd، nginx به‌عنوان پروکسی معکوس، توکن ربات تلگرام و
  توکن یا GitHub App برای گیت‌هاب.
- عامل کدنویسی برای اجرای تسک‌ها: خط فرمان هرمس (`hermes chat --query-file - --oneshot --format stream-json`) روی همان میزبان یا در دسترس کارگر، یا هر عامل خط فرمانی که با رکورد `cli-generic`
  توصیف شود. برای اجرای آزمایشی و بی‌شبکه، ارایه‌دهنده و عامل و موتور `mock` به هیچ‌چیز نیاز ندارند.

## ۲. پروندهٔ محیط

همهٔ پیکربندی از محیط خوانده و در آغاز به کار اعتبارسنجی می‌شود (`src/config/env.ts`)؛ اگر مقدار لازم
نبود یا نامعتبر بود، پروسه با خطا بیرون می‌آید. از `.env.example` رونوشت بگیرید و ویرایش کنید:

- متغیر `NODE_ENV`: محیط اجرا، یکی از `development`، `test` یا `production`؛ پیش‌فرض `development`.
- متغیر `DATABASE_URL`: نشانی پستگرس، الزامی؛ نمونه: `postgresql://orchestrator:pass@127.0.0.1:5432/orchestrator`.
- متغیر `TEST_DATABASE_URL`: پایگاه‌دادهٔ جدا برای مجموعهٔ آزمون؛ هرگز آن را به پایگاه‌دادهٔ عملیاتی
  وصل نکنید.
- متغیر `PORT`: درگاه API؛ پیش‌فرض ۴۰۰۰.
- متغیر `HOST`: نشانی شنود API؛ پیش‌فرض `127.0.0.1`.
- متغیر `WEB_ORIGIN`: فهرست مجاز CORS برای داشبورد؛ پیش‌فرض `http://127.0.0.1:3000`.
- متغیر `PUBLIC_URL`: نشانی پایهٔ فراخوانی‌های بیرونی مانند وب‌هوک تلگرام؛ پیش‌فرض `http://127.0.0.1:4000`.
- متغیر `ORCHESTRATOR_ENCRYPTION_KEY`: کلید ۳۲ بایتی base64 برای رمزنگاری AES-256-GCM، الزامی؛ بسازید
  با `openssl rand -base64 32`.
- متغیر `BOOTSTRAP_TOKEN`: توکن یک‌بارمصرف برای ساخت نخستین حساب مالک.
- متغیر `WORKSPACE_ROOT`: زندان فضای کار هر تلاش؛ پیش‌فرض `./.data/workspaces`.
- متغیر `ARTIFACT_ROOT`: محل مصنوع‌ها مانند خروجی تلاش و گزارش تحویل؛ پیش‌فرض `./.data/artifacts`.
- متغیر `LOG_LEVEL`: سطح گزارش pino؛ پیش‌فرض `info` و مسیرهای حساس پوشانده می‌شوند.
- متغیر `WORKER_CONCURRENCY`: شمار حلقه‌های هم‌زمان برداشتن کار در کارگر، میان ۱ تا ۶۴؛ پیش‌فرض ۲.
- متغیر `WORKER_LEASE_SECONDS`: مدت اجارهٔ کار؛ پیش‌فرض ۱۲۰ و اجارهٔ منقضی در بازیابی بازپس گرفته
  می‌شود.
- متغیر `RECONCILE_INTERVAL_SECONDS`: فاصلهٔ پویش بازیابی؛ پیش‌فرض ۳۰.
- متغیر `STEP_TIMEOUT_MS`: مهلت یک گام گردش کار؛ پیش‌فرض ۹۰۰۰۰۰.
- متغیر `WORKER_JOB_TIMEOUT_MS`: مهلت یک کار صف که یک تلاش ۳۰ دقیقه‌ای را هم پوشش می‌دهد؛ پیش‌فرض
  ۳۰۰۰۰۰۰.
- متغیر `DEFAULT_PROJECT_BUDGET_USD`: بودجهٔ سخت دلاری هر پروژهٔ تازه؛ پیش‌فرض ۲۵.
- متغیر `DEFAULT_RUN_MAX_MINUTES`: سقف زمانی هر اجرا به دقیقه؛ پیش‌فرض ۲۴۰.
- متغیر `SESSION_TTL_HOURS`: عمر نشست JWT؛ پیش‌فرض ۱۶۸ ساعت.
- متغیر `GITHUB_TOKEN`: توکن دسترسی شخصی به‌عنوان جایگزین GitHub App.
- متغیرهای `GITHUB_APP_ID`، `GITHUB_APP_PRIVATE_KEY` و `GITHUB_INSTALLATION_ID`: اعتبارنامهٔ GitHub App که روش ترجیحی است.
- متغیر `GITHUB_WEBHOOK_SECRET`: رمز HMAC برای مسیر `POST /api/v1/webhooks/github`.
- متغیر `GITHUB_API_BASE`: نشانی پایهٔ API؛ پیش‌فرض `https://api.github.com`.
- متغیر `TELEGRAM_BOT_TOKEN`: توکن ربات تلگرام.
- متغیر `TELEGRAM_WEBHOOK_SECRET`: رمز مسیر وب‌هوک تلگرام.
- متغیر `TELEGRAM_POLLING`: با مقدار `true` ربات با نظرسنجی طولانی (`getUpdates`) کار می‌کند و به
  وب‌هوک عمومی نیاز نیست.
- متغیر `TELEGRAM_ALLOWED_CHAT_IDS`: فهرست شناسه‌های مجاز چت با ویرگول.
- متغیر `TELEGRAM_API_BASE`: نشانی پایهٔ API تلگرام؛ پیش‌فرض `https://api.telegram.org`.
- متغیر `OTEL_EXPORTER_OTLP_ENDPOINT`: نشانی اختیاری OTLP.
- متغیر `DISABLE_RATE_LIMIT`: فقط برای آزمون‌ها.
- متغیرهای `LIVE_PROVIDER_TESTS`، `LIVE_HERMES_TESTS`، `LIVE_GITHUB_TESTS` و `LIVE_TELEGRAM_TESTS`:
  دروازه‌های آزمون زنده که پیش‌فرضشان خاموش است.

رازها (توکن‌ها، رمزها، کلید رمزنگاری و کلید خصوصی) باید در پروندهٔ محیط با اجازهٔ ۰۶۰۰ و مالکیت کاربر
سرویس بمانند.

## ۳. نصب محلی برای توسعه

```bash
cp .env.example .env
# ویرایش .env: DATABASE_URL، ORCHESTRATOR_ENCRYPTION_KEY، BOOTSTRAP_TOKEN
npm ci
npx prisma migrate deploy
npm run build            # dist/server.js و dist/worker.js
npm test                 # نیازمند TEST_DATABASE_URL روی پایگاه‌دادهٔ جدا

npm start                # پایانهٔ ۱: API روی درگاه ۴۰۰۰
npm run start:worker     # پایانهٔ ۲: کارگر

cd web && npm ci && npm run build && npm start    # پایانهٔ ۳: داشبورد روی درگاه ۳۰۰۰
```

ساخت نخستین حساب مالک (یک‌بار، با `BOOTSTRAP_TOKEN` در محیط):

```bash
npx tsx src/scripts/bootstrap.ts --email you@example.com --name "Your Name" --password '<strong-password>'
```

داشبورد نشانی API را از `NEXT_PUBLIC_API_URL` می‌خواند (پیش‌فرض `http://127.0.0.1:4000`)؛ اگر API روی
جای دیگری است، آن را پیش از `npm run build` تنظیم کنید.

## ۴. نصب عملیاتی (systemd روی یک میزبان)

چیدمانی که واحدهای همراه مخزن فرض می‌کنند:

- مسیر `/opt/ai-development-orchestrator`: کد برنامه، بستهٔ ساخته‌شدهٔ `dist/` و برنامهٔ وب.
- مسیر `/etc/orchestrator/orchestrator.env`: پروندهٔ محیط با اجازهٔ ۰۶۰۰.
- مسیر `/var/lib/orchestrator`: پوشه‌های `workspaces`، `artifacts` و `reports` که کاربر سرویس می‌تواند
  بنویسد.
- مسیر `/var/backups/orchestrator`: پشتیبان‌های واحد پشتیبان‌گیری.

```bash
# ۱. کاربر سرویس و پوشه‌ها
useradd -r -m -d /var/lib/orchestrator -s /usr/sbin/nologin orchestrator
install -d -o orchestrator -g orchestrator /opt/ai-development-orchestrator \
  /var/lib/orchestrator/workspaces /var/lib/orchestrator/artifacts /var/lib/orchestrator/reports \
  /var/backups/orchestrator
install -d -m 0750 -o root -g orchestrator /etc/orchestrator

# ۲. پایگاه‌داده
sudo -u postgres createuser --pwprompt orchestrator
sudo -u postgres createdb -O orchestrator orchestrator

# ۳. کد
git clone https://github.com/ehssanehs/ai-development-orchestrator.git /opt/ai-development-orchestrator
cd /opt/ai-development-orchestrator
cp .env.example /etc/orchestrator/orchestrator.env && chmod 0600 /etc/orchestrator/orchestrator.env
# ویرایش پروندهٔ محیط: DATABASE_URL، ORCHESTRATOR_ENCRYPTION_KEY، WORKSPACE_ROOT، ARTIFACT_ROOT،
# PUBLIC_URL، WEB_ORIGIN و در صورت استفاده از توکن ثابت گیت‌هاب، کلیدهای ارایه‌دهنده

# ۴. وابستگی‌ها، شِما و ساخت
npm ci
set -a && . /etc/orchestrator/orchestrator.env && set +a
npx prisma migrate deploy
npm run build
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator

# ۵. داشبورد وب
cd web
NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm ci
NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm run build
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator/web

# ۶. سرویس‌ها
install -m 0644 deploy/orchestrator-api.service deploy/orchestrator-worker.service \
  deploy/orchestrator-web.service deploy/orchestrator-backup.service deploy/orchestrator-backup.timer \
  /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now orchestrator-api orchestrator-worker orchestrator-web
systemctl enable --now orchestrator-backup.timer

# ۷. بررسی‌ها
curl -s http://127.0.0.1:4000/health
curl -s http://127.0.0.1:4000/ready
curl -s http://127.0.0.1:4000/metrics | head
```

سرویس API و کارگر با یک کاربر بی‌امتیاز اجرا می‌شوند و واحدها با `ProtectSystem=strict`، `ProtectHome=true`، `PrivateTmp=true` و `ReadWritePaths=/var/lib/orchestrator` محدود می‌شوند. داشبورد به `127.0.0.1:3000`
گوش می‌دهد؛ برای دسترسی بیرونی، آن را از پشت nginx با TLS منتشر کنید و API را روی `127.0.0.1:4000`
نگه دارید.

حساب مالک را با اسکریپت bootstrap و از داخل `/opt/ai-development-orchestrator` با پروندهٔ محیط بارگذاری‌شده
بسازید.

### داکر Compose (جایگزین)

```bash
cp .env.example .env    # تنظیم POSTGRES_PASSWORD، ORCHESTRATOR_ENCRYPTION_KEY، BOOTSTRAP_TOKEN
docker compose up -d --build postgres api worker web
docker compose run --rm migrate
```

## ۵. پیکربندی نخستین اجرا

هیچ‌چیز به‌جز تعریف ۱۱ نقش پیش‌فرض، از پیش پر نمی‌شود. ترتیب کار:

1. ارایه‌دهنده با `POST /api/v1/providers` و پیکر `{key, name, kind, config, apiKey}` ثبت می‌شود؛ گونه‌ها
   عبارت‌اند از `openrouter`، `anthropic`، `gemini`، `openai`، `openai-compatible`، `deepseek`، `self-hosted`، `custom` و `mock`. کلید رمز می‌شود و `POST /api/v1/providers/:key/check` آن را
   می‌آزماید.
2. مدل‌ها با `POST /api/v1/models` و `{providerKey، modelId، displayName، inputCostPer1M، outputCostPer1M، supportsTools، supportsStructuredOutput، enabled}` ثبت می‌شوند. اگر می‌خواهید
   تاریخچه سالم بماند، مدل را غیرفعال کنید نه حذف.
3. نقش‌ها با `POST /api/v1/agent-roles/seed-defaults` ساخته می‌شوند: developer، debugging، qa_engineer، code_reviewer، security_reviewer، architect، product_manager، project_manager، documentation، cost_analyst و release_manager. با `POST /api/v1/routing/preview` ببینید هر نقش به
   کدام مدل می‌رسد.
4. عامل کدنویسی با `POST /api/v1/coding-agents` و گونهٔ `hermes`، `cli-generic` یا `mock` ثبت می‌شود.
   برای هرمس، پیکربندی نمونه چنین است:

   ```json
   {
     "key": "hermes", "name": "Hermes CLI", "kind": "hermes", "enabled": true,
     "config": {
       "yolo": true,
       "maxTurns": 60,
       "hermesHome": "/var/lib/orchestrator/hermes-home",
       "passProvider": true,
       "providerName": "openrouter"
     }
   }
   ```

   کلید `yolo` خط فرمان را بدون پرسش تعاملی می‌راند، `maxTurns` حلقهٔ عامل را کران‌دار می‌کند و `hermesHome` پیکربندی خود هرمس را از خانهٔ سرویس جدا نگه می‌دارد. با `passProvider` و `providerName` گزینهٔ `--provider <name>` به فرمان افزوده می‌شود.
5. موتور اجرایی با `POST /api/v1/execution-engines` و گونهٔ `local`، `cloudroom` یا `mock` ثبت می‌شود؛
   موتور محلی عامل را به‌صورت پروسهٔ فرزند در زندان فضای کار و با فهرست سفید متغیرها می‌راند.
6. اتصال گیت‌هاب (اختیاری) با `PUT /api/v1/projects/:id/github` و `{repoFullName، defaultBranch، authMode}` ثبت می‌شود. احراز هویت از `GITHUB_TOKEN` محیط یا از متغیرهای GitHub App می‌آید و می‌توان
   توکن را از بدنهٔ همان درخواست هم داد که رمز می‌شود.
7. ربات تلگرام (اختیاری): با BotFather ربات بسازید، `TELEGRAM_BOT_TOKEN` را بگذارید و `TELEGRAM_POLLING=true` را روشن کنید، یا وب‌هوک را با `TELEGRAM_WEBHOOK_SECRET` تنظیم کنید. کد پیوند
   را از `POST /api/v1/telegram/link-code` بگیرید و به ربات `/link <CODE>` بفرستید.
8. سیاست پروژه به‌صورت JSON در هر پروژه: `maxRemediationLoops` (پیش‌فرض ۶)، `testCommands`، `maxRunMinutes`، `approvals.deliveryApproval`، `approvals.unapprovedSpendThresholdUsd`، `approvals.requiredFor`، `allowedPaths`، `deniedPaths`، `allowNetwork`، `defaultEngine` و `maxConcurrentTasks`. بودجه با `PUT /api/v1/projects/:id/budget` و `{limitUsd, hardLimit}` تنظیم
   می‌شود.

## ۶. ارتقا

پیش از هر ارتقا پشتیبان بگیرید؛ پایگاه‌داده تنها وضعیتی است که از فایل‌ها بازساخته نمی‌شود.

```bash
BACKUP_DIR=/var/backups/orchestrator DATABASE_URL="…" ./deploy/backup.sh
cd /opt/ai-development-orchestrator
git pull --ff-only origin main
npm ci
set -a && . /etc/orchestrator/orchestrator.env && set +a
npx prisma migrate deploy
npm run build
(cd web && npm ci && NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm run build)
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator
systemctl restart orchestrator-api orchestrator-worker orchestrator-web
curl -s http://127.0.0.1:4000/ready
```

بازگشت به عقب: سرویس‌ها را متوقف کنید، با `git checkout` به برچسب یا کامیت پیشین برگردید، وابستگی‌ها را
دوباره نصب و بسته‌ها را بسازید و اگر نسخهٔ تازه مهاجرت پایگاه‌داده داشته، پشتیبان پیش از ارتقا را بازگردانید (`DATABASE_URL="…" ./deploy/restore.sh /var/backups/orchestrator/orchestrator-<stamp>.dump`)، سپس `npx prisma migrate deploy` بزنید و سرویس‌ها را دوباره روشن کنید. اجراها در طول راه‌اندازی دوباره پایدار
می‌مانند، چون کارگر کارهای صف‌شده را در آغاز دوباره برمی‌دارد.

## ۷. پشتیبان‌گیری، بازیابی و چرخش کلید

- پشتیبان‌گیری با `deploy/backup.sh` انجام می‌شود: پایگاه‌داده را به قالب custom تخلیه می‌کند، از `ARTIFACT_ROOT` آرشیو می‌سازد، کنار هر فایل یک `.sha256` می‌نویسد و ۱۴ پشتیبان تازه را نگه می‌دارد. واحد `deploy/orchestrator-backup.timer` آن را هر شب ساعت ۰۲:۳۰ با تأخیر تصادفی اجرا می‌کند.
- بازیابی با `deploy/restore.sh <dump>` روی پایگاه‌دادهٔ خالی انجام می‌شود و اگر شِمای ارکسترتر موجود باشد
  بدون `FORCE=1` جلو می‌ایستد. پس از بازیابی، `prisma migrate deploy` بزنید و `/health` و `/ready` را
  بیازمایید.
- آنچه باید پشتیبان شود: تخلیهٔ پایگاه‌داده، `WORKSPACE_ROOT` اگر به فضای کار تاریخی نیاز دارید، `ARTIFACT_ROOT` و پروندهٔ محیط، به‌خصوص `ORCHESTRATOR_ENCRYPTION_KEY` که بدون آن کلیدهای ذخیره‌شدهٔ
  ارایه‌دهنده‌ها باز نمی‌شوند.
- چرخش کلید رمزنگاری: کلید تازه بسازید و اجرا کنید:

  ```bash
  ORCHESTRATOR_OLD_ENCRYPTION_KEY='<old>' ORCHESTRATOR_ENCRYPTION_KEY='<new>' npm run rotate-key
  ```

  سپس پروندهٔ محیط را به‌روز کنید و سرویس‌ها را دوباره راه بیندازید.

## ۸. سلامت، گزارش‌ها و بررسی‌های روزمره

- بررسی زنده‌بودن: `curl -s http://127.0.0.1:4000/health`
- آمادگی (پایگاه‌داده و تپش تازهٔ کارگر): `curl -s http://127.0.0.1:4000/ready`
- سنجه‌ها: `curl -s http://127.0.0.1:4000/metrics`
- وضعیت سامانه (صف، کارگر، ارایه‌دهنده‌ها، کارهای اخیر): `GET /api/v1/system/status`
- گزارش‌ها: `journalctl -u orchestrator-api -u orchestrator-worker -u orchestrator-web -f`
- رد ممیزی: `GET /api/v1/audit`

## ۹. رفع اشکال

- اگر `/ready` آماده برنگرداند، `components.database` و `components.worker` را ببینید؛ معمولاً پایگاه‌داده
  در دسترس نیست یا کارگر اجرا نمی‌شود. با `systemctl status orchestrator-worker` بررسی کنید.
- اگر دروازه `TASKS_NOT_DONE` بدهد، در `GET /api/v1/projects/:id/tasks` دنبال تسک ناموفق یا `BLOCKED`
  بگردید و آن را دوباره بفرستید یا وابستگی‌اش را درست کنید.
- اگر دروازه `BLOCKING_FINDINGS_OPEN` بدهد، در `GET /api/v1/projects/:id/reviews` یافته‌های `CRITICAL`
  یا `HIGH` بدون اصلاحِ نشسته را ببینید؛ یا بگذارید چرخهٔ اصلاح برسد یا یافته را با دلیل حل‌شده اعلام
  کنید.
- اگر اجرا با `REMEDIATION_STAGNATED` بایستد، شمار یافته‌ها در دو چرخه کاهش نداشته؛ یافته‌ها را بخوانید،
  درخواست یا سیاست را اصلاح کنید و اجرا را از سر بگیرید.
- اگر `BUDGET_BLOCKED` دیدید، `GET /api/v1/projects/:id/cost-summary` را بخوانید و سقف بودجه را بالا
  ببرید یا مدل ارزان‌تر بگیرید.
- اگر ارایه‌دهنده خطای `401` یا `403` داد، `POST /api/v1/providers/:key/check` را بزنید؛ کلیدها فقط‌نوشتنی
  هستند، برای تغییر کلید خود رکورد ارایه‌دهنده را دوباره ذخیره کنید.
- اگر خطای مدل «روی این ارایه‌دهنده موجود نیست» دیدید، `POST /api/v1/routing/preview` را ببینید؛ نقش به
  مدلی رفته که ارایه‌دهنده ارائه نمی‌دهد یا مدل غیرفعال شده است.
- اگر بازبینی می‌گوید «اجرا نشد»، رویدادهای گردش کار را ببینید؛ فراخوانی ارایه‌دهنده تایم‌اوت یا خطا داده
  و ارکسترتر بازبینی‌های ناشده را در دور بعد دوباره می‌آزماید.
- اگر ربات تلگرام ساکت است، `TELEGRAM_POLLING`، `TELEGRAM_BOT_TOKEN` و وضعیت پیوند را بررسی کنید؛ یا توکن
  اشتباه است، یا نظرسنجی خاموش است و وب‌هوک نیست، یا چت پیوند نشده است.
- اگر ساخت پول‌ریکوئست خطا داد، `github.reason` در وضعیت اجرا و رویداد `GITHUB_PR_FAILED` در ممیزی را
  بخوانید؛ اتصال گیت‌هاب ثبت نشده، دامنهٔ توکن کافی نیست یا مخزن وجود ندارد.
