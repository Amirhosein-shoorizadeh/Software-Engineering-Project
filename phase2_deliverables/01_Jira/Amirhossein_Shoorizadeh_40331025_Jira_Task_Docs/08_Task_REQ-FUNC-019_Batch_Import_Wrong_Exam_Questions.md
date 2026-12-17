# طراحی افزودن پاسخ‌های غلط آزمون به دفترچه (REQ-FUNC-019 & REQ-REL-003)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-019, REQ-REL-003, REQ-FUNC-002, REQ-SEC-001`

## هدف تسک
انتخاب سؤالات غلط از صفحه نتیجه آزمون اختصاصی و ثبت دسته‌ای و یکپارچه (Atomic) آن‌ها در دفترچه غلط‌ها.

## مسیر و گام‌های طراحی
1. دریافت `POST /api/v1/notebook/entries/batch-from-exam` شامل `examId` و `questionIds`.
2. اعتبارسنجی JWT، تأیید مالکیت آزمون و بررسی این‌که تمام `questionIds` متعلق به پاسخ‌های غلط همان آزمون پایان‌یافته باشند (`REQ-SEC-001`).
3. اجرای `NotebookEntry.executeAtomicBatchInsert(userId, questionIds)` در یک تراکنش واحد (`@Transactional` با Rollback خودکار در هر خطا — `REQ-REL-003`).
4. برای هر سؤال در لیست: اگر ورودی فعال قبلی وجود داشته باشد به جای خطا یا ایجاد رکورد دوم، در شمارنده `skippedDuplicateCount` لحاظ می‌شود (`REQ-FUNC-002`)؛ سؤالات جدید با `entryType = WRONG` ثبت می‌شوند.
5. در صورت بروز هر خطای غیرمنتظره یا اعتبارسنجی در میانه مجموعه، کل تراکنش بازگردانده (Rollback) شده و هیچ بخشی ناقص ثبت نمی‌شود.

## تصمیم معماری کلیدی
جداسازی «رد تکراری مجاز» از «خطای سیستمی/اعتبارسنجی» باعث می‌شود جلوگیری از تکرار به معنی شکست تراکنش نباشد، اما خطای واقعی کل مجموعه را به عقب برگرداند.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
