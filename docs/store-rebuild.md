# إعادة بناء المتجر — Routineena Store

آخر تحديث: 28‏/12‏/2026.

## الفكرة

تحوّل الموقع من صفحة هبوط طويلة إلى **متجر مختارات (curated store)** صغير ومقصود: 9 منتجات فقط من متجرين إسرائيليين شريكين مفعّلين على Affiracle. الفكرة المركزية: **«رفّ صغير. عناية بإيقاع.»** — لا سلة شراء هنا؛ كل بطاقة تفتح صفحة المنتج في المتجر الشريك عبر رابط عمولة معلَّم.

- **اللغة:** عربية (افتراضية، RTL) / English (LTR) / עברית (RTL). الشعار `Routineena` والعبارة `Care, in a rhythm.` يبقيان بالإنجليزية.
- **الهوية:** نفس ألوان العلامة (forest `#16382E`، cream `#F7F0E4`، terra `#D26A4A`، sage، peach، gold) وخطوطها (Tajawal، DM Sans، Fraunces، Heebo).
- **الرسومات:** 9 رسومات SVG أصلية للمنتجات + مشهد رفّ متجر في الهيرو، مرسومة داخل `build_store_page.py` بالكامل. لا تُستخدم صور المتاجر ولا شعارات العلامات داخل الرسومات.

## التشكيلة (9 منتجات)

| # | id | المنتج | العلامة | المتجر | السعر | الحجم | خطوة الاستخدام | لماذا هو هنا |
|---:|---|---|---|---|---:|---|---|---|
| 1 | `hyloren` | Hyloren Hyaluronic Acid Shampoo | MON PLATIN | Lashantel | ₪99.00 | 500 مل | وقت الغسل | شامبو بلا أملاح للشعر المُملَّس/الجاف؛ بداية نظيفة للروتين. |
| 2 | `allinone` | All-in-One Leave-In Mask | ROSMARINE | Lashantel | ₪79.00 | 250 مل | بعد الغسل | ماسك مغذٍّ بدون شطف يفكّ التشابك ويتعامل مع الأطراف المتقصفة. |
| 3 | `ampoule` | Keratin Ampoule (1×) | ROSMARINE | Lashantel | ₪25.00 | 10 مل | دفعة أسبوعية | أصغر منتج وأقل سعر: تجربة سهلة وخطوة تركيز أسبوعية. |
| 4 | `olaplex` | N°3 Hair Perfector | OLAPLEX | Lashantel | ₪129.00 | 100 مل | قبل الغسل · أسبوعياً | الأغلى والأشهر: علاج منزلي معروف قبل الشامبو. |
| 5 | `moroccanoil` | Mini | MOROCCANOIL | Lashantel | ₪29.00 | 10 مل | لمسة أخيرة | زيت معروف بحجم صغير: قطرة للأطراف أو للسفر. |
| 6 | `massage` | Baby Massage Oil | Mommycare | Mommycare | ₪35.90 | 100 مل | بعد الحمّام | لمسة تدليك هادئة ضمن إيقاع المساء. |
| 7 | `diaper` | Calendula Classic Diaper Cream | Mommycare | Mommycare | ₪25.90 | — | عند كل تغيير | كريم الحفّاض الأساسي بخلاصة القطيفة. |
| 8 | `soap` | Calendula Baby Soap | Mommycare | Mommycare | ₪34.90 | 400 مل | وقت الحمّام | صابون سائل لطيف بخلاصة القطيفة. |
| 9 | `jojoba` | Jojoba Soothing Gel | Mommycare | Mommycare | ₪39.90 | 70 مل | عند الحاجة | جلّ خفيف بالجوجوبا والصبار؛ من عمر 6 أشهر وليس للوجه. |

- **روتين الشعر الأسبوعي (5 خطوات):** Olaplex ← Hyloren ← Rosmarine All-in-One ← Rosmarine أمبولة ← Moroccanoil Mini. المجموع ₪361.
- **إيقاع المساء (4 خطوات):** Mommycare صابون ← زيت التدليك ← كريم الحفّاض ← جلّ الجوجوبا. المجموع ₪136.60.
- **كريم الحفّاض:** لم يظهر حجمه في صفحة المتجر فلم يُذكر حجم في البطاقة.
- **الأسعار:** مأخوذة من WooCommerce Store API الخاص بـLashantel (توفر كل المنتجات = true) ومن صفحات Mommycare (`price_value`) بتاريخ 28/12/2026.
- **ملاحظة Mommycare:** برنامج اشتراكات — العمولة على التجديدات وقد تكون الدفعة الأولى 0. الموقع ينبّه الزائرة إلى فحص نوع الطلب (مرة واحدة أم اشتراك) قبل الدفع.
- **غير المدرج عمداً:** NAVA وAlchymist (طلبات معلّقة)، صبغات Lashantel (قرار لون شخصي/حساسية)، ومنتجات غير متوفرة. القائمة الكاملة في [israeli-affiliates.md](israeli-affiliates.md).

