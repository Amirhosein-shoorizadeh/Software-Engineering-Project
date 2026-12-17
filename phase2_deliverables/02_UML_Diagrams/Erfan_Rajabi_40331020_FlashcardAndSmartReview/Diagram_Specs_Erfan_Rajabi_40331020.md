# مستند طراحی UML و ردیابی نیازمندی‌ها — زیرسیستم فلش‌کارت و مرور هوشمند

- **دانشجو:** عرفان رجبی (`40331020`)
- **سناریو:** زیرسیستم فلش‌کارت و مرور هوشمند (`Smart Flashcard Review`)
- **فایل Enterprise Architect:** `Erfan_Rajabi_40331020_FlashcardAndSmartReview.qea`

## فهرست نمودارهای ۶گانه در فایل `.qea`

| شماره | نام نمودار در EA | نوع UML | وضعیت و اجزا |
|---:|---|---|---|
| 1 | `UC-01 - Smart Flashcard Review` | Use Case | ۱۲ المان، ۱۳ ارتباط (`Student`، `Assessment Service`، ۹ Use Case شامل `<<include>>` و `<<extend>>`) |
| 2 | `Activity-01 - Smart Flashcard Review` | Activity | ۷۲ المان، ۶۸ یال (۳ Swimlane، دو `InterruptibleActivityRegion` برای لغو، اصلاح تایپوی `Calculate Next Review Time`) |
| 3 | `Smart Flashcard Review Sequence` | Sequence | ۱۳ المان، ۵۷ پیام شماره‌گذاری‌شده (`1..57`) بین `Student`، `Personal Practice Service` و `Assessment Service` |
| 4 | `Smart Flashcard Review Collaboration` | Collaboration | ۳ شیء همکار (`Student`، `Personal Practice Service`، `Assessment Service`) + ۳ پیوند ساختاری + ۱۳ پیام همکار گروهی پوشش‌دهنده تمام ۵۷ پیام Sequence |
| 5 | `Smart Flashcard Review Class Diagram` | Class | ۱۵ کلاس/اینترفیس/Enum و ۱۳ ارتباط + افزودن `sourceAvailable: boolean` و `markSourceUnavailable(): void` روی `Flashcard` |
| 6 | `Flashcard State Machine` | State Machine | وضعیت مرکب `ACTIVE` (شامل `DueForReview`، `Reviewing_FrontShown`، `Reviewing_BackRevealed`، `Scheduled`) + `SourceUnavailable` + `INACTIVE` + گره‌های `Initial`، `Choice` و `Final` |

## جدول ردیابی نیازمندی‌های SRS به مدل UML

| شناسه نیازمندی | شرح الزام | نگاشت در نمودارهای UML |
|---|---|---|
| `REQ-FUNC-008` | ساخت فلش‌کارت از سؤال دفترچه (`front` = صورت سؤال، `back` = پاسخ/توضیح) | Use Case: `Create Flashcard from Question`؛ `FlashcardService.createFlashcardFromQuestion()`؛ `AssessmentService.getQuestionWithAnswer()` |
| `REQ-FUNC-009` | ساخت فلش‌کارت با متن دلخواه از یادداشت شخصی | Use Case: `Create Flashcard from Personal Notes`؛ `FlashcardService.createFlashcardFromNote()`؛ `validateFlashcardText()` |
| `REQ-FUNC-010` | مشاهده، ویرایش و غیرفعال‌سازی فلش‌کارت‌های شخصی با حفظ سابقه | Use Case: `View/Edit/Deactivate Flashcard`؛ `Flashcard.updateContent()`، `deactivate()`؛ State: انتقال `ACTIVE -> INACTIVE` و خودانتقال ویرایش |
| `REQ-FUNC-011` / `REQ-REL-002` | نمایش کارت‌های سررسیدشده بر مبنای زمان UTC سرور (`nextReviewTime = createdAt` هنگام ساخت) | `ReviewService.getDueFlashcards()`، `Flashcard.isDueAt()`؛ State: ورود فوری به `DueForReview` و انتقال `Scheduled -> DueForReview` |
| `REQ-FUNC-012` / `REQ-SEC-003` | ثبت نتیجه یادآوری (`FAILED`, `HARD`, `GOOD`, `EASY`) با جلوگیری از ثبت تکراری | `RecallResult` enum؛ `ReviewService.validateRecallResult()`، `recordReviewResult()`؛ Guard: `!duplicateRequest (REQ-SEC-003)` |
| `REQ-FUNC-013` | محاسبه زمان مرور بعدی (`10m`، `max(1d,prev)`، `max(3d,2*prev)`، `max(7d,3*prev)` با سقف ۹۰ روز) | `ReviewService.calculateNextReviewTime()`، `getPreviousScheduledInterval()`، `Flashcard.scheduleNextReview()`؛ انتقال‌های `Choice -> Scheduled` |
| `REQ-FUNC-014` / `REQ-REL-004` | نمایش تاریخچه مرور به‌ترتیب زمانی و حفظ سوابق پس از غیرفعال‌سازی | `ReviewService.getReviewHistory()`، `sortReviewHistoryChronologically()`؛ وضعیت `INACTIVE` با حفظ `ReviewRecord` |
| `REQ-REL-005` | مدیریت حذف/نامعتبرشدن سؤال مرجع در بانک سؤال | `Flashcard.sourceAvailable`، `Flashcard.markSourceUnavailable()`؛ State: `ACTIVE -> SourceUnavailable -> INACTIVE` |
| `REQ-SEC-001` | ایزوله‌سازی داده‌های شخصی و کنترل مالکیت در سمت سرور | `FlashcardService.validateFlashcardOwnership()`، `ReviewService.validateFlashcardOwnership()` |
