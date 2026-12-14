---
description: Build a full feature (Figma + Postman → Clean Architecture → tests → quality gate) on flutter_base. Send the feature name and links; the workflow does the rest.
argument-hint: Feature: <name> | Figma: <link(s)> | Postman: <link or path> | Mode: UI_AND_API|UI_ONLY
---

# Feature workflow — flutter_base

Input from the user:

```text
$ARGUMENTS
```

## 0. Parse the input (ask only for what is missing)

Read these fields from the input. Any order and free text are accepted.

| Field | Required | Default |
|---|---|---|
| `Feature` | yes | — (snake_case, e.g. `auth`, `home`, `orders`) |
| `Screens` | no | inferred from the Figma links / preset below |
| `Figma` | yes | one link, or `screen=link` per screen |
| `Postman` | if Mode is UI_AND_API | link, or a path inside the project |
| `Mode` | no | `UI_AND_API` when Postman is given, otherwise ask |
| `API Source` | no | `EXISTING_POSTMAN`; `AUTO_GENERATE` only when the user asks |
| `Approve` | no | `ask` (stop once at the plan); `auto` = do not stop |

If a required field is missing, ask **one** short question listing everything
that is missing, then continue. Never invent a Figma value, endpoint, field or
response.

---

## 🚨 The Strict Six Rules (every feature)

| # | Rule |
|---|---|
| 1 | No unnecessary comments — a comment explains *why*, never *what*. |
| 2 | No hardcoded values in the View — text/colors/sizes/icons/assets come from `LocaleKeys` / `AppColors` / `AppSize`·`AppPadding`·`AppMargin`·`AppCircular`·`FontSizeManager` / `AppAssets`. |
| 3 | The View is clean — no functions in a Screen except `build`/`initState`/`dispose`. Handlers, validators, formatters and sheet openers live in the Cubit, the ViewController, or a separate widget. |
| 4 | Performance first — no `setState`. Use `ValueNotifier` + `ValueListenableBuilder` for ephemeral UI state, `BlocSelector` for partial state, `AsyncBlocBuilder` for `AsyncCubit`. |
| 5 | Most classes Stateless — `StatefulWidget` only for real lifecycle (cubit/ViewController ownership, animation, focus). |
| 6 | No `Widget _buildSomething()` in the View — every section is a private `class _Something extends StatelessWidget` in its own file under `presentation/widgets/`, declared as a `part` of the imports hub. |

Mindset: senior Flutter developer, Dart 3.14 (records, sealed classes, switch
expressions where they make code clearer). `BlocListener` only for side effects
and always with `listenWhen`; prefer split `BlocListener` + `BlocBuilder` over
`BlocConsumer`.

---

## 1. Load context (mandatory, before anything else)

Read: `CLAUDE.md`, `.claude/skills/flutter-base-production/SKILL.md`,
`docs/REUSABLE_COMPONENT_CATALOG.md`, `lib/src/features/products/README.md`
(the reference feature — if it was removed by `remove_demo.sh`, use the
catalog only), and `docs/HARDENING_NOTES.md`.

If the catalog and the products README disagree, **the catalog wins**
(e.g. images use `AppMedia`, not `CachedImage`).

## 2. Audit what already exists

1. `lib/src/config/res/color_manager.dart` → all `AppColors` (reuse by *purpose*, not only hex).
2. `lib/src/config/res/app_sizes.dart` → `AppSize`, `AppPadding`, `AppMargin`, `AppCircular`, `FontSizeManager`.
3. `lib/src/config/res/assets.gen.dart` → `AppAssets`.
4. `lib/src/core/widgets/` and `lib/src/core/state/` → reusable widgets/state.
5. `lib/src/features/` → existing entities/widgets to reuse; never duplicate a card across features.
6. `lib/src/core/network/api_endpoints.dart` → endpoints that already exist.

Golden rule: if it exists in `core/` or `config/`, use it.

## 3. Feature presets (apply when the feature name matches)

