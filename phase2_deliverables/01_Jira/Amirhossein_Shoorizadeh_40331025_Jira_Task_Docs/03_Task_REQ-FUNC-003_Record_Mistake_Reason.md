# طراحی ثبت دلیل اشتباه سؤال (REQ-FUNC-003)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-003`

## هدف تسک
برای ورودی‌های از نوع «غلط»، امکان انتخاب دلیل اشتباه از فهرست مجاز ۶گانه و رد مقادیر خارج از فهرست.

## مسیر و گام‌های طراحی
1. تعریف `MistakeReason` enum شامل مقادیر مجاز: `CONCEPT_GAP`, `FORGOT_FORMULA`, `CALCULATION_ERROR`, `CARELESSNESS`, `TIME_PRESSURE`, `OPTION_CONFUSION`.
2. در `NotebookEntry.setMistakeReason(reason)` بررسی می‌شود: اگر `reason` خارج از enum مجاز باشد، `HTTP 400` برگردانده شود.
3. برای ورودی با `entryType == BOOKMARKED` انتخاب دلیل اشتباه اختیاری است؛ اما اگر کاربر برای آن دلیل اشتباه ثبت کند، نوع ورودی می‌تواند به `Active_Wrong` ارتقا یابد (`switchToWrong()`).
4. ذخیره و نمایش دلیل اشتباه در پاسخ جزئیات و کارت‌های داشبورد.

## تصمیم معماری کلیدی
استفاده از Enum بسته به جای رشته آزاد، دقت فیلتر و تحلیل الگوی اشتباهات دانش‌آموز را تضمین می‌کند.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
