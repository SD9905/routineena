# منشورات تسويق «تشكيلة الشتاء» — The Winter Edit

آخر تحديث: 28‏/12‏/2026. **الحالة: مسودّات جاهزة للنشر — لم تُنشر بعد على فيسبوك أو إنستغرام.**

## الفكرة

حملة **The Winter Edit**: أربعة منتجات جديدة أُضيفت إلى متجر Routineena، اثنان للشعر (Lashantel) واثنان للأم والطفل (Mommycare). أُنتجت **5 منشورات**:

1. منشور جماعي يعرّف بالإضافات الأربع.
2. منشور لكل منتج من الأربعة.

الصور بقياس **1080×1350 (4:5)** بهوية Routineena (الأخضر الداكن، الكريمي، الطيني، الذهبي، خطوط Fraunces وDM Sans). نصوص الصور بالإنجليزية (أسماء المنتجات والأسعار)، أما الكابشنات فمجهّزة بالعربية والعبرية والإنجليزية — تُستخدم نسخة واحدة لكل نشر.

**روابط المتجر في الكابشنات** تشير إلى commit الموقع الحالي `8882c36`:

- الأساس: `https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html`
- مع اللغات والمرساة: `?lang=ar|he|en` ثم `#store` أو `#p-haset` / `#p-k18` / `#p-drycream` / `#p-bathoil`.

> RawCDN قد يعرض صفحة «One more step» قبل الموقع؛ هذا طبيعي. إن أردت رابطاً أنظف لاحقاً ففعّل GitHub Pages.

## المنتجات الجديدة (أُضيفت للمتجر في 28‏/12‏/2026)

| # | المنتج | المتجر | السعر | الحجم / المعلومة | لماذا للتسويق؟ |
|---:|---|---|---:|---|---|
| 1 | H.A — طقم شامبو وماسك الكيراتين بدون أملاح | Lashantel | ₪109 | 500 مل + 500 مل | خطوتان في طقم واحد؛ الطقم أرخص من القطعتين منفردتين (₪158 وقت الفحص) — مناسب لمنشور «توفير». |
| 2 | K18 — ماسك الترميم الجزيئي (Leave-In) | Lashantel | ₪259 | 50 مل | علامة معروفة عالمياً؛ الأغلى في الرفّ وقصة استخدام بسيطة: 4 دقائق بلا شطف. |
| 3 | Mommycare — كريم الأطفال للبشرة الجافة والبرد | Mommycare | ₪29.90 | 50 مل، من عمر يوم (0+) | منتج موسمي شتوي بسعر منخفض — أسهل مدخل للشراء. |
| 4 | Mommycare — زيت حمّام الأطفال بالقطيفة | Mommycare | ₪79.90 | 6 مل لكل حمّام، من عمر يوم | روتين مساء هادئ؛ يستكمل قصة «Care, in a rhythm.» |

- الأسعار كما في 28‏/12‏/2026 وقد تتغير. كل الروابط عمولة عبر Affiracle وتحتاج إفصاحاً (موجود في كل كابشن).
- معلومات المنتجات مأخوذة من صفحات المتاجر: K18 بدون شطف / 4 دقائق على شعر نظيف ورطب؛ كريم Mommycare بلا بشر ولا زيوت معدنية ومن 0+؛ زيت الحمّام 6 مل مع ملعقة قياس ومن عمر يوم واحد؛ H.A طقم 500+500 مل.
- **Mommycare** برنامج اشتراكات — نُدرج تنبيهاً في الكابشنات (فحص نوع الطلب: مرة واحدة أم اشتراك).

## الصور

| # | الملف | المقاس | الاستخدام |
|---:|---|---|---|
| 01 | `marketing/winter-edit/01-winter-edit-roundup.png` | 1080×1350 | المنشور الجماعي (4 منتجات) |
| 02 | `marketing/winter-edit/02-h-a-set.png` | 1080×1350 | H.A — طقم الشامبو والماسك |
| 03 | `marketing/winter-edit/03-k18.png` | 1080×1350 | K18 — 50 مل |
| 04 | `marketing/winter-edit/04-baby-dry-cream.png` | 1080×1350 | Mommycare — كريم الجفاف والبرد |
| 05 | `marketing/winter-edit/05-baby-bath-oil.png` | 1080×1350 | Mommycare — زيت حمّام القطيفة |

- **المصدر:** `assets/source/build_winter_posts.py` يولّد ملفات HTML من رسومات SVG الأصلية (`body_svg`) في `build_store_page.py`، ثم تُحوَّل إلى PNG بـChrome headless. (بطاقات الموقع نفسها تستخدم صور المنتجات الرسمية؛ المنشورات تحتفظ بالطابع التوضيحي.) لإعادة التوليد لاحقاً راجع نهاية هذا الملف.