### `auth` (login · otp · register · forgot/reset password)
- One feature `auth`, entity `user`: `bash scripts/new_feature.sh auth user`.
- Endpoints already declared: `ApiEndpoints.login`, `register`, `forgotPassword`, `resetPassword`, `logout`, `refreshToken`. Align them with the collection; add OTP verify/resend only if the collection has them.
- On login/verify success call `UserCubit.setUserLoggedIn(...)` (read its signature in `lib/src/core/shared/cubits/user_cubit/user_cubit.dart`). Never write tokens yourself.
- Account needs activation (PHP `needActive`) → `UserCubit.markNeedsActivation(activationData: ...)`; blocked → `markBlocked`. Routing is done by `SessionNavigationCoordinator` — do not navigate manually for these.
- Replace the `/login` and `/activation` placeholders in `lib/src/core/navigation/route_generator.dart` with the real screens; add new routes to `named_routes.dart`.
- OTP: `AppOtpField` + `OtpResendRow` (do not build another OTP widget).
- Phone/number fields: `ArabicNumbersFormatter` + `.toEnglishNumbers()` before the API call; validators from `Validators`.
- Screens: plain `Scaffold` + `SafeArea` + `Helpers.changeStatusbarColor(...)`; no back arrow on the root login.

### `home`
- Multi-section → `CustomScrollView` + slivers; one `AsyncCubit` per endpoint/section, each section with its own `AsyncBlocBuilder`.
- `RefreshIndicator` + `AlwaysScrollableScrollPhysics`; an empty section collapses with `SizedBox.shrink()`.
- Bottom navigation: `core/widgets/navigation_bar/` (`CustomNavigationBar`).

### `profile` / `settings`
- User data from `UserCubit`; logout = `UserCubit.logout()` (cleanup is automatic).
- Language switch: `Languages.setLocaleWithContext` from a mounted context.
- Image change: `AppImagePickerField`; upload with `asFormData: true`.

### List / details features (orders, products, notifications, …)
- Paginated list: `PaginatedAsyncCubit<T>` + `PaginatedListWidget`.
- Search: real `DefaultTextField` + rxdart debounce (see `products_screen.dart`).
- Details: `Go.to(Screen(id: ...))`; refresh the parent with the result of `Go.to`.
- Create/edit/delete: optimistic local update with `setData` + rollback — never re-fetch.

## 4. Read Figma (Figma MCP)

- Read every screen and state: main, empty, loading, error, modals, bottom sheets.
- Map every value: hex → `AppColors`, px → `AppSize`/`AppPadding`/`AppCircular`, font → `FontSizeManager`.
- **Screen body padding:** ≤ 12px keep; > 12px reduce by 2–4px (16 → 12/14, 20 → 16). Body only, not card internals.
- **Font size:** ≤ 13sp keep as-is; 14–18sp reduce by 1–2sp; ≥ 20sp reduce by 2sp.
- **Colors:** match an existing color by purpose; a truly new color gets a generic name (never `loginPrimary`).
- **Icons:** check whether the asset already has its background before wrapping it; icon sizes match Figma exactly; icon inside a colored container is wrapped in `Center`.
- **RTL:** MCP output can be mirrored — when it contradicts the screenshot, trust the screenshot. Figma right = Flutter `start`, left = `end`; in a `Row` the right element is the first child.
- Download approved assets into `assets/` (never ship temporary Figma/MCP URLs), then regenerate `assets.gen.dart`.

## 5. API (skip for UI_ONLY)

**EXISTING_POSTMAN**
- Read every request/response of the feature's folder: method, path, headers, body type (urlencoded / formdata / JSON), pagination, envelope `key`, validation errors.
- Compare with `ApiEndpoints`, the Figma screens and existing code. Produce: endpoints ↔ screens, missing services, ambiguities. If something is missing, list it as a question — do not fake it with mock data.
- One cubit per endpoint. Pagination → `PaginatedAsyncCubit`.

**AUTO_GENERATE** (only when asked)
- Derive the services from the screens (list/detail/create/update/delete, upload, multi-step validation), show the list, and wait for approval.
- Add them as a folder in one collection `postman/<app>.postman_collection.json`, with success and error examples.

## 6. Plan (one checkpoint)

Show briefly:
1. Folder tree (each section/card in its own widget file).
2. Entity fields and model JSON types.
3. Cubits (one per endpoint, `@injectable`) and ViewControllers.
4. New `AppColors`/sizes (with a reason) and new locale keys.
5. Screen chrome per screen and the routes to add.
6. CRUD local-update plan and widgets reused from other features.

`Approve: ask` → wait for approval. `Approve: auto` → continue.

## 7. Implement

