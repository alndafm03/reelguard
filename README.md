# ReelGuard

A personal Android digital wellbeing project designed to help users manage their own short-form video consumption on Instagram, Facebook and YouTube. It is not intended for Google Play distribution.

## Features

- Shared short-video count budgets or foreground app time budgets.
- Notification-only and restriction modes.
- Configurable cooldown periods and delayed relaxation of limits.
- Per-platform detection calibration and diagnostics.
- Local-first design; the existing documentation states that no internet permission is required.

## Technology stack

Kotlin, Android SDK (minSdk 26), Gradle, Android AccessibilityService, overlays, JUnit and GitHub Actions.

## Build and test

Use Android Studio, a compatible JDK and Android SDK Platform 34. Consult the repository Gradle configuration for exact toolchain versions.

```bash
git clone https://github.com/alndafm03/reelguard.git
cd reelguard
./gradlew testDebugUnitTest assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Device walkthrough

```mermaid
flowchart LR
    Mode{Budget mode} -->|Count| Clips[Qualifying clips]
    Mode -->|Time| Time[Foreground time]
    Clips --> Limit[Budget exhausted]
    Time --> Limit
    Limit --> Alert[Notification only]
    Limit --> Restrict[Restriction mode]
```

For a reversible demo on your own test device, use notification-only mode and one supported app. Record the original settings before changing them.

| Check | Action | Expected observation |
| --- | --- | --- |
| Count | View a distinct clip for less than four seconds, then advance | No qualifying view for the short visit |
| Count | Stay on a new clip for five seconds and advance | One qualifying view if detection succeeds |
| Time | Switch to the home screen | The selected app stops consuming foreground time |
| Limit | Exhaust a notification-only budget | A notice appears without blocking the app |

Allow for configured cooldowns before switching modes. Restore the original settings after the demo. Check the [manifest](app/src/main/AndroidManifest.xml) for service declarations and [build configuration](app/build.gradle.kts) for SDK versions.

## Architecture

| Module | Responsibility |
| --- | --- |
| `core/` | Budgets, policy, session and restriction logic |
| `platform/` | Platform-specific detection and calibration |
| `accessibility/` | Accessibility service and overlays |
| `data/` | Local persistence |
| `ui/` | Settings, dashboard and diagnostics |

These paths are under `app/src/main/java/com/reelguard/`.

## Limitations and privacy

Detection is sensitive to third-party interface changes and may miscount content. Facebook detection is particularly uncertain. Accessibility permissions are sensitive; use the app only on your own device with informed consent. This documentation revision has not independently run the Android build or device tests.

## Detailed documentation (Arabic)

أداة شخصية (للاستعمال الخاص، غير مخصصة للنشر على Google Play) تحدّ من مشاهدة المقاطع القصيرة في:
**Instagram Reels** و**Facebook Reels** و**YouTube Shorts**. كل شيء محلي ولا يوجد إذن إنترنت.

## كيف تعمل
تختار أحد **نظامين للحماية** (ويمكن تغييره لاحقًا بقيود، ولا يُبدَّل أبدًا أثناء الإيقاف):
- **حسب عدد الريلز:** تُحتسب المقاطع التي شوهدت ≥ 4 ثوانٍ، برصيد مشترك بين التطبيقات المختارة (1–999).
- **حسب الوقت:** يُحتسب الوقت الذي تقضيه داخل التطبيق كاملًا (الشاشة مضاءة والتطبيق في الواجهة)، بمدة تحددها (1–720 دقيقة). لا يُقرأ محتوى الشاشة في هذا النظام.

**وضعا الحماية** (في النظامين):
- **تنبيه فقط:** تنبيه عند نفاد الرصيد/الوقت دون قفل، ثم تُعاد التعبئة بعد «مدة الإيقاف».
- **رصيد + تقييد فوري:** عند نفاد الوقت يُقفل التطبيق فورًا؛ وفي نظام الريلز تُكمل المقطع الحالي ثم يُقفل عند أي مقطع جديد.

**مدة الإيقاف** حرّة (1–1440 دقيقة). بعد انتهائها تبدأ دورة جديدة برصيد كامل.

لا يوجد إيقاف للحماية ولا إيقاف مؤقت. **التشديد يسري فورًا، والتخفيف مؤجَّل 24 ساعة** (رفع الريلز أو الوقت، تقصير الإيقاف، وضع أخفّ، إزالة تطبيق، تبديل النظام) حتى أثناء القفل. المدة في `PolicySettings.WEAKEN_DELAY_MS`.
القفل يحجب التطبيق المحميّ كله، والصوت قد يستمر تحته.

## التقنيات المستخدمة
 Kotlin، Android SDK 34 (minSdk 26)، Gradle 9.6.0 + AGP 9.4.1، AccessibilityService، Overlay، بلا مكتبات خارجية (JUnit فقط)، وCI عبر GitHub Actions.
 
## الكشف
لكل تطبيق ملف في `app/src/main/assets/detection_profile_<app>.json`. المعرّفات فيها **ترشيحات غير مؤكدة** وتتغير بين إصدارات التطبيقات:
عايِر كل تطبيق من شاشة «معايرة الكشف». Facebook هو الأضعف (واجهته بلا معرّفات تقريبًا) ويبدأ بالاعتماد على contentDescription.

## بصمة هوية المحتوى
`حساب + بداية الوصف (80 حرفًا) + عنصر ثالث (مقطع الصوت إن اكتُشف)`. عند تمريرة مستقرة تنتهي بنفس البصمة يُعامل المحتوى كجديد
(بلا منع تكرار) ويُسجَّل اشتباه تصادم في «التشخيص» (`identityCollisionSuspects` ونسبته إلى الانتقالات).

## البناء والاختبار
المتطلبات: Android Studio حديث (JDK 17+)، وAGP 9.4.1 مع Gradle 9.6.0 (يُنزَّل تلقائيًا عبر الـwrapper)، وحزمة Android SDK Platform 34.
```
./gradlew testDebugUnitTest assembleDebug
```
الـAPK: `app/build/outputs/apk/debug/app-debug.apk`. فعّل الخدمة من إعدادات الوصول، وعلى Android 13+ مع APK مثبّت يدويًا اسمح أولًا بـ«الإعدادات المقيّدة» من معلومات التطبيق.
