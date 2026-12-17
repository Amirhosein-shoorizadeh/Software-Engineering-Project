# طراحی جست‌وجو و فیلتر دفترچه (REQ-FUNC-006 & REQ-PERF-001)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-006, REQ-PERF-001, REQ-SEC-001`

## هدف تسک
جست‌وجوی متنی و فیلتر ترکیبی ورودی‌های دفترچه با ایزوله‌سازی کاربر و کارایی p95 زیر ۵۰۰ میلی‌ثانیه.

## مسیر و گام‌های طراحی
1. دریافت `NotebookSearchCriteria` (`keyword`, `subjectId`, `topicId`, `entryType`, `mistakeReason`) از `GET /api/v1/notebook/entries`.
2. اعمال اجباری شرط `user_id = :authenticatedUserId AND status != 'ARCHIVED'` در تمام کوئری‌ها برای تضمین `REQ-SEC-001`.
3. استفاده از ایندکس B-Tree ترکیبی برای فیلترهای ساختاریافته و ایندکس GIN برای جست‌وجوی متنی در یادداشت، متن کش‌شده سؤال و نام برچسب‌ها جهت دستیابی به `p95 < 500ms` در ۱۰۰ کاربر هم‌زمان و ۱۰۰۰۰ ورودی (`REQ-PERF-001`).
4. پشتیبانی از صفحه‌بندی (Pagination) و بازگرداندن لیست خالی با پیام مناسب برای حالت بدون نتیجه (Empty State).

## تصمیم معماری کلیدی
افزودن ستون کش متنی کوتاه/خلاصه و استفاده از ایندکس ترکیبی + صفحه‌بندی، نیاز به تماس با سرویس خارجی در هر جست‌وجو را حذف می‌کند.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