**Scaffold first:** `bash scripts/new_feature.sh <feature> [entity]`, then adapt
the generated files. Add the endpoints in `api_endpoints.dart` (relative, no
leading `/`).

**Layers**
- Data source extends `BaseRemoteSource` and calls `request<T>(...)` → `Either<Failure, T>`; multipart with `asFormData: true`.
- Model parses JSON safely: `?? ''`, `?? 0`, `tryParse` only (never `parse`), `?? []`; nullable stays nullable. Mapper does Model → Entity.
- Entity is pure Dart with `factory initial()` for skeletons. Domain imports nothing from Flutter/Dio/data (the architecture test enforces it).
- Cubit takes **use cases** only: `AsyncCubit<T>` / `PaginatedAsyncCubit<T>`, `execute(...)`, `setData` for local updates.

**Presentation**
- Every presentation file is `part of '../imports/<feature>_imports.dart';`.
- ViewController (`presentation/controllers/`) owns every `TextEditingController`, `ValueNotifier`, `ScrollController`, `FocusNode`; the Screen creates it in `initState` and disposes it in `dispose`.
- Forms: params `with FormMixin`, submit via `validateAndScroll()`.

**Canonical widgets** (the deprecated ones in parentheses are forbidden in new code)

| Need | Use | Not |
|---|---|---|
| Button | `AppButton` (variants primary/secondary/destructive/text; async `onPressed` = automatic loading) | `LoadingButton`, `DefaultButton`, `CustomAnimatedButton` |
| Text field | `DefaultTextField` | — |
| Dropdown | `AppDropdown<T>` | custom selection sheets |
| Loading/empty/error | `AsyncBlocBuilder`, `PaginatedListWidget`, `AppStateView.loading/empty/error/offline` | `EmptyWidget`, `ErrorView`, `CustomLoading` |
| Page | `AppPageShell` / `AppPageShell.sliver` (inner pages) | `DefaultScaffold` |
| Images/video | `AppMedia(request: AppMediaRequest.detect(url))` | `CachedImage`, `Image.network`, `UniversalMediaWidget` |
| Image picking | `AppImagePickerField` | `UploadImageWidget` |
| OTP | `AppOtpField` + `OtpResendRow` | `OrbitOtpField` |
| Icon | `IconWidget` + `AppAssets` | `Icons.*` |
| Message | `MessageUtils.showSnackBar(context:, baseStatus:, message:)` | `ScaffoldMessenger` |
| Dialog/sheet | `successDialog`, `showDefaultBottomSheet` | raw `showDialog` |
| Blocking overlay | `FullScreenLoadingManager` (only when a button loader is not enough) | global loaders |
| Navigation | `Go.to / off / offAll / back` | `Navigator.push` |

**Values and layout**
- Spacing `12.szH` / `16.szW` (never `SizedBox(height:)`); padding/margin via `.paddingAll()`, `.paddingStart()`, `.marginStart()` extensions (never a `Padding` widget).
- Text style `const TextStyle().setMainTextColor.s14.medium`; text `LocaleKeys.xxx.tr()` only.
- `const` wherever possible. Multi-section pages use slivers; nested `shrinkWrap` lists are forbidden.
- RTL: `EdgeInsetsDirectional`, `AlignmentDirectional`, `PositionedDirectional`; never `left/right`, `TextAlign.left`, or a layout-wide `Directionality`.
- No `print`/`debugPrint`; never show raw backend/exception text.

**Translations:** add every key to both `assets/translations/ar.json` and
`en.json`.

## 8. Generate

```text
dart run tool/generate_locale_keys.dart
dart run build_runner build --delete-conflicting-outputs
```

## 9. Tests

Follow `test/features/products/` (cubit test with `mocktail`, screen test
registering the cubit in `injector`, ViewController test). Cover success,
failure, empty, pagination/retry, and concurrent actions. Use
`test/core/widgets/localized_widget_harness.dart` for Arabic/RTL widget tests.

```text
flutter test test/features/<feature>
```

## 10. Verify and report

```text
bash scripts/flutter_quality_gate.sh quick
```

Fix every failure (format, analyzer, architecture boundaries, translation
parity, tests) and run it again until it passes. Then report:

- Files created/changed and routes added.
- Endpoints used, and the questions/missing services for the backend.
- Gate result (paste the final line) and what still needs a real device/backend check.

Never claim a run, screenshot or live API check that was not actually executed.
