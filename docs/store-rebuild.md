# إعادة بناء المتجر — Routineena Store

آخر تحديث: 28‏/12‏/2026.

## الفكرة

تحوّل الموقع من صفحة هبوط طويلة إلى **متجر مختارات (curated store)** صغير ومقصود: 13 منتجاً من متجرين إسرائيليين شريكين مفعّلين على Affiracle. الفكرة المركزية: **«رفّ صغير. عناية بإيقاع.»** — لا سلة شراء هنا؛ كل بطاقة تفتح صفحة المنتج في المتجر الشريك عبر رابط عمولة معلَّم.

- **اللغة:** عربية (افتراضية، RTL) / English (LTR) / עברית (RTL). الشعار `Routineena` والعبارة `Care, in a rhythm.` يبقيان بالإنجليزية.
- **الهوية:** نفس ألوان العلامة (forest `#16382E`، cream `#F7F0E4`، terra `#D26A4A`، sage، peach، gold) وخطوطها (Tajawal، DM Sans، Fraunces، Heebo).
- **الرسومات:** 9 رسومات SVG أصلية للمنتجات + مشهد رفّ متجر في الهيرو، مرسومة داخل `build_store_page.py` بالكامل. لا تُستخدم صور المتاجر ولا شعارات العلامات داخل الرسومات.

## التشكيلة (13 منتجاً)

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

## تشكيلة الشتاء — إضافة 28‏/12‏/2026

أُضيفت 4 منتجات جديدة إلى المتجر (المجموع **13**: 7 للشعر + 6 للأم والطفل)، واختيرت للتسويق ضمن حملة **The Winter Edit**:

| id | المنتج | المتجر | السعر | الحجم | لماذا |
|---|---|---|---:|---|---|
| `haset` | H.A — طقم شامبو وماسك الكيراتين بدون أملاح | Lashantel | ₪109 | 500 + 500 مل | خطوتان في طقم؛ أرخص من القطعتين (₪158) وقت الفحص. |
| `k18` | K18 — Leave-In Molecular Repair Mask | Lashantel | ₪259 | 50 مل | علامة معروفة؛ 4 دقائق بلا شطف. |
| `drycream` | Mommycare — كريم البشرة الجافة والبرد | Mommycare | ₪29.90 | 50 مل (0+) | منتج شتوي بسعر منخفض؛ بلا عطر/زيوت معدنية حسب المتجر. |
| `bathoil` | Mommycare — زيت حمّام القطيفة | Mommycare | ₪79.90 | 6 مل لكل حمّام | روتين مساء؛ من عمر يوم؛ حجم العبوة غير مذكور فلم يُعرض. |

- **واجهة المتجر:** ملصق «جديد» على البطاقات الأربع (`data-new="1"`, `.new-pill`)، زر فلتر خامس «جديد · 4»، وبطاقة `#promoNew` داكنة بعد البطاقات (تظهر فقط في «الكل») تملأ الصف الأخير وتقود إلى الفلتر الجديد.
- **النصوص:** تحديث كل الأعداد والنصوص في AR/EN/HE: 13 منتجاً، الفلاتر 13/7/6/4، «لماذا هذه الثلاثة عشر؟»، سلّم أسعار ₪25–₪259، والعنوان «التشكيلة. ثلاثة عشر، لا أكثر.».
- **الاختبارات (28‏/12‏/2026):** 13 بطاقة و13 زر شراء (7 Lashantel + 6 Mommycare) — كلها `302` صحيحة؛ الفلاتر 13/7/6/4؛ بطاقة «جديد على الرف» تختفي خارج «الكل»؛ لا تجاوز أفقي (1440/390/320)؛ `check_i18n.py` = OK (150 مفتاحاً لكل لغة؛ div 120، button 8، svg 14، article 20).
- **تسويق:** 5 صور 1080×1350 + كابشنات AR/HE/EN في `marketing/winter-edit/`؛ المولّد `assets/source/build_winter_posts.py`؛ التوثيق [store-marketing-posts.md](store-marketing-posts.md). **مسودّات لم تُنشر بعد.**

## الروابط

- **قاعدة Lashantel:** `https://track.affiracle.com/l/J8upLV66A98sqKpKCF7nf2`
- **قاعدة Mommycare:** `https://track.affiracle.com/l/BQUhjSsDzNJAHgYChDaWAh`
- **الصيغة:** `base + "?affiracle_url=" + urlencode(product_url)` — مولّد الصفحة يبنيها تلقائياً في `track()`.
- **التحقق (28/12/2026):** كل الروابط الثلاثة عشر أعادت `302` إلى المنتج الصحيح مع معاملات العمولة:
  - Lashantel: `aff_camp_id=28&aff_id=10205`
  - Mommycare: `aff_camp_id=82&aff_id=10205`
- **الوسم:** `<a class="buy" href="..." target="_blank" rel="sponsored noopener">` + شارة «رابط عمولة» على كل بطاقة.
- **تنبيه:** رابط Lashantel القديم (شامبو Agiva 800 مل) لم يعد مستخدماً لأن المنتج خارج التشكيلة.

## الملفات

