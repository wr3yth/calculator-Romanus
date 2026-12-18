# Calculator Romanus · CALCULATOR ROMANVS

> A Roman-native calculator. Not a decimal calculator wearing Roman numerals —
> a working reconstruction of how Rome actually reckoned.

**Live:** https://coughy.net/toolbox/calculator_romanvs

---

## What this is

Calculator Romanus is a single-file, all-in-one tool that operates **inside the
Roman mathematical worldview**, not on top of it. It does not translate Roman
numerals into decimal and back. It reckons the way a Roman clerk, builder,
merchant, or surveyor would have reckoned:

- **On a counting board**, not in a line of symbols. The abacus is the working
  instrument; the numeral is only the record.
- **With no zero** — because zero is not a number in the Roman world. An empty
  board is "nothing placed," not "0."
- **With no negative numbers** — subtraction that would go below nothing is
  refused, and the refusal is explained.
- **In twelfths** — the *as* divided into twelve *unciae*, each with its own
  name: uncia, sextans, quadrans, triens, quincunx, semis, septunx, bes,
  dodrans, dextans, deunx.
- **With Columella's practical formulas** — not modern π. A circle is
  `D × D × 11 ÷ 14`. A semicircle is `base × depth × 11 ÷ 14`. These are the
  rules a Roman surveyor actually used, from *De Re Rustica*.
- **With vinculum notation** — the overline that multiplies by 1000, so
  `_V` is 5,000 and `_M` is 1,000,000.
- **In iugera and scripula** — Roman land area, not square metres. One
  *iugerum* = 28,800 square Roman feet = 240 × 120 pedes.

## What this is not

This is a **historically informed reconstruction for learning**, not a surviving
ancient device. The Roman world was diverse and changed over centuries; Greek
theoretical geometry, Roman practical reckoning, and local measurement
traditions overlapped. The numeral keypad is a modern convenience for checking
written results — Romans commonly reckoned with counters, fingers, and
memorised tables.

The tool says this about itself, in a "Nota bene" box near the top, because
an honest reconstruction declares its own limits.

## Why it exists

Most "Roman calculators" are decimal calculators with Roman numerals pasted on.
They assume the modern contract — place value, zero, negative numbers, decimal
fractions — and merely change the symbols. That hides the interesting question.

The interesting question is: **what changes when the contract changes?**

The Roman world had a different contract. It had no zero. It had no negatives.
It had no decimal point. It multiplied by repeated addition on a board, not by
a memorised table. It measured a circle with 11/14, not π. It taught a child by
drawing a figure and working on the figure, not by writing a formula line by
line.

Those are not "primitive" versions of our mathematics. They are a different
mathematics — one path the human mind took, not the only path. Calculator
Romanus is a specimen of that path, built so that a stranger with no context
can open it, understand what world they are in, what that world assumes, and
what it cannot do.

The "what it cannot do" part is the most important. That is where the contract
shows.

## Features

| Section | What it does |
|---|---|
| **I · Tabula** | The board. Type a Roman numeral, use the numeral pad (including vinculum `_V`, `_M`), see the current number. |
| **II · Abacus** | A working clickable counting board. Four columns (I, X, C, M). Click to place a counter, click again to remove. Read the board into a Roman numeral. |
| **III · Operationes** | Add, subtract, multiply, divide — each explained in Roman terms. Addition combines and simplifies. Subtraction cancels matching symbols. Multiplication is repeated addition. Division is repeated subtraction, with a remainder. Negative results are refused. |
| **IV · Fractiones** | The twelve duodecimal fractions of the *as*, each with its Latin name and hover explanation. |
| **V · Agrimensura** | Rectangle, right triangle, circle, semicircle, trapezium, and solid volume (block, cylinder) — using Columella's rules, with results in iugera and scripula. Plus a live square-pedes → iugera/heredia converter. |
| **VI · Mensurae** | Glossary of Roman measures: pes, passus, actus, iugerum, heredium, uncia, scripulum, modius. |
| **VII · Schola** | Eight lessons on Roman reckoning, finger-counting, worked examples, field geometry, and what this instrument is and is not. Plus the scholarly sources. |

