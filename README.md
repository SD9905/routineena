# Routineena — Landing Page

صفحة هبوط بثلاث لغات (العربية والإنجليزية والعبرية) بهوية Routineena الإنجليزية الجديدة، جاهزة للنشر على GitHub Pages. الشعار والاسم `Routineena` يبقيان بالإنجليزية في اللغات الثلاث.

- الملف الرئيسي: `site/index.html`
- الأصول: `site/assets/logo-mark.svg` و`site/assets/og-cover.png`
- رابط مؤقت يعمل الآن (العربية افتراضياً): `https://rawcdn.githack.com/SD9905/routineena/ad243bcbfd90eb03eacdb9896c485a159ebfad92/site/index.html`
- النسخة الإنجليزية: `https://rawcdn.githack.com/SD9905/routineena/ad243bcbfd90eb03eacdb9896c485a159ebfad92/site/index.html?lang=en`
- النسخة العبرية: `https://rawcdn.githack.com/SD9905/routineena/ad243bcbfd90eb03eacdb9896c485a159ebfad92/site/index.html?lang=he`
- رابط GitHub Pages الرسمي بعد التفعيل: `https://sd9905.github.io/routineena/`
- تحتوي الصفحة على: تعريف بالهوية، اختيارات الشهر، قائمة إعادة تعبئة محلية، إفصاح واضح، وروابط التواصل.
- الروابط التابعة تُضاف لاحقاً في بطاقات «اختيارات الشهر» بعد الموافقة على برنامج iHerb عبر Impact.

## اللغات

- **العربية:** RTL، اللغة الافتراضية.
- **English:** LTR.
- **עברית:** RTL.

المبدّل `AR / EN / HE` موجود في رأس الصفحة، ويغيّر النصوص واتجاه الصفحة والخطوط والعنوان ووصف الصفحة وتسميات ARIA. اللغة المختارة تُحفظ في `localStorage`، ويمكن فتح لغة محددة مباشرة عبر `?lang=ar` أو `?lang=en` أو `?lang=he`.

الخطوط: `Tajawal` للعربية، `DM Sans` و`Fraunces` للإنجليزية، `Heebo` للعبرية، عبر Google Fonts.

## ملاحظات

- الصفحة لا تجمع بيانات ولا ترسلها. حالة قائمة التعبئة واللغة تُحفظان في `localStorage` على جهاز الزائر فقط.
- **RawCDN (githack):** قد يعرض صفحة تحقق أولى بعنوان «One more step» قبل فتح الموقع. هذا سلوك من خدمة الاستضافة المؤقتة. GitHub Pages بعد تفعيله هو الرابط الرسمي المباشر.
- أي تعديل على المحتوى يتم في المصدر المحلي `routineena/site/index.html` (قاموس `I18N`)، ثم يُعاد توليد نسخة النشر بـ`assets/source/build_deploy_page.py` وتُنسخ إلى هذا المستودع.

## تفعيل GitHub Pages

أول تشغيل لـworkflow تعذّر لأن GitHub لم يكن قد فعّل Pages للمستودع. من حساب المالك:

1. افتح `Settings → Pages`.
2. اختر `GitHub Actions` كمصدر للنشر.
3. أعد تشغيل workflow باسم `Deploy Routineena to GitHub Pages` من تبويب Actions.

بعد النجاح يعمل الرابط الرسمي أعلاه، ويمكن استبدال الرابط المؤقت في نبذات الحسابات وفي حقل Website بصفحة فيسبوك.
