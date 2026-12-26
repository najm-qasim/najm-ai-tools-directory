# NAJM | دليل أدوات الذكاء الاصطناعي بالعربية

دليل عربي بسيط وسريع لأدوات ونماذج الذكاء الاصطناعي، مصنّفة حسب هدفك، من مشروع **NAJM | نجم** لخدمة صناع المحتوى العرب.

> 🌐 **جرّب الموقع الحي الآن:** [https://najm-qasim.github.io/najm-ai-tools-directory/](https://najm-qasim.github.io/najm-ai-tools-directory/)
>
> 🌐 **Try the live site:** [https://najm-qasim.github.io/najm-ai-tools-directory/](https://najm-qasim.github.io/najm-ai-tools-directory/)

> ⚠️ تختلف إمكانيات الأدوات وخططها المجانية والمدفوعة، وليست جميعها تولّد المشاهد بالطريقة نفسها. تحقق دائماً من حدود الخطة المجانية في موقع الأداة قبل الاعتماد عليها.

## ما المشروع؟

صفحة ويب واحدة عربية بالكامل (RTL، من اليمين لليسار) تجمع **29 أداة ونموذجاً**:

- 🎥 **توليد فيديو ومشاهد** (12 أداة): Runway وGoogle Veo وKling AI وLuma AI وPika وAdobe Firefly وHailuo AI وPixVerse وVidu AI وDreamina وHiggsfield AI وLTX Studio.
- 👤 **شخصيات ونصوص** (8 أدوات): HeyGen وSynthesia وFliki وPictory وLumen5 وColossyan وInVideo AI وD-ID.
- 🤖 **نماذج محادثة** (9 نماذج): ChatGPT وClaude وGemini وGrok وMuse وDots (أمريكية)، وDeepSeek وQwen وKimi (صينية).

## المزايا

- بحث فوري باسم الأداة أو الهدف.
- تصفية حسب النوع: الكل / توليد فيديو ومشاهد / شخصيات ونصوص / نماذج محادثة.
- وصف عربي مختصر لكل أداة ورابط مباشر لتجربتها.
- تصميم متجاوب يعمل على الجوال والحاسوب، بهوية NAJM الفحمية `#171717` والذهبية `#F5C542`.
- ملف واحد `index.html` بلا مكتبات خارجية، يعمل عند فتحه مباشرة وينشر على GitHub Pages كما هو.

## التشغيل محلياً

افتح `index.html` في المتصفح مباشرة، أو شغّل خادماً محلياً بسيطاً:

```bash
python3 -m http.server 8000
# ثم افتح http://localhost:8000
```

## إضافة أداة جديدة

البيانات موجودة في مكانين متطابقين:

1. `data/tools.json` — النسخة المنظمة للمراجعة والمساهمة.
2. مصفوفة `T` داخل `index.html` — النسخة التي يقرأها الموقع فعلياً (مضمنة حتى يعمل الملف عند فتحه مباشرة دون خادم).

لإضافة أداة: أضف عنصراً جديداً في المكانين بنفس الشكل:

```json
{"name": "Tool Name", "name_ar": "الاسم بالعربية", "category": "video", "description_ar": "وصف عربي مختصر وصادق", "url": "https://example.com"}
```

`category` إما `video` (توليد فيديو ومشاهد) أو `avatar` (شخصيات ونصوص) أو `chat` (نماذج محادثة).

## خارطة الطريق

- [ ] إضافة أدوات جديدة مع كل فيديو جديد في قناة NAJM.
- [ ] تصنيفات إضافية: صور، صوت، دراسة، إنتاجية.
- [ ] صفحة تفاصيل لكل أداة مع حدود الخطة المجانية الموثقة وتاريخ التحقق.
- [ ] مقارنة بين أداتين حسب الهدف.

## تابع NAJM

- Instagram (إنستجرام): [@n.aj.m2](https://www.instagram.com/n.aj.m2/)
- Telegram (تيليجرام): [t.me/nagm177ab](https://t.me/nagm177ab) — الروابط والملفات والأدوات الجديدة هناك.

## الرخصة

MIT — انظر [LICENSE](LICENSE).

---

# NAJM | Arabic AI Tools Directory

A simple, fast Arabic directory of AI tools and models, organized by goal — a **NAJM** project serving Arabic content creators.

> ⚠️ Tool capabilities and free/paid plans differ, and not all tools generate scenes the same way. Always check the free-plan limits on the tool's own site.

## What is it?

A single Arabic RTL web page listing **29 AI tools and models**:

- 🎥 **Video & scene generation** (12): Runway, Google Veo, Kling AI, Luma AI, Pika, Adobe Firefly, Hailuo AI, PixVerse, Vidu AI, Dreamina, Higgsfield AI, LTX Studio.
- 👤 **Avatars & text-to-video** (8): HeyGen, Synthesia, Fliki, Pictory, Lumen5, Colossyan, InVideo AI, D-ID.
- 🤖 **Chat models** (9): ChatGPT, Claude, Gemini, Grok, Muse, Dots (US); DeepSeek, Qwen, Kimi (China).

## Features

- Instant search by tool name or goal.
- Filter by type: All / Video & scenes / Avatars & text / Chat models.
- Short Arabic description and a direct link for every tool.
- Responsive design in the NAJM charcoal `#171717` and gold `#F5C542` identity.
- One self-contained `index.html`, no external libraries; works opened directly and on GitHub Pages.

## Run locally

Open `index.html` in your browser, or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Add a tool

Data lives in two matching places: `data/tools.json` (structured, for review/contribution) and the `T` array inside `index.html` (what the site actually reads, embedded so the file works without a server). Add the same entry to both; `category` is `video`, `avatar`, or `chat`.

## Roadmap

- [ ] New tools with every new NAJM video.
- [ ] More categories: images, audio, study, productivity.
- [ ] A details page per tool with verified free-plan limits and check date.
- [ ] Side-by-side comparison by goal.

## Follow NAJM

- Instagram: [@n.aj.m2](https://www.instagram.com/n.aj.m2/)
- Telegram: [t.me/nagm177ab](https://t.me/nagm177ab)

## License

MIT — see [LICENSE](LICENSE).
