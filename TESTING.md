# Test Cases + CI/CD Flow

## ۱. Test Case ها (برای Tasks API)

| # | نام تست | نوع | ورودی | نتیجه‌ی مورد انتظار |
|---|---|---|---|---|
| 1 | دریافت لیست وظایف | Unit/Integration | GET /api/tasks | کد 200 و آرایه‌ای از وظایف |
| 2 | دریافت یک وظیفه‌ی موجود | Unit/Integration | GET /api/tasks/1 | کد 200 و همان وظیفه |
| 3 | دریافت وظیفه‌ی ناموجود | Unit/Integration | GET /api/tasks/999 | کد 404 |
| 4 | ساخت وظیفه‌ی معتبر | Unit/Integration | POST /api/tasks با title | کد 201 و وظیفه‌ی جدید ساخته شود |
| 5 | ساخت وظیفه‌ی بدون title | Unit/Integration | POST /api/tasks بدون title | کد 400 با پیام خطا |

## ۲. Pipeline مفهومی (CI/CD Flow)

```
Push → Install → Test → Build → Deploy → Monitor
```

| مرحله | کار | ابزار نمونه |
|---|---|---|
| Push | تغییر کد به مخزن ارسال می‌شود | Git / GitHub |
| Install | نصب وابستگی‌ها | npm ci |
| Test | اجرای ۵ Test Case بالا | npm test |
| Build | ساخت Docker Image | docker build |
| Deploy | اجرای Container در Cloud | docker run / Cloud |
| Monitor | بررسی لاگ و سلامت سرویس | docker logs |

## ۳. مرحله‌ی شکست Test

اگر هر یک از ۵ Test Case بالا شکست بخورد (مثلاً Test شماره ۵ که انتظار کد 400 دارد ولی API کد 201 برگرداند)، Pipeline در **مرحله‌ی Test** متوقف می‌شود و به مرحله‌ی Build نمی‌رسد:

```
Push → Install → Test ✗ FAIL → گزارش خطا (Build و Deploy انجام نمی‌شود)
```

این یعنی کد معیوب هرگز به‌صورت Image ساخته یا Deploy نمی‌شود.

## ۴. ارتباط Pipeline با Docker

- مرحله‌ی **Build** در Pipeline همان جایی است که دستور `docker build -t smart-task-api .` اجرا می‌شود؛ یعنی کد تست‌شده به یک Image تبدیل می‌شود.
- مرحله‌ی **Deploy** همان `docker run` یا ارسال Image به یک Registry و اجرا در Cloud است.
- چون Test **قبل از** Build اجرا می‌شود، فقط کدی که تست‌هایش پاس شده وارد Image می‌شود؛ این یعنی Container همیشه نسخه‌ی سالم و تأییدشده‌ی برنامه را اجرا می‌کند، نه نسخه‌ی معیوب.
