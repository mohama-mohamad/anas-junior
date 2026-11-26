# ملف المتجر — Anas Junior (`com.anas.anas_app`)

| الملف | الاستخدام في Play Console | المواصفات |
|---|---|---|
| `play_icon_512.png` | أيقونة التطبيق | 512×512 PNG |
| `feature_graphic_1024x500.png` | الصورة المميزة (Feature graphic) | 1024×500، رسم Gemini + نص الاسم |
| `screenshots/screenshot_1..8.png` | لقطات شاشة الهاتف | 1080×1920 (9:16)، لقطات حقيقية من التطبيق |
| `store-listing-ar.md` | الاسم، الوصف المختصر والكامل، ملاحظات الإصدار (العربية، الافتراضية) | ضمن الحدود: 27/30، 74/80 |
| `store-listing-en.md` | الترجمة الإنجليزية | ضمن الحدود: 27/30، 78/80 |
| `privacy-policy.html` | سياسة الخصوصية | منشورة على الرابط أدناه |
| `data-safety.md` | إجابات «أمان البيانات» | لا جمع ولا مشاركة |
| `app-content-declarations.md` | الجمهور المستهدف (أطفال)، تصنيف المحتوى، الإعلانات، الأذونات | نصوص جاهزة |
| `gemini/` | الصور الخام من Gemini وقوالب HTML التي أُخرجت منها الصور | لإعادة التوليد |

## روابط
- سياسة الخصوصية: https://mohama-mohamad.github.io/anas-junior/privacy-policy.html
- المستودع: https://github.com/mohama-mohamad/anas-junior

## قائمة التحقق قبل النشر
- [ ] **معرّف التطبيق** `com.anas.anas_app` نهائي بعد أول رفع؛ غيّره الآن إن أردت معرّفاً آخر.
- [ ] مفتاح توقيع (upload key) وبناء `flutter build appbundle` ← `build/app/outputs/bundle/release/app-release.aab`.
- [ ] **حقوق الصور:** صور «مَن يفعل ماذا؟» الأصلية الأربع (`s_*`) مأخوذة من صور نموذجية؛ استبدلها بصور Gemini قبل النشر إن لم تكن صاحب حقوقها.
- [ ] Target API: يجب أن يستهدف التطبيق أحدث API تطلبه Play.
- [ ] ملء Data safety والجمهور المستهدف وتصنيف المحتوى من الملفات أعلاه.
- [ ] رفع الأيقونة والصورة المميزة واللقطات، ونسخ النصوص.