### نص بديل للصورة (Alt text — EN)

- **01:** "Routineena Winter Edit graphic on a dark green background: four cream product cards showing H.A Shampoo + Mask Set ₪109, K18 Molecular Repair Mask ₪259, Mommycare Dryness & Cold Cream ₪29.90 and Calendula Bath Oil ₪79.90."
- **02:** "Routineena graphic: H.A salt-free shampoo and keratin mask illustrated in a cream arch, with ₪109, 500 ml + 500 ml, and the line 'Wash day, in two steps.'"
- **03:** "Routineena graphic: K18 leave-in mask bottle with ₪259, 50 ml, and the line 'Four minutes. Then carry on.'"
- **04:** "Routineena graphic: Mommycare baby cream tube on a pale blue background with ₪29.90, 50 ml, and the line 'For little cheeks on cold mornings.'"
- **05:** "Routineena graphic: Mommycare calendula bath oil bottle with ₪79.90, 6 ml per bath, and the line 'Bath time, slowed down.'"

## جدول النشر المقترح

| اليوم | التاريخ | الوقت | المنشور |
|---|---|---|---|
| 1 | الثلاثاء 29‏/12‏/2026 | 10:00 | 01 — The Winter Edit (جماعي) |
| 2 | الأربعاء 30‏/12‏/2026 | 10:00 | 02 — H.A set |
| 3 | الخميس 31‏/12‏/2026 | 10:00 | 03 — K18 |
| 4 | السبت 02‏/01‏/2027 | 19:30 | 04 — Mommycare dry-skin cream |
| 5 | الاثنين 04‏/01‏/2027 | 19:30 | 05 — Mommycare bath oil |

- المنشور 01 يعرّف بالإضافات الأربع؛ المنشورات 02–05 تفصّل كل منتج مع صورة خاصة.
- يمكن نشر نسخة عربية على فيسبوك ونسخة عبرية على إنستغرام، أو العكس — الكابشنات الثلاث جاهزة.
- إن أردت رابطاً في أول تعليق بدل الكابشن، ضع رابط المتجر المناسب من الجدول أعلاه.

---

## المنشور 01 — The Winter Edit (جماعي)

**الصورة:** `marketing/winter-edit/01-winter-edit-roundup.png`

### العربية

```
رفّ الشتاء وصل. 🤍
أضفنا أربعة اختيارات جديدة إلى متجر Routineena — اثنان للشعر واثنان للأم والطفل:

• H.A — طقم شامبو وماسك بدون أملاح (500 مل + 500 مل) بـ₪109
• K18 — ماسك الترميم الجزيئي بدون شطف (50 مل) بـ₪259
• Mommycare — كريم البشرة الجافة والبرد (50 مل) بـ₪29.90
• Mommycare — زيت حمّام الأطفال بالقطيفة بـ₪79.90

كلها على الرفّ الآن، مع رابط كل منتج في صفحة المتجر.
الأسعار كما في 28.12.2026 وقد تتغير؛ الشراء والدفع والشحن يتمّون عبر المتجر الشريك.

إفصاح: قد نربح عمولة عند الشراء عبر روابط المتجر دون تكلفة إضافية عليك. #إعلان #Routineena

المتجر: https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=ar#store
```

### העברית

```
מדף החורף הגיע. 🤍
הוספנו ארבעה מוצרים חדשים לחנות של Routineena — שניים לשיער ושניים לאמא ולתינוק:

• H.A — סט שמפו ומסכה ללא מלחים (500 מ״ל + 500 מ״ל) ב-109 ₪
• K18 — מסכה ללא שטיפה לשיקום מולקולרי (50 מ״ל) ב-259 ₪
• Mommycare — קרם טיפולי לעור יבש וקר (50 מ״ל) ב-29.90 ₪
• Mommycare — שמן אמבט קלנדולה לתינוק ב-79.90 ₪

כולם על המדף עכשיו, עם קישור לכל מוצר בעמוד החנות.
המחירים נכונים ל-28.12.2026 ועשויים להשתנות; הקנייה, התשלום והמשלוח מתבצעים בחנות השותפה.

גילוי נאות: אנחנו עשויים לקבל עמלה מקנייה דרך קישורי החנות, בלי תוספת מחיר לכם. #פרסומת #Routineena

החנות: https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=he#store
```

### English

```
The winter shelf has landed. 🤍
We've added four new picks to the Routineena store — two for hair, two for baby:

• H.A — Salt-Free Shampoo + Keratin Mask Set (500 ml + 500 ml) — ₪109
• K18 — Leave-In Molecular Repair Mask (50 ml) — ₪259
• Mommycare — Baby Cream for Dryness & Cold (50 ml) — ₪29.90
• Mommycare — Calendula Baby Bath Oil — ₪79.90

All four are on the shelf now, each linked from the store page.
Prices are as of 28 Dec 2026 and can change; purchase, payment and shipping happen at the partner store.

Disclosure: we may earn a commission when you buy through our store links, at no extra cost to you. #ad #Routineena

The store: https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=en#store
```

