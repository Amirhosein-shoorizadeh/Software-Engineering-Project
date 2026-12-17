# طراحی جلوگیری از ثبت تکراری سؤال (REQ-FUNC-002 & REQ-REL-001)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-002, REQ-REL-001`

## هدف تسک
جلوگیری از ایجاد بیش از یک ورودی فعال برای ترکیب `(userId, questionId)` در شرایط عادی و ارسال هم‌زمان ۵۰ درخواست موازی.

## مسیر و گام‌های طراحی
1. جست‌وجوی ورودی فعال پیش از درج: `NotebookEntry.findActiveByUserAndQuestion(userId, questionId)`.
2. در سطح پایگاه داده، تعریف قید یکتایی جزئی `UNIQUE (user_id, question_id) WHERE status != 'ARCHIVED'` برای محافظت قطعی در هم‌زمانی.
3. پشتیبانی از `Idempotency-Key` اختیاری در هدر درخواست (با TTL ۲۴ ساعته در کش/جدول کلیدها) و مدیریت استثنای `UniqueConstraintViolation` با واکشی و بازگرداندن همان ورودی فعال موجود (`HTTP 200` با فلگ `alreadyExisted = true`).
4. اگر ورودی قبلی در وضعیت `ARCHIVED` بوده باشد، امکان ثبت مجدد یا فعال‌سازی دوباره فراهم است بدون آن‌که بیش از یک ورودی فعال ایجاد شود.

## تصمیم معماری کلیدی
اتکا صرف به چک سطح اپلیکیشن در ۵۰ درخواست هم‌زمان دچار Race Condition می‌شود؛ لذا ترکیب Partial Unique Index + Catch/Return Idempotent انتخاب شد.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
