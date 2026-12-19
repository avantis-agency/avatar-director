# Avatar Director：看起来像真人的 AI 数字人，适用于任何细分领域。免费。

[Português](README.md) | [English](README.en.md) | [中文](README.zh.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [العربية](README.ar.md)

你告诉它细分领域、受众和语气。Avatar Director 会返回数字人的身份卡和全部提示词，从脸部到视频镜头，并带有防止脸部变化、防止皮肤变成"塑料感"的锁定规则。它还会在你发布前检查每一个镜头。

**免费。适用于你正在使用的生成工具。无需 API 密钥。**

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```

---

### "差一点"就像真人的 AI 数字人

你生成了一张好看的脸。第二张图就已经变成另一个人。视频里，痣换到了另一边，杯子变了颜色，多出第六根手指，正在拍摄的手机出现在画面里，皮肤带着滤镜光泽，第一秒就暴露了是机器生成的。于是你在提示词里堆上 "ultra realistic, 8K, hyperdetailed"，结果更糟。

问题不在工具，而在于缺少方法：没人锁定身份，没人去掉人工痕迹，也没人逐帧检查镜头。

**Avatar Director** 是把 *Ultrarealistic Avatar Director* mind-clone 打包成的 squad。它带来一套从需求简报到镜头通过的完整方法，每条规则都来自真实制作中遇到的缺陷。

### 适合谁

- **创作者和品牌**：想在 Reels、TikTok 和 Shorts 上有一张固定的脸，自己不必出镜。
- **社媒运营和代理机构**：为不同细分领域的客户打造数字人（健身、理财、健康、房地产、教育、美妆）。
- **知识付费和电商**：需要同一张脸出现在几十个场景里的 UGC。
- **已经在用 AI 生成图片和视频的人**：受够了每个镜头之间脸都在变。

**不适合**：写脚本、文案、视频剪辑、声音克隆，或未经授权使用真人的脸。Avatar Director 只负责视觉和身份。

### 你会得到什么

- **数字人身份卡**，按你的细分领域填写：年龄、表型、皮肤、眼睛、头发、按画面左右描述的独特标记和配饰、永不改变的部分以及色彩锁定。它会变成一段英文区块，原样放进每个提示词。
- **基础脸部提示词**，附带需要去掉的清单（滤镜、HDR、虚化、影棚灯光）和选出官方参考图的规则。
- **3 格参考图**，#808080 灰色背景：大号 3/4 特写、正面全身、背面全身。不是 24 格，那会让脸部变化。
- **4 段式场景静帧**（身份、场景、真实感、收尾），手机拍摄质感，光源在场景内，顶部留出放文字的空间。
- **结束帧**，用于首尾帧方法：眼睛睁开、标记清晰、物体位置不变。
- **视频镜头提示词**，无对白或有对白：第一帧就开口、无背景音、无音乐，附带"在缺陷出现前剪掉"的规则和人声后期处理。
- **换装系列**：同一张脸、多套造型，每次只改一处。
- **6 关键帧 QC**：眼睛、标记、手指、物体、嘴巴和构图，给出 APPROVED（通过）、APPROVED WITH CUT（剪辑后通过）或 REDO（重做）的结论。
- **两个完整示例**（私人教练和个人理财），开始前先看效果。
- **完整的 mind-clone**（5 层 DNA），供使用 Nirvana-OS、想把它放进自己库里的人。

### 使用前后对比

| 问题 | 没有方法 | 使用 Avatar Director |
|---|---|---|
| 不同图片之间脸会变 | 每个提示词都用文字描述脸 | 附一张参考图 + 固定身份区块 |
| 塑料感皮肤 | 堆砌 "ultra realistic, 8K" | 去掉滤镜、HDR、虚化和影棚灯光；要求毛孔和手机噪点 |
| 痣或耳环换边 | "左脸颊有痣" | 按画面左右描述特征 |
| 视频里物体变化 | 数字人拿起、喝、放下 | 物体静止在手中，并在提示词里声明固定 |
| 手机出现在画面里 | "用手机拍摄" | 以 "in a silent candid moment" 开头 |
| 发布后才发现缺陷 | 只看一遍视频 | 检查 6 个关键帧，在缺陷前剪掉 |

### 证明：信任之前你可以检查什么

- **真实制作方法。** DNA 来自同一个数字人的一组系列视频：方法中的每个锁定（每张静帧只附一张脸部参考、3 格参考图、物体保持静止、在 bug 出现前剪掉）都来自镜头中真实出现的缺陷。全部公开在 `data/mind-clone/` 中。
- **已验证。** `squads validate` 对该 squad 给出 **SAFE**，Nirvana-OS 验证器也无错误地接纳了它。
- **开放且只有文本。** 除了你要求的内容，不会在你的电脑上运行任何东西。使用前可以阅读每个文件。MIT 许可证。
- **包内附示例。** `examples/` 中的两个示例展示了身份卡和可直接粘贴的提示词。

### 安装

你需要 Node.js（用于 `npx`）和一个能读取 squad 的 AI 智能体：Claude Code、Codex 或 Gemini CLI。拥有 Nirvana-OS 的 Genesis Circle 成员请选方案 B。

**方案 A：Claude Code，不用 Nirvana（2 步）**

1. 下载 squad。它会放在你运行命令的文件夹下的 `squads/avatar-director` 中。

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
```

同一条命令已经在 Claude Code 中创建了该 agent 的命令（文件夹 `.claude/commands/ava/`）：在聊天中输入 `/` 并查找 `ultrarealistic-avatar-director`。

2. 也可以把它安装为 Claude Code 子代理（可选，便于在任何项目中按名称调用）。

```bash
mkdir -p ~/.claude/agents
cp ~/squads/avatar-director/agents/ultrarealistic-avatar-director.md ~/.claude/agents/
```

Windows（PowerShell）：`New-Item -ItemType Directory -Force $HOME\.claude\agents; Copy-Item $HOME\squads\avatar-director\agents\ultrarealistic-avatar-director.md $HOME\.claude\agents\`

**方案 B：使用 Nirvana-OS（3 步）**

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
nrv validate squad avatar-director --fix
nrv activate avatar-director
```

也想把 mind-clone 放进你的库？把 `~/squads/avatar-director/data/mind-clone/ultrarealistic-avatar-director` 复制到 `~/businesses/_library/dna/`，然后运行 `nrv validate mind-clone ultrarealistic-avatar-director --fix`。

| 如果出现 | 这样做 |
|---|---|
| 无法识别 `npx` | 安装 Node.js LTS（Windows 用 `winget install OpenJS.NodeJS.LTS`，macOS 用 `brew install node`），然后关闭并重新打开终端。 |
| `No squad.yaml found` | 检查命令：路径应以 `/avatar-director/avatar-director` 结尾。 |
| Claude Code 中看不到这个 agent | 把文件复制到 `~/.claude/agents/` 后，关闭并重新打开 Claude Code。 |

**用 squads.sh 的 ".zip" 按钮下载的？** 把 `avatar-director` 文件夹解压到 `~/squads/` 中，然后从你所选方案的第 2 步继续。这个包只有文本，所以 zip 包含全部内容。

### 3 步做出第一个数字人

1. **在聊天中提出：** "use ultrarealistic-avatar-director：我想要一个 &lt;你的细分领域&gt; 的数字人，面向 &lt;你的受众&gt;，语气 &lt;你的语气&gt;"。在 Nirvana 中，命令是 `*criar-avatar`。
2. **检查身份卡。** 它会标出替你决定的部分，只询问会改变脸部的内容。在你的生成工具中生成基础脸部，并按它给的规则选出参考图。
3. **请求场景和镜头**（`*frame`、`*frame-final`、`*take`），在你的视频生成工具中生成，发布前把画面发给 `*qc`。

### 命令

| 命令 | 作用 |
|---|---|
| `*criar-avatar` | 简报 → 身份卡 → 基础脸部 → 参考图 → QC |
| `*ficha` | 身份卡 |
| `*rosto-base` | 基础脸部提示词 |
| `*sheet` | 3 格参考图 |
| `*frame` | 4 段式场景静帧 |
| `*frame-final` | 首尾帧方法的结束帧 |
| `*take` | 视频提示词，无对白或有对白 |
| `*qc` | 6 关键帧 QC |
| `*serie` | 换装系列 |

### 包含内容

**Agent**

| Agent | 角色 | Archetype |
|---|---|---|
| `ultrarealistic-avatar-director` | 带着该 clone 的完整 DNA，从简报一路指导到镜头通过 | Builder |

**Tasks**

| Task | 交付 | atomic_layer |
|---|---|---|
| `fillIdentityCard()` | 身份卡 + identity lock | Molecule |
| `writeBaseFacePrompt()` | 基础脸部提示词 | Atom |
| `writeReferenceSheetPrompt()` | 3 格参考图提示词 | Atom |
| `writeSceneStillPrompt()` | 4 段式静帧 + location plate | Molecule |
| `writeClosingFramePrompt()` | 结束帧 | Atom |
| `writeVideoTakePrompt()` | 镜头提示词 + 人声后期 | Molecule |
| `runAvatarVisualQc()` | 6 关键帧 QC | Molecule |
| `writeWardrobeSeriesPrompt()` | 换装系列 | Atom |

**Workflows**

| Workflow | 顺序 |
|---|---|
| `create-avatar` | 身份卡 → 基础脸部 → 参考图 → QC |
| `produce-avatar-take` | 静帧 → 结束帧 → 镜头 → QC |
| `avatar-series` | 换装 → QC |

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

### 工具

适用于任何合格的生成工具。提示词以英文输出，可直接粘贴。示例：图片用 Nano Banana Pro；视频用 Veo 3.1（Frames 模式）、Kling 或 Meta Muse。ffmpeg 可选，只用于提取 QC 关键帧和人声后期处理。

### 负责任地使用

- Avatar Director 不会在没有书面同意的情况下生成真人的脸，也不生成裸露、色情、暴力内容或儿童数字人。
- 在平台上把内容标记为 AI 生成（TikTok、Instagram、Facebook 和 YouTube 都有该标签），并查看你发布所在国家的规定。
- 它不承诺播放量、粉丝或销量。

### 许可证与致谢

MIT。*Ultrarealistic Avatar Director* mind-clone 由 Nirvana-OS 的 Fábrica de Gênios 编制；squad 由 avantis-agency 发布。可搭配同样在 squads.sh 免费提供的 **EditAi** 剪辑镜头：`npx squads add avantis-agency/editai/editai -y`。

### 立即下载

免费，2 步安装，你的下一个数字人就能锁定同一张脸。

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```
