# مستند طراحی استوری: مدیریت دفترچه شخصی و دفترچه غلط‌ها (`p2-s1`)

- **مالک سناریو در Jira:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **نیازمندی‌های کارکردی:** `REQ-FUNC-001`, `REQ-FUNC-002`, `REQ-FUNC-003`, `REQ-FUNC-004`, `REQ-FUNC-005`, `REQ-FUNC-006`, `REQ-FUNC-007`, `REQ-FUNC-019`
- **قیود غیرکارکردی:** `REQ-REL-001`, `REQ-REL-003`, `REQ-REL-005`, `REQ-PERF-001`, `REQ-SEC-001`, `REQ-SEC-002`, `REQ-CAP-001`, `REQ-USE-001`, `REQ-USE-002`, `REQ-AVAIL-001`

---

## ۱. جریان‌های اصلی (Main Flows)
1. **افزودن سؤال تکی به دفترچه (`REQ-FUNC-001..005`):**
   - دانش‌آموز با توکن JWT معتبر وارد فرم افزودن سؤال می‌شود (`NotebookUI.openAddQuestionForm()`).
   - `NotebookController.addEntry(token, reqDto)` توکن را از طریق `AuthServiceClient.verifyToken()` اعتبارسنجی کرده و `questionId` را با `AssessmentServiceClient.validateQuestion()` بررسی می‌کند.
   - `NotebookEntry.findActiveByUserAndQuestion(userId, questionId)` برای جلوگیری از ثبت تکراری فراخوانی می‌شود.
   - در نبود رکورد فعال، `NotebookEntry.createEntry()` رکورد جدید را ثبت می‌کند؛ در صورت `entryType == WRONG` دلیل اشتباه مجاز (`setMistakeReason`) ثبت شده و یادداشت (`PersonalNote.saveNote` تا ۲۰۰۰ کاراکتر) و دسته‌بندی/برچسب (`updateCategory` و `attachTags`) اعمال می‌شوند.
2. **جست‌وجو، فیلتر، ویرایش و حذف نرم (`REQ-FUNC-006..007`):**
   - `searchEntries(token, criteria)` جست‌وجوی متنی و فیلتر ترکیبی (درس، مبحث، نوع ثبت، دلیل اشتباه) را فقط روی داده‌های متعلق به همان `userId` و با زمان پاسخ `p95 < 500ms` اجرا می‌کند.
   - `archiveEntry(token, entryId)` پس از بررسی مالکیت (`isOwnedBy(userId)`) وضعیت ورودی را به `ARCHIVED` تغییر می‌دهد تا تاریخچه مرور و فلش‌کارت‌های متصل حفظ شوند.
3. **انتقال گروهی پاسخ‌های غلط آزمون به دفترچه (`REQ-FUNC-019`, `REQ-REL-003`):**
   - پس از پایان آزمون اختصاصی، دانش‌آموز سؤالات غلط را انتخاب کرده و `batchAddWrongQuestions(token, examId, qIds)` را فراخوانی می‌کند.
   - عملیات در یک تراکنش یکپارچه (`Atomic Transaction`) اجرا می‌شود: سؤالات جدید با نوع `WRONG` ثبت و سؤالات دارای ورودی فعال قبلی بدون خطا یا تکرار رد می‌شوند (`BatchImportResult`).

## ۲. جریان‌های جایگزین و استثناها (Exceptions & Edge Cases)
| کد خطا / وضعیت | شرط وقوع | رفتار طراحی‌شده | الزام مرتبط |
| :--- | :--- | :--- | :--- |
| `HTTP 401 Unauthorized` | نبود توکن، توکن نامعتبر یا منقضی | رد درخواست پیش از دسترسی به داده | `REQ-SEC-002` |
| `HTTP 403 Forbidden` | تلاش برای مشاهده/ویرایش/حذف ورودی کاربر دیگر | کنترل مالکیت سمت سرور (`isOwnedBy`) | `REQ-SEC-001` |
| `HTTP 400 Bad Request` | شناسه سؤال نامعتبر، یادداشت > ۲۰۰۰ کاراکتر، دلیل اشتباه خارج از enum، یا مبحث نامرتبط با درس | رد با پیام مشخص و حفظ وضعیت قبلی | `REQ-FUNC-001, 003, 005`, `REQ-CAP-001` |
| ثبت تکراری / هم‌زمان | درخواست تکراری برای `(userId, questionId)` یا ۵۰ درخواست هم‌زمان | برگرداندن ورودی فعال موجود با قید یکتایی جزئی و Idempotency | `REQ-FUNC-002`, `REQ-REL-001` |
| خطا در میانه ثبت گروهی | خطای پایگاه داده یا اعتبارسنجی حین `batchAddWrongQuestions` | Rollback کامل تراکنش؛ هیچ رکورد ناقصی ثبت نمی‌شود | `REQ-REL-003`, `REQ-FUNC-019` |
| حذف سؤال از بانک مرجع | نامعتبر شدن سؤال در `Assessment Service` | تغییر وضعیت به `SOURCE_UNAVAILABLE` و نمایش پیام بدون اختلال در سایر ورودی‌ها | `REQ-REL-005`, `REQ-AVAIL-001` |

## ۳. تصمیم‌های معماری و پایگاه داده
- **جدول `notebook_entries`:** دارای قید یکتایی جزئی `UNIQUE (user_id, question_id) WHERE status != 'ARCHIVED'` برای تضمین `REQ-FUNC-002` و `REQ-REL-001`.
- **ایندکس‌های جست‌وجو (`REQ-PERF-001`):** ایندکس ترکیبی `(user_id, status, subject_id, topic_id, entry_type, mistake_reason)` + ایندکس GIN تمام‌متن روی یادداشت و برچسب‌ها.
- **حفظ تاریخچه (`REQ-FUNC-007`, `REQ-REL-005`):** حذف ورودی به‌صورت Soft Delete (`ARCHIVED`) انجام می‌شود و حذف سؤال مرجع به وضعیت `SOURCE_UNAVAILABLE` نگاشت می‌شود.