Every control has a hover explanation. The tool is designed to explain itself
without assuming the reader is inside its world.

## Sources

- J. Hilton Turner, "Roman Elementary Mathematics," *Classical Journal* 47 (1951) — finger reckoning, counting boards, arithmetic teaching.
- MacTutor, "The Teaching of Mathematics in Ancient Rome."
- Newcastle University research on the *Corpus Agrimensorum Romanorum* and Roman surveyors.
- Oxford Classical Dictionary, "Abacus."
- NYU Institute for the Study of the Ancient World, "Measuring the World."
- Columella, *De Re Rustica* — the field formulas.

## How to run

It is a single HTML file. Open it in a browser. No build step, no dependencies,
no network calls. The fonts are loaded from Google Fonts; everything else is
inline.

## License

Free to use, study, and adapt. If you build another specimen in this family —
a Babylonian reckoner, an Egyptian unit-fraction calculator, a Vedic
place-value tool — link it back, so the collection can grow.

## Author

Made by [Ali Ghorbani](https://coughy.net/me).

Part of the [Coughy toolbox](https://coughy.net/toolbox).

---

# README — فارسی

# Calculator Romanus · ماشین‌حساب رومی

> یک ماشین‌حساب بومی رومی. نه یک ماشین‌حساب ده‌دهی که لباس numeral رومی پوشیده باشد —
> بازسازیِ کارکردیِ شیوه‌ای که روم واقعاً با آن محاسبه می‌کرد.

**نسخهٔ زنده:** https://coughy.net/toolbox/calculator_romanvs

---

## این چیست

Calculator Romanus یک ابزار تک‌فایلی و همه‌کاره است که **درون جهان‌بینی ریاضیاتی روم**
کار می‌کند، نه روی آن. numeral رومی را به ده‌دهی ترجمه نمی‌کند و برنمی‌گرداند.
به همان شیوه‌ای محاسبه می‌کند که یک منشی، معمار، بازرگان یا نقشه‌بردار رومی
محاسبه می‌کرد:

- **روی تختهٔ شمارش**، نه در یک خط نماد. اباکوس ابزار کار است؛ numeral فقط ثبت نتیجه.
- **بدون صفر** — چون صفر در جهان روم عدد نیست. تختهٔ خالی «چیزی گذاشته نشده»،
  نه «۰».
- **بدون اعداد منفی** — تفریقی که به کمتر از هیچ برسد رد می‌شود، و دلیلش توضیح
  داده می‌شود.
- **با کسرهای دوازده‌تایی** — *as* به دوازده *uncia* تقسیم می‌شد، هر یک با نامی:
  uncia، sextans، quadrans، triens، quincunx، semis، septunx، bes، dodrans،
  dextans، deunx.
- **با فرمول‌های عملی کولوملا** — نه π مدرن. دایره `D × D × 11 ÷ 14` است. نیم‌دایره
  `قاعده × عمق × 11 ÷ 14`. این‌ها قواعدی هستند که نقشه‌بردار رومی واقعاً به کار
  می‌برد، از *De Re Rustica*.
- **با نماد vinculum** — خط بالای numeral که در ۱۰۰۰ ضرب می‌کند، پس `_V` می‌شود
  ۵٬۰۰۰ و `_M` می‌شود ۱٬۰۰۰٬۰۰۰.
- **با iugerum و scripulum** — واحد سطح رومی، نه متر مربع. یک *iugerum* =
  ۲۸٬۸۰۰ پا مربع رومی = ۲۴۰ × ۱۲۰ pedes.

## این چه چیزی نیست

این یک **بازسازی آگاهانه از نظر تاریخی برای یادگیری** است، نه یک دستگاه بازماندهٔ
باستانی. جهان روم متنوع بود و در طول قرن‌ها تغییر کرد؛ هندسهٔ نظری یونانی، محاسبهٔ
عملی رومی، و سنت‌های محلی اندازه‌گیری با هم همپوشانی داشتند. صفحه‌کلید numeral یک
راحتی مدرن برای بررسی نتایج نوشتاری است — رومی‌ها معمولاً با سنگ‌ریزه، انگشت، و
جدول‌های حفظی محاسبه می‌کردند.

ابزار این را دربارهٔ خودش، در یک کادر «Nota bene» نزدیک بالای صفحه، می‌گوید — چون
یک بازسازی صادق محدودیت‌های خودش را اعلام می‌کند.

## چرا وجود دارد

بیشتر «ماشین‌حساب‌های رومی» ماشین‌حساب ده‌دهی‌اند با numeral رومی چسبانده‌شده. آن‌ها
قرارداد مدرن را فرض می‌کنند — ارزش مکانی، صفر، اعداد منفی، کسرهای ده‌دهی — و فقط
نمادها را عوض می‌کنند. این پرسش جالب را پنهان می‌کند.

پرسش جالب این است: **وقتی قرارداد عوض می‌شود، چه چیزی عوض می‌شود؟**

جهان روم قرارداد دیگری داشت. صفر نداشت. منفی نداشت. ممیز نداشت. ضرب را با جمع
مکرر روی تخته انجام می‌داد، نه با جدول حفظی. دایره را با ۱۱/۱۴ اندازه می‌گرفت، نه
با π. به کودک با کشیدن شکل و کار روی شکل یاد می‌داد، نه با نوشتن فرمول خط به خط.

این‌ها نسخه‌های «ابتدایی» ریاضیات ما نیستند. یک ریاضیات متفاوت‌اند — یک مسیر که ذهن
انسان پیمود، نه تنها مسیر. Calculator Romanus نمونه‌ای از آن مسیر است، ساخته‌شده
تا غریبه‌ای بدون هیچ زمینه‌ای بتواند بازش کند، بفهمد در چه جهانی است، آن جهان چه
فرض می‌کند، و چه کاری نمی‌تواند بکند.

بخش «چه کاری نمی‌تواند بکند» مهم‌ترین بخش است. آنجاست که قرارداد خودش را نشان
می‌دهد.

## ویژگی‌ها

| بخش | کار |
|---|---|
| **I · Tabula** | تخته. numeral رومی تایپ کنید، از صفحه‌کلید numeral (شامل vinculum `_V`، `_M`) استفاده کنید، عدد جاری را ببینید. |
| **II · Abacus** | یک تختهٔ شمارش کلیک‌پذیر کارآمد. چهار ستون (I، X، C، M). کلیک کنید تا سنگ‌ریزه بگذارید، دوباره کلیک کنید تا بردارید. تخته را به numeral رومی بخوانید. |
| **III · Operationes** | جمع، تفریق، ضرب، تقسیم — هر یک به زبان رومی توضیح داده شده. جمع ترکیب و ساده‌سازی می‌کند. تفریق نمادهای مشترک را حذف می‌کند. ضرب جمع مکرر است. تقسیم تفریق مکرر است، با باقی‌مانده. نتیجهٔ منفی رد می‌شود. |
| **IV · Fractiones** | دوازده کسر دوازده‌تایی *as*، هر یک با نام لاتین و توضیح با هاور. |
| **V · Agrimensura** | مستطیل، مثلث قائم‌الزاویه، دایره، نیم‌دایره، ذوزنقه، و حجم جسم (مکعب مستطیل، استوانه) — با قواعد کولوملا، با نتیجه به iugerum و scripulum. به‌علاوهٔ مبدل زندهٔ pedes مربع → iugerum/heredium. |
| **VI · Mensurae** | واژه‌نامهٔ اندازه‌های رومی: pes، passus، actus، iugerum، heredium، uncia، scripulum، modius. |
| **VII · Schola** | هشت درس دربارهٔ محاسبهٔ رومی، شمارش با انگشت، مثال‌های حل‌شده، هندسهٔ میدانی، و اینکه این ابزار چیست و چه چیزی نیست. به‌علاوهٔ منابع پژوهشی. |

هر کنترل یک توضیح با هاور دارد. ابزار طوری طراحی شده که خودش را توضیح دهد، بدون
اینکه فرض کند خواننده درون جهان آن است.

## منابع

- J. Hilton Turner، «Roman Elementary Mathematics»، *Classical Journal* ۴۷ (۱۹۵۱) —
  شمارش با انگشت، تخته‌های شمارش، آموزش حساب.
- MacTutor، «The Teaching of Mathematics in Ancient Rome».
- پژوهش دانشگاه نیوکاسل روی *Corpus Agrimensorum Romanorum* و نقشه‌برداران رومی.
- Oxford Classical Dictionary، «Abacus».
- NYU Institute for the Study of the Ancient World، «Measuring the World».
- کولوملا، *De Re Rustica* — فرمول‌های میدانی.

## اجرا

یک فایل HTML است. در مرورگر بازش کنید. بدون مرحلهٔ ساخت، بدون وابستگی، بدون
فراخوانی شبکه. فونت‌ها از Google Fonts بارگذاری می‌شوند؛ بقیه درون‌خطی است.

## مجوز

آزاد برای استفاده، مطالعه، و اقتباس. اگر نمونهٔ دیگری در این خانواده ساختید —
محاسبه‌گر بابلی، ماشین‌حساب کسر واحد مصری، ابزار ارزش مکانی ودایی — به اینجا لینک
بدهید تا مجموعه رشد کند.

## نویسنده

ساختهٔ [علی قربانی](https://coughy.net/me).

بخشی از [جعبه‌ابزار Coughy](https://coughy.net/toolbox).

---

# README — Latina

# Calculator Romanus · CALCULATOR ROMANVS

> Calculator Romanus nativus. Non calculator decimalis qui numeros Romanos
> induit — sed reconstructio operativa eius modi quo Roma vere computabat.

**Vivus:** https://coughy.net/toolbox/calculator_romanvs

---

## Quid sit

Calculator Romanus est instrumentum unius fasciculi, omnibus numeris absolutum,
quod **intra mundi visionem mathematicam Romanam** operatur, non supra eam.
Numeros Romanos in decimales non vertit et retro. Eo modo computat quo scriba,
architectus, mercator, vel agrimensor Romanus computabat:

- **In tabula calculorum**, non in linea symbolorum. Abacus est instrumentum
  operis; numerus Romanus est tantum memoria.
- **Sine zero** — quia zero numerus non est in mundo Romano. Tabula vacua est
  "nihil positum," non "0."
- **Sine numeris negativis** — subtractio quae infra nihil cadit recusatur, et
  recusatio explicatur.
- **In duodecimis** — *as* in duodecim *uncias* dividebatur, quae singulae nomen
  suum habebant: uncia, sextans, quadrans, triens, quincunx, semis, septunx,
  bes, dodrans, dextans, deunx.
- **Formulis Columellae** — non π moderno. Circulus est `D × D × 11 ÷ 14`.
  Semicirculus est `basis × altitudo × 11 ÷ 14`. Hae sunt regulate quibus
  agrimensor Romanus vere utebatur, ex *De Re Rustica*.
- **Notatione vinculi** — linea super numerum quae per 1000 multiplicat, ita
  `_V` est 5,000 et `_M` est 1,000,000.
- **Iugeribus et scripulis** — mensura areae Romana, non metra quadrata. Unum
  *iugerum* = 28,800 pedes quadrati Romani = 240 × 120 pedes.

## Quid non sit

Haec est **reconstructio historice informata ad discendum**, non instrumentum
antiquum superstitiosum. Mundus Romanus diversus erat et per saecula mutabatur;
geometria theorica Graeca, computatio practica Romana, et traditiones locales
mensurae inter se convergebant. Claviatura numerorum commoditas moderna est ad
eventus scriptos inspiciendos — Romani plerumque calculis, digitis, et tabulis
memoratis computabant.

Instrumentum hoc de se ipso dicit, in capsa "Nota bene" prope summam paginae,
quia reconstructio honesta fines suos declarat.

## Cur sit

Plerique "calculatores Romani" calculatores decimales sunt quibus numeri Romani
affixi sunt. Illi pactum modernum praesumunt — locum, zerum, numeros negativos,
fractiones decimales — et tantum symbola mutant. Hoc quaestionem iucundam celat.

Quaestio iucunda est: **quid mutatur cum pactum mutatur?**

Mundus Romanus aliud pactum habebat. Zerum non habebat. Negativos non habebat.
Punctum decimale non habebat. Multiplicabat additione repetita in tabula, non
tabula memorata. Circulum 11/14 metiebatur, non π. Puerum docebat figuram
ducendo et in figura operando, non formulam lineatim scribendo.

Haec non sunt versiones "primitivae" matheseos nostrae. Alia mathesis sunt —
una via quam mens humana ingressa est, non sola via. Calculator Romanus
specimen est illius viae, ita constructum ut extraneus sine ullo contextu
aperire possit, intellegat in quo mundo sit, quid ille mundus praesumat, et
quid facere non possit.

Pars "quid facere non possit" maxima est. Ibi pactum se ostendit.

## Notae

| Pars | Quid facit |
|---|---|
| **I · Tabula** | Tabula. Numerum Romanum scribe, claviatura numerorum utere (incluso vinculo `_V`, `_M`), numerum praesentem vide. |
| **II · Abacus** | Tabula calculorum clicabilis et operans. Quattuor columnae (I, X, C, M). Clic ut calculum ponas, iterum clic ut tollas. Tabulam in numerum Romanum lege. |
| **III · Operationes** | Adde, deme, multiplica, divide — quodque verbis Romanis explicatum. Additio componit et simplificat. Subtractio symbola communia delet. Multiplicatio est additio repetita. Divisio est subtractio repetita, cum residuo. Eventus negativus recusatur. |
| **IV · Fractiones** | Duodecim fractiones duodecimae partis *as*, quaeque nomine Latino et explanatione in suspensione. |
| **V · Agrimensura** | Rectangulum, triangulum rectum, circulus, semicirculus, trapezium, et solidum (cubus, cylindrus) — regulis Columellae, eventu in iugeribus et scripulis. Et conversio viva pedum quadratorum → iugerum/heredium. |
| **VI · Mensurae** | Glossarium mensurarum Romanarum: pes, passus, actus, iugerum, heredium, uncia, scripulum, modius. |
| **VII · Schola** | Octo lectiones de computatione Romana, digitis numerando, exemplis solutis, geometria agresti, et quid hoc instrumentum sit et non sit. Et fontes eruditi. |

Omnis moderamen explanationem in suspensione habet. Instrumentum ita
constructum est ut se ipsum explicet, sine praesumptione lectorem intra mundum
eius esse.

## Fontes

- J. Hilton Turner, "Roman Elementary Mathematics," *Classical Journal* 47
  (1951) — digitis numerare, tabulae calculorum, doctrina arithmetica.
- MacTutor, "The Teaching of Mathematics in Ancient Rome."
- Investigatio Universitatis Novocastrensis de *Corpus Agrimensorum Romanorum*
  et agrimensoribus Romanis.
- Oxford Classical Dictionary, "Abacus."
- NYU Institute for the Study of the Ancient World, "Measuring the World."
- Columella, *De Re Rustica* — regulate agrestes.

## Quomodo currendum

Fasciculus HTML unus est. Aperi in navigatro. Nulla gradus constructionis,
nullae dependentiae, nullae petitiones retis. Fontes ex Google Fonts onerantur;
cetera in linea sunt.

## Licentia

Liber ad utendum, studendum, adaptandum. Si aliud specimen in hac familia
construxeris — calculator Babylonius, calculator fractionum unitariarum
Aegyptius, instrumentum loci Vedicum — huc revoca, ut collectio crescat.

## Auctor

Factus ab [Ali Ghorbani](https://coughy.net/me).

Pars [Coughy toolbox](https://coughy.net/toolbox).