---

## المنشور 02 — H.A: يوم الغسل في خطوتين

**الصورة:** `marketing/winter-edit/02-h-a-set.png`

### العربية

```
يوم الغسل… في خطوتين. 🤍
شامبو بلا أملاح 500 مل + ماسك كيراتين 500 مل من H.A — طقم واحد للغسل والتغذية، للشعر الجاف أو المُملَّس.

₪109 للطقم، مقابل ₪158 للقطعتين منفردتين وقت مراجعة الأسعار (28.12.2026).
عبر Lashantel. الرابط في صفحة المتجر.

إفصاح: قد نربح عمولة دون تكلفة إضافية عليك. #إعلان #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=ar#p-haset
```

### העברית

```
יום החפיפה… בשני שלבים. 🤍
שמפו ללא מלחים 500 מ״ל + מסכת קרטין 500 מ״ל מבית H.A — סט אחד לחפיפה ולטיפול, לשיער יבש או חלק.

109 ₪ לסט, לעומת 158 ₪ לשני המוצרים בנפרד בבדיקת המחירים (28.12.2026).
דרך Lashantel. הקישור בעמוד החנות.

גילוי נאות: אנחנו עשויים לקבל עמלה בלי תוספת מחיר לכם. #פרסומת #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=he#p-haset
```

### English

```
Wash day, in two steps. 🤍
A 500 ml salt-free shampoo plus a 500 ml keratin mask from H.A — wash and treatment in one set, for dry or straightened hair.

₪109 for the set, versus ₪158 for the two separately at the time we checked prices (28 Dec 2026).
Via Lashantel. Link on the store page.

Disclosure: we may earn a commission at no extra cost to you. #ad #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=en#p-haset
```

---

## المنشور 03 — K18: 4 دقائق

**الصورة:** `marketing/winter-edit/03-k18.png`

### العربية

```
4 دقائق، ثم تصفّفين شعرك كالمعتاد. ⏱️
K18 — ماسك بدون شطف على شعر نظيف ورطب: اتركيه 4 دقائق ولا تشطفيه. عبوة 50 مل بـ₪259.

خطوة الشتاء للشعر الذي مرّ بالصبغة أو الحرارة. عبر Lashantel.

إفصاح: قد نربح عمولة دون تكلفة إضافية عليك. #إعلان #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=ar#p-k18
```

### העברית

```
4 דקות, ואז ממשיכים כרגיל. ⏱️
K18 — מסכה ללא שטיפה על שיער נקי ולח: להמתין 4 דקות, בלי לשטוף. בקבוק 50 מ״ל ב-259 ₪.

הצעד החורפי לשיער שעבר צבע או חום. דרך Lashantel.

גילוי נאות: אנחנו עשויים לקבל עמלה בלי תוספת מחיר לכם. #פרסומת #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=he#p-k18
```

### English

```
Four minutes. Then carry on. ⏱️
K18 — the leave-in mask for clean, damp hair: work it in, wait four minutes, don't rinse. The 50 ml bottle is ₪259.

The winter step for hair that has seen colour or heat. Via Lashantel.

Disclosure: we may earn a commission at no extra cost to you. #ad #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=en#p-k18
```

---

## المنشور 04 — Mommycare: كريم البشرة الجافة والبرد

**الصورة:** `marketing/winter-edit/04-baby-dry-cream.png`

### العربية

```
خدود صغيرة، صباحات باردة. 🤍
كريم Mommycare للبشرة الجافة أو المعرّضة للبرد — بلا عطر وبلا زيوت معدنية حسب وصف المتجر، ومن عمر يوم واحد (0+). 50 مل بـ₪29.90.

لمسة الشتاء اليومية عبر Mommycare.
تنبيه: المتجر يعمل ببرنامج اشتراكات — تأكدي من نوع الطلب (مرة واحدة أم اشتراك) قبل الدفع.

إفصاح: قد نربح عمولة دون تكلفة إضافية عليك. #إعلان #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=ar#p-drycream
```

### העברית

```
לחיים קטנות, בוקרים קרים. 🤍
הקרם של Mommycare לעור יבש או לעור שנחשף לקור — בלי בישום ובלי שמנים מינרליים לפי תיאור החנות, מגיל לידה (0+). 50 מ״ל ב-29.90 ₪.

מגע החורף היומי דרך Mommycare.
שימו לב: החנות פועלת בתוכנית מנויים — כדאי לבדוק האם ההזמנה חד-פעמית או מנוי לפני התשלום.

גילוי נאות: אנחנו עשויים לקבל עמלה בלי תוספת מחיר לכם. #פרסומת #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=he#p-drycream
```

