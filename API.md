# API Contract - فصل 3

توی این فعالیت Endpoint های مربوط به Tasks و Users رو طراحی کردم.

## Tasks

GET /api/tasks  -> لیست همه وظایف، اگه موفق بود 200
GET /api/tasks/:id  -> یه وظیفه خاص، اگه نبود 404
POST /api/tasks  -> ساخت وظیفه جدید، موفق = 201، اگه title نداشته باشه 400
PUT /api/tasks/:id  -> ویرایش، اگه وجود نداشت 404
DELETE /api/tasks/:id  -> حذف وظیفه

## Users

GET /api/users
GET /api/users/:id
POST /api/users  -> فقط ادمین باید بتونه، وگرنه 403
PUT /api/users/:id
DELETE /api/users/:id  -> این یکی هم فقط ادمین

نکته: توی URL ها فعل نذاشتم (مثلا /getTasks غلطه)، چون method خودش کار رو مشخص می‌کنه.
برای خطاها هم از status code های استاندارد استفاده کردم: 400 برای ورودی غلط، 401/403 برای مشکل دسترسی، 404 وقتی چیزی پیدا نشه.

## دیاگرام ساده

User -> Front-End -> REST API -> Back-End -> Database

و برعکسش هم همینطوری جواب برمیگرده.
