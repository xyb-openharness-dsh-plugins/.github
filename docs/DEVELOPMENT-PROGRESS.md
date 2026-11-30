# 工作台全局开发进度与待开发清单（唯一进度跟踪表）

> **更新纪律（提交一个更新一次）**：每完成并提交/发布 1 个病种工作台（或每完成一组 2 个并行交付），必须在同一收口步骤中同步更新以下三处并提交推送：
> 1. 本文件 `docs/DEVELOPMENT-PROGRESS.md`（将对应条目移入已交付区并登记版本号、Issue、Release 与装机状态）；
> 2. `BACKLOG.md`（对应病种状态更新为 `🔵 v0.1.0`）；
> 3. `profile/README.md`（`## 患者工作台路线图` 总表同步新增/更新条目）。

---

## 一、全局盘点总览（截至 2026-11-27）

| 目录范围 | 总条目 | 已建仓/已覆盖 | 待开发 / 待续建说明 |
| --- | --- | --- | --- |
| **NCCN 主要癌种** | 67 项（+1 补充） | **67 项已全部建仓/并入（100%）** | 主表 2 项未建仓项（`#22 成人 ALL`、`#60 儿童 ALL`）已补齐交付；仅余 3 项 T3 挂靠未独立建仓 |
| **罕见病 · R1 肿瘤型（挂靠）** | 20 项 | **19 项已独立建仓或挂靠** | 16 项已独立建仓（含并发在途），3 项已含/在途，仅余 **1 项** `#31 GEP-NET` 未独立建仓 |
| **罕见病 · R2 非肿瘤慢性病型** | 34 项 | **34 项远端仓库已 100% 建立** | 全部已建仓或已交付装机 |
| **罕见病 · R3 儿童/遗传型** | 32 项 | **32 项远端仓库已 100% 建立** | 其中 19 项已交付/在途，**13 项为远端 M0–M2 私有孵化仓**（非空仓，缺 M3–M7 与 DSH 装机） |
| **跨病种 · 并发症线 / 生活服务线** | 14 项（`CX-001`..`CX-014`）+ 生活线 | 2 项已启动（`CX-001` 消化道出血、`CX-005` 恶性肠梗阻 `#175`） | **9 项核心并发症 + 1 项生活服务工作台**完全未认领、无仓 |

> **关于 R2 / R3 孵化仓的重要澄清**：
> 目前罕见病 R2（34 项）与 R3（32 项）的远端仓库已 **100% 建立**。其中 13 个 R3 远端私有孵化仓（`alagille-workbench` 等，Issue `#126`–`#147`）**不是空仓库**，而是已完成 **M0–M2（`init.mjs` + G1 草案 + 单文件静态 HTML 原型）** 的半成品仓，尚缺 **M3–M7（SQLite schema/db、服务端路由、`public/` 生产移植、Puppeteer 实渲截图墙、`v0.1.0` `.tgz` 发布与 DSH Desktop 装机）**。

---

## 二、待开发与待续建任务清单（按领取模式分类）

### 第一类（建议 1-A）：跨病种并发症线 & 生活服务线（0 认领 Issue + 0 仓库，可全新净起盘）

