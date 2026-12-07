# Contributing to a Disease Workbench · 贡献手册

> **Language / 语言**: [English Guide](#english-guide) · [中文版（完整）](#中文版完整)
>
> For everyone who wants to help: **developers, clinicians & researchers, patient advocacy volunteers, patients & caregivers, translators & medical writers**.
> Master Plan: [PROGRAM-PLAN.md](PROGRAM-PLAN.md) · Backlog: [BACKLOG.md](BACKLOG.md) · Rare Diseases (207): [docs/rare-diseases-207.md](docs/rare-diseases-207.md) · Scaffold Reflow: [SCAFFOLD-ITERATION.md](SCAFFOLD-ITERATION.md) · Roadmap: [ROADMAP.md](ROADMAP.md).
> Individual workbench repos may have a more specific `CONTRIBUTING.md`; **repo-local rules take precedence**, and this document is the org-wide default.

**Core Stance**: We build tools for **information organization and clinical-visit preparation** only — never diagnosis, never treatment recommendations, never replacing clinical judgment.

---

## English Guide

### Local-Only Use vs. Community Contribution

- **Local personal use only**: Follow [LOCAL-WORKBENCH-DEVELOPMENT.md](https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter/blob/main/prompts/LOCAL-WORKBENCH-DEVELOPMENT.md) directly. No issue claim, upload, or community gates are required.
- **Always read the latest DSH spec first**: Before creating or updating any workbench, read [DSH Online Workbench Development Docs](https://dshdesktop.com/workbench/docs/development.md) for current packaging, runtime, and local verification rules.
- **Bilingual UI Standard**: New and updated workbenches follow the English-first UI + Chinese fallback standard in [docs/42-I18N-BILINGUAL.md](https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter/blob/main/docs/42-I18N-BILINGUAL.md).

### 1. Four Non-Negotiables (Every Contribution Must Pass)

1. **No diagnosis or clinical advice**: Never output "recommended treatment / likely recurrence / can stop medication / no need to see a doctor / cure rate." User notes are recorded as "opinions" and labeled "not a clinician's conclusion."
2. **Local-first privacy**: Patient data stays on-device. Never add silent uploads; any cloud parsing must explicitly disclose what is sent.
3. **Traceable sources**: Cite source and version for medical content; mark unverified items **"Unverified / 未核实"**. Never extrapolate from adjacent diseases.
4. **No copying guideline prose**: Cite only disease names, version numbers, and public table-of-contents entries as scope references.

### 2. Four Contribution Tracks

| Track | Who You Are | Deliverable | Prerequisite |
| --- | --- | --- | --- |
| **A. Disease Claimer** | Patient / caregiver / clinician / volunteer / developer | Full workbench (`BRIEF -> SPEC -> HTML -> Implementation -> V1/V2/V3`) | Open a Claim Issue in `.github` and await tier/wave confirmation |
| **B. Module Contributor** | Developer | Single module, scenario, API endpoint, or test | Disease Gate 3 signed (schema frozen) |
| **C. Content & Medical Reviewer** | Clinician, patient group, medical editor | Metric dictionary, staging terminology, plain-language copy, guideline version check | **No coding required** |
| **D. Scaffold Contributor** | Developer with experience in ≥ 1 workbench | Upstream templates, prompts, checks, or docs to `xyb-workbench-starter` | Reproduced in 2+ workbenches (see [SCAFFOLD-ITERATION.md](SCAFFOLD-ITERATION.md)) |

Track A supports three commitment tiers ([BACKLOG.md §4.1](BACKLOG.md#41-三种投入方式按门槛从高到低)):
- **① Full Workbench**: Long-term owner or small team (`G1 -> G2 -> G3 -> Implementation -> V1/V2/V3`).
- **② Single Module / Subtype Package**: Solo developer contributing a differentiated module to a host workbench (no new repo).
- **③ Content / Interview / Medical Review**: No coding required — use the **Content & Medical Review** issue template (`03-content-medical.yml`).

### 3. Quick Start for Track A & B

1. Check [BACKLOG.md](BACKLOG.md) and [docs/rare-diseases-207.md](docs/rare-diseases-207.md) (Batch 1 2018: 121 + Batch 2 2023: 86 = 207 diseases) to verify the disease is unclaimed.
2. Open an issue in **this `.github` repo** using **Claim a Disease Workbench** (`01-workbench-claim.yml`) and comment `/claim` to trigger the bot.
3. Clone the scaffold and run checks:
   ```bash
   git clone https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter.git
   cd xyb-workbench-starter && npm link --ignore-scripts --no-audit --no-fund
   dsh-wb-cli doctor
   ```
4. Follow the sequential gates:
   - **G1**: `BRIEF.md` / `SPEC.md` / `SCENARIOS.md` / `DESIGN-SESSION.md` + `docs/DIFF-MATRIX.md` (**≥ 3 disease-specific differentials**; re-skinning an existing workbench is rejected).
   - **G2**: Single-file interactive HTML prototype + `PROTOTYPE-REVIEW.md`. Do not write production code before G2 sign-off.
   - **G3**: `SCHEMA-SPEC.md` / `DATA-FLOW-SPEC.md` / migration draft (append-only migrations; never edit frozen migrations).
   - **V1 / V2 / V3**: Run `NODE_OPTIONS= npm run check` (clear `NODE_OPTIONS` to avoid host shim false failures), verify `VERSION` single-source sync across header/footer/about/`package.json`/`workbench.json`, verify real DSH Desktop `.tgz` install (V2) and end-to-end user flow (V3).

### 4. Repository Visibility & Access (§10.3 Summary)

- **Current policy (since 2026-11-19): All disease workbench repositories are public.** Anyone can browse code, prototypes, and docs directly.
- **Claiming at the Issue layer requires no permissions.** Write access (`push`) is granted minimally per repository by maintainers after G1 sign-off (`gh api repos/.../collaborators/<login> -f permission=push`), or external contributors can work fork-first and submit PRs.
- **License & Disclaimer**: Contributions are released under each repository's license (default MIT). This project is public-benefit open source and does not constitute medical advice.

---

## 中文版（完整）

> 面向所有想参与的人：**开发者、临床/研究者、病友组织志愿者、患者与家属、翻译与写作者**。
> 总纲 [PROGRAM-PLAN.md](PROGRAM-PLAN.md) · 目标池 [BACKLOG.md](BACKLOG.md) · 207 种罕见病目录 [docs/rare-diseases-207.md](docs/rare-diseases-207.md) · 脚手架回流 [SCAFFOLD-ITERATION.md](SCAFFOLD-ITERATION.md) · 路线图 [ROADMAP.md](ROADMAP.md)。
> 各病种仓库可能有更细的 `CONTRIBUTING.md`；**仓库内文件优先**，本文是组织级默认。

**立场先行**：我们只做**信息整理与就诊准备**，不做诊断、不做治疗建议、不替代临床判断。

---

### 先选：只在本机使用，还是参与社区贡献

只想在自己电脑上制作和使用 DSH Desktop 工作台，请直接使用 [本地工作台开发完整指令](https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter/blob/main/prompts/LOCAL-WORKBENCH-DEVELOPMENT.md)。无需认领、上传、投稿或发布身份，可使用自己的开发流程；下文社区贡献阶段不作为本地开发前置条件。每次只问一个必要问题，复用已提供需求，业务目标与最小范围明确并确认后即可开工。

**所有工作台每次新建或更新，都先阅读 [DSH 线上最新工作台开发规范](https://dshdesktop.com/workbench/docs/development.md)**，按当次要求完成包格式、运行与本地自测。开发说明、提示词与脚手架应引用这个线上地址，规范变化时同步调整相应模板和检查要求；本地 `reference/official/` 快照仅作离线备用，不能代替最新版。无法访问线上时须说明尚未核对最新版本。

**双语界面要求**：新建与升级工作台遵循 [英文优先双语界面标准（docs/42-I18N-BILINGUAL.md）](https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter/blob/main/docs/42-I18N-BILINGUAL.md)。

参与社区协作、审核与发布时，再按下文既有贡献流程推进。

---

### 0. 四条不可让步（任何贡献都要先过）

1. **不做诊断与处置**：不写"建议治疗/可能复发/可以停药/无需就医/治愈率"。用户自己的判断记为"看法"，并标"不是医生结论"。
2. **本机优先**：患者数据不出设备。任何改动不得引入静默上传；云解析必须明确告知发送内容。
3. **来源可追溯**：医学内容必须标注来源与版本；未核实项明确写「未核实」。禁止用相邻疾病外推。
4. **不复制指南临床内容**：只引用病种名称、版本号、公开目录作为范围参照。

---

### 1. 四条贡献路径（选一条开始）

| 路径 | 你可能是 | 交付物 | 前置 |
| --- | --- | --- | --- |
| **A 病种认领者** | 患者/家属/临床/志愿者/开发者，愿意陪一个病种走完 | 完整工作台（BRIEF→SPEC→HTML→实现→装机验证） | 提认领 Issue，维护者确认级别与波次 |
| **B 模块贡献者** | 开发者 | 单个模块/场景/接口/测试 | 该病种 G3 已签（数据契约冻结） |
| **C 内容与医学核对者** | 临床、病友组织、医学编辑 | 指标字典、分型分期术语、患者可读解释、指南版本核对、文案红线自查 | 无需写代码 |
| **D 脚手架贡献者** | 有 ≥1 个病种实战经验的开发者 | 模板/提示词/检查项/文档上提 | 需满足双病种复现（见 SCAFFOLD-ITERATION §1） |

> **路径 A 不是只有"做整个工作台"一种领法。** 见 [BACKLOG §4.1 三种投入方式](BACKLOG.md#41-三种投入方式按门槛从高到低)：① 整仓认领（T0/T1，长期投入或小团队）② 模块认领（T2/T3 挂靠，单人可做，不建仓）③ 内容 / 访谈认领（**不需要写代码**，两小时的一次访谈也算贡献）。
> BACKLOG 里每个 ⬜ 条目后的「招募对象」列用角色代码写明了缺的是谁：👤 患者/家属 · 👨‍👩‍👧 患儿家长 · 🩺 临床科研 · 💻 开发 · 📝 内容写作 · 🤝 病友组织。**大部分病种最先缺的不是开发，而是有真实经历的人和能做医学核对的人。**

---

### 2. 路径 A：认领一个病种

#### 2.0 先选投入档位（BACKLOG §4.1）

| 档位 | 你能投入的角色 | 交付物 | 是否建仓 |
| --- | --- | --- | --- |
| ① 整仓认领 | 需要 👤/🩺 与 💻 至少各一（可以是同一个人长期投入） | 完整工作台，走完 G1→G2→G3→实现→V1/V2/V3 | 是（G1 通过后由维护者建） |
| ② 模块认领 | 💻 或 📝 单人即可 | 一个差异化模块 / 分型包，进宿主工作台 | 否 |
| ③ 内容 / 访谈 | 👤 👨‍👩‍👧 🩺 📝 任一 | 访谈记录、就诊问题清单、术语表、核对意见 | 否 |

选 ③ 的人不需要走 2.2 的闸口流程——直接开一个「内容与医学核对」Issue（模板 03）附你的材料即可，维护者会把它挂到对应病种下。

#### 2.1 开工前

```bash
# 1) 提认领 Issue（用「病种认领」模板），填分级判定卡
# 2) 等维护者回复级别（T0/T1/T2）与波次
# 3) 装脚手架
git clone https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter.git
cd xyb-workbench-starter && npm link --ignore-scripts --no-audit --no-fund
dsh-wb-cli doctor

# 4) 初始化仓库（维护者会先建好空仓库，或用你的 fork 后再迁）
dsh-wb-cli init --prepare
# 编辑 project.config.json
dsh-wb-cli init <name>-workbench --dry-run
dsh-wb-cli init <name>-workbench
cd <name>-workbench && dsh-wb-cli check
```

#### 2.2 阶段与闸口（顺序不可跳）

| 阶段 | 产物 | 出口（谁签） |
| --- | --- | --- |
| 调研 | `docs/USER-RESEARCH.md`（含证据分层与缺口） | — |
| 需求确认 | `BRIEF.md` / `SPEC.md` / `SCENARIOS.md` / `DESIGN-SESSION.md` | **G1**：确认业务流程与范围，留痕确认人/原话/日期 |
| HTML 原型 | 单文件可交互原型 + `PROTOTYPE-REVIEW.md`（路径+hash+自检） | **G2**：确认具体版本与模块范围。**未确认不得写业务实现** |
| 数据契约 | `SCHEMA-SPEC.md` / `DATA-FLOW-SPEC.md` / 迁移草案 | **G3**：未签不建表、不写迁移 |
| 实现 | 代码 + 单测 + `PARITY.md` | V1 `npm run check` 全绿；parity >98% |
| 装机 | tgz + Desktop profile 真加载 | V2 版本三处同源、真加载成功 |
| 业务验证 | 真机走通核心闭环，留证据 | V3 用户实机确认 |

#### 2.3 差异化矩阵是准入门槛

`docs/DIFF-MATRIX.md` 必须给出 **≥3 条本病种特有差异**，每条追溯到 `场景 S → 功能 F → 验收 A`。
**换名复用（只改病种名和配色）的 PR 一律打回。**

#### 2.4 完成定义（DoD）

- [ ] G1/G2/G3 均有留痕签认
- [ ] `npm run check` 全绿（版本同步 / 语法 / schema 冻结合同 / 文案红线 / 密钥扫描 / 单测）
- [ ] `VERSION` 唯一来源，顶栏 / 页脚 / 关于 / `package.json` / `workbench.json` 同源
- [ ] V1 + V2 + V3 三层验证证据齐备
- [ ] `PARITY.md` 一致性 >98%，偏差逐条有原因与批准
- [ ] 独立 review 已做（记录模型标识与日期）
- [ ] `README.md` 写明"未支持什么"

---

### 3. 路径 B：贡献一个模块

```bash
git switch -c feat/<模块名>      # 或 fix/ docs/ chore/ test/
# 改动 + 单测
NODE_OPTIONS= npm run check      # 置空 NODE_OPTIONS，避免宿主 shim 假失败
git commit -m "feat: <一句话>"
git push -u origin feat/<模块名>
```

**要求**：
- 一个 PR 只做一件事；不混格式改动与逻辑改动。
- 新增接口必须登记到服务端的已知接口清单，否则未选目录时先报 404（家族已知坑）。
- 测试一律用内存库（`:memory:`），不依赖固定目录路径；不用 `os.tmpdir()`。
- 涉及事实层的写入，必须说明走哪条契约（看法恒不为结论 / 四点位 / 更正只新增版本 / 事实四层不合并）。

---

### 4. 路径 C：内容与医学核对

不需要写代码，但价值极高。常见任务：

| 任务 | 交付形式 | 注意 |
| --- | --- | --- |
| 指标字典整理 | `docs/METRIC-DICT.md`：名称、拉丁别名、单位、常见参考范围、可比序列 | `<0.5` 这类留原文，`value_num` 置空；参考范围不当作结果 |
| 分型/分期术语核对 | 注明指南/分类标准名称与版本、获取日期 | 拿不到原文就写"未取得原文"，不写"已按最新指南" |
| 患者可读解释 | 通俗解释 + 来源 + 版本 | 不得引申为建议；不确定处写「未核实」 |
| CTCAE 阈值核对 | 只对有绝对阈值的指标启用；注明版本 | "×ULN" 类不启用；标志物永不分级 |
| 文案红线自查 | PR 里贴检查链输出 | 禁用词命中即打回 |

**红线**：论坛叙述只作线索，不能当作总体比例；单中心比例保留正确分母。

---

### 5. 路径 D：脚手架贡献

见 [SCAFFOLD-ITERATION.md](SCAFFOLD-ITERATION.md)。一句话：**两个病种复现过 + 临时目录重生成 diff + 两个真实项目回归**，缺一不可。

---

### 6. 提交与 PR 规范

- 分支：`feat/` `fix/` `docs/` `chore/` `test/` + 短横线短语。
- 提交信息：[Conventional Commits](https://www.conventionalcommits.org/)：`feat: ` `fix: ` `docs: ` `chore: ` `test: `。
- PR 描述：动机 / 范围 / 验证方式 / 未验证事项。涉及医疗内容额外说明安全与隐私考量。
- 至少 **1 名维护者**评审通过才合入；涉及闸口或数据契约的改动需 **2 名**。

#### PR 自检清单（贴到 PR 描述）

```text
- [ ] npm run check 全绿（贴输出）
- [ ] 版本号：VERSION 已改，顶栏/页脚/关于/package.json/workbench.json 同源
- [ ] 文案红线：零命中
- [ ] 无密钥、无患者可识别信息、无真实病历截图
- [ ] 新增/修改的医学内容均已标注来源与版本，未核实项标「未核实」
- [ ] 涉及数据层：未修改已冻结迁移，只新增 0003_*.sql
- [ ] 涉及事实写入：符合四条契约
- [ ] 单测：新增功能带测试，全部用内存库
- [ ] 已说明"未支持什么 / 未验证什么"
```

#### 评审者清单（Rubric）

1. 差异是否真实（防换名复用）？
2. 闸口是否按顺序签认并留痕？
3. 是否有诊断/建议类越界表述？
4. 数据来源与版本是否可追溯？未核实项是否标注？
5. 私密项是否默认关闭？是否引入上传？
6. 版本是否三处同源？迁移是否只增不改？
7. 是否把"页面/包生成"写成"功能完成"？
8. 未验证事项是否如实列出？

---

### 7. 常见打回原因（Top 8）

| 现象 | 正确做法 |
| --- | --- |
| 只改病种名与配色 | 先写差异化矩阵 |
| "截图通过"当作确认 | G2 需明确版本+范围签认 |
| "npm 通过"当作完成 | 只是 V1，还差 V2 装机与 V3 业务 |
| 改了已冻结迁移 | 只新增 `0003_*.sql` |
| 手改 `lib/version.js` | 改根 `VERSION` 后重新生成 |
| 测试依赖 `os.tmpdir()` / 固定路径 | 用内存库 + 用户目录下的临时目录 |
| 把 `apiBase` 兜底成 `/api` | `apiBase` 不含 `/api`，调用写 `${apiBase}/api/...` |
| 未跑 `NODE_OPTIONS=` 导致假失败 | 跑测试/装包前置空 |

---

### 8. 沟通与节奏

- 提问用 Issues；认领用「病种认领」模板（**统一提在 `.github` 仓库**，见 §10）；脚手架问题用「脚手架反馈」模板。
- 在途项目每周交一次短交接：**版本/分支 → 已完成（带证据）→ 真实失败 → 未验证 → 下一条命令**。
- 波末 1–2 周是**回流窗口**，不开工新病种。

---

### 9. 许可与免责

- 提交即表示同意以该仓库当前许可证（默认 MIT，见各仓库 `LICENSE`）发布你的贡献，并确认你有权据此授权。
- 本项目为公益开源，不构成医疗建议；所有输出仅供研究与信息参考，不替代专业医疗诊断与医嘱。

---

### 10. 认领自动化与维护者手册

#### 10.1 `/claim` 机器人（部署在 `.github` 仓库）

认领流程：

1. 在 **`.github` 仓库**用「病种认领」模板提 Issue（填分级判定卡 + 差异化矩阵草案）。
2. 在自己的 Issue 下评论 **`/claim`** —— 机器人会：
   - 把 Issue **指派**给评论者（外部贡献者只要评论过就可以被指派）；
   - 打 `claimed` 标签并回帖下一步清单；
   - 已被认领的 Issue 拒绝重复认领。
3. 维护者 triage：确认级别（T0/T1/T2）与波次 → 建仓与授权（见 10.2）。

> **注意**：GitHub 工作流只对所在仓库生效。**认领 Issue 统一提在 `.github` 仓库**；若某病种仓库需要同样的机器人，把 `.github/workflows/issue-claim.yml` 复制到该仓库即可。

#### 10.2 建仓与权限：哪些自动化、哪些不

| 动作 | 自动化程度 | 说明 |
| --- | --- | --- |
| 指派 Issue（assign） | ✅ 已自动化 | 被指派者需是协作者/组织成员/已评论者；外部人评论 `/claim` 即满足 |
| 打标签、回帖引导 | ✅ 已自动化 | |
| 建组织仓库 | ⚠️ 需 admin token / GitHub App | 默认 `GITHUB_TOKEN` 做不到；且建仓即产生维护与治理成本 |
| 给外部人开仓库权限 | ❌ **不自动** | 等同向任意账号自动开放写权限，必须人工审核 |

**推荐节奏：认领 ≠ 建仓，G1 通过才建仓。** 需求与差异化矩阵先在 Issue 里过关，维护者确认后 30 秒建仓：

```bash
gh repo create xyb-openharness-dsh-plugins/<name>-workbench --public \
  --description "<病种>患者工作台：<一句话差异化>"

# 给成员或深度贡献者加写权限（最小化到单个仓库）：
gh api repos/xyb-openharness-dsh-plugins/<name>-workbench/collaborators/<login> -f permission=push
```

#### 10.3 外部贡献者与仓库可见性（**当前策略：全部 public，2026-11-19 起**）

**决定（2026-10-21，维护者；2026-11-19 修订）**：病种工作台仓库**已全部转为 public**（71/71），外部贡献者可直接浏览代码、原型与文档。协作仍按本文档的认领与评审流程走：Issue 层认领不需要权限，写代码需维护者逐人最小授权。

外部贡献者**可直接浏览公开仓库代码**；写权限仍按最小授权管理。对外协作走下面三档，按门槛从低到高：

| 档位 | 你不需要什么 | 怎么协作 |
| --- | --- | --- |
| **① Issue 层（默认开放）** | 不需要仓库权限 | 在 `.github` 提认领 Issue，把 SPEC 摘要、场景清单、差异化矩阵草案、问题清单写在 Issue 里评审。**认领、讨论、内容与医学核对都在这一层完成** |
| **② 展示层（可选）** | 不需要组织写权限 | 原型是单文件 HTML：把可公开的 demo 页面放到 public 的 `xyb-workbench-starter` 示例目录或你自己的仓库，评审看 demo |
| **③ 代码层（逐人授权）** | 需要人工审核 | 维护者用 `gh api repos/.../collaborators/<login> -f permission=push` **最小化授权到单个仓库**，只给已走完 G1 且需要写代码的人 |

**外部贡献者 fork-first 流程**：自有仓库或 fork 开工 → Issue 里走完 G1（需求与差异化签认）→ 维护者建组织公开仓（或直接向目标公开仓提 PR）→ 按人最小授权协作。
**成员流程**：认领 → 维护者建仓 + 加 collaborator → 正常分支 → PR → 合并。

> 换句话说：**认领不需要权限，写代码需要授权**。如果你只有真实经历或医学背景，停在 ① 就够了——那正是最缺的部分。
> 新建或公开任何仓库前的先决检查：确保提交历史里不含本机路径、内网名、患者信息与密钥。