| الملف | الوظيفة |
|---|---|
| `assets/source/build_store_page.py` | **مصدر الصفحة الجديد**: بيانات المنتجات الثلاثة عشر (AR/EN/HE)، النصوص، رسومات SVG، مولّد البطاقات والروتينات، وقاموس I18N. يكتب `site/index.html`. |
| `site/index.html` | النسخة المحلية (خطوط محلية + أصول)، 150 مفتاح i18n لكل لغة. |
| `deploy/site/index.html` | نسخة النشر: `build_deploy_page.py` يستبدل `@font-face` بـGoogle Fonts ويضبط `og:image` على GitHub raw. |
| `site/preview-store-ar.png` | معاينة سطح المكتب كاملة بالعربية (1440px). |
| `site/preview-store-en.png` | معاينة الصفحة الكاملة بالإنجليزية. |
| `site/preview-store-he.png` | معاينة الصفحة الكاملة بالعبرية. |
| `site/preview-store-mobile.png` | معاينة الهاتف الكاملة (390px). |
| `site/preview-store-mobile-hero.png` | الهاتف — الهيرو. |
| `site/preview-store-mobile-store.png` | الهاتف — عنوان المتجر والفلاتر وأول بطاقة. |
| `site/preview-store-mobile-card.png` | الهاتف — بطاقة منتج كاملة. |
| `site/preview-store-mobile-routines.png` | الهاتف — قسم الروتينات. |
| `site/preview-store-new-card.png` | بطاقة H.A الجديدة (ملصق «جديد» والطقم). |
| `assets/source/build_winter_posts.py` | مولّد صور منشورات «The Winter Edit» (HTML ← PNG) من نفس رسومات SVG للمتجر. |
| `marketing/winter-edit/` | 5 صور منشورات 1080×1350 + ملفات HTML المصدرية في `src/`. |
| `docs/israeli-affiliates.md` | حالة البرامج، المنتجات، الروابط، قواعد المحتوى. |
| `docs/store-marketing-posts.md` | كابشنات AR/HE/EN للمنشورات الخمسة + جدول النشر + الإفصاحات. |
| `docs/store-rebuild.md` | هذا الملف. |

## بنية الصفحة الجديدة

1. **رأس لاصق:** شعار `Routineena / The store`، روابط (المتجر، الروتينات، معايير الاختيار، الإفصاح)، مبدّل AR/EN/HE، زر «تسوّقي الآن».
2. **هيرو:** عنوان «رفّ صغير. عناية بإيقاع.» + نص + زرّان + 3 شرائح ثقة، وعلى الجانب بطاقة داكنة برسم رفّ (شامبو، ماسك، زيت) مع شارة «13 منتجاً» وعبارة `Care, in a rhythm.`
3. **شريط القيم:** 4 عناصر (منتجات تتكرر، سبب لكل اختيار، إفصاح كامل، بلا وعود طبية).
4. **المتجر:** 4 فلاتر (الكل 13 / الشعر 7 / الأم والطفل 6 / جديد 4) + تاريخ مراجعة الأسعار + شبكة 13 بطاقة (SVG، فئة، شارة عمولة، العلامة، الاسم، الحجم/الخطوة، الوصف، السعر، زر الشراء) + ملصق «جديد» على الإضافات الأربع + بطاقة داكنة «جديد على الرف» تقود إلى فلتر «جديد».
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
- **i18n:** 150 مفتاحاً في كل لغة (المفاتيح `meta.*` تُطبَّق عبر JS وليست `data-i18n`). `check_i18n.py` لا يبلّغ عن أي مفتاح ناقص.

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

- `build_store_page.py`: نجح — 13 منتجاً، 150 مفتاحاً لكل لغة.
- `check_i18n.py`: `RESULT: OK` — لا مفاتيح ناقصة، الوسوم متوازنة (`div 103/103`, `section 6/6`, `span 177/177`, `button 6/6`, `a 30/30`, `p 30/30`, `svg 10/10`, `article 15/15`).
- `build_deploy_page.py`: نجح (~112.7KB) ونسخ `logo-mark.svg` و`og-cover.png`.
- **DOM audit** عبر Chrome headless/CDP: 13 بطاقة، 13 زر شراء بـ`rel="sponsored noopener"` و`target="_blank"`، الفلاتر 13/7/6/4/الجديد 4، بطاقة «جديد على الرف» تختفي خارج وضع «الكل»، تبديل اللغة يغيّر `lang` و`dir` والعنوان والبطاقات، لا تجاوز أفقي.
- **روابط:** 13/13 تعيد `302` إلى المنتجات الصحيحة مع معاملات Affiracle (7 روابط Lashantel + 6 Mommycare).
- **المعاينات:** أُعيد التقاطها بعد آخر تعديل.

## الخطوات التالية

1. نشر `deploy/site/index.html` + `docs/israeli-affiliates.md` + `docs/store-rebuild.md` على GitHub (`main`) والحصول على SHA الجديد.
2. تحديث روابط RawCDN في `README.md` و`deploy/README.md` و`docs/accounts.md` و`docs/brand-english.md` إلى الـSHA الجديد، وتحديث رابط الموقع في حقل Links لصفحة فيسبوك الرئيسية (Chrome — حساب الإدارة).
3. إعادة بناء `routineena-launch-kit.zip`.
4. مراجعة الأسعار شهرياً: Lashantel عبر Store API، Mommycare عبر صفحاتها (API محجوب 403).
5. عند الموافقة على NAVA وAlchymist: إضافتهما إلى `PRODUCTS` في المولّد مع روابط تتبّع مخصّصة، ثم إعادة البناء والنشر.
