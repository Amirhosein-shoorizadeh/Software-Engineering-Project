# طراحی افزودن سؤال به دفترچه شخصی (REQ-FUNC-001)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-001, REQ-SEC-001, REQ-SEC-002, REQ-USE-001`

## هدف تسک
دانش‌آموز باید بتواند یک سؤال معتبر از بانک سؤال را با نوع «غلط» (`WRONG`) یا «نشان‌دار» (`BOOKMARKED`) به دفترچه شخصی خود اضافه کند.

## مسیر و گام‌های طراحی
1. دریافت درخواست `POST /api/v1/notebook/entries` شامل `questionId` و `entryType` به همراه هدر `Authorization: Bearer <JWT>`.
2. اعتبارسنجی توکن در `AuthServiceClient.verifyToken(token)` و استخراج `userId` (در صورت خطا: `HTTP 401`).
3. استعلام اعتبار و متادیتای سؤال از `AssessmentServiceClient.validateQuestion(questionId)`؛ اگر سؤال نامعتبر باشد، رد درخواست با `HTTP 400 / 404`.
4. بررسی `entryType` در enum مجاز (`WRONG`, `BOOKMARKED`) و ثبت رکورد با وضعیت `ACTIVE` و `sourceAvailable = true` متعلق به `userId`.
5. بازگرداندن `EntryDto` شامل اطلاعات پایه سؤال و محتوای ریسپانسیو متن/فرمول/تصویر (`REQ-USE-001`).

## تصمیم معماری کلیدی
جداسازی مالکیت بانک سؤال: این سرویس تنها `questionId` و متادیتای حداقلی کش‌شده را نگه می‌دارد و مرجع اصلی همچنان Assessment Service است.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
