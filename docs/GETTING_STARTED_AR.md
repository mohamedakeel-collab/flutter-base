# دليل البدء: من أول تشغيل لحد الرفع

الخطوات بالترتيب لأي مشروع جديد مبني على `flutter_base`. الأوامر مكتوبة لـ PowerShell على Windows.
ملفات الـ scripts مكتوبة بـ bash، عشان كده بتتشغّل بـ `bash scripts/...` (محتاجة Git Bash).

> **قبل ما تبدأ:** الـ Flutter المطلوب `>=3.47.1` للتطبيق الأساسي، و `>=3.50.0` لو هتستخدم `packages/app_notifications`.
> اعرف نسختك بـ `flutter --version`، وحدّث بـ `flutter upgrade` لو محتاج.

---

## المرحلة 1: إعداد المشروع (مرة واحدة)

### 1. اعمل نسخة للمشروع الجديد
**ليه:** الـ base يفضل نضيف للمشاريع الجاية، والـ scripts اللي في الخطوة 3 بتمسح ملفات.

```powershell
robocopy C:\Users\Mohamed_Akeel\AndroidStudioProjects\flutter_base C:\Users\Mohamed_Akeel\AndroidStudioProjects\my_app /E /XD .git build .dart_tool
```

```powershell
cd C:\Users\Mohamed_Akeel\AndroidStudioProjects\my_app
```

```powershell
git init
```

### 2. نزّل الـ packages
**ليه:** من غيرها مفيش حاجة هتعمل compile.

```powershell
flutter pub get
```

### 3. نضّف حاجات الـ template
**ليه:** يمسح تاريخ بناء الـ base (`docs/HISTORY.md` و `reports/` و `md/` و `.claude/reference` و `.cursor/reference`)، والمشروع الجديد مش محتاجه.

```powershell
bash scripts/start_new_project.sh
```

> سيب الـ demo `products` موجود دلوقتي، لأنه المثال اللي هتنسخ منه. هتمسحه في الخطوة 14.

### 4. ولّد الملفات الـ generated
**ليه:** الـ DI (injectable) ومفاتيح الترجمة لازم يتولّدوا قبل التشغيل.

```powershell
dart run build_runner build --delete-conflicting-outputs
```

```powershell
dart run tool/generate_locale_keys.dart
```

### 5. اعمل ملف إعدادات البيئة
**ليه:** الـ base URL والإعدادات التانية بتتبعت للتطبيق من ملف، مش مكتوبة في الكود.

```powershell
Copy-Item config/example.json config/development.json
```

افتح `config/development.json` وعدّل:

| المفتاح | القيمة |
|---|---|
| `API_BASE_URL` | رابط سيرفر الـ dev، ولازم ينتهي بـ `/` |
| `PHP_RESPONSE_MODE` | `true` لو الباك إند PHP بيرجّع `key` جوه الـ JSON، و `false` لو بيعتمد على الـ status code |
| `TLS_SHA256_PINS` | سيبه فاضي في الـ dev |

> ملفات `config/*.json` في `.gitignore`، فمش هتترفع على git.

### 6. شغّل التطبيق
**ليه:** تتأكد إن كل حاجة شغالة قبل ما تعدّل أي حاجة.

```powershell
flutter run --flavor development -t lib/main_development.dart --dart-define-from-file=config/development.json
```

### 7. اتأكد إن الـ base سليم على جهازك
**ليه:** لو حاجة فشلت هنا، يبقى المشكلة في الإعداد مش في كودك.

```powershell
flutter test
```

---

## المرحلة 2: هوية المشروع (مرة واحدة)

### 8. غيّر الاسم والـ IDs
- `com.flutter.newproject` في Android و iOS للـ 3 flavors (development و staging و production).
- اسم التطبيق والأيقونة والـ splash.
- الألوان والخطوط في `lib/src/config/res/` و `lib/src/config/themes/`.

**التفاصيل:** `docs/TEMPLATE_CUSTOMIZATION.md` والـ checklist آخر `README.md`.

### 9. اتأكد إن مفيش حاجة قديمة فاضلة
**ليه:** لو نسيت ID واحد، الـ dev والـ prod ممكن يدخلوا في بعض، أو المتجر يرفض التطبيق.

```powershell
bash scripts/check_project_identity.sh
```

كرر الخطوتين 8 و 9 لحد ما يقولك `Identity audit passed`.

---

## المرحلة 3: لكل feature (بتتكرر طول المشروع)

### الطريقة السريعة: `/feature-prompt`
ابعت لـ Claude Code وانت فاتح المشروع:

```text
/feature-prompt
Feature: auth
Figma: login=<link> otp=<link> register=<link>
Postman: <link أو مسار الـ collection>
Mode: UI_AND_API
```

الـ command (`.claude/commands/feature-prompt.md`) بيعمل الخطوات من 10 لـ 13 كلها لوحده:
الـ scaffold، قراءة Figma و Postman، الكود بالويدجتس الـ canonical، الترجمة، التيستات، وفي الآخر الـ quality gate.
بيقف مرة واحدة يعرض الـ plan. لو مش عايزه يقف، ضيف `Approve: auto`.
فيه إعدادات جاهزة لـ `auth` و `home` و `profile`/`settings` و features القوايم.

