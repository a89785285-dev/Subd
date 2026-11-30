# BLOCK MASTER — Levels Source

هذا المستودع يحتوي على ملفات مصدر نظام المراحل للعبة BLOCK MASTER.

## الملف الأصلي
- `BlockMaster-Levels-AllFiles (2).zip`
- تم رفعه إلى جذر المستودع كما هو.
- لم يتم تعديل محتوياته.

## ما يحتويه الأرشيف
ملفات Kotlin مبنية باستخدام Jetpack Compose، وتشمل شاشات اللعبة والصفحة الرئيسية ونظام المراحل وبياناتها.

ملف `README.txt` داخل الأرشيف يوضح أن هذه الملفات تُنسخ إلى مشروع Android موجود، مع استبدال `App.kt` و`HomeScreen.kt` و`GameScreen.kt`.

## حالة التحويل إلى APK
الأرشيف ليس مشروع Android مستقلاً جاهزاً للبناء. لا يتضمن إعدادات Gradle أو AndroidManifest.xml أو Activity رئيسية أو Gradle Wrapper.

يلزم إحضار مشروع BLOCK MASTER الأساسي أولاً، ثم دمج ملفات Kotlin فيه وتجهيز GitHub Actions لإنتاج APK.