| 编号 | 类型 | 病种 / 主题名称 | 建议仓库名 | 状态 |
| --- | --- | --- | --- | --- |
| **CX-007** | 并发症线 | 静脉血栓栓塞（VTE / 深静脉血栓与肺栓塞） | `vte-workbench` | 🔵 `v0.1.0` 已交付（小栓宝 VtePal · #180） |
| **CX-009** | 并发症线 | 消化道穿孔（GI Perforation） | `gi-perforation-workbench` | 🔵 `v0.1.0` 已交付（小护胃宝 GiPerfPal · #183） |
| **CX-010** | 并发症线 | 谵妄 / 急性意识改变（Delirium） | `delirium-workbench` | 🔵 `v0.1.0` 已交付（小清神宝 DeliriumPal · #184） |
| **CX-011** | 并发症线 | 疼痛危象 / 剧痛（Pain Crisis） | `pain-crisis-workbench` | 🔵 `v0.1.0` 已交付（小镇痛宝 PainPal · #185） |
| **CX-012** | 并发症线 | 恶病质 / 营养不良（Cachexia） | `cachexia-workbench` | 🔵 `v0.1.0` 已交付（小营宝 CachexPal · #186） |
| **CX-013** | 并发症线 | 黄疸 / 胆道梗阻（Biliary Obstruction） | `biliary-obstruction-workbench` | 🔵 `v0.1.0` 已交付（小清胆宝 BiliObsPal · #187） |
| **生活线** | 生活服务线 | 肿瘤患者生活服务工作台（医保/津贴/基金会/理赔） | `life-service-workbench` | 🔵 `v0.1.0` 已交付（小生服宝 LifePal · #188） |

### 第二类（建议 1-B）：NCCN T3 / 罕见病 R1 原挂靠未独立建仓项（0 认领 Issue + 0 独立仓）

| 目录编号 | 类型 | 病种名称 | 原挂靠宿主 | 建议独立仓库名 |
| --- | --- | --- | --- | --- |
| **NCCN #16** | NCCN W1 · T3 | 肝胆癌（Hepatobiliary Cancers） | `hepatobiliary-workbench` | 🔵 `v0.1.0` 已交付（小肝胆宝 HepbiliPal · #182） |
| **NCCN #05** | NCCN W0 · T3 | 直肠癌（Rectal Cancer） | `colorectal-workbench` | `rectal-workbench`（未建仓） |
| **NCCN #07** | NCCN W0 · T3 | 小细胞肺癌（SCLC） | 已并入 `lung-cancer-workbench` | 已作为分型并入肺癌仓 |

### 第三类（建议 2-A）：NCCN 主表已认领但远端/本地均未建仓（✅ 已全部清零）

> NCCN `#22 成人急性淋巴细胞白血病`（`all-workbench` · Issue `#55`）与 NCCN `#60 儿童急性淋巴细胞白血病`（`pediatric-all-workbench` · Issue `#40`）均已于 2026-11-27 补齐建仓并交付 `v0.1.0`。

### 第四类（建议 2-B）：13 个 R3 远端 M0–M2 私有孵化仓（非空仓，待接管续建 M3–M7 并装机）

> 领取方式：不新建重复 Issue，直接关联既有 Issue 并 `git clone` 远端仓库，保留既有 G1 草案与原型设计，补齐 `schema/` + `lib/db.mjs` + `dsh/` + `public/` 生产移植 + 双门禁 + Puppeteer 截图墙 + `v0.1.0` 发布与 DSH 装机。