## الروابط

- **قاعدة Lashantel:** `https://track.affiracle.com/l/J8upLV66A98sqKpKCF7nf2`
- **قاعدة Mommycare:** `https://track.affiracle.com/l/BQUhjSsDzNJAHgYChDaWAh`
- **الصيغة:** `base + "?affiracle_url=" + urlencode(product_url)` — مولّد الصفحة يبنيها تلقائياً في `track()`.
- **التحقق (28/12/2026):** كل الروابط التسعة أعادت `302` إلى المنتج الصحيح مع معاملات العمولة:
  - Lashantel: `aff_camp_id=28&aff_id=10205`
  - Mommycare: `aff_camp_id=82&aff_id=10205`
- **الوسم:** `<a class="buy" href="..." target="_blank" rel="sponsored noopener">` + شارة «رابط عمولة» على كل بطاقة.
- **تنبيه:** رابط Lashantel القديم (شامبو Agiva 800 مل) لم يعد مستخدماً لأن المنتج خارج التشكيلة.

## الملفات

| الملف | الوظيفة |
|---|---|
| `assets/source/build_store_page.py` | **مصدر الصفحة الجديد**: بيانات المنتجات التسعة (AR/EN/HE)، النصوص، رسومات SVG، مولّد البطاقات والروتينات، وقاموس I18N. يكتب `site/index.html`. |
| `site/index.html` | النسخة المحلية (خطوط محلية + أصول)، 129 مفتاح i18n لكل لغة. |
| `deploy/site/index.html` | نسخة النشر: `build_deploy_page.py` يستبدل `@font-face` بـGoogle Fonts ويضبط `og:image` على GitHub raw. |
| `site/preview-store-ar.png` | معاينة سطح المكتب كاملة بالعربية (1440px). |
| `site/preview-store-en.png` | معاينة الصفحة الكاملة بالإنجليزية. |
| `site/preview-store-he.png` | معاينة الصفحة الكاملة بالعبرية. |
| `site/preview-store-mobile.png` | معاينة الهاتف الكاملة (390px). |
| `site/preview-store-mobile-hero.png` | الهاتف — الهيرو. |
| `site/preview-store-mobile-store.png` | الهاتف — عنوان المتجر والفلاتر وأول بطاقة. |
| `site/preview-store-mobile-card.png` | الهاتف — بطاقة منتج كاملة. |
| `site/preview-store-mobile-routines.png` | الهاتف — قسم الروتينات. |
| `docs/israeli-affiliates.md` | حالة البرامج، المنتجات، الروابط، قواعد المحتوى. |
| `docs/store-rebuild.md` | هذا الملف. |

## بنية الصفحة الجديدة

1. **رأس لاصق:** شعار `Routineena / The store`، روابط (المتجر، الروتينات، معايير الاختيار، الإفصاح)، مبدّل AR/EN/HE، زر «تسوّقي الآن».
2. **هيرو:** عنوان «رفّ صغير. عناية بإيقاع.» + نص + زرّان + 3 شرائح ثقة، وعلى الجانب بطاقة داكنة برسم رفّ (شامبو، ماسك، زيت) مع شارة «9 منتجات» وعبارة `Care, in a rhythm.`
3. **شريط القيم:** 4 عناصر (منتجات تتكرر، سبب لكل اختيار، إفصاح كامل، بلا وعود طبية).
4. **المتجر:** 3 فلاتر (الكل 9 / الشعر 5 / الأم والطفل 4) + تاريخ مراجعة الأسعار + شبكة 9 بطاقات (SVG، فئة، شارة عمولة، العلامة، الاسم، الحجم/الخطوة، الوصف، السعر، زر الشراء).
5. **الروتينات:** قسم داكن، بطاقتان بخطوات مرقّمة مع روابط داخلية للبطاقات، أسعار فردية، والمجموع + ملاحظة «ليست عبوات مجمّعة».
6. **معايير الاختيار:** 4 بطاقات.
7. **الإفصاح:** بطاقة بأربعة أعمدة + ملاحظة اشتراكات Mommycare.
8. **الأسئلة الشائعة:** 4 أسئلة (`<details>`).
9. **التذييل:** حقوق + رابط الإفصاح.

