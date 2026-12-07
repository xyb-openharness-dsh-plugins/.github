# 工作台全局开发进度与待开发清单（唯一进度跟踪表）

> **更新纪律（提交一个更新一次）**：每完成并提交/发布 1 个病种工作台（或每完成一组 2 个并行交付），必须在同一收口步骤中同步更新以下三处并提交推送：
> 1. 本文件 `docs/DEVELOPMENT-PROGRESS.md`（将对应条目移入已交付区并登记版本号、Issue、Release 与装机状态）；
> 2. `BACKLOG.md`（对应病种状态更新为 `🔵 v0.1.0`）；
> 3. `profile/README.md`（`## 患者工作台路线图` 总表同步新增/更新条目）。
>
> **双语标准源**：[xyb-workbench-starter `docs/42-I18N-BILINGUAL.md`](https://github.com/xyb-openharness-dsh-plugins/xyb-workbench-starter/blob/main/docs/42-I18N-BILINGUAL.md)（`1.10.0-rc.71`），试点进度：`gep-net-workbench` ✅ / `vhl-workbench` ⏳ / `sepsis-workbench` ⏳（三试点完成后再按优先级向急症/并发症线等分批推广，不一次性改存量）。

---

## 一、全局盘点总览（截至 2026-12-06）

| 目录范围 | 总条目 | 已建仓/已覆盖 | 待开发 / 待续建说明 |
| --- | --- | --- | --- |
| **NCCN 主要癌种** | 67 项（+1 补充） | **67 项已全部建仓/并入（100%）** | 主表 2 项未建仓项（`#22 成人 ALL`、`#60 儿童 ALL`）已补齐交付；仅余 3 项 T3 挂靠未独立建仓 |
| **罕见病 · R1 肿瘤型（挂靠）** | 20 项 | **19 项已独立建仓或挂靠** | 16 项已独立建仓（含并发在途），3 项已含/在途，仅余 **1 项** `#31 GEP-NET` 未独立建仓 |
| **罕见病 · R2 非肿瘤慢性病型** | 34 项 | **34 项远端仓库已 100% 建立** | 全部已建仓或已交付装机 |
| **罕见病 · R3 儿童/遗传型** | 32 项 | **32 项远端仓库已 100% 建立** | 其中 19 项已交付/在途，**13 项为远端 M0–M2 私有孵化仓**（非空仓，缺 M3–M7 与 DSH 装机） |
| **罕见病 · 第一批（2018 · 121 种）** | 121 项 | **5 项已由既有仓覆盖** | **净增 116 项全新待开发**（均走模式 A · 全新净起盘，见 [rare-diseases-207.md](rare-diseases-207.md)） |
| **跨病种 · 并发症线 / 生活服务线** | 14 项（`CX-001`..`CX-014`）+ 生活线 | **100% 已交付 `v0.1.0` 并装机** | `CX-001`..`CX-014F` 与生活服务线 `life-service-workbench` 已全部交付收口 |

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


### 第五类（模式 A · 全新扩容）：第一批罕见病目录（2018 年 · 净增 116 项待开发，按 14 专科分组）

> 2026-12-06 扩容纳入《第一批罕见病目录》（121 种），扣除已有既有工作台直接覆盖的 5 项（`#16 Castleman病`、`#26 ECD`、`#60 LCH`、`#96 原发性轻链型淀粉样变`、`#114 结节性硬化症`），**净增 116 项**均适用 **模式 A（0 仓全新净起盘 M0–M7）**。后续「继续领取 2 个开发」可直接从下表按双轨节奏领取：

| 批次内序号 | 中文名 | 英文名 | 专科/系统 | 建议仓库名 | 状态 |
| ---: | --- | --- | --- | --- | --- |
| #1 | 21-羟化酶缺乏症 | 21-Hydroxylase Deficiency | 内分泌与遗传代谢病 | `21-hydroxylase-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #2 | 白化病 | Albinism | 皮肤与结缔组织疾病 | `albinism-workbench` | ⬜ 待认领（模式 A） |
| #3 | Alport综合征 | Alport Syndrome | 肾脏与泌尿系统疾病 | `alport-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #4 | 肌萎缩侧索硬化 | Amyotrophic Lateral Sclerosis | 神经系统与神经肌肉疾病 | `als-workbench` | ⬜ 待认领（模式 A） |
| #5 | Angelman氏症候群（天使综合征） | Angelman Syndrome | 多系统综合征与发育异常 | `angelman-workbench` | ⬜ 待认领（模式 A） |
| #6 | 精氨酸酶缺乏症 | Arginase Deficiency | 内分泌与遗传代谢病 | `arginase-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #7 | 热纳综合征（窒息性胸腔失养症） | Asphyxiating Thoracic Dystrophy (Jeune Syndrome) | 骨骼与肌肉发育疾病 | `jeune-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #8 | 非典型溶血性尿毒症 | Atypical Hemolytic Uremic Syndrome | 肾脏与泌尿系统疾病 | `ahus-workbench` | ⬜ 待认领（模式 A） |
| #9 | 自身免疫性脑炎 | Autoimmune Encephalitis | 神经系统与神经肌肉疾病 | `autoimmune-encephalitis-workbench` | ⬜ 待认领（模式 A） |
| #10 | 自身免疫性垂体炎 | Autoimmune Hypophysitis | 内分泌与遗传代谢病 | `autoimmune-hypophysitis-workbench` | ⬜ 待认领（模式 A） |
| #11 | 自身免疫性胰岛素受体病 | Autoimmune Insulin Receptopathy (Type B insulin resistance) | 内分泌与遗传代谢病 | `type-b-insulin-resistance-workbench` | ⬜ 待认领（模式 A） |
| #12 | β-酮硫解酶缺乏症 | Beta-ketothiolase Deficiency | 内分泌与遗传代谢病 | `beta-ketothiolase-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #13 | 生物素酶缺乏症 | Biotinidase Deficiency | 内分泌与遗传代谢病 | `biotinidase-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #14 | 心脏离子通道病 | Cardiac Ion Channelopathies | 心血管系统疾病 | `cardiac-ion-channelopathies-workbench` | ⬜ 待认领（模式 A） |
| #15 | 原发性肉碱缺乏症 | Carnitine Deficiency | 内分泌与遗传代谢病 | `carnitine-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #17 | 腓骨肌萎缩症 | Charcot-Marie-Tooth Disease | 神经系统与神经肌肉疾病 | `cmt-workbench` | ⬜ 待认领（模式 A） |
| #18 | 瓜氨酸血症 | Citrullinemia | 内分泌与遗传代谢病 | `citrullinemia-workbench` | ⬜ 待认领（模式 A） |
| #19 | 先天性肾上腺发育不良 | Congenital Adrenal Hypoplasia | 内分泌与遗传代谢病 | `congenital-adrenal-hypoplasia-workbench` | ⬜ 待认领（模式 A） |
| #20 | 先天性高胰岛素性低血糖血症 | Congenital Hyperinsulinemic Hypoglycemia | 内分泌与遗传代谢病 | `congenital-hyperinsulinemic-hypoglyc-workbench` | ⬜ 待认领（模式 A） |
| #21 | 先天性肌无力综合征 | Congenital Myasthenic Syndrome | 神经系统与神经肌肉疾病 | `congenital-myasthenic-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #22 | 先天性肌强直（非营养不良性肌强直综合征） | Congenital Myotonia Syndrome (Non-Dystrophic Myotonia, NDM) | 神经系统与神经肌肉疾病 | `congenital-myotonia-workbench` | ⬜ 待认领（模式 A） |
| #23 | 先天性脊柱侧弯 | Congenital Scoliosis | 骨骼与肌肉发育疾病 | `congenital-scoliosis-workbench` | ⬜ 待认领（模式 A） |
| #24 | 冠状动脉扩张病 | Coronary Artery Ectasia | 心血管系统疾病 | `coronary-artery-ectasia-workbench` | ⬜ 待认领（模式 A） |
| #25 | 先天性纯红细胞再生障碍性贫血 | Diamond-Blackfan Anemia | 血液与造血系统疾病 | `diamond-blackfan-anemia-workbench` | ⬜ 待认领（模式 A） |
| #27 | 法布雷病 | Fabry Disease | 内分泌与遗传代谢病 | `fabry-disease-workbench` | ⬜ 待认领（模式 A） |
| #28 | 家族性地中海热 | Familial Mediterranean Fever | 风湿免疫与自身炎症性疾病 | `fmf-workbench` | ⬜ 待认领（模式 A） |
| #29 | 范可尼贫血 | Fanconi Anemia | 血液与造血系统疾病 | `fanconi-anemia-workbench` | ⬜ 待认领（模式 A） |
| #30 | 半乳糖血症 | Galactosemia | 内分泌与遗传代谢病 | `galactosemia-workbench` | ⬜ 待认领（模式 A） |
| #31 | 戈谢病 | Gaucher's Disease | 内分泌与遗传代谢病 | `gaucher-s-disease-workbench` | ⬜ 待认领（模式 A） |
| #32 | 全身型重症肌无力 | Generalized Myasthenia Gravis | 神经系统与神经肌肉疾病 | `myasthenia-gravis-workbench` | ⬜ 待认领（模式 A） |
| #33 | Gitelman综合征 | Gitelman Syndrome | 肾脏与泌尿系统疾病 | `gitelman-workbench` | ⬜ 待认领（模式 A） |
| #34 | 戊二酸血症I型 | Glutaric Acidemia Type I | 内分泌与遗传代谢病 | `glutaric-acidemia-1-workbench` | ⬜ 待认领（模式 A） |
| #35 | 糖原累积病（I型、Ⅱ型） | Glycogen Storage Disease (Type I, II) | 内分泌与遗传代谢病 | `glycogen-storage-disease-workbench` | ⬜ 待认领（模式 A） |
| #36 | 血友病 | Hemophilia | 血液与造血系统疾病 | `hemophilia-workbench` | ⬜ 待认领（模式 A） |
| #37 | 肝豆状核变性 | Hepatolenticular Degeneration (Wilson Disease) | 消化与肝胆系统疾病 | `wilson-disease-workbench` | ⬜ 待认领（模式 A） |
| #38 | 遗传性血管性水肿 | Hereditary Angioedema (HAE) | 风湿免疫与自身炎症性疾病 | `hae-workbench` | ⬜ 待认领（模式 A） |
| #39 | 遗传性大疱性表皮松解症 | Hereditary Epidermolysis Bullosa | 皮肤与结缔组织疾病 | `epidermolysis-bullosa-workbench` | ⬜ 待认领（模式 A） |
| #40 | 遗传性果糖不耐受症 | Hereditary Fructose Intolerance | 内分泌与遗传代谢病 | `hereditary-fructose-intolerance-workbench` | ⬜ 待认领（模式 A） |
| #41 | 遗传性低镁血症 | Hereditary Hypomagnesemia | 肾脏与泌尿系统疾病 | `hereditary-hypomagnesemia-workbench` | ⬜ 待认领（模式 A） |
| #42 | 遗传性多发脑梗死性痴呆 | Hereditary Multi-infarct Dementia (Cerebral Autosomal Dominant Arteriopathy with Subcortical Infarcts and Leukoencephalopathy, CADASIL) | 神经系统与神经肌肉疾病 | `cadasil-workbench` | ⬜ 待认领（模式 A） |
| #43 | 遗传性痉挛性截瘫 | Hereditary Spastic Paraplegia | 神经系统与神经肌肉疾病 | `hereditary-spastic-paraplegia-workbench` | ⬜ 待认领（模式 A） |
| #44 | 全羧化酶合成酶缺乏症 | Holocarboxylase Synthetase Deficiency | 内分泌与遗传代谢病 | `holocarboxylase-synthetase-deficienc-workbench` | ⬜ 待认领（模式 A） |
| #45 | 同型半胱氨酸血症 | Homocysteinemia | 内分泌与遗传代谢病 | `homocysteinemia-workbench` | ⬜ 待认领（模式 A） |
| #46 | 纯合子家族性高胆固醇血症 | Homozygous Hypercholesterolemia | 内分泌与遗传代谢病 | `homozygous-fh-workbench` | ⬜ 待认领（模式 A） |
| #47 | 亨廷顿舞蹈病 | Huntington Disease | 神经系统与神经肌肉疾病 | `huntington-disease-workbench` | ⬜ 待认领（模式 A） |
| #48 | HHH综合征 | Hyperornithinaemia-Hyperammonaemia-Homocitrullinuria Syndrome | 内分泌与遗传代谢病 | `hhh-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #49 | 高苯丙氨酸血症 | Hyperphenylalaninemia | 内分泌与遗传代谢病 | `hyperphenylalaninemia-workbench` | ⬜ 待认领（模式 A） |
| #50 | 低碱性磷酸酶血症 | Hypophosphatasia | 骨骼与肌肉发育疾病 | `hypophosphatasia-workbench` | ⬜ 待认领（模式 A） |
| #51 | 低磷性佝偻病 | Hypophosphatemic Rickets | 骨骼与肌肉发育疾病 | `hypophosphatemic-rickets-workbench` | ⬜ 待认领（模式 A） |
| #52 | 特发性心肌病 | Idiopathic Cardiomyopathy | 心血管系统疾病 | `idiopathic-cardiomyopathy-workbench` | ⬜ 待认领（模式 A） |
| #53 | 特发性低促性腺激素性性腺功能减退症 | Idiopathic Hypogonadotropic Hypogonadism | 内分泌与遗传代谢病 | `ihh-workbench` | ⬜ 待认领（模式 A） |
| #54 | 特发性肺动脉高压 | Idiopathic Pulmonary Arterial Hypertension | 心血管系统疾病 | `ipah-workbench` | ⬜ 待认领（模式 A） |
| #55 | 特发性肺纤维化 | Idiopathic Pulmonary Fibrosis | 呼吸与胸科疾病 | `ipf-workbench` | ⬜ 待认领（模式 A）（关联参考 `pf-ild-workbench`（进行性纤维化性间质性肺疾病）） |
| #56 | IgG4相关性疾病 | IgG4 related Disease | 风湿免疫与自身炎症性疾病 | `igg4-rd-workbench` | ⬜ 待认领（模式 A） |
| #57 | 先天性胆汁酸合成障碍 | Inborn Errors of Bile Acid Synthesis | 消化与肝胆系统疾病 | `inborn-errors-of-bile-acid-synthesis-workbench` | ⬜ 待认领（模式 A） |
| #58 | 异戊酸血症 | Isovaleric Acidemia | 内分泌与遗传代谢病 | `isovaleric-acidemia-workbench` | ⬜ 待认领（模式 A） |
| #59 | 卡尔曼综合征 | Kallmann Syndrome | 内分泌与遗传代谢病 | `kallmann-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #61 | 莱伦氏综合征 | Laron Syndrome | 内分泌与遗传代谢病 | `laron-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #62 | Leber遗传性视神经病变 | Leber Hereditary Optic Neuropathy | 眼科疾病 | `lhon-workbench` | ⬜ 待认领（模式 A） |
| #63 | 长链3-羟酰基辅酶A脱氢酶缺乏症 | Long Chain 3-hydroxyacyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `lchad-workbench` | ⬜ 待认领（模式 A） |
| #64 | 淋巴管肌瘤病 | Lymphangioleiomyomatosis (LAM) | 呼吸与胸科疾病 | `lam-workbench` | ⬜ 待认领（模式 A） |
| #65 | 赖氨酸尿蛋白不耐受症 | Lysinuric Protein Intolerance | 内分泌与遗传代谢病 | `lysinuric-protein-intolerance-workbench` | ⬜ 待认领（模式 A） |
| #66 | 溶酶体酸性脂肪酶缺乏症 | Lysosomal Acid Lipase Deficiency | 内分泌与遗传代谢病 | `lysosomal-acid-lipase-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #67 | 枫糖尿症 | Maple Syrup Urine Disease | 内分泌与遗传代谢病 | `maple-syrup-urine-disease-workbench` | ⬜ 待认领（模式 A） |
| #68 | 马凡综合征 | Marfan Syndrome | 皮肤与结缔组织疾病 | `marfan-workbench` | ⬜ 待认领（模式 A） |
| #69 | McCune-Albright综合征 | McCune-Albright Syndrome | 骨骼与肌肉发育疾病 | `mccune-albright-workbench` | ⬜ 待认领（模式 A） |
| #70 | 中链酰基辅酶A脱氢酶缺乏症 | Medium Chain Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `mcadd-workbench` | ⬜ 待认领（模式 A） |
| #71 | 甲基丙二酸血症 | Methylmalonic Acidemia | 内分泌与遗传代谢病 | `mma-workbench` | ⬜ 待认领（模式 A） |
| #72 | 线粒体脑肌病 | Mitochondrial Encephalomyopathy | 神经系统与神经肌肉疾病 | `mitochondrial-encephalomyopathy-workbench` | ⬜ 待认领（模式 A） |
| #73 | 黏多糖贮积症 | Mucopolysaccharidosis | 内分泌与遗传代谢病 | `mps-workbench` | ⬜ 待认领（模式 A） |
| #74 | 多灶性运动神经病 | Multifocal Motor Neuropathy | 神经系统与神经肌肉疾病 | `mmn-workbench` | ⬜ 待认领（模式 A） |
| #75 | 多种酰基辅酶A脱氢酶缺乏症 | Multiple Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `madd-workbench` | ⬜ 待认领（模式 A） |
| #76 | 多发性硬化 | Multiple Sclerosis | 神经系统与神经肌肉疾病 | `multiple-sclerosis-workbench` | ⬜ 待认领（模式 A） |
| #77 | 多系统萎缩 | Multiple System Atrophy | 神经系统与神经肌肉疾病 | `msa-workbench` | ⬜ 待认领（模式 A） |
| #78 | 肌强直性营养不良 | Myotonic Dystrophy | 神经系统与神经肌肉疾病 | `myotonic-dystrophy-workbench` | ⬜ 待认领（模式 A） |
| #79 | N-乙酰谷氨酸合成酶缺乏症 | N-acetylglutamate Synthase Deficiency | 内分泌与遗传代谢病 | `nags-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #80 | 新生儿糖尿病 | Neonatal Diabetes Mellitus | 内分泌与遗传代谢病 | `neonatal-diabetes-mellitus-workbench` | ⬜ 待认领（模式 A） |
| #81 | 视神经脊髓炎 | Neuromyelitis Optica | 神经系统与神经肌肉疾病 | `nmo-workbench` | ⬜ 待认领（模式 A） |
| #82 | 尼曼匹克病 | Niemann-Pick Disease | 内分泌与遗传代谢病 | `niemann-pick-workbench` | ⬜ 待认领（模式 A） |
| #83 | 非综合征性耳聋 | Non-Syndromic Deafness | 耳鼻喉及其他 | `non-syndromic-deafness-workbench` | ⬜ 待认领（模式 A） |
| #84 | Noonan综合征 | Noonan Syndrome | 多系统综合征与发育异常 | `noonan-workbench` | ⬜ 待认领（模式 A） |
| #85 | 鸟氨酸氨甲酰基转移酶缺乏症 | Ornithine Transcarbamylase Deficiency | 内分泌与遗传代谢病 | `otc-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #86 | 成骨不全症（脆骨病） | Osteogenesis Imperfecta (Brittle Bone Disease) | 骨骼与肌肉发育疾病 | `osteogenesis-imperfecta-workbench` | ⬜ 待认领（模式 A） |
| #87 | 帕金森病（青年型、早发型） | Parkinson Disease (Young-onset, Early-onset) | 神经系统与神经肌肉疾病 | `early-onset-parkinson-workbench` | ⬜ 待认领（模式 A） |
| #88 | 阵发性睡眠性血红蛋白尿 | Paroxysmal Nocturnal Hemoglobinuria | 血液与造血系统疾病 | `pnh-workbench` | ⬜ 待认领（模式 A） |
| #89 | 黑斑息肉综合征 | Peutz-Jeghers Syndrome | 消化与肝胆系统疾病 | `peutz-jeghers-workbench` | ⬜ 待认领（模式 A） |
| #90 | 苯丙酮尿症 | Phenylketonuria | 内分泌与遗传代谢病 | `pku-workbench` | ⬜ 待认领（模式 A） |
| #91 | POEMS综合征 | POEMS Syndrome | 血液与造血系统疾病 | `poems-workbench` | ⬜ 待认领（模式 A） |
| #92 | 卟啉病 | Porphyria | 内分泌与遗传代谢病 | `porphyria-workbench` | ⬜ 待认领（模式 A） |
| #93 | Prader-Willi综合征 | Prader-Willi Syndrome | 多系统综合征与发育异常 | `prader-willi-workbench` | ⬜ 待认领（模式 A） |
| #94 | 原发性联合免疫缺陷 | Primary Combined Immune Deficiency | 风湿免疫与自身炎症性疾病 | `primary-combined-immune-deficiency-workbench` | ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| #95 | 原发性遗传性肌张力不全 | Primary Hereditary Dystonia | 神经系统与神经肌肉疾病 | `primary-hereditary-dystonia-workbench` | ⬜ 待认领（模式 A） |
| #97 | 进行性家族性肝内胆汁淤积症 | Progressive Familial Intrahepatic Cholestasis | 消化与肝胆系统疾病 | `pfic-workbench` | ⬜ 待认领（模式 A） |
| #98 | 进行性肌营养不良 | Progressive Muscular Dystrophy | 神经系统与神经肌肉疾病 | `dmd-pmd-workbench` | ⬜ 待认领（模式 A） |
| #99 | 丙酸血症 | Propionic Acidemia | 内分泌与遗传代谢病 | `propionic-acidemia-workbench` | ⬜ 待认领（模式 A） |
| #100 | 肺泡蛋白沉积症 | Pulmonary Alveolar Proteinosis | 呼吸与胸科疾病 | `pap-workbench` | ⬜ 待认领（模式 A） |
| #101 | 肺囊性纤维化 | Pulmonary Cystic Fibrosis | 呼吸与胸科疾病 | `cystic-fibrosis-workbench` | ⬜ 待认领（模式 A） |
| #102 | 视网膜色素变性 | Retinitis Pigmentosa | 眼科疾病 | `retinitis-pigmentosa-workbench` | ⬜ 待认领（模式 A） |
| #103 | 视网膜母细胞瘤 | Retinoblastoma | 肿瘤与罕见实体瘤 | `retinoblastoma-workbench` | ⬜ 待认领（模式 A） |
| #104 | 重症先天性粒细胞缺乏症 | Severe Congenital Neutropenia | 血液与造血系统疾病 | `scn-workbench` | ⬜ 待认领（模式 A） |
| #105 | 婴儿严重肌阵挛性癫痫（Dravet综合征） | Severe Myoclonic Epilepsy in Infancy (Dravet Syndrome) | 神经系统与神经肌肉疾病 | `dravet-workbench` | ⬜ 待认领（模式 A） |
| #106 | 镰刀型细胞贫血病 | Sickle Cell Disease | 血液与造血系统疾病 | `sickle-cell-workbench` | ⬜ 待认领（模式 A） |
| #107 | Silver-Russell综合征 | Silver-Russell Syndrome | 多系统综合征与发育异常 | `silver-russell-workbench` | ⬜ 待认领（模式 A） |
| #108 | 谷固醇血症 | Sitosterolemia | 内分泌与遗传代谢病 | `sitosterolemia-workbench` | ⬜ 待认领（模式 A） |
| #109 | 脊髓延髓肌萎缩症（肯尼迪病） | Spinal and Bulbar Muscular Atrophy (Kennedy Disease) | 神经系统与神经肌肉疾病 | `kennedy-disease-workbench` | ⬜ 待认领（模式 A） |
| #110 | 脊髓性肌萎缩症 | Spinal Muscular Atrophy | 神经系统与神经肌肉疾病 | `sma-workbench` | ⬜ 待认领（模式 A） |
| #111 | 脊髓小脑性共济失调 | Spinocerebellar Ataxia | 神经系统与神经肌肉疾病 | `sca-workbench` | ⬜ 待认领（模式 A） |
| #112 | 系统性硬化症 | Systemic Sclerosis | 风湿免疫与自身炎症性疾病 | `systemic-sclerosis-workbench` | ⬜ 待认领（模式 A） |
| #113 | 四氢生物蝶呤缺乏症 | Tetrahydrobiopterin Deficiency | 内分泌与遗传代谢病 | `bh4-deficiency-workbench` | ⬜ 待认领（模式 A） |
| #115 | 原发性酪氨酸血症 | Tyrosinemia | 内分泌与遗传代谢病 | `tyrosinemia-workbench` | ⬜ 待认领（模式 A） |
| #116 | 极长链酰基辅酶A脱氢酶缺乏症 | Very Long Chain Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `vlcad-workbench` | ⬜ 待认领（模式 A） |
| #117 | 威廉姆斯综合征 | Williams Syndrome | 多系统综合征与发育异常 | `williams-syndrome-workbench` | ⬜ 待认领（模式 A） |
| #118 | 湿疹血小板减少伴免疫缺陷综合征 | Wiskott-Aldrich Syndrome | 风湿免疫与自身炎症性疾病 | `wiskott-aldrich-workbench` | ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| #119 | X-连锁肾上腺脑白质营养不良 | X-linked Adrenoleukodystrophy | 神经系统与神经肌肉疾病 | `x-ald-workbench` | ⬜ 待认领（模式 A） |
| #120 | X-连锁无丙种球蛋白血症 | X-linked Agammaglobulinemia | 风湿免疫与自身炎症性疾病 | `xla-workbench` | ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| #121 | X-连锁淋巴增生症 | X-linked Lymphoproliferative Disease | 风湿免疫与自身炎症性疾病 | `xlp-workbench` | ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |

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
