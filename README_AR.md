# M.Ramdan HSE – حزمة بناء APK و EXE

تطبيق تجريبي ثنائي اللغة مبني على واجهة HTML الحالية، مع إعدادات بناء Android عبر Capacitor وWindows عبر Electron.

## تشغيل البناء
- GitHub Actions يشغّل بناء Android APK وبناء Windows EXE عند الدفع إلى main.
- يمكن تشغيل كل عملية يدويًا من تبويب Actions.
- نواتج البناء تحفظ كـ Artifacts داخل تشغيل GitHub Actions.

## ملاحظات
- APK الناتج Debug للتجربة وليس إصدار متجر موقّعًا.
- Windows ينتج مثبت NSIS ونسخة Portable.
- هذه النسخة واجهة أولية؛ النماذج لا ترسل بيانات، ولا توجد قاعدة بيانات أو ربط بمحتوى Google Sites حتى الآن.
- لا تضع مفاتيح توقيع أو أسرارًا في ملفات المستودع.

تم تعطيل النشر التلقائي في بناء Windows حتى يتم إنشاء ملفات EXE كـ Artifacts فقط.
