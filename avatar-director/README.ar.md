# Avatar Director: شخصيات أفاتار بالذكاء الاصطناعي تبدو كأشخاص حقيقيين، لأي مجال. مجانًا.

[Português](README.md) | [English](README.en.md) | [中文](README.zh.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [العربية](README.ar.md)

أنت تحدد المجال والجمهور والنبرة. يعيد إليك Avatar Director بطاقة هوية الأفاتار وكل الأوامر النصية (prompts)، من الوجه إلى لقطة الفيديو، مع أقفال تمنع الوجه من التغيّر والبشرة من أن تبدو بلاستيكية. ويفحص كل لقطة قبل أن تنشرها.

**مجاني. يعمل مع المولّد الذي تستخدمه بالفعل. بلا مفتاح API.**

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```

---

### الأفاتار الذي يبدو "تقريبًا" حقيقيًا

تولّد وجهًا جميلًا. في الصورة الثانية يصبح شخصًا آخر. في الفيديو تنتقل الشامة إلى الجهة الأخرى، ويتغيّر لون الكوب، ويظهر إصبع سادس، ويظهر الهاتف الذي يصوّر داخل الإطار، وللبشرة لمعة الفلتر التي تفضح الآلة من الثانية الأولى. ثم تضيف "ultra realistic, 8K, hyperdetailed" إلى الأمر فيزداد الأمر سوءًا.

المشكلة ليست في الأداة، بل في غياب المنهج: لم يثبّت أحد الهوية، ولم يُزل أحد ما هو مصطنع، ولم يفحص أحد اللقطة إطارًا بإطار.

**Avatar Director** هو الـ mind-clone المسمّى *Ultrarealistic Avatar Director* في صورة squad. يقدّم منهجًا مغلقًا من الموجز حتى اللقطة المعتمدة، وكل قاعدة فيه وُلدت من عيب حقيقي ظهر أثناء الإنتاج.

### لمن هو

- **صنّاع المحتوى والعلامات التجارية** الذين يريدون وجهًا ثابتًا لـ Reels وTikTok وShorts دون الظهور أمام الكاميرا.
- **مديرو وسائل التواصل والوكالات** الذين يصنعون أفاتارات لعملاء في مجالات مختلفة (اللياقة، المال، الصحة، العقارات، التعليم، التجميل).
- **صنّاع الدورات والتجارة الإلكترونية** الذين يحتاجون محتوى UGC بالوجه نفسه في عشرات المشاهد.
- **من يولّد الصور والفيديو بالذكاء الاصطناعي** وتعب من تغيّر الوجه بين لقطة وأخرى.

**ليس لمن** يريد كتابة السيناريو أو النصوص التسويقية أو مونتاج الفيديو أو استنساخ الصوت أو وجه شخص حقيقي دون إذن. يتولى Avatar Director الجانب البصري والهوية.

### ماذا تحصل عليه

- **بطاقة هوية** للأفاتار مملوءة لمجالك: العمر، الملامح العامة، البشرة، العينان، الشعر، العلامات المميزة والإكسسوارات موصوفة بحسب جهة الإطار، ما لا يتغيّر أبدًا، وقفل الألوان. تتحول إلى كتلة بالإنجليزية تدخل كما هي في كل أمر.
- **أمر الوجه الأساسي،** مع قائمة ما يجب إزالته (الفلتر، HDR، التشويش الخلفي، إضاءة الاستوديو) وقاعدة اختيار المرجع الرسمي.
- **لوحة مرجعية من 3 أجزاء** على رمادي #808080: لقطة قريبة كبيرة بزاوية 3/4، الجسم كاملًا من الأمام، الجسم كاملًا من الخلف. وليست 24 جزءًا، فذلك يجعل الوجه يتغيّر.
- **لقطة ثابتة للمشهد في 4 كتل** (الهوية، المشهد، الواقعية، الختام)، بمظهر الهاتف، وإضاءة مصدرها ظاهر في المشهد، ومساحة فارغة في الأعلى للنص.
- **الإطار الختامي** لطريقة البداية والنهاية: عينان مفتوحتان، علامات واضحة، أشياء في مكانها.
- **أمر لقطة الفيديو،** صامتة أو ناطقة: الكلام من الإطار الأول، بلا أصوات خلفية، بلا موسيقى، مع قاعدة القص قبل العيب ومعالجة الصوت.
- **سلسلة تغيير الملابس:** الوجه نفسه في عدة إطلالات، تغيير واحد في كل مرة.
- **فحص QC في 6 إطارات مفتاحية:** العينان، العلامات، الأصابع، الأشياء، الفم، والتأطير، مع حكم APPROVED أو APPROVED WITH CUT أو REDO.
- **مثالان كاملان** (مدرب شخصي ومالية شخصية) لترى النتيجة قبل أن تبدأ.
- **الـ mind-clone كاملًا** (5 طبقات DNA)، لمستخدمي Nirvana-OS الذين يريدونه في مكتبتهم.

### قبل وبعد

| المشكلة | بلا منهج | مع Avatar Director |
|---|---|---|
| الوجه يتغيّر بين الصور | وصف الوجه نصًا في كل أمر | مرجع واحد مرفق + كتلة هوية ثابتة |
| بشرة بلاستيكية | تكديس "ultra realistic, 8K" | إزالة الفلتر وHDR والتشويش وإضاءة الاستوديو؛ طلب المسام وضجيج الهاتف |
| الشامة أو القرط يغيّر جهته | "شامة على الخد الأيسر" | السمة موصوفة بحسب جهة الإطار |
| شيء يتغيّر في الفيديو | الأفاتار يمسك ويشرب ويضع | شيء ثابت في اليد، مُعلن ثابتًا في الأمر |
| الهاتف يظهر في الإطار | "مصوّر بالهاتف" | البداية بـ "in a silent candid moment" |
| اكتشاف العيب بعد النشر | مشاهدة الفيديو مرة واحدة | فحص 6 إطارات مفتاحية والقص قبل العيب |

### الدليل: ما تتحقق منه قبل أن تثق

- **منهج إنتاج حقيقي.** جُمع الـ DNA من سلسلة فيديوهات بالأفاتار نفسه: كل قفل في المنهج (مرفق وجه واحد لكل لقطة ثابتة، لوحة من 3 أجزاء، شيء ثابت، القص قبل الخلل) وُلد من عيب ظهر في لقطة. كل ذلك مفتوح في `data/mind-clone/`.
- **مُتحقَّق منه.** يعطي `squads validate` نتيجة **SAFE** لهذا الـ squad، ويقبله مدقق Nirvana-OS دون أخطاء.
- **مفتوح ونصي فقط.** لا يُشغَّل شيء على حاسوبك سوى ما تطلبه. اقرأ كل ملف قبل استخدامه. رخصة MIT.
- **أمثلة داخل الحزمة.** يعرض المثالان في `examples/` البطاقة والأوامر جاهزة للصق.

### التثبيت

تحتاج إلى Node.js (من أجل `npx`) ووكيل ذكاء اصطناعي يقرأ الـ squads: Claude Code أو Codex أو Gemini CLI. أعضاء Genesis Circle الذين لديهم Nirvana-OS يتبعون الخيار B.

**الخيار A: Claude Code دون Nirvana (خطوتان)**

1. نزّل الـ squad. سيُوضع في المجلد `squads/avatar-director` داخل المجلد الذي تشغّل فيه الأمر.

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
```

الأمر نفسه ينشئ بالفعل أمرًا للـ agent في Claude Code (المجلد `.claude/commands/ava/`): في المحادثة اكتب `/` وابحث عن `ultrarealistic-avatar-director`.

2. ثبّته أيضًا كـ subagent في Claude Code (اختياري، لاستدعائه بالاسم في أي مشروع).

```bash
mkdir -p ~/.claude/agents
cp ~/squads/avatar-director/agents/ultrarealistic-avatar-director.md ~/.claude/agents/
```

على Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\agents; Copy-Item $HOME\squads\avatar-director\agents\ultrarealistic-avatar-director.md $HOME\.claude\agents\`

**الخيار B: مع Nirvana-OS (3 خطوات)**

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
nrv validate squad avatar-director --fix
nrv activate avatar-director
```

هل تريد الـ mind-clone في مكتبتك أيضًا؟ انسخ `~/squads/avatar-director/data/mind-clone/ultrarealistic-avatar-director` إلى `~/businesses/_library/dna/` ثم شغّل `nrv validate mind-clone ultrarealistic-avatar-director --fix`.

| إذا ظهر | افعل هذا |
|---|---|
| `npx` غير معروف | ثبّت Node.js LTS (`winget install OpenJS.NodeJS.LTS` على Windows، و`brew install node` على macOS)، ثم أغلق الطرفية وافتحها من جديد. |
| `No squad.yaml found` | راجع الأمر: المسار ينتهي بـ `/avatar-director/avatar-director`. |
| الـ agent لا يظهر في Claude Code | أغلق Claude Code وافتحه من جديد بعد نسخ الملف إلى `~/.claude/agents/`. |

**هل نزّلت بزر ".zip" في squads.sh؟** فك ضغط المجلد `avatar-director` داخل `~/squads/` وتابع من الخطوة 2 في خيارك. هذه الحزمة نصية فقط، لذا يحتوي الملف المضغوط على كل شيء.

### أول أفاتار في 3 خطوات

1. **اطلب في المحادثة:** "use ultrarealistic-avatar-director: أريد أفاتار لمجال &lt;مجالك&gt;، يخاطب &lt;جمهورك&gt;، بنبرة &lt;نبرتك&gt;". في Nirvana الأمر هو `*criar-avatar`.
2. **راجع البطاقة.** يوضّح ما قرّره نيابةً عنك ولا يسأل إلا عمّا يغيّر الوجه. ولّد الوجه الأساسي في مولّدك واختر المرجع بالقاعدة التي يعطيها.
3. **اطلب المشهد واللقطة** (`*frame`، `*frame-final`، `*take`)، ولّدها في مولّد الفيديو، وأرسل الإطارات إلى `*qc` قبل النشر.

### الأوامر

| الأمر | ماذا يفعل |
|---|---|
| `*criar-avatar` | الموجز → البطاقة → الوجه الأساسي → اللوحة → QC |
| `*ficha` | بطاقة الهوية |
| `*rosto-base` | أمر الوجه الأساسي |
| `*sheet` | لوحة من 3 أجزاء |
| `*frame` | لقطة ثابتة للمشهد في 4 كتل |
| `*frame-final` | الإطار الختامي لطريقة البداية والنهاية |
| `*take` | أمر الفيديو، صامت أو ناطق |
| `*qc` | فحص QC في 6 إطارات مفتاحية |
| `*serie` | سلسلة تغيير الملابس |

### ماذا يوجد في الداخل

**Agent**

| Agent | الدور | Archetype |
|---|---|---|
| `ultrarealistic-avatar-director` | يوجّه الأفاتار من الموجز حتى اللقطة المعتمدة، مع الـ DNA الكامل للـ clone | Builder |

**Tasks**

| Task | ما يسلّمه | atomic_layer |
|---|---|---|
| `fillIdentityCard()` | بطاقة الهوية + identity lock | Molecule |
| `writeBaseFacePrompt()` | أمر الوجه الأساسي | Atom |
| `writeReferenceSheetPrompt()` | أمر اللوحة من 3 أجزاء | Atom |
| `writeSceneStillPrompt()` | لقطة ثابتة في 4 كتل + location plate | Molecule |
| `writeClosingFramePrompt()` | الإطار الختامي | Atom |
| `writeVideoTakePrompt()` | أمر اللقطة + معالجة الصوت | Molecule |
| `runAvatarVisualQc()` | فحص QC في 6 إطارات مفتاحية | Molecule |
| `writeWardrobeSeriesPrompt()` | سلسلة تغيير الملابس | Atom |

**Workflows**

| Workflow | التسلسل |
|---|---|
| `create-avatar` | البطاقة → الوجه الأساسي → اللوحة → QC |
| `produce-avatar-take` | اللقطة الثابتة → الإطار الختامي → اللقطة → QC |
| `avatar-series` | تغيير الملابس → QC |

```text
avatar-director/
├── squad.yaml
├── agents/ultrarealistic-avatar-director.md
├── tasks/            8 tasks
├── workflows/        3 workflows
├── templates/        identity-card.md, four-block-prompt.md
├── checklists/       six-keyframe-qc.md
├── examples/         avatar-personal-trainer.md, avatar-financas-pessoais.md
├── config/
└── data/mind-clone/ultrarealistic-avatar-director/
```

### الأدوات

يعمل مع أي مولّد كفء. تخرج الأوامر بالإنجليزية جاهزة للصق. أمثلة: Nano Banana Pro للصور؛ Veo 3.1 (وضع Frames) أو Kling أو Meta Muse للفيديو. ffmpeg اختياري، فقط لاستخراج إطارات الفحص ومعالجة الصوت.

### الاستخدام المسؤول

- لا ينشئ Avatar Director وجه شخص حقيقي دون موافقة موثّقة، ولا عريًا أو محتوى جنسيًا أو عنيفًا، ولا أفاتار لطفل.
- ضع على المحتوى علامة "مولَّد بالذكاء الاصطناعي" في المنصة (لدى TikTok وInstagram وFacebook وYouTube هذه العلامة) وراجع قواعد البلد الذي تنشر فيه.
- لا يعد بمشاهدات أو متابعين أو مبيعات.

### الرخصة والشكر

MIT. جمعت Fábrica de Gênios في Nirvana-OS الـ mind-clone المسمّى *Ultrarealistic Avatar Director*؛ ونشرت avantis-agency الـ squad. يتكامل مع **EditAi**، المجاني أيضًا على squads.sh، لمونتاج اللقطات: `npx squads add avantis-agency/editai/editai -y`.

### نزّله الآن

مجاني، يُثبَّت في خطوتين، وأفاتارك القادم يخرج بوجه ثابت.

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```