| 罕见病编号 | 病种名称 | 远端仓库（已有 M0–M2） | 既有 Issue | 当前状态 |
| --- | --- | --- | --- | --- |
| **#05** | 阿拉杰里综合征（Alagille） | `alagille-workbench` | `#136` | 🔵 `v0.1.0` 已交付（小杰宝 AlagillePal · #136 已关闭） |
| **#08** | Bardet-Biedl 综合征 | `bbs-workbench` | `#137` | 🔵 `v0.1.0` 已交付（小纤毛宝 BbsPal · #137 已关闭） |
| **#11** | CDKL5 缺乏症 | `cdkl5-workbench` | `#143` | 🔵 `v0.1.0` 已交付（小激酶宝 Cdkl5Pal · #143 已关闭） |
| **#12** | 无脉络膜症（Choroideremia） | `choroideremia-workbench` | `#131` | 🔵 `v0.1.0` 已交付（小脉络宝 ChmPal · #131 已关闭） |
| **#16** | 先天性胆道闭锁 | `biliary-atresia-workbench` | `#142` | 🔵 `v0.1.0` 已交付（小胆宝 BaPal · #142 已关闭） |
| **#21** | 胱氨酸贮积症（Cystinosis） | `cystinosis-workbench` | `#141` | 🔵 `v0.1.0` 已交付（小胱宝 CystiPal · #141 已关闭） |
| **#27** | 家族性腺瘤性息肉病（FAP） | `fap-workbench` | `#129` | 🔵 `v0.1.0` 已交付（小息宝 FapPal · #129 已关闭） |
| **#29** | 脆性 X 综合征（Fragile X） | `fragile-x-workbench` | `#130` | 🔵 `v0.1.0` 已交付（小脆宝 FragxPal · #130 已关闭） |
| **#39** | 高林综合征（Gorlin） | `gorlin-workbench` | `#145` | 🔵 `v0.1.0` 已交付（小高林宝 GorlinPal · #145 已关闭） |
| **#41** | 早老症（Progeria / HGPS） | `progeria-workbench` | `#146` | 🔵 `v0.1.0` 已交付（小早老宝 ProgeriaPal · #146 已关闭） |
| **#43** | Leber 先天性黑矇（LCA） | `lca-workbench` | `#135` | 🔵 `v0.1.0` 已交付（小明眸宝 LcaPal · #135 已关闭） |
| **#71** | 早产儿视网膜病（ROP） | `rop-workbench` | `#147` | 🔵 `v0.1.0` 已交付（小早瞳宝 RopPal · #147 已关闭） |
| **#72** | Rett 综合征 | `rett-workbench` | `#126` | 🔵 `v0.1.0` 已交付（小蕾宝 RettPal · #126 已关闭） |

---

## 三、近期已完成交付 & 并发在途核验记录

### 本轮已交付发布 `v0.1.0` 并写入 DSH Desktop（已同步 `BACKLOG.md` & `profile/README.md`）
- **NCCN #61 儿童中枢神经系统肿瘤**：`pediatric-cns-workbench` `v0.1.0`（小童脑宝 PedCnsPal · Issue `#161` 已关闭 · 已装机）
- **NCCN #64 儿童霍奇金淋巴瘤**：`pediatric-hodgkin-workbench` `v0.1.0`（小童霍宝 PedHlPal · Issue `#162` 已关闭 · 已装机）
- **NCCN #65 儿童侵袭性成熟 B 细胞淋巴瘤**：`pediatric-b-cell-workbench` `v0.1.0`（小童淋宝 PedBcellPal · Issue `#163` 已关闭 · 已装机）
- **罕见病 #77 腱鞘巨细胞瘤 / PVNS**：`tgct-workbench` `v0.1.0`（小腱宝 TgctPal · Issue `#164` 已关闭 · 已装机）
- **罕见病 #57 骨肉瘤**：`osteosarcoma-workbench` `v0.1.0`（小骨肉宝 OsteoPal · Issue `#171` 已关闭 · 已写入 DSH `package.json`）
- **罕见病 #14 肾透明细胞肉瘤**：`ccsk-workbench` `v0.1.0`（小清肾宝 CcskPal · Issue `#172` 已关闭 · 已写入 DSH `package.json`）
- **NCCN #22 成人急性淋巴细胞白血病**：`all-workbench` `v0.1.0`（小急淋宝 AllPal · Issue `#55` 已关闭 · 已装机）
- **NCCN #60 儿童急性淋巴细胞白血病（T0 儿童样板）**：`pediatric-all-workbench` `v0.1.0`（小童白宝 PedAllPal · Issue `#40` 已关闭 · 已装机）
- **并发症线 CX-006 发热性中性粒细胞减少（FN）**：`fn-workbench` `v0.1.0`（小粒护宝 FnPal · Issue `#176` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **罕见病 #31 胃肠胰神经内分泌肿瘤（GEP-NET）**：`gep-net-workbench` `v0.1.0`（小肠肽宝 GepNetPal · Issue `#177` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **并发症线 CX-003 脓毒症/严重感染风险（Sepsis）**：`sepsis-workbench` `v0.1.0`（小清源宝 SepsisPal · Issue `#178` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **并发症线 CX-008 急性肾损伤（AKI）**：`aki-workbench` `v0.1.0`（小护肾宝 AkiPal · Issue `#179` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **并发症线 CX-009 消化道穿孔（GI Perforation）**：`gi-perforation-workbench` `v0.1.0`（小护胃宝 GiPerfPal · Issue `#183` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **并发症线 CX-010 谵妄 / 急性意识改变（Delirium）**：`delirium-workbench` `v0.1.0`（小清神宝 DeliriumPal · Issue `#184` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **罕见病 #39 高林综合征（Gorlin）**：`gorlin-workbench` `v0.1.0`（小高林宝 GorlinPal · 模式 B M3–M7 续建交付 · Issue `#145` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **罕见病 #41 早老症（Progeria / HGPS）**：`progeria-workbench` `v0.1.0`（小早老宝 ProgeriaPal · 模式 B M3–M7 续建交付 · Issue `#146` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）