### تفاصيل تقنية

- **الفلاتر:** أزرار `.filter` مع `aria-pressed`؛ تُخفي/تُظهر بطاقات `.product[data-cat]` بـ`hidden`. اختُبرت: 9 → 5 → 4 → 9.
- **اللغة:** نفس مفتاح `localStorage` القديم `routineena-lang-v1` و`?lang=ar|en|he`؛ `applyLanguage()` يحدّث `lang` و`dir` والعنوان وmeta وكل `data-i18n` و`data-aria-key`. لا توجد حالة قائمة تعبئة الآن.
- **الأصول:** الشعار `assets/logo-mark.svg` فقط؛ بقية الرسومات inline SVG (خفيفة ولا تحتاج طلبات شبكة).
- **RTL/LTR:** استُخدمت خصائص منطقية (`inset-inline`, `margin-inline`, `text-align:start`) واتجاه ثابت فقط للنصوص اللاتينية (الشعار، العلامات، الأسعار، `Care, in a rhythm.`).
- **الاستجابة:** 3 أعمدة ← 2 (≤1040px) ← 1 (≤640px)؛ لا تجاوز أفقي عند 1440 و390 و320 بكسل.
- **إمكانية الوصول:** `aria-label` للأقسام والأزرار، `aria-hidden` للرسومات الزخرفية، `focus-visible` واضح، `prefers-reduced-motion`.
- **i18n:** 129 مفتاحاً في كل لغة (المفاتيح `meta.*` تُطبَّق عبر JS وليست `data-i18n`). `check_i18n.py` لا يبلّغ عن أي مفتاح ناقص.

## أوامر إعادة البناء

```powershell
$env:PYTHONIOENCODING='utf-8'
$py='C:\Users\Sosod\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe'
& $py 'routineena\assets\source\build_store_page.py'   # يولّد site/index.html
& $py 'routineena\assets\source\check_i18n.py'         # فحص المفاتيح والوسوم
& $py 'routineena\assets\source\build_deploy_page.py'  # يولّد deploy/site/index.html
```

لتعديل منتج: عدّلي `PRODUCTS` في `build_store_page.py` (الاسم/الوصف/السعر/الحجم/الرابط/المفتاح اللوني)، ثم أعيدي البناء. لإضافة منتج جديد أضيفي `body_svg` للرسم وأضيفيه إلى `ROUTINES` إن لزم.

## الاختبارات التي أُجريت في 28‏/12‏/2026

- `build_store_page.py`: نجح — 9 منتجات، 129 مفتاحاً لكل لغة.
- `check_i18n.py`: `RESULT: OK` — لا مفاتيح ناقصة، الوسوم متوازنة (`div 103/103`, `section 6/6`, `span 177/177`, `button 6/6`, `a 30/30`, `p 30/30`, `svg 10/10`, `article 15/15`).
- `build_deploy_page.py`: نجح (~112.7KB) ونسخ `logo-mark.svg` و`og-cover.png`.
- **DOM audit** عبر Chrome headless/CDP: 9 بطاقات، 9 أزرار شراء بـ`rel="sponsored noopener"` و`target="_blank"`، الفلاتر 5/4/9، تبديل اللغة يغيّر `lang` و`dir` والعنوان والبطاقات، لا تجاوز أفقي.
- **روابط:** 9/9 تعيد `302` إلى المنتجات الصحيحة مع معاملات Affiracle.
- **المعاينات:** أُعيد التقاطها بعد آخر تعديل.

## الخطوات التالية

1. نشر `deploy/site/index.html` + `docs/israeli-affiliates.md` + `docs/store-rebuild.md` على GitHub (`main`) والحصول على SHA الجديد.
2. تحديث روابط RawCDN في `README.md` و`deploy/README.md` و`docs/accounts.md` و`docs/brand-english.md` إلى الـSHA الجديد، وتحديث رابط الموقع في حقل Links لصفحة فيسبوك الرئيسية (Chrome — حساب الإدارة).
3. إعادة بناء `routineena-launch-kit.zip`.
4. مراجعة الأسعار شهرياً: Lashantel عبر Store API، Mommycare عبر صفحاتها (API محجوب 403).
5. عند الموافقة على NAVA وAlchymist: إضافتهما إلى `PRODUCTS` في المولّد مع روابط تتبّع مخصّصة، ثم إعادة البناء والنشر.