### English

```
For little cheeks on cold mornings. 🤍
Mommycare's cream for skin that is dry or exposed to cold — fragrance-free and without mineral oils, as the store describes. From birth (0+), 50 ml, ₪29.90.

A small winter touch via Mommycare.
Note: the store runs a subscription programme — check whether your order is one-time or a subscription before paying.

Disclosure: we may earn a commission at no extra cost to you. #ad #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=en#p-drycream
```

---

## المنشور 05 — Mommycare: زيت حمّام القطيفة

**الصورة:** `marketing/winter-edit/05-baby-bath-oil.png`

### العربية

```
حمّام المساء… على مهل. 🛁
زيت حمّام الأطفال بالقطيفة من Mommycare: 6 مل فقط في حوض الحمّام مع ملعقة القياس المرفقة، ثم شطف بالماء. من عمر يوم واحد حسب المتجر. بـ₪79.90.

عبر Mommycare.
تنبيه: المتجر يعمل ببرنامج اشتراكات — تأكدي من نوع الطلب قبل الدفع.

إفصاح: قد نربح عمولة دون تكلفة إضافية عليك. #إعلان #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=ar#p-bathoil
```

### העברית

```
זמן אמבט, לאט. 🛁
שמן אמבט קלנדולה לתינוק של Mommycare: 6 מ״ל בלבד באמבט עם כוסית המדידה המצורפת, ואחר כך שטיפה במים. מגיל לידה לפי החנות. ב-79.90 ₪.

דרך Mommycare.
שימו לב: החנות פועלת בתוכנית מנויים — כדאי לבדוק את סוג ההזמנה לפני התשלום.

גילוי נאות: אנחנו עשויים לקבל עמלה בלי תוספת מחיר לכם. #פרסומת #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=he#p-bathoil
```

### English

```
Bath time, slowed down. 🛁
Mommycare's calendula bath oil for babies: just 6 ml in the bath with the measuring cup included, then rinse with water. From birth according to the store. ₪79.90.

Via Mommycare.
Note: the store runs a subscription programme — check the order type before paying.

Disclosure: we may earn a commission at no extra cost to you. #ad #Routineena

https://rawcdn.githack.com/SD9905/routineena/8882c36f2ff83f2f7bc8f034e7f0df949740760d/site/index.html?lang=en#p-bathoil
```

---

## قواعد النشر والالتزام

- **الإفصاح:** كل كابشن يحتوي سطر إفصاح + هاشتاغ `#إعلان` / `#פרסומת` / `#ad`. لا تحذفه عند النسخ.
- **لا ادعاءات طبية:** لا تعد بأي نتيجة علاجية. المعلومات (بلا عطر، بلا زيوت معدنية، من عمر يوم، 4 دقائق بلا شطف، 6 مل لكل حمّام) منقولة كما وردت في صفحات المتاجر.
- **الأسعار:** مذكورة بتاريخ 28‏/12‏/2026 في الكابشنات والصور. إن تغيّر أي سعر قبل النشر، حدّث الكابشن (والصورة إن أمكن).
- **Mommycare:** برنامج اشتراكات؛ التنبيه مذكور في منشوري 04 و05.
- **الروابط:** كلها إلى متجر Routineena (ومنها إلى روابط العمولة). لا تستخدم روابط NAVA أو Alchymist قبل الموافقة على برنامجيهما.
- **الوسوم:** يمكن إضافة `#שגרתטיפוח` / `#טיפוחשיער` / `#אמאותינוק` / `#Routineena`. تجنّب المبالغة في الهاشتاغات.

## كيف أُعيد توليد الصور؟

```powershell
$env:PYTHONIOENCODING='utf-8'
$py='C:\Users\Sosod\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe'
& $py 'routineena\assets\source\build_winter_posts.py'   # يكتب HTML في marketing/winter-edit/src
# ثم شغّل Chrome headless لكل ملف:
# chrome --headless=new --disable-gpu --hide-scrollbars --window-size=1080,1350 --force-device-scale-factor=1 --virtual-time-budget=4500 --screenshot="OUT.png" "file:///.../src/01-winter-edit-roundup.html"
```

- الرسومات التوضيحية للمنشورات تأتي من `body_svg()` في `assets/source/build_store_page.py`؛ أما صور بطاقات الموقع فتأتي من `site/assets/products/` عبر `build_product_images.py`.
- الصور النهائية في `marketing/winter-edit/*.png`؛ الملفات المصدرية للصور في `marketing/winter-edit/src/*.html`.
- **هذه المسودّات لم تُنشر.** عند الموافقة على النصوص يمكن نشرها من صفحة فيسبوك (يدوياً أو بجدولة)؛ أخبرني لأبدأ بذلك.
