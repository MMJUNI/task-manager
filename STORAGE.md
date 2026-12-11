# Storage Architecture

## ۱. ذخیره‌سازی پیشنهادی برای Task Manager

| نوع داده | محل ذخیره | دلیل |
|---|---|---|
| داده‌ی اصلی (Users, Tasks, Auth) | SQL (PostgreSQL / MySQL) | داده‌ها ساختاریافته‌اند و رابطه‌ی مشخص دارند (یک User چند Task دارد)، نیاز به Transaction و Data Integrity بالا (مثلاً حذف کاربر نباید داده را ناقص رها کند) |
| Cache (نتیجه‌ی GET /api/tasks، Session کاربر) | Redis | این داده‌ها پرتکرار خوانده می‌شوند و نیازی به دقت تراکنشی ندارند؛ Redis سرعت بالا و TTL می‌دهد تا بار SQL Database کم شود |
| داده‌ی متغیر (Metadata وظایف، مثل فیلدهای اختیاری Attachment یا Custom Fields) | Document DB (MongoDB) | ساختار این داده از وظیفه‌ای به وظیفه‌ی دیگر فرق می‌کند و Schema ثابت لازم ندارد |

## ۲. جدا کردن سه نوع داده

```
Application
   ├── SQL Database  → Users, Tasks (core), Auth, Reports
   ├── Redis Cache   → Session کاربر، نتیجه‌ی Query های پرتکرار، Rate Limiting روی Login
   └── Document DB   → Metadata متغیر وظایف (فیلدهای اختیاری، پیوست‌ها، تنظیمات شخصی‌سازی‌شده)
```

جریان نمونه: درخواست ابتدا به Redis می‌رود؛ اگر داده در Cache بود همان برگردانده می‌شود (Cache Hit)؛ اگر نبود (Cache Miss)، از SQL Database خوانده و در Redis هم ذخیره می‌شود تا دفعه‌ی بعد سریع‌تر پاسخ داده شود.

## ۳. دلیل انتخاب هر فناوری

- **SQL:** چون داده‌ی اصلی پروژه (کاربران، وظایف، رابطه‌ی User-Task) ساختاریافته و دارای رابطه‌ی مشخص است و به Transaction مطمئن نیاز دارد (ACID)، SQL بهترین انتخاب است.
- **Redis:** چون هدف فقط سرعت‌بخشیدن به خواندن داده‌های پرتکرار و مدیریت Session/Rate Limiting است، نه ذخیره‌ی دائمی؛ Redis به‌عنوان Cache و نه جایگزین Database اصلی استفاده می‌شود.
- **MongoDB:** چون بخشی از داده (مثل فیلدهای اختیاری یا Metadata وظایف) ساختار ثابتی ندارد و ممکن است در طول زمان تغییر کند، مدل Document انعطاف لازم را فراهم می‌کند بدون نیاز به تغییر Schema در SQL.

این یک الگوی **Polyglot Persistence** است: به‌جای یک Database برای همه‌چیز، هر نوع داده در ابزار مناسب خودش ذخیره می‌شود.
