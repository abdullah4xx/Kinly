[English](README.md) · **العربية**

<div dir="rtl">

# Kinly

تطبيق دردشة خاص للعائلة. يعمل على الشبكة المحلية (Wi-Fi أو هوتسبوت الهاتف) بدون إنترنت وبدون سيرفر. كل الرسائل والملفات مشفّرة من طرف إلى طرف (end-to-end).

**المؤلف:** عبدالله ([@abdullah4xx](https://github.com/abdullah4xx))

## المنصات

- أندرويد (ملف APK مباشر، الأساسي، من Android 9 / API 28 وما فوق)
- Arch Linux (ثانوي)

## هيكل الريبو

```
core/                 نواة Rust (البروتوكول، التشفير، الاكتشاف، التخزين، الملفات) + اختبارات
app/                  تطبيق Flutter (أندرويد + لينكس)، كل الواجهة هنا
  android/            كود Kotlin للنظام (خدمة أمامية، بلوتوث، MulticastLock)
docs/                 مواصفات البروتوكول وقرارات التصميم
.github/workflows/    ci.yml وrelease.yml
```

`PLAN.md` هو المرجع للنطاق والقرارات والمراحل، و`ui-reference.png` هو تصميم الواجهة المرجعي.

## التطوير

المتطلبات: Flutter 3.50.0 وRust (stable) وAndroid SDK/NDK لبناء أندرويد.

```bash
# نواة Rust
cd core && cargo test

# تطبيق Flutter
cd app && flutter pub get && flutter test
flutter run                      # على جهاز أندرويد موصول
```

النواة فيها أيضاً عميل طرفية (`cargo run --bin kinly -- --name <اسمك>`) يجرّب الاكتشاف والمصافحة المشفّرة والرسائل والملفات. على نفس الشبكة تجد الأجهزة بعضها عبر mDNS.

التوقيع والـ secrets وبقية التفاصيل في [README الإنجليزي](README.md).

</div>
