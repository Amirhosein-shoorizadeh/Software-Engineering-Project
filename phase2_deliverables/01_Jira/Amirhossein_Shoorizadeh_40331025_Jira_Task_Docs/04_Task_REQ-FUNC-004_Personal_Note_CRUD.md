# طراحی ثبت یادداشت و نکته شخصی متنی (REQ-FUNC-004 & REQ-CAP-001)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-004, REQ-CAP-001, REQ-SEC-001`

## هدف تسک
ثبت، ویرایش و حذف یادداشت متنی برای هر ورودی دفترچه با سقف مجاز ۲۰۰۰ کاراکتر.

## مسیر و گام‌های طراحی
1. موجودیت `PersonalNote` با رابطه `0..1` ترکیب (Composition) به `NotebookEntry` متصل است (`noteId`, `entryId`, `content`, `updatedAt`).
2. متد `PersonalNote.validateLength(text)` طول رشته نرمال‌شده (trimmed) را بررسی کرده و در صورت `length > 2000` یا متن تهی، خطای `HTTP 400 Bad Request` بدون ذخیره هیچ داده ناقصی برمی‌گرداند (`REQ-CAP-001`).
3. اندپوینت‌های `PUT /entries/{id}/note` (ثبت/ویرایش) و `DELETE /entries/{id}/note` (حذف یادداشت) پیش از اجرا مالکیت `NotebookEntry.isOwnedBy(userId)` را بررسی می‌کنند.
4. یادداشت صرفاً متنی (`TEXT`) در پایگاه داده ذخیره می‌شود و نیازی به آپلود فایل ندارد.

## تصمیم معماری کلیدی
جداسازی جدول `personal_notes` از `notebook_entries` با رابطه ۱ به ۰..۱ باعث سبک ماندن رکوردهای بدون یادداشت و ساده‌سازی ایندکس متن می‌شود.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
