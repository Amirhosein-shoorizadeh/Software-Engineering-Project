# طراحی دسته‌بندی سؤال‌های دفترچه (REQ-FUNC-005 & REQ-USE-002)

- **تهیه‌کننده:** امیرحسین شوری‌زاده (۴۰۳۳۱۰۲۵)
- **برچسب Jira:** `p2-s1`
- **شناسه‌های مرتبط:** `REQ-FUNC-005, REQ-USE-002`

## هدف تسک
تعیین درس، مبحث معتبر و برچسب‌های شخصی اختیاری به همراه پیشنهاد برچسب‌های قبلی کاربر زیر ۲۰۰ میلی‌ثانیه.

## مسیر و گام‌های طراحی
1. در `NotebookController.updateCategoryAndTags(...)` ابتدا سازگاری `topicId` با `subjectId` از طریق `AssessmentServiceClient.verifySubjectTopic(subjectId, topicId)` بررسی می‌شود؛ در صورت عدم تطابق، تغییر با `HTTP 400` رد و دسته‌بندی قبلی حفظ می‌شود.
2. برچسب‌های شخصی (`PersonalTag`) متعلق به هر `userId` با نام نرمال‌شده (Trim + Case-insensitive) و قید یکتایی `(user_id, lower(name))` ذخیره می‌شوند تا برچسب تکراری ایجاد نشود (`REQ-USE-002`).
3. ایجاد ورودی بدون برچسب کاملاً مجاز است.
4. متد `PersonalTag.suggestTags(userId, prefix)` با ایندکس `(user_id, name varchar_pattern_ops)` پیشنهادهای قبلی کاربر را با صدک ۹۵ کمتر از `200ms` برمی‌گرداند.

## تصمیم معماری کلیدی
بررسی سلسله‌مراتب درس/مبحث در برابر مرجع Assessment Service مانع از ناسازگاری دسته‌بندی بین دفترچه و آزمون اختصاصی می‌شود.

## ارجاع به نمودارها و وایرفریم
- **UML:** `phase2_deliverables/02_UML_Diagrams/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
- **Wireframe:** `phase2_deliverables/wireframe/Amirhossein_Shoorizadeh_40331025_PersonalNotebook/`