### 并发实例在途（勿重复认领）
- `monogenic-obesity-workbench`（#159）、`pphn-workbench`（#160）、`epithelioid-sarcoma-workbench`（#165）、`ppgl-workbench`（#166）、`imt-workbench`（#167）、`gctb-workbench`（#168）、`polycythemia-vera-workbench`（#173）、`myelofibrosis-workbench`（#174）、`gorlin-workbench`（#145）、`progeria-workbench`（#146）。
- 本轮补齐交付：`malignant-bowel-obstruction-workbench`（CX-005 · 小通宝 MboPal · #175 已关闭）、`pghd-workbench`（罕见病 #64 · 小苗宝 PghdPal · #157 已关闭）、`igf1d-workbench`（罕见病 #65 · 小素宝 IgfPal · #158 已关闭）。
- **CX-014 肿瘤急症 6 项工作台交付（2026-11-29 · 6 路 Swarm 并发交付 `v0.1.0` + DSH 已装机）**：
  - **CX-014A 肿瘤溶解综合征（TLS）**：`tls-workbench` `v0.1.0`（小溶护宝 TlsPal · Issue `#189` 已关闭 · `v0.1.0` Release · DSH 已装机）
  - **CX-014B 免疫检查点抑制剂相关不良反应（irAE）**：`irae-workbench` `v0.1.0`（小免护宝 IraePal · Issue `#190` 已关闭 · `v0.1.0` Release · DSH 已装机）
  - **CX-014C 恶性高钙血症**：`hypercalcemia-workbench` `v0.1.0`（小钙护宝 CalciPal · Issue `#191` 已关闭 · `v0.1.0` Release · DSH 已装机）
  - **CX-014D 心包填塞 / 恶性心包积液**：`cardiac-tamponade-workbench` `v0.1.0`（小心包宝 TampoPal · Issue `#192` 已关闭 · `v0.1.0` Release · DSH 已装机）
  - **CX-014E 严重过敏与输注反应（IRR）**：`infusion-reaction-workbench` `v0.1.0`（小输护宝 InfusPal · Issue `#193` 已关闭 · `v0.1.0` Release · DSH 已装机）
  - **CX-014F 癫痫持续状态（SE）**：`status-epilepticus-workbench` `v0.1.0`（小定惊宝 SeizurePal · Issue `#194` 已关闭 · `v0.1.0` Release · DSH 已装机）
- **罕见病 #83 Von Hippel-Lindau 综合征（VHL）**：`vhl-workbench` `v0.1.0`（小荷宝 VHLPal · 模式 B M1–M7 续建交付 · Issue `#66` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
- **结节性硬化症（TSC）**：`xfb-workbench`（`@xyb-community/tsc-workbench`）`v0.1.0`（小结硬宝 TscPal · 占位空仓激活交付 · Issue `#195` 已关闭 · `v0.1.0` Release · 已写入 DSH `package.json` 并装机）
