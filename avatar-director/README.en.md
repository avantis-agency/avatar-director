# Avatar Director: AI avatars that look like real people, for any niche. Free.

[Português](README.md) | [English](README.en.md) | [中文](README.zh.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [العربية](README.ar.md)

You give the niche, the audience and the tone. Avatar Director returns the avatar's identity card and every prompt, from the face to the video take, with the locks that stop the face from changing and the skin from turning into plastic. And it checks every take before you post.

**Free. Works with the generator you already use. No API key.**

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```

---

### The AI avatar that "almost" looks real

You generate a good-looking face. By the second image it is someone else. In the video the mole switches sides, the mug changes color, a sixth finger shows up, the phone that was filming appears in the frame and the skin has that filter glow that gives the machine away in the first second. Then you stack "ultra realistic, 8K, hyperdetailed" in the prompt and it gets worse.

The problem is not the tool. It is the lack of a method: nobody locked the identity, nobody removed what is artificial and nobody checked the take frame by frame.

**Avatar Director** is the *Ultrarealistic Avatar Director* mind-clone packaged as a squad. It brings a closed method, from briefing to approved take, where every rule was born from a real defect seen in production.

### Who it is for

- **Creators and brands** who want a fixed face for Reels, TikTok and Shorts without being on camera.
- **Social media managers and agencies** building avatars for clients in different niches (fitness, finance, health, real estate, education, beauty).
- **Course creators and e-commerce** who need UGC with the same face across dozens of scenes.
- **Anyone already generating images and video with AI** who is tired of the face changing from one take to the next.

**Not for** scripts, copy, video editing, voice cloning or a real person's face without permission. Avatar Director handles the visual side and the identity.

### What you get

- **Identity card** for the avatar, filled in for your niche: age, phenotype, skin, eyes, hair, unique marks and accessories described by side of the frame, what never changes and the color lock. It becomes an English block that goes unchanged into every prompt.
- **Base-face prompt,** with the list of what to remove (filter, HDR, bokeh, studio light) and the rule for picking the official reference.
- **3-panel reference sheet** on #808080 grey: large 3/4 close-up, full body front, full body back. Not 24 panels, which make the face vary.
- **Scene still in 4 blocks** (identity, scene, realism, closing), with a phone look, light with a source in the scene and calm space at the top for text.
- **Closing frame** for the start+end method: eyes open, marks sharp, objects in the same place.
- **Video take prompt,** silent or spoken: speech on the first frame, no background sound, no music, with the cut-before-the-bug rule and the voice finish.
- **Wardrobe series:** the same face in several looks, one change at a time.
- **6-keyframe QC:** eyes, marks, fingers, objects, mouth and framing, with an APPROVED, APPROVED WITH CUT or REDO verdict.
- **Two complete examples** (personal trainer and personal finance) so you see the result before you start.
- **The whole mind-clone** (5 DNA layers), for Nirvana-OS users who want the clone in their library.

### Before and after

| Problem | Without a method | With Avatar Director |
|---|---|---|
| Face changes between images | describing the face in text in every prompt | one attached reference + a fixed identity block |
| Plastic skin | stacking "ultra realistic, 8K" | removing filter, HDR, bokeh and studio light; asking for pores and phone noise |
| Mole or earring switches sides | "mole on the left cheek" | trait described by side of the frame |
| Object changes in the video | the avatar picks up, drinks, puts down | object held still, declared as fixed in the prompt |
| Phone appears in the frame | "filmed by a phone" | opening "in a silent candid moment" |
| Defect found after posting | watching the video once | 6 keyframes checked, cut before the defect |

### Proof: what you check before trusting it

- **A real production method.** The DNA was compiled from a video series with the same avatar: every lock in the method (one face attachment per still, 3-panel sheet, object held still, cut before the bug) was born from a defect seen in a take. It is all open in `data/mind-clone/`.
- **Validated.** `squads validate` returns **SAFE** for the squad, and the Nirvana-OS validator admits it with no errors.
- **Open and text only.** Nothing runs on your computer beyond what you ask for. Read every file before using it. MIT license.
- **Examples in the package.** The two examples in `examples/` show the card and the prompts ready to paste.

### Install

You need Node.js (for `npx`) and an AI agent that reads squads: Claude Code, Codex or Gemini CLI. Genesis Circle members with Nirvana-OS follow option B.

**Option A: Claude Code, without Nirvana (2 steps)**

1. Download the squad. It goes to the `squads/avatar-director` folder inside the folder where you run the command.

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
```

The same command already creates an agent command in Claude Code (folder `.claude/commands/ava/`): in the chat, type `/` and look for `ultrarealistic-avatar-director`.

2. Also install it as a Claude Code subagent (optional, to call it by name in any project).

```bash
mkdir -p ~/.claude/agents
cp ~/squads/avatar-director/agents/ultrarealistic-avatar-director.md ~/.claude/agents/
```

On Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\agents; Copy-Item $HOME\squads\avatar-director\agents\ultrarealistic-avatar-director.md $HOME\.claude\agents\`

**Option B: with Nirvana-OS (3 steps)**

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
nrv validate squad avatar-director --fix
nrv activate avatar-director
```

Want the mind-clone in your library too? Copy `~/squads/avatar-director/data/mind-clone/ultrarealistic-avatar-director` to `~/businesses/_library/dna/` and run `nrv validate mind-clone ultrarealistic-avatar-director --fix`.

| If you see | Do this |
|---|---|
| `npx` is not recognized | Install Node.js LTS (`winget install OpenJS.NodeJS.LTS` on Windows, `brew install node` on macOS), then close and reopen the terminal. |
| `No squad.yaml found` | Check the command: the path ends in `/avatar-director/avatar-director`. |
| The agent does not show up in Claude Code | Close and reopen Claude Code after copying the file to `~/.claude/agents/`. |

**Downloaded with the squads.sh ".zip" button?** Unzip the `avatar-director` folder inside `~/squads/` and continue from step 2 of your option. This package is text only, so the zip has everything.

### First avatar in 3 steps

1. **Ask in the chat:** "use ultrarealistic-avatar-director: I want an avatar for the &lt;your niche&gt; niche, talking to &lt;your audience&gt;, &lt;your tone&gt; tone". In Nirvana the command is `*criar-avatar`.
2. **Check the card.** It marks what it decided for you and asks only what changes the face. Generate the base face in your generator and pick the reference with the rule it gives.
3. **Ask for the scene and the take** (`*frame`, `*frame-final`, `*take`), generate in your video generator and send the frames to `*qc` before posting.

### Commands

| Command | What it does |
|---|---|
| `*criar-avatar` | Briefing → card → base face → sheet → QC |
| `*ficha` | Identity card |
| `*rosto-base` | Base-face prompt |
| `*sheet` | 3-panel sheet |
| `*frame` | Scene still in 4 blocks |
| `*frame-final` | Closing frame for start+end |
| `*take` | Video prompt, silent or spoken |
| `*qc` | 6-keyframe QC |
| `*serie` | Wardrobe series |

### What is inside

**Agent**

| Agent | Role | Archetype |
|---|---|---|
| `ultrarealistic-avatar-director` | Directs the avatar from briefing to approved take, with the clone's full DNA | Builder |

**Tasks**

| Task | Delivers | atomic_layer |
|---|---|---|
| `fillIdentityCard()` | identity card + identity lock | Molecule |
| `writeBaseFacePrompt()` | base-face prompt | Atom |
| `writeReferenceSheetPrompt()` | 3-panel sheet prompt | Atom |
| `writeSceneStillPrompt()` | 4-block still + location plate | Molecule |
| `writeClosingFramePrompt()` | closing frame | Atom |
| `writeVideoTakePrompt()` | take prompt + voice finish | Molecule |
| `runAvatarVisualQc()` | 6-keyframe QC | Molecule |
| `writeWardrobeSeriesPrompt()` | wardrobe series | Atom |

**Workflows**

| Workflow | Sequence |
|---|---|
| `create-avatar` | card → base face → sheet → QC |
| `produce-avatar-take` | still → closing frame → take → QC |
| `avatar-series` | wardrobe change → QC |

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

### Tools

Works with any capable generator. Prompts come out in English, ready to paste. Examples: Nano Banana Pro for images; Veo 3.1 (Frames mode), Kling or Meta Muse for video. ffmpeg is optional, only to extract the QC keyframes and apply the voice finish.

### Responsible use

- Avatar Director does not create a real person's face without documented consent, nor nudity, sexual or violent content, or a child avatar.
- Label the content as AI-generated on the platform (TikTok, Instagram, Facebook and YouTube have the label) and check the rules of the country where you publish.
- It does not promise views, followers or sales.

### License and credits

MIT. *Ultrarealistic Avatar Director* mind-clone compiled by the Nirvana-OS Fábrica de Gênios; squad published by avantis-agency. Pairs with **EditAi**, also free on squads.sh, to edit the takes: `npx squads add avantis-agency/editai/editai -y`.

### Download now

It is free, installs in 2 steps and your next avatar comes out with its face locked.

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```
