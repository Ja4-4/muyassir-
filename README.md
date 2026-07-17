<div align="center">

<img src="./public/assets/muyassir-logo.png" alt="شعار مُيسر" width="112" height="112" />

# مُيسر · Muyassir

**المساعد الذكي للتمويل الإسلامي — نظام أربعة وكلاء وفق معايير AAOIFI**

_AI assistant for Islamic financing — a four-agent engine aligned with AAOIFI standards_

<br/>

![React](https://img.shields.io/badge/React-18-0C2A33?logo=react&logoColor=F2906B)
![TypeScript](https://img.shields.io/badge/TypeScript-5-0C2A33?logo=typescript&logoColor=F2906B)
![Vite](https://img.shields.io/badge/Vite-5-0C2A33?logo=vite&logoColor=F2906B)
![Tailwind](https://img.shields.io/badge/Tailwind-3-0C2A33?logo=tailwindcss&logoColor=F2906B)
![Agents](https://img.shields.io/badge/الوكلاء-4_مراحل-F2906B)
![RTL](https://img.shields.io/badge/RTL-عربي_كامل-3DD68C)
![MVP](https://img.shields.io/badge/MVP-يعمل_بالكامل-3DD68C)

بنك الإنماء × أكاديمية طويق

</div>

---

<div dir="rtl">

## المحتوى
- [المشكلة](#المشكلة)
- [الحل](#الحل)
- [نطاق الـ MVP](#نطاق-الـ-mvp)
- [نظام الوكلاء الأربعة](#نظام-الوكلاء-الأربعة)
- [كيف يختار مُيسر العقد](#كيف-يختار-مُيسر-العقد)
- [أبرز الميزات](#أبرز-الميزات)
- [معايير التحكيم](#معايير-التحكيم)
- [التقنيات](#التقنيات)
- [التشغيل](#التشغيل)
- [وضع العرض](#وضع-العرض)

## المشكلة
اختيار العقد التمويلي الإسلامي المناسب (مرابحة / إجارة منتهية بالتمليك / تورّق) يتطلب خبرة شرعية ووقتاً، وقد يربك العميل وموظف الفرع، مع احتمال عدم التوافق مع الضوابط الشرعية.

## الحل
**مُيسر** يحلّل احتياج العميل بلغته الطبيعية (نصاً أو صوتاً)، ويقترح العقد الأنسب فوراً مع مخرجات متكاملة:

| المخرج | الوصف |
|---|---|
| العقد الأنسب | مرابحة · إجارة منتهية بالتمليك · تورّق — يتغيّر بتغيّر الغرض |
| المبرر الشرعي | مبرر موجز مع الاستشهاد بالمعيار من AAOIFI |
| درجة الملاءمة | نسبة ملاءمة العقد للحالة |
| جدول السداد | المبلغ · المدة · القسط · الإجمالي · نسبة الربح (محسوب رياضياً) |
| مسودة العقد | نموذج منسّق قابل للطباعة والتحميل مع تنويه الاعتماد |

## نطاق الـ MVP
مُيسر منتج أولي قابل للتطبيق (MVP) يعمل من طرف إلى طرف — ليس واجهة ثابتة (mockup):

| القدرة | الحالة |
|---|---|
| فهم الطلب بالعربية الطبيعية (نص/صوت) | ✅ يعمل |
| نظام الوكلاء الأربعة كامل المراحل | ✅ يعمل |
| اختيار عقد متمايز حسب الغرض مع مبرر شرعي ومعيار AAOIFI | ✅ يعمل |
| جدول سداد محسوب رياضياً ومسودة عقد قابلة للطباعة | ✅ يعمل |
| تاريخ الطلبات + لوحة تحكم + مقارنة العقود | ✅ يعمل |
| محرك محلي احتياطي يعمل بلا مفتاح API | ✅ يعمل |

**خارج نطاق الـ MVP حالياً** (خطوات التوسع): ربط بأنظمة البنك الأساسية، توثيق العميل (KYC)، اعتماد إلكتروني موقّع من الهيئة الشرعية، ولوحة تحكم للموظفين.

## نظام الوكلاء الأربعة

```mermaid
flowchart LR
    U["طلب العميل<br/>نص أو صوت"] --> C{"تصنيف النية"}
    C -->|تحية / سؤال عام| G["رد ترحيبي مباشر"]
    C -->|طلب تمويل| A1

    subgraph P ["خط أنابيب الوكلاء"]
      direction LR
      A1["١ · التحليل<br/>المبلغ · المدة · الغرض"] --> A2["٢ · الاسترجاع الشرعي<br/>ترشيح من قاعدة AAOIFI"]
      A2 --> A3["٣ · الاختيار<br/>العقد الأنسب + المبرر"]
      A3 --> A4["٤ · الصياغة<br/>المسودة + جدول السداد"]
    end

    A4 --> R["النتيجة الكاملة"]
```

كل المراحل مفصولة في `src/services/agents/`، ونداءات النموذج معزولة في دالة واحدة، ما يجعل استبدال المزوّد أو نقله خلف backend أمراً مباشراً. عند غياب المفتاح يعمل مُيسر بمحرك محلي كامل فيبقى العرض سليماً بلا انقطاع.

## كيف يختار مُيسر العقد
الاختيار يتبع المنطق الشرعي لا العشوائية، ويتمايز فعلياً حسب الغرض:

| الغرض | العقد المختار | المعيار |
|---|---|---|
| تملّك أصل مادي (سيارة، معدّة) | **مرابحة** | المعيار الشرعي (8) |
| عقار يُملّك تدريجياً | **إجارة منتهية بالتمليك** | المعيار الشرعي (9) |
| حاجة سيولة أو تمويل شخصي | **تورّق** | المعيار الشرعي (30) |

## أبرز الميزات
- تصنيف النية قبل تشغيل الوكلاء (تحية/سؤال ← رد مباشر، طلب تمويل ← وكلاء).
- مؤشر تقدّم يعرض المراحل الأربع بالتسلسل الفعلي أثناء المعالجة.
- بطاقات نتيجة تفاعلية، وزر عرض العقود البديلة مع سبب تفضيل الأنسب دون تغيير التوصية.
- مسودة عقد منسّقة قابلة للطباعة والتحميل.
- وضع صوتي عربي (ar-SA) مع موجات صوت حيّة على Canvas وحالات: استماع · تفكير · تحدث.
- تاريخ الطلبات، لوحة تحكم بإحصائيات ورسم بياني، ومقارنة العقود الثلاثة.
- هوية بنك الإنماء الداكنة، RTL كامل، وانتقالات سلسة وحالات تحميل وفراغ وخطأ أنيقة.

## معايير التحكيم

| المعيار | الوزن | كيف يحقّقه مُيسر |
|---|:---:|---|
| الأثر وملاءمة الحل | 25% | يختصر اختيار العقد الشرعي من ساعات إلى ثوانٍ ويقلّل مخاطر عدم التوافق والعبء على الفرع |
| الحل التقني | 20% | نظام وكلاء متعدّد، سقوط آمن لمحرك محلي، كود TypeScript آمن الأنواع |
| الابتكار | 25% | تفكيك القرار الشرعي إلى أربعة وكلاء مقيّدين بقاعدة معرفة AAOIFI + وضع صوتي عربي كامل |
| الاستدامة وقابلية التوسع | 15% | إضافة عقد جديد = إدخال واحد في قاعدة المعرفة؛ النداءات معزولة وقابلة للنقل خلف backend |
| تجربة المستخدم | 10% | هوية الإنماء الداكنة، RTL كامل، انتقالات سلسة، حالات أنيقة |
| وضوح العرض | 5% | وضع عرض بضغطة واحدة، بيانات أولية جاهزة، ولوحة تحكم تُظهر الأثر |

## التقنيات
`React 18` · `TypeScript` · `Vite` · `Tailwind CSS` · `framer-motion` · `react-router-dom` · `lucide-react` · `Web Speech API (ar-SA)` · `Web Audio API`

## التشغيل
```bash
npm install
npm run dev
```
ثم افتح: `http://localhost:5173`

> **لتجربة مُيسر لا تحتاج أي مفتاح API** — التطبيق يعمل بمحرك محلي كامل جاهز للعرض. المفتاح اختياري لتفعيل النموذج اللغوي الحقيقي فقط.

## وضع العرض
- زر **وضع العرض** في الشاشة الرئيسية يشغّل سيناريو كاملاً بضغطة واحدة.
- زر **تشغيل العرض التوضيحي** داخل شاشة مُيسر.
- بيانات أولية جاهزة تملأ تاريخ الطلبات ولوحة التحكم فوراً.

## تفعيل النموذج اللغوي الحقيقي (اختياري)
1. انسخ `.env.example` إلى `.env.local` وضع مفتاحك في `VITE_AI_API_KEY`.
2. أبقِ `USE_REAL_AI = true` في `src/constants/config.ts`.
3. أعد تشغيل `npm run dev` — يمرّر خادم التطوير النداءات عبر proxy لتجاوز قيود CORS.

> `.env.local` مستثنى من git ولا يُرفع. عند غياب المفتاح يسقط مُيسر تلقائياً للمحرك المحلي فلا ينكسر العرض.

</div>

---

<div align="center">

### English Summary

</div>

**Muyassir** is a high-fidelity prototype of the Alinma Bank app with an embedded assistant that recommends the most suitable Islamic contract (Murabaha / Ijara Muntahia Bittamleek / Tawarruq) in line with **AAOIFI** standards.

An intent classifier gates a four-agent pipeline: **Analyzer** → **Shariah Retrieval** (strictly from an AAOIFI knowledge base) → **Selection** (contract + justification + suitability) → **Drafting** (draft + repayment schedule). Every model call is isolated in one function, with an automatic fallback to a full local engine so the demo never breaks.

It is a working end-to-end **MVP** (not a static mockup): natural-language understanding, the full agent pipeline, differentiated contract selection, a computed repayment schedule, a printable draft, request history, dashboard, and comparison — all functional.

Contract logic: physical asset → Murabaha · gradually-owned real estate → Ijara · liquidity/personal need → Tawarruq.

**Stack:** React 18, TypeScript, Vite, Tailwind CSS, framer-motion, lucide-react, Web Speech API (ar-SA), Web Audio API.

```bash
npm install && npm run dev   # http://localhost:5173
```

> No API key is required to try Muyassir — it runs on a complete local engine. A key only enables the real language model.

<div align="center">
<sub>بنك الإنماء × أكاديمية طويق</sub>
</div>
