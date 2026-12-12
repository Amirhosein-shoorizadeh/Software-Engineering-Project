# چک‌لیست نهایی تحویل فاز دوم مهندسی نرم‌افزار ۱ — میکروسرویس تمرین شخصی (گرادیان)

تمامی فایل‌های فاز دوم متناسب با سند `srs/SRS.pdf`، فایل‌های `srs/Func_Req.xlsx` و `srs/NonFunc_Req.xlsx` و دستورالعمل فاز دوم در پوشه `phase2_deliverables/` و فایل فشرده آماده `P2_SE_GroupID_40331020_40331025_40331007.zip` تولید شده‌اند.

## ساختار فایل‌های تحویلی

### ۱. بخش اول — Jira (`01_Jira/`)
- `Jira_Project_Link_and_Guide.md` و `Jira_Project_Link_and_Guide.pdf`: راهنمای گام‌به‌گام ساخت سایت `*autse405.atlassian.net`، پروژه `Team-managed Scrum` با دسترسی `Limited`، دعوت اعضا و افزودن تدریسیار با نقش `Administrator`.
- `jira_import_issues.csv`: فایل آماده ایمپورت شامل ۳ Epic، ۷ Story، ۲۱ Task و Sub-taskهای `Review` توزیع‌شده میان هر ۳ عضو.
- `Jira_Board.pdf` و `Jira_Backlog.pdf`: نمونه کامل بورد ۳ اسپرینت (با ستون‌های `To Do`, `In Progress`, `In Review`, `Done`) و بک‌لاگ.
  > **اقدام تکمیلی پیش از آپلود نهایی:** پس از ساخت حساب و ایمپورت `jira_import_issues.csv` در Atlassian Cloud، لینک واقعی پروژه را در `Jira_Project_Link_and_Guide` قرار دهید و PDF خروجی زنده از Board و Backlog واقعی Jira خود را جایگزین کنید.

### ۲. بخش دوم — نمودارهای UML (`02_UML_Diagrams/`)
مطابق الزام پروژه، برای ۳ سناریو، ۳ فایل مجزا با نام هر عضو (شامل فایل مدل XMI 2.1 قابل ایمپورت در Enterprise Architect، هر ۶ اسکرین‌شات و PDF ردیابی و ارائه شفاهی) آماده شده است:
1. **`Erfan_Rajabi_40331020_PersonalNotebook.zip`** (عرفان رجبی — ۴۰۳۳۱۰۲۰): زیرسیستم دفترچه شخصی (`REQ-FUNC-001`..`007`)
2. **`Amirhossein_Shoorizadeh_40331025_FlashcardAndSmartReview.zip`** (امیرحسین شوری‌زاده — ۴۰۳۳۱۰۲۵): زیرسیستم فلش‌کارت و مرور هوشمند (`REQ-FUNC-008`..`014`)
3. **`Mohammadamin_Baghbanvali_40331007_CustomExamAndResults.zip`** (محمدامین باغبان‌والی — ۴۰۳۳۱۰۰۷): زیرسیستم آزمون اختصاصی و نتایج (`REQ-FUNC-015`..`020`)

> **نکته ایمپورت در Enterprise Architect (در صورت نیاز به خروجی بومی `.qea`/`.eapx`):** در EA از منوی `Publish -> Model Exchange -> Import XMI` فایل `EA_Model_*.xml` داخل هر پوشه را ایمپورت کنید تا تمام پکیج‌ها، کلاس‌ها، متدها، حالات و یوزکیس‌ها وارد پروژه شوند.

### ۳. بخش سوم — وایرفریم (`wireframe/`)
- `wireframe.pptx`: فایل پاورپوینت ۱۰ اسلایدی Low-Fidelity (کاملاً سیاه‌وسفید، اشکال پایه، جای‌نگهدار `[X]` برای تصاویر، منوی یکپارچه و فوتر مسیر کاربر `User Journey`).
- `screenshots/`: ۱۰ اسکرین‌شات باکیفیت استخراج‌شده مستقیم از PowerPoint (`01_User_Journey_Map.png` تا `10_Exam_Result_And_Export_Wrong.png`).

## اقدام نهایی قبل از ارسال در سامانه آموزشی
1. نام فایل نهایی `P2_SE_GroupID_40331020_40331025_40331007.zip` را با جایگزینی `GroupID` با شماره گروه واقعی خود تغییر نام دهید.
2. در صورت وجود بخش ارسال انفرادی (`P2_SE_StudentNumber.zip`)، فایل زیپ سناریوی مربوط به خودتان را با نام `P2_SE_<StudentNumber>.zip` ارسال کنید.
