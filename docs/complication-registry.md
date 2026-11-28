# 并发症登记册（唯一事实源 · v0 初版）

- 建立：2026-11-18，依据《并发症工作台产品线立项评估》（2026-11-18，Codex/sam2，结论：有条件做）与用户 2026-11-18 21:41 拍板（消化道出血排入队列、位于脑梗死之后，先补登记册前置）。
- 用途：并发症方向的唯一登记与去重闸门。任何并发症新仓/新模块开工前，必须先查本册 + 全组织仓库列表 + Issue 搜索 + 别名核对；状态为 unknown/stale 的条目一律视为「不得建新仓」，先人工核实。
- 落位计划：本地为初版存档；消化道出血启动前，由流水线看守将本册落入组织 `.github` 仓 `docs/complication-registry.md` 并 commit+push，此后以仓内版本为事实源、本地为镜像。
- 状态机：`proposed → researching → approved → active → released → retired`；另有 `split-required`（总题太宽、不可直接交付，须拆分管理）与 `deferred`（明确缓行）。
- 每条必填：canonical ID、名称、别名、范围、主要病种群、状态、仓库/包名、最后核验时间、来源版本、复用位置、负责人。

## 条目

| ID | 名称 | 别名/近义 | 范围一句话 | 主要病种群 | 状态 | 仓库/包名 | 来源版本（初筛） | 复用位置 |
|---|---|---|---|---|---|---|---|---|
| CX-001 | 消化道出血 | GI bleeding、上消化道出血、下消化道出血 | 患者/照护者识别需立即求助的出血表现＋结构化就诊信息摘要；不诊断、不分级、不给药 | 消化道肿瘤、溃疡/肝病、血液病、抗栓治疗人群 | **active（试点首项，排脑梗死之后；开发中）** | gastrointestinal-bleeding-workbenchxyb-openharness-dsh-plugins/gastrointestinal-bleeding-workbench | ACG 2021 上消化道出血指南；WSES 2020 | 独立台试点；疾病台后续引用同一内容版本 |
| CX-002 | 感染（总题） | 感染、治疗相关感染 | 总题太宽，不可直接交付；须拆为具体条目（如 CX-003）或定义为「治疗相关感染风险识别」 | 肿瘤/免疫抑制、术后、慢病、导管人群 | split-required | — | — | — |
| CX-003 | 脓毒症/严重感染风险 | sepsis、严重感染 | 患者端只做紧急求助提示与信息交接，不做脓毒症自诊 | 感染高风险群、肿瘤、慢病、术后、老年/免疫低下 | proposed | — | SSC 2021 | 待评估 |
| CX-004 | 梗阻（总题） | obstruction | 不是单一疾病，不可混器官交付；按器官拆独立条目 | 消化道/泌尿道/胆道肿瘤、术后、结石 | split-required | — | — | — |
| CX-005 | 恶性肠梗阻 | MBO、肠梗阻 | 晚期肿瘤肠梗阻的识别与照护信息；姑息目标差异大，边界复杂 | 卵巢、结直肠、胃、胰胆等晚期肿瘤 | **released（`v0.1.0` 已交付 · 小通宝 MboPal · [Issue #175](https://github.com/xyb-openharness-dsh-plugins/.github/issues/175)）** | [malignant-bowel-obstruction-workbench](https://github.com/xyb-openharness-dsh-plugins/malignant-bowel-obstruction-workbench) | ESGE / MASCC / ESMO | 独立工作台已交付（DSH 装机） |
| CX-006 | 发热性中性粒细胞减少 | FN、粒缺伴发热 | 化疗/血液肿瘤人群的高时效求助提示；依治疗团队个体化指示 | 化疗/血液肿瘤、移植 | proposed（第二候选） | — | ASCO/IDSA 2018 更新；SEOM 2018 | 待首项验收后评估 |
| CX-007 | 静脉血栓栓塞 | VTE、深静脉血栓、肺栓塞、导管相关性血栓 CRT | 识别与交接为主；预防与治疗内容不进患者台 | 肿瘤、手术/制动、妊娠、既往血栓 | **released（`v0.1.0` 已交付 · 小栓宝 VtePal · [Issue #180](https://github.com/xyb-openharness-dsh-plugins/.github/issues/180)）** | [vte-workbench](https://github.com/xyb-openharness-dsh-plugins/vte-workbench) | ASH 2021（癌症人群） | 独立工作台已交付（DSH 装机） |
| CX-008 | 急性肾损伤 | AKI | 患者自评局限大（需化验/尿量/基线），定位待论证 | 慢病、感染、肿瘤治疗、术后、老年 | proposed | — | KDIGO 2012（更新状态待核） | 待评估 |
| CX-009 | 消化道穿孔 | perforation | 极强急诊属性、相对专科，优先级低 | 溃疡、消化道肿瘤、炎症、术后 | proposed | — | WSES 2020 | 待评估 |
| CX-010 | 谵妄/急性意识改变 | delirium | 照护者发现为主；须排除急性原因 | 老年、肿瘤、感染、术后 | proposed | — | ESMO 2018（成人癌症） | 待评估 |
| CX-011 | 疼痛危象/剧痛 | 疼痛危象 | 按新发/突变/伴随危险信号分层；不做镇痛用药推荐 | 癌症、术后、神经病理性疼痛等 | **released（`v0.1.0` 已交付 · 小镇痛宝 PainPal · [Issue #185](https://github.com/xyb-openharness-dsh-plugins/.github/issues/185)）** | [pain-crisis-workbench](https://github.com/xyb-openharness-dsh-plugins/pain-crisis-workbench) | NCCN Adult Cancer Pain / ESMO | 独立工作台已交付（DSH 装机） |
| CX-012 | 恶病质/营养不良 | cachexia | 急症性弱，更适合疾病台共用长期管理模块 | 肿瘤、慢性器官病 | **released（`v0.1.0` 已交付 · 小营宝 CachexPal · [Issue #186](https://github.com/xyb-openharness-dsh-plugins/.github/issues/186)）** | [cachexia-workbench](https://github.com/xyb-openharness-dsh-plugins/cachexia-workbench) | ESMO 2021（癌症恶病质） | 独立工作台已交付（DSH 装机） |
| CX-013 | 黄疸/胆道梗阻 | 胆道梗阻 | 拆症状识别与病因；专科差异大 | 胰胆/肝/壶腹肿瘤、胆石症、肝病 | **released（`v0.1.0` 已交付 · 小清胆宝 BiliObsPal · [Issue #187](https://github.com/xyb-openharness-dsh-plugins/.github/issues/187)）** | [biliary-obstruction-workbench](https://github.com/xyb-openharness-dsh-plugins/biliary-obstruction-workbench) | ACG / ESGE / TG18 | 独立工作台已交付（DSH 装机） |
| CX-014 | 其他低频高危（组） | 高钙血症、肿瘤溶解综合征、心包填塞、免疫治疗相关肺炎/心肌炎、过敏/输注反应、癫痫持续状态 | 拆分为 6 项独立急症工作台：`CX-014A` 肿瘤溶解综合征（`tls-workbench` · #189）、`CX-014B` 免疫治疗不良反应 irAE（`irae-workbench` · #190）、`CX-014C` 恶性高钙血症（`hypercalcemia-workbench` · #191）、`CX-014D` 心包填塞（`cardiac-tamponade-workbench` · #192）、`CX-014E` 严重过敏与输注反应（`infusion-reaction-workbench` · #193）、`CX-014F` 癫痫持续状态（`status-epilepticus-workbench` · #194） | 特定肿瘤/治疗人群 | **released（6 项 `v0.1.0` 全部已交付 · DSH 已装机）** | [tls-workbench](https://github.com/xyb-openharness-dsh-plugins/tls-workbench) 等 6 仓 | ASCO / ESMO / NCCN / BSH | 6 个独立工作台均已交付（DSH 装机） |

## 边界备忘

- 脑梗死不是并发症条目：它是用户 2026-11-18 定性的「第一个急症工作台」（慢病队列第 1 项、双重属性），其卒中专属症状/时效规则由原台负责；并发症台可复用其急症安全壳与交接组件概念，但不得复制其内容、不得取代其定位。
- 患者版安全口径（全条目通用）：先急诊后记录、安全出口首屏可达、不诊断、不输出分诊分数/低风险结论、不给用药建议；指南阈值转译为患者语言前须临床审阅与地区适配。
- 最后核验时间：2026-11-18（初版建立，来源为评估报告初筛；发生率数字多数未取得，指南 2026 现行版本状态待逐项复核）。
