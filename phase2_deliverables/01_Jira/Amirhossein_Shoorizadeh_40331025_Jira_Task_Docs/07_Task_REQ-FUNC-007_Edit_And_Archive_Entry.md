# طراحی ویرایش و حذف ورودی دفترچه (REQ-FUNC-007 & REQ-REL-005)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-007, REQ-REL-005, REQ-SEC-001, REQ-AVAIL-001`

## هدف تسک
ویرایش اطلاعات شخصی ورودی، حذف نرم پس از تأیید کاربر بدون حذف سابقه مرور و مدیریت سؤال حذف‌شده از بانک مرجع.

## مسیر و گام‌های طراحی
1. در `PATCH /api/v1/notebook/entries/{entryId}` و `DELETE /api/v1/notebook/entries/{entryId}` ابتدا `isOwnedBy(userId)` بررسی می‌شود؛ در غیر این صورت `HTTP 403 Forbidden` برگردانده می‌شود.
2. متد `NotebookEntry.archive()` حذف نرم را انجام می‌دهد (`status = ARCHIVED`)؛ بنابراین سوابق مرور فلش‌کارت‌های متصل (`ReviewRecord`) دست‌نخورده باقی می‌مانند.
3. در صورت حذف یا نامعتبر شدن سؤال در بانک سؤال مرجع، متد `markSourceUnavailable()` وضعیت را به `SOURCE_UNAVAILABLE` می‌برد تا یادداشت و تاریخچه کاربر در دسترس بمانند و بارگذاری سایر ورودی‌ها با خطا متوقف نشود (`REQ-REL-005`).

## تصمیم معماری کلیدی
انتخاب Soft Delete (`ARCHIVED`) و وضعیت `SOURCE_UNAVAILABLE` مستقیماً پایداری داده و حفظ تاریخچه را در کل میکروسرویس تضمین می‌کند.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
