# Security Review

## ۱. سطح دسترسی نقش‌ها (Roles)

| نقش | دسترسی |
|---|---|
| Member | مشاهده و مدیریت وظایف خودش (GET/POST/PUT/DELETE روی tasks خودش) |
| Manager | مشاهده و مدیریت وظایف تیم خودش + گزارش‌گیری (Reports) |
| Admin | دسترسی کامل به همه‌ی Resourceها از جمله مدیریت کاربران (Users) |

## ۲. Endpoint های حساس

| Endpoint | چرا حساس است |
|---|---|
| POST /api/users | ساخت کاربر جدید، نیاز به Authorization سطح Admin |
| DELETE /api/users/:id | حذف کاربر، باید فقط Admin اجازه داشته باشد |
| PUT /api/tasks/:id | ویرایش وظیفه‌ی دیگران نباید مجاز باشد مگر برای Manager/Admin |
| GET /api/reports | داده‌ی حساس و تجمیعی، نباید در دسترس Member باشد |
| POST /api/auth/login | هدف اصلی حملات Brute Force و نیاز به Rate Limiting |

## ۳. پنج Risk امنیتی و راهکار

| # | Risk | راهکار |
|---|---|---|
| 1 | SQL Injection از طریق ورودی کاربر | استفاده از Parameterized Query / Prepared Statement به‌جای ساخت Query با رشته |
| 2 | ذخیره‌ی رمز عبور به‌صورت Plain Text | Hash کردن رمز با bcrypt یا Argon2id قبل از ذخیره در دیتابیس |
| 3 | دسترسی غیرمجاز به Endpointهای حساس (مثل حذف کاربر توسط Member) | پیاده‌سازی Authorization مبتنی بر Role در هر Endpoint |
| 4 | حمله‌ی Brute Force روی صفحه‌ی Login | اعمال Rate Limiting بر اساس IP/Account برای تلاش‌های ورود |
| 5 | افشای اطلاعات حساس در Error Message | نمایش پیام خطای عمومی به کاربر و ثبت جزئیات فنی فقط در لاگ سرور |