الخطوات اليدوية تحت لو حبيت تعملها بإيدك.

### 10. اعمل الـ scaffold
**ليه:** بيعملك ملفات الـ Clean Architecture كلها (entity و model و mapper و datasource و repository و usecase و cubit و screen) صح من أول مرة.

```powershell
bash scripts/new_feature.sh orders
```

> لو اسم الـ entity مختلف عن اسم الـ feature: `bash scripts/new_feature.sh blog_posts post`

### 11. ضيف الـ endpoint وولّد الـ DI
- ضيف الـ endpoint في `lib/src/core/network/api_endpoints.dart` (relative، ومن غير `/` في الأول).

```powershell
dart run build_runner build --delete-conflicting-outputs
```

### 12. اكتب الكود
- عدّل الـ model حسب الـ response الحقيقي.
- ابني الشاشة بالويدجتس الـ canonical: `AppButton` و `AppStateView` و `DefaultTextField` و `AppDropdown` و `AppPageShell` و `AppMedia` و `AppImagePickerField` و `AppOtpField`.
  المرجع: `docs/REUSABLE_COMPONENT_CATALOG.md`.
- لو ضفت keys ترجمة، ضيفها في العربي والإنجليزي، وبعدين شغّل:

```powershell
dart run tool/generate_locale_keys.dart
```

### 13. اختبر
**ليه:** تتأكد إن الـ cubit شغال صح، وإنك ما كسرتش قواعد الـ architecture.

1. انسخ `test/features/products/` لـ `test/features/orders/` وعدّل الأسماء.
2. شغّل تيستات الـ feature:

```powershell
flutter test test/features/orders
```

3. قبل ما تقول "خلصت"، شغّل الفحص الكامل. بيعمل format و analyze وكل التيستات، ومعاهم الـ architecture tests:

```powershell
bash scripts/flutter_quality_gate.sh quick
```

4. لو عدّى، اعمل commit.

---

## المرحلة 4: امسح الـ demo (مرة واحدة بعد ما تفهم الـ pattern)

### 14. امسح `products`
**ليه:** الـ products مثال بس، ومش جزء من تطبيقك.

> خد نسخة من `test/features/products/` قبل المسح لو هتستخدمها كقالب للتيستات.

```powershell
bash scripts/remove_demo.sh
```

```powershell
dart run build_runner build --delete-conflicting-outputs
```

---

## المرحلة 5: الـ packages الاختيارية (لو محتاجها بس)

### 15. ضيف الـ package
الـ packages المتاحة: `app_notifications` و `app_remote_config` و `app_maps` و `app_webview` و `app_socket`.

1. ضيفها في `pubspec.yaml`:

```yaml
dependencies:
  app_notifications:
    path: packages/app_notifications
```

2. اتأكد إنها مش متعارضة مع باقي الـ packages:

```powershell
bash scripts/check_optional_resolution.sh app_notifications
```

3. اعمل الإعداد الـ native المكتوب في `packages/<package>/README.md` (Firebase أو API keys أو permissions).
4. نزّل الـ packages:

```powershell
flutter pub get
```

> ما تشغّلش الـ package جوه الـ splash، ولو ليها علاقة بالسيشن سجّلها في `SessionCleanupRegistry`.
> التفاصيل: `docs/INTEGRATION_GUIDE.md`.

---

## المرحلة 6: قبل الرفع

### 16. اعمل ملف الـ production

```powershell
Copy-Item config/example.json config/production.json
```

- `API_BASE_URL`: الرابط الحقيقي بـ HTTPS.
- `TLS_SHA256_PINS`: pin أساسي و pin احتياطي، وإلا التطبيق مش هيقوم. الصيغة في `docs/HARDENING_NOTES.md`.

### 17. الفحص الكامل

```powershell
bash scripts/flutter_quality_gate.sh full
```

### 18. build للرفع

```powershell
flutter build appbundle --release --flavor production -t lib/main_production.dart --dart-define-from-file=config/production.json --split-debug-info=build/symbols/production
```

> احتفظ بفولدر `build/symbols/production`، من غيره مش هتقدر تقرا الـ crash reports.

### 19. جرّب على جهاز حقيقي

```powershell
flutter test integration_test
```

باقي الخطوات في `docs/RELEASE_CHECKLIST.md`. الـ build بتاع iOS محتاج Mac.

---

## الخلاصة

| إمتى | الأمر |
|---|---|
| بعد `pub get` أو تعديل DI | `dart run build_runner build --delete-conflicting-outputs` |
| بعد تعديل الترجمة | `dart run tool/generate_locale_keys.dart` |
| تشغيل يومي | `flutter run --flavor development -t lib/main_development.dart --dart-define-from-file=config/development.json` |
| feature جديدة | `bash scripts/new_feature.sh <name>` |
| قبل كل commit | `bash scripts/flutter_quality_gate.sh quick` |
| قبل الرفع | `bash scripts/flutter_quality_gate.sh full` وبعدين build الـ production |
