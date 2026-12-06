# 中国官方罕见病目录（第一批 121 种 + 第二批 86 种 = 207 种）全量清单与专科分布

> 数据来源：国家卫生健康委等部门联合发布《第一批罕见病目录》（2018 年，121 种）与《第二批罕见病目录》（2023 年，86 种，对应《86 个罕见病病种诊疗指南（2025 年版）》）。
> 更新日期：2026-12-06

## 一、核心统计概览

| 总收录病种数 | 第一批（2018 年） | 第二批（2023 年） | 涵盖主要专科/系统 | 占比最高专科 |
| --- | --- | --- | --- | --- |
| **207 种** | **121 种** | **86 种** | **14 个大类** | **内分泌与遗传代谢病（52 种，25.1%）** |

## 二、14 个主要专科/疾病系统分布

| 主要所属专科/疾病系统 | 第一批（2018 年） | 第二批（2023 年） | 合计（种） | 占比 |
| --- | ---: | ---: | ---: | ---: |
| 内分泌与遗传代谢病 | 44 | 8 | 52 | 25.1% |
| 神经系统与神经肌肉疾病 | 23 | 10 | 33 | 15.9% |
| 血液与造血系统疾病 | 11 | 12 | 23 | 11.1% |
| 肿瘤与罕见实体瘤 | 1 | 18 | 19 | 9.2% |
| 风湿免疫与自身炎症性疾病 | 8 | 9 | 17 | 8.2% |
| 多系统综合征与发育异常 | 6 | 5 | 11 | 5.3% |
| 消化与肝胆系统疾病 | 4 | 7 | 11 | 5.3% |
| 骨骼与肌肉发育疾病 | 6 | 2 | 8 | 3.9% |
| 皮肤与结缔组织疾病 | 3 | 4 | 7 | 3.4% |
| 心血管系统疾病 | 4 | 3 | 7 | 3.4% |
| 眼科疾病 | 2 | 5 | 7 | 3.4% |
| 呼吸与胸科疾病 | 4 | 2 | 6 | 2.9% |
| 肾脏与泌尿系统疾病 | 4 | 0 | 4 | 1.9% |
| 耳鼻喉及其他 | 1 | 1 | 2 | 1.0% |
| **总计** | **121** | **86** | **207** | **100.0%** |

## 三、第一批（2018 年 · 121 种）与已有仓库交叉核验

- **已由既有工作台直接覆盖（5 项）**：
  1. `#16 Castleman病` → `castleman-workbench`（NCCN #29）
  2. `#26 Erdheim-Chester病` → `histiocytic-neoplasms-workbench`（NCCN #33，含 ECD）
  3. `#60 朗格汉斯组织细胞增生症` → `histiocytic-neoplasms-workbench`（NCCN #33，含 LCH）
  4. `#96 原发性轻链型淀粉样变` → `light-chain-amyloidosis-workbench`（NCCN #30）
  5. `#114 结节性硬化症` → `xfb-workbench`（`@xyb-community/tsc-workbench` · `v0.1.0` · DSH 已装机 · Issue `#195`）
- **净增全新待开发工作台（116 项）**：均适用 **模式 A（0 仓全新净起盘 M0–M7）**；其中 `#55 特发性肺纤维化`（关联 `pf-ild-workbench`）与 `#94/#118/#120/#121`（关联 `primary-immunodeficiency-workbench`）已加注谱系关联参考。

## 四、207 种罕见病分类全表

| 总序号 | 批次 | 批内序号 | 中文名 | 英文名 | 主要所属专科/疾病系统 | 建议仓库 / 覆盖状态 |
| ---: | --- | ---: | --- | --- | --- | --- |
| 1 | 第一批（2018年） | 1 | 21-羟化酶缺乏症 | 21-Hydroxylase Deficiency | 内分泌与遗传代谢病 | `21-hydroxylase-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 2 | 第一批（2018年） | 2 | 白化病 | Albinism | 皮肤与结缔组织疾病 | `albinism-workbench` · ⬜ 待认领（模式 A） |
| 3 | 第一批（2018年） | 3 | Alport综合征 | Alport Syndrome | 肾脏与泌尿系统疾病 | `alport-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 4 | 第一批（2018年） | 4 | 肌萎缩侧索硬化 | Amyotrophic Lateral Sclerosis | 神经系统与神经肌肉疾病 | `als-workbench` · ⬜ 待认领（模式 A） |
| 5 | 第一批（2018年） | 5 | Angelman氏症候群（天使综合征） | Angelman Syndrome | 多系统综合征与发育异常 | `angelman-workbench` · ⬜ 待认领（模式 A） |
| 6 | 第一批（2018年） | 6 | 精氨酸酶缺乏症 | Arginase Deficiency | 内分泌与遗传代谢病 | `arginase-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 7 | 第一批（2018年） | 7 | 热纳综合征（窒息性胸腔失养症） | Asphyxiating Thoracic Dystrophy (Jeune Syndrome) | 骨骼与肌肉发育疾病 | `jeune-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 8 | 第一批（2018年） | 8 | 非典型溶血性尿毒症 | Atypical Hemolytic Uremic Syndrome | 肾脏与泌尿系统疾病 | `ahus-workbench` · ⬜ 待认领（模式 A） |
| 9 | 第一批（2018年） | 9 | 自身免疫性脑炎 | Autoimmune Encephalitis | 神经系统与神经肌肉疾病 | `autoimmune-encephalitis-workbench` · ⬜ 待认领（模式 A） |
| 10 | 第一批（2018年） | 10 | 自身免疫性垂体炎 | Autoimmune Hypophysitis | 内分泌与遗传代谢病 | `autoimmune-hypophysitis-workbench` · ⬜ 待认领（模式 A） |
| 11 | 第一批（2018年） | 11 | 自身免疫性胰岛素受体病 | Autoimmune Insulin Receptopathy (Type B insulin resistance) | 内分泌与遗传代谢病 | `type-b-insulin-resistance-workbench` · ⬜ 待认领（模式 A） |
| 12 | 第一批（2018年） | 12 | β-酮硫解酶缺乏症 | Beta-ketothiolase Deficiency | 内分泌与遗传代谢病 | `beta-ketothiolase-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 13 | 第一批（2018年） | 13 | 生物素酶缺乏症 | Biotinidase Deficiency | 内分泌与遗传代谢病 | `biotinidase-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 14 | 第一批（2018年） | 14 | 心脏离子通道病 | Cardiac Ion Channelopathies | 心血管系统疾病 | `cardiac-ion-channelopathies-workbench` · ⬜ 待认领（模式 A） |
| 15 | 第一批（2018年） | 15 | 原发性肉碱缺乏症 | Carnitine Deficiency | 内分泌与遗传代谢病 | `carnitine-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 16 | 第一批（2018年） | 16 | Castleman病 | Castleman Disease | 血液与造血系统疾病 | `castleman-workbench` · 🔵 已由 NCCN #29 `castleman-workbench` 覆盖 |
| 17 | 第一批（2018年） | 17 | 腓骨肌萎缩症 | Charcot-Marie-Tooth Disease | 神经系统与神经肌肉疾病 | `cmt-workbench` · ⬜ 待认领（模式 A） |
| 18 | 第一批（2018年） | 18 | 瓜氨酸血症 | Citrullinemia | 内分泌与遗传代谢病 | `citrullinemia-workbench` · ⬜ 待认领（模式 A） |
| 19 | 第一批（2018年） | 19 | 先天性肾上腺发育不良 | Congenital Adrenal Hypoplasia | 内分泌与遗传代谢病 | `congenital-adrenal-hypoplasia-workbench` · ⬜ 待认领（模式 A） |
| 20 | 第一批（2018年） | 20 | 先天性高胰岛素性低血糖血症 | Congenital Hyperinsulinemic Hypoglycemia | 内分泌与遗传代谢病 | `congenital-hyperinsulinemic-hypoglyc-workbench` · ⬜ 待认领（模式 A） |
| 21 | 第一批（2018年） | 21 | 先天性肌无力综合征 | Congenital Myasthenic Syndrome | 神经系统与神经肌肉疾病 | `congenital-myasthenic-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 22 | 第一批（2018年） | 22 | 先天性肌强直（非营养不良性肌强直综合征） | Congenital Myotonia Syndrome (Non-Dystrophic Myotonia, NDM) | 神经系统与神经肌肉疾病 | `congenital-myotonia-workbench` · ⬜ 待认领（模式 A） |
| 23 | 第一批（2018年） | 23 | 先天性脊柱侧弯 | Congenital Scoliosis | 骨骼与肌肉发育疾病 | `congenital-scoliosis-workbench` · ⬜ 待认领（模式 A） |
| 24 | 第一批（2018年） | 24 | 冠状动脉扩张病 | Coronary Artery Ectasia | 心血管系统疾病 | `coronary-artery-ectasia-workbench` · ⬜ 待认领（模式 A） |
| 25 | 第一批（2018年） | 25 | 先天性纯红细胞再生障碍性贫血 | Diamond-Blackfan Anemia | 血液与造血系统疾病 | `diamond-blackfan-anemia-workbench` · ⬜ 待认领（模式 A） |
| 26 | 第一批（2018年） | 26 | Erdheim-Chester病 | Erdheim-Chester Disease | 血液与造血系统疾病 | `histiocytic-neoplasms-workbench` · 🔵 已由 NCCN #33 `histiocytic-neoplasms-workbench`（含 ECD）覆盖 |
| 27 | 第一批（2018年） | 27 | 法布雷病 | Fabry Disease | 内分泌与遗传代谢病 | `fabry-disease-workbench` · ⬜ 待认领（模式 A） |
| 28 | 第一批（2018年） | 28 | 家族性地中海热 | Familial Mediterranean Fever | 风湿免疫与自身炎症性疾病 | `fmf-workbench` · ⬜ 待认领（模式 A） |
| 29 | 第一批（2018年） | 29 | 范可尼贫血 | Fanconi Anemia | 血液与造血系统疾病 | `fanconi-anemia-workbench` · ⬜ 待认领（模式 A） |
| 30 | 第一批（2018年） | 30 | 半乳糖血症 | Galactosemia | 内分泌与遗传代谢病 | `galactosemia-workbench` · ⬜ 待认领（模式 A） |
| 31 | 第一批（2018年） | 31 | 戈谢病 | Gaucher's Disease | 内分泌与遗传代谢病 | `gaucher-s-disease-workbench` · ⬜ 待认领（模式 A） |
| 32 | 第一批（2018年） | 32 | 全身型重症肌无力 | Generalized Myasthenia Gravis | 神经系统与神经肌肉疾病 | `myasthenia-gravis-workbench` · ⬜ 待认领（模式 A） |
| 33 | 第一批（2018年） | 33 | Gitelman综合征 | Gitelman Syndrome | 肾脏与泌尿系统疾病 | `gitelman-workbench` · ⬜ 待认领（模式 A） |
| 34 | 第一批（2018年） | 34 | 戊二酸血症I型 | Glutaric Acidemia Type I | 内分泌与遗传代谢病 | `glutaric-acidemia-1-workbench` · ⬜ 待认领（模式 A） |
| 35 | 第一批（2018年） | 35 | 糖原累积病（I型、Ⅱ型） | Glycogen Storage Disease (Type I, II) | 内分泌与遗传代谢病 | `glycogen-storage-disease-workbench` · ⬜ 待认领（模式 A） |
| 36 | 第一批（2018年） | 36 | 血友病 | Hemophilia | 血液与造血系统疾病 | `hemophilia-workbench` · ⬜ 待认领（模式 A） |
| 37 | 第一批（2018年） | 37 | 肝豆状核变性 | Hepatolenticular Degeneration (Wilson Disease) | 消化与肝胆系统疾病 | `wilson-disease-workbench` · ⬜ 待认领（模式 A） |
| 38 | 第一批（2018年） | 38 | 遗传性血管性水肿 | Hereditary Angioedema (HAE) | 风湿免疫与自身炎症性疾病 | `hae-workbench` · ⬜ 待认领（模式 A） |
| 39 | 第一批（2018年） | 39 | 遗传性大疱性表皮松解症 | Hereditary Epidermolysis Bullosa | 皮肤与结缔组织疾病 | `epidermolysis-bullosa-workbench` · ⬜ 待认领（模式 A） |
| 40 | 第一批（2018年） | 40 | 遗传性果糖不耐受症 | Hereditary Fructose Intolerance | 内分泌与遗传代谢病 | `hereditary-fructose-intolerance-workbench` · ⬜ 待认领（模式 A） |
| 41 | 第一批（2018年） | 41 | 遗传性低镁血症 | Hereditary Hypomagnesemia | 肾脏与泌尿系统疾病 | `hereditary-hypomagnesemia-workbench` · ⬜ 待认领（模式 A） |
| 42 | 第一批（2018年） | 42 | 遗传性多发脑梗死性痴呆 | Hereditary Multi-infarct Dementia (Cerebral Autosomal Dominant Arteriopathy with Subcortical Infarcts and Leukoencephalopathy, CADASIL) | 神经系统与神经肌肉疾病 | `cadasil-workbench` · ⬜ 待认领（模式 A） |
| 43 | 第一批（2018年） | 43 | 遗传性痉挛性截瘫 | Hereditary Spastic Paraplegia | 神经系统与神经肌肉疾病 | `hereditary-spastic-paraplegia-workbench` · ⬜ 待认领（模式 A） |
| 44 | 第一批（2018年） | 44 | 全羧化酶合成酶缺乏症 | Holocarboxylase Synthetase Deficiency | 内分泌与遗传代谢病 | `holocarboxylase-synthetase-deficienc-workbench` · ⬜ 待认领（模式 A） |
| 45 | 第一批（2018年） | 45 | 同型半胱氨酸血症 | Homocysteinemia | 内分泌与遗传代谢病 | `homocysteinemia-workbench` · ⬜ 待认领（模式 A） |
| 46 | 第一批（2018年） | 46 | 纯合子家族性高胆固醇血症 | Homozygous Hypercholesterolemia | 内分泌与遗传代谢病 | `homozygous-fh-workbench` · ⬜ 待认领（模式 A） |
| 47 | 第一批（2018年） | 47 | 亨廷顿舞蹈病 | Huntington Disease | 神经系统与神经肌肉疾病 | `huntington-disease-workbench` · ⬜ 待认领（模式 A） |
| 48 | 第一批（2018年） | 48 | HHH综合征 | Hyperornithinaemia-Hyperammonaemia-Homocitrullinuria Syndrome | 内分泌与遗传代谢病 | `hhh-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 49 | 第一批（2018年） | 49 | 高苯丙氨酸血症 | Hyperphenylalaninemia | 内分泌与遗传代谢病 | `hyperphenylalaninemia-workbench` · ⬜ 待认领（模式 A） |
| 50 | 第一批（2018年） | 50 | 低碱性磷酸酶血症 | Hypophosphatasia | 骨骼与肌肉发育疾病 | `hypophosphatasia-workbench` · ⬜ 待认领（模式 A） |
| 51 | 第一批（2018年） | 51 | 低磷性佝偻病 | Hypophosphatemic Rickets | 骨骼与肌肉发育疾病 | `hypophosphatemic-rickets-workbench` · ⬜ 待认领（模式 A） |
| 52 | 第一批（2018年） | 52 | 特发性心肌病 | Idiopathic Cardiomyopathy | 心血管系统疾病 | `idiopathic-cardiomyopathy-workbench` · ⬜ 待认领（模式 A） |
| 53 | 第一批（2018年） | 53 | 特发性低促性腺激素性性腺功能减退症 | Idiopathic Hypogonadotropic Hypogonadism | 内分泌与遗传代谢病 | `ihh-workbench` · ⬜ 待认领（模式 A） |
| 54 | 第一批（2018年） | 54 | 特发性肺动脉高压 | Idiopathic Pulmonary Arterial Hypertension | 心血管系统疾病 | `ipah-workbench` · ⬜ 待认领（模式 A） |
| 55 | 第一批（2018年） | 55 | 特发性肺纤维化 | Idiopathic Pulmonary Fibrosis | 呼吸与胸科疾病 | `ipf-workbench` · ⬜ 待认领（模式 A）（关联参考 `pf-ild-workbench`（进行性纤维化性间质性肺疾病）） |
| 56 | 第一批（2018年） | 56 | IgG4相关性疾病 | IgG4 related Disease | 风湿免疫与自身炎症性疾病 | `igg4-rd-workbench` · ⬜ 待认领（模式 A） |
| 57 | 第一批（2018年） | 57 | 先天性胆汁酸合成障碍 | Inborn Errors of Bile Acid Synthesis | 消化与肝胆系统疾病 | `inborn-errors-of-bile-acid-synthesis-workbench` · ⬜ 待认领（模式 A） |
| 58 | 第一批（2018年） | 58 | 异戊酸血症 | Isovaleric Acidemia | 内分泌与遗传代谢病 | `isovaleric-acidemia-workbench` · ⬜ 待认领（模式 A） |
| 59 | 第一批（2018年） | 59 | 卡尔曼综合征 | Kallmann Syndrome | 内分泌与遗传代谢病 | `kallmann-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 60 | 第一批（2018年） | 60 | 朗格汉斯组织细胞增生症 | Langerhans Cell Histiocytosis | 血液与造血系统疾病 | `histiocytic-neoplasms-workbench` · 🔵 已由 NCCN #33 `histiocytic-neoplasms-workbench`（含 LCH）覆盖 |
| 61 | 第一批（2018年） | 61 | 莱伦氏综合征 | Laron Syndrome | 内分泌与遗传代谢病 | `laron-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 62 | 第一批（2018年） | 62 | Leber遗传性视神经病变 | Leber Hereditary Optic Neuropathy | 眼科疾病 | `lhon-workbench` · ⬜ 待认领（模式 A） |
| 63 | 第一批（2018年） | 63 | 长链3-羟酰基辅酶A脱氢酶缺乏症 | Long Chain 3-hydroxyacyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `lchad-workbench` · ⬜ 待认领（模式 A） |
| 64 | 第一批（2018年） | 64 | 淋巴管肌瘤病 | Lymphangioleiomyomatosis (LAM) | 呼吸与胸科疾病 | `lam-workbench` · ⬜ 待认领（模式 A） |
| 65 | 第一批（2018年） | 65 | 赖氨酸尿蛋白不耐受症 | Lysinuric Protein Intolerance | 内分泌与遗传代谢病 | `lysinuric-protein-intolerance-workbench` · ⬜ 待认领（模式 A） |
| 66 | 第一批（2018年） | 66 | 溶酶体酸性脂肪酶缺乏症 | Lysosomal Acid Lipase Deficiency | 内分泌与遗传代谢病 | `lysosomal-acid-lipase-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 67 | 第一批（2018年） | 67 | 枫糖尿症 | Maple Syrup Urine Disease | 内分泌与遗传代谢病 | `maple-syrup-urine-disease-workbench` · ⬜ 待认领（模式 A） |
| 68 | 第一批（2018年） | 68 | 马凡综合征 | Marfan Syndrome | 皮肤与结缔组织疾病 | `marfan-workbench` · ⬜ 待认领（模式 A） |
| 69 | 第一批（2018年） | 69 | McCune-Albright综合征 | McCune-Albright Syndrome | 骨骼与肌肉发育疾病 | `mccune-albright-workbench` · ⬜ 待认领（模式 A） |
| 70 | 第一批（2018年） | 70 | 中链酰基辅酶A脱氢酶缺乏症 | Medium Chain Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `mcadd-workbench` · ⬜ 待认领（模式 A） |
| 71 | 第一批（2018年） | 71 | 甲基丙二酸血症 | Methylmalonic Acidemia | 内分泌与遗传代谢病 | `mma-workbench` · ⬜ 待认领（模式 A） |
| 72 | 第一批（2018年） | 72 | 线粒体脑肌病 | Mitochondrial Encephalomyopathy | 神经系统与神经肌肉疾病 | `mitochondrial-encephalomyopathy-workbench` · ⬜ 待认领（模式 A） |
| 73 | 第一批（2018年） | 73 | 黏多糖贮积症 | Mucopolysaccharidosis | 内分泌与遗传代谢病 | `mps-workbench` · ⬜ 待认领（模式 A） |
| 74 | 第一批（2018年） | 74 | 多灶性运动神经病 | Multifocal Motor Neuropathy | 神经系统与神经肌肉疾病 | `mmn-workbench` · ⬜ 待认领（模式 A） |
| 75 | 第一批（2018年） | 75 | 多种酰基辅酶A脱氢酶缺乏症 | Multiple Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `madd-workbench` · ⬜ 待认领（模式 A） |
| 76 | 第一批（2018年） | 76 | 多发性硬化 | Multiple Sclerosis | 神经系统与神经肌肉疾病 | `multiple-sclerosis-workbench` · ⬜ 待认领（模式 A） |
| 77 | 第一批（2018年） | 77 | 多系统萎缩 | Multiple System Atrophy | 神经系统与神经肌肉疾病 | `msa-workbench` · ⬜ 待认领（模式 A） |
| 78 | 第一批（2018年） | 78 | 肌强直性营养不良 | Myotonic Dystrophy | 神经系统与神经肌肉疾病 | `myotonic-dystrophy-workbench` · ⬜ 待认领（模式 A） |
| 79 | 第一批（2018年） | 79 | N-乙酰谷氨酸合成酶缺乏症 | N-acetylglutamate Synthase Deficiency | 内分泌与遗传代谢病 | `nags-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 80 | 第一批（2018年） | 80 | 新生儿糖尿病 | Neonatal Diabetes Mellitus | 内分泌与遗传代谢病 | `neonatal-diabetes-mellitus-workbench` · ⬜ 待认领（模式 A） |
| 81 | 第一批（2018年） | 81 | 视神经脊髓炎 | Neuromyelitis Optica | 神经系统与神经肌肉疾病 | `nmo-workbench` · ⬜ 待认领（模式 A） |
| 82 | 第一批（2018年） | 82 | 尼曼匹克病 | Niemann-Pick Disease | 内分泌与遗传代谢病 | `niemann-pick-workbench` · ⬜ 待认领（模式 A） |
| 83 | 第一批（2018年） | 83 | 非综合征性耳聋 | Non-Syndromic Deafness | 耳鼻喉及其他 | `non-syndromic-deafness-workbench` · ⬜ 待认领（模式 A） |
| 84 | 第一批（2018年） | 84 | Noonan综合征 | Noonan Syndrome | 多系统综合征与发育异常 | `noonan-workbench` · ⬜ 待认领（模式 A） |
| 85 | 第一批（2018年） | 85 | 鸟氨酸氨甲酰基转移酶缺乏症 | Ornithine Transcarbamylase Deficiency | 内分泌与遗传代谢病 | `otc-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 86 | 第一批（2018年） | 86 | 成骨不全症（脆骨病） | Osteogenesis Imperfecta (Brittle Bone Disease) | 骨骼与肌肉发育疾病 | `osteogenesis-imperfecta-workbench` · ⬜ 待认领（模式 A） |
| 87 | 第一批（2018年） | 87 | 帕金森病（青年型、早发型） | Parkinson Disease (Young-onset, Early-onset) | 神经系统与神经肌肉疾病 | `early-onset-parkinson-workbench` · ⬜ 待认领（模式 A） |
| 88 | 第一批（2018年） | 88 | 阵发性睡眠性血红蛋白尿 | Paroxysmal Nocturnal Hemoglobinuria | 血液与造血系统疾病 | `pnh-workbench` · ⬜ 待认领（模式 A） |
| 89 | 第一批（2018年） | 89 | 黑斑息肉综合征 | Peutz-Jeghers Syndrome | 消化与肝胆系统疾病 | `peutz-jeghers-workbench` · ⬜ 待认领（模式 A） |
| 90 | 第一批（2018年） | 90 | 苯丙酮尿症 | Phenylketonuria | 内分泌与遗传代谢病 | `pku-workbench` · ⬜ 待认领（模式 A） |
| 91 | 第一批（2018年） | 91 | POEMS综合征 | POEMS Syndrome | 血液与造血系统疾病 | `poems-workbench` · ⬜ 待认领（模式 A） |
| 92 | 第一批（2018年） | 92 | 卟啉病 | Porphyria | 内分泌与遗传代谢病 | `porphyria-workbench` · ⬜ 待认领（模式 A） |
| 93 | 第一批（2018年） | 93 | Prader-Willi综合征 | Prader-Willi Syndrome | 多系统综合征与发育异常 | `prader-willi-workbench` · ⬜ 待认领（模式 A） |
| 94 | 第一批（2018年） | 94 | 原发性联合免疫缺陷 | Primary Combined Immune Deficiency | 风湿免疫与自身炎症性疾病 | `primary-combined-immune-deficiency-workbench` · ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| 95 | 第一批（2018年） | 95 | 原发性遗传性肌张力不全 | Primary Hereditary Dystonia | 神经系统与神经肌肉疾病 | `primary-hereditary-dystonia-workbench` · ⬜ 待认领（模式 A） |
| 96 | 第一批（2018年） | 96 | 原发性轻链型淀粉样变 | Primary Light Chain Amyloidosis | 血液与造血系统疾病 | `light-chain-amyloidosis-workbench` · 🔵 已由 NCCN #30 `light-chain-amyloidosis-workbench` 覆盖 |
| 97 | 第一批（2018年） | 97 | 进行性家族性肝内胆汁淤积症 | Progressive Familial Intrahepatic Cholestasis | 消化与肝胆系统疾病 | `pfic-workbench` · ⬜ 待认领（模式 A） |
| 98 | 第一批（2018年） | 98 | 进行性肌营养不良 | Progressive Muscular Dystrophy | 神经系统与神经肌肉疾病 | `dmd-pmd-workbench` · ⬜ 待认领（模式 A） |
| 99 | 第一批（2018年） | 99 | 丙酸血症 | Propionic Acidemia | 内分泌与遗传代谢病 | `propionic-acidemia-workbench` · ⬜ 待认领（模式 A） |
| 100 | 第一批（2018年） | 100 | 肺泡蛋白沉积症 | Pulmonary Alveolar Proteinosis | 呼吸与胸科疾病 | `pap-workbench` · ⬜ 待认领（模式 A） |
| 101 | 第一批（2018年） | 101 | 肺囊性纤维化 | Pulmonary Cystic Fibrosis | 呼吸与胸科疾病 | `cystic-fibrosis-workbench` · ⬜ 待认领（模式 A） |
| 102 | 第一批（2018年） | 102 | 视网膜色素变性 | Retinitis Pigmentosa | 眼科疾病 | `retinitis-pigmentosa-workbench` · ⬜ 待认领（模式 A） |
| 103 | 第一批（2018年） | 103 | 视网膜母细胞瘤 | Retinoblastoma | 肿瘤与罕见实体瘤 | `retinoblastoma-workbench` · ⬜ 待认领（模式 A） |
| 104 | 第一批（2018年） | 104 | 重症先天性粒细胞缺乏症 | Severe Congenital Neutropenia | 血液与造血系统疾病 | `scn-workbench` · ⬜ 待认领（模式 A） |
| 105 | 第一批（2018年） | 105 | 婴儿严重肌阵挛性癫痫（Dravet综合征） | Severe Myoclonic Epilepsy in Infancy (Dravet Syndrome) | 神经系统与神经肌肉疾病 | `dravet-workbench` · ⬜ 待认领（模式 A） |
| 106 | 第一批（2018年） | 106 | 镰刀型细胞贫血病 | Sickle Cell Disease | 血液与造血系统疾病 | `sickle-cell-workbench` · ⬜ 待认领（模式 A） |
| 107 | 第一批（2018年） | 107 | Silver-Russell综合征 | Silver-Russell Syndrome | 多系统综合征与发育异常 | `silver-russell-workbench` · ⬜ 待认领（模式 A） |
| 108 | 第一批（2018年） | 108 | 谷固醇血症 | Sitosterolemia | 内分泌与遗传代谢病 | `sitosterolemia-workbench` · ⬜ 待认领（模式 A） |
| 109 | 第一批（2018年） | 109 | 脊髓延髓肌萎缩症（肯尼迪病） | Spinal and Bulbar Muscular Atrophy (Kennedy Disease) | 神经系统与神经肌肉疾病 | `kennedy-disease-workbench` · ⬜ 待认领（模式 A） |
| 110 | 第一批（2018年） | 110 | 脊髓性肌萎缩症 | Spinal Muscular Atrophy | 神经系统与神经肌肉疾病 | `sma-workbench` · ⬜ 待认领（模式 A） |
| 111 | 第一批（2018年） | 111 | 脊髓小脑性共济失调 | Spinocerebellar Ataxia | 神经系统与神经肌肉疾病 | `sca-workbench` · ⬜ 待认领（模式 A） |
| 112 | 第一批（2018年） | 112 | 系统性硬化症 | Systemic Sclerosis | 风湿免疫与自身炎症性疾病 | `systemic-sclerosis-workbench` · ⬜ 待认领（模式 A） |
| 113 | 第一批（2018年） | 113 | 四氢生物蝶呤缺乏症 | Tetrahydrobiopterin Deficiency | 内分泌与遗传代谢病 | `bh4-deficiency-workbench` · ⬜ 待认领（模式 A） |
| 114 | 第一批（2018年） | 114 | 结节性硬化症 | Tuberous Sclerosis Complex | 多系统综合征与发育异常 | `xfb-workbench` · 🔵 已由 `@xyb-community/tsc-workbench`（`xfb-workbench` v0.1.0 · #195）覆盖 |
| 115 | 第一批（2018年） | 115 | 原发性酪氨酸血症 | Tyrosinemia | 内分泌与遗传代谢病 | `tyrosinemia-workbench` · ⬜ 待认领（模式 A） |
| 116 | 第一批（2018年） | 116 | 极长链酰基辅酶A脱氢酶缺乏症 | Very Long Chain Acyl-CoA Dehydrogenase Deficiency | 内分泌与遗传代谢病 | `vlcad-workbench` · ⬜ 待认领（模式 A） |
| 117 | 第一批（2018年） | 117 | 威廉姆斯综合征 | Williams Syndrome | 多系统综合征与发育异常 | `williams-syndrome-workbench` · ⬜ 待认领（模式 A） |
| 118 | 第一批（2018年） | 118 | 湿疹血小板减少伴免疫缺陷综合征 | Wiskott-Aldrich Syndrome | 风湿免疫与自身炎症性疾病 | `wiskott-aldrich-workbench` · ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| 119 | 第一批（2018年） | 119 | X-连锁肾上腺脑白质营养不良 | X-linked Adrenoleukodystrophy | 神经系统与神经肌肉疾病 | `x-ald-workbench` · ⬜ 待认领（模式 A） |
| 120 | 第一批（2018年） | 120 | X-连锁无丙种球蛋白血症 | X-linked Agammaglobulinemia | 风湿免疫与自身炎症性疾病 | `xla-workbench` · ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| 121 | 第一批（2018年） | 121 | X-连锁淋巴增生症 | X-linked Lymphoproliferative Disease | 风湿免疫与自身炎症性疾病 | `xlp-workbench` · ⬜ 待认领（模式 A）（关联参考 `primary-immunodeficiency-workbench`（原发性免疫缺陷）） |
| 122 | 第二批（2023年） | 1 | 软骨发育不全 | Achondroplasia | 骨骼与肌肉发育疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 123 | 第二批（2023年） | 2 | 获得性血友病 | Acquired hemophilia | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 124 | 第二批（2023年） | 3 | 肢端肥大症 | Acromegaly | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 125 | 第二批（2023年） | 4 | 成人斯蒂尔病 | Adult-onset Still disease | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 126 | 第二批（2023年） | 5 | 阿拉基综合征 | Alagille syndrome | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 127 | 第二批（2023年） | 6 | α-1-抗胰蛋白酶缺乏症 | Alpha-1-antitrypsin deficiency | 呼吸与胸科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 128 | 第二批（2023年） | 7 | ANCA相关性血管炎 | ANCA-associated vasculitis | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 129 | 第二批（2023年） | 8 | 巴尔得-别德尔综合征 | Bardet-Biedl syndrome | 多系统综合征与发育异常 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 130 | 第二批（2023年） | 9 | 白塞病/贝赫切特综合征 | Behçet's disease | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 131 | 第二批（2023年） | 10 | 蓝色橡皮疱样痣 | Blue rubber bleb nevus | 皮肤与结缔组织疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 132 | 第二批（2023年） | 11 | CDKL5缺乏症 | CDKL5-deficiency disorder | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 133 | 第二批（2023年） | 12 | 无脉络膜症 | Choroideremia | 眼科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 134 | 第二批（2023年） | 13 | 慢性炎性脱髓鞘性多发性神经根神经病 | Chronic inflammatory demyelinating polyneuropathy | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 135 | 第二批（2023年） | 14 | 肾透明细胞肉瘤 | Clear cell sarcoma of kidney | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 136 | 第二批（2023年） | 15 | 冷凝集素病 | Cold agglutinin disease | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 137 | 第二批（2023年） | 16 | 先天性胆道闭锁 | Congenital biliary atresia | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 138 | 第二批（2023年） | 17 | 先天性凝血因子VII缺乏症 | Congenital factor VII deficiency | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 139 | 第二批（2023年） | 18 | 冷吡啉（冷炎素）相关周期性综合征/NLRP3相关自身炎症性疾病 | Cryopyrin-associated periodic syndrome / NLRP3-associated systemic autoinflammatory disease | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 140 | 第二批（2023年） | 19 | 皮肤神经内分泌癌（梅克尔细胞癌） | Cutaneous neuroendocrine carcinoma (Merkel cell carcinoma) | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 141 | 第二批（2023年） | 20 | 皮肤T细胞淋巴瘤 | Cutaneous T-cell lymphomas | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 142 | 第二批（2023年） | 21 | 胱氨酸贮积症 | Cystinosis | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 143 | 第二批（2023年） | 22 | 隆突性皮肤纤维肉瘤 | Dermatofibrosarcoma protuberans | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 144 | 第二批（2023年） | 23 | 嗜酸性粒细胞性胃肠炎 | Eosinophilic gastroenteritis | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 145 | 第二批（2023年） | 24 | 上皮样肉瘤 | Epithelioid sarcoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 146 | 第二批（2023年） | 25 | 面肩肱型肌营养不良症 | Facioscapulohumeral muscular dystrophy | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 147 | 第二批（2023年） | 26 | 家族性噬血细胞淋巴组织细胞增生症 | Familial hemophagocytic lymphohistiocytosis | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 148 | 第二批（2023年） | 27 | 家族性腺瘤性息肉病 | Familial adenomatous polyposis | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 149 | 第二批（2023年） | 28 | 进行性骨化性纤维发育不良 | Fibrodysplasia ossificans progressiva | 骨骼与肌肉发育疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 150 | 第二批（2023年） | 29 | 脆性X综合征 | Fragile X syndrome | 多系统综合征与发育异常 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 151 | 第二批（2023年） | 30 | 神经节苷脂贮积症 | Gangliosidosis | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 152 | 第二批（2023年） | 31 | 胃肠胰神经内分泌肿瘤 | Gastroenteropancreatic neuroendocrine neoplasm | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 153 | 第二批（2023年） | 32 | 胃肠间质瘤 | Gastrointestinal stromal tumor | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 154 | 第二批（2023年） | 33 | 泛发性脓疱型银屑病 | Generalized pustular psoriasis | 皮肤与结缔组织疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 155 | 第二批（2023年） | 34 | 遗传性甲状旁腺功能减退症 | Genetic hypoparathyroidism | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 156 | 第二批（2023年） | 35 | 巨细胞动脉炎 | Giant cell arteritis | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 157 | 第二批（2023年） | 36 | 骨巨细胞瘤 | Giant cell tumor of bone | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 158 | 第二批（2023年） | 37 | 血小板无力症 | Glanzmann thrombasthenia | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 159 | 第二批（2023年） | 38 | 胶质母细胞瘤 | Glioblastoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 160 | 第二批（2023年） | 39 | 高林综合征 | Gorlin syndrome | 多系统综合征与发育异常 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 161 | 第二批（2023年） | 40 | 化脓性汗腺炎 | Hidradenitis suppurativa | 皮肤与结缔组织疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 162 | 第二批（2023年） | 41 | 早老症 | Hutchinson-Gilford progeria syndrome | 多系统综合征与发育异常 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 163 | 第二批（2023年） | 42 | 炎性肌纤维母细胞瘤 | Inflammatory myofibroblastic tumor | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 164 | 第二批（2023年） | 43 | 莱伯氏先天性黑矇症 | Leber congenital amaurosis | 眼科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 165 | 第二批（2023年） | 44 | 伦诺克斯-加斯托综合征 | Lennox-Gastaut syndrome | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 166 | 第二批（2023年） | 45 | 角膜缘干细胞缺乏症 | Limbal stem cell deficiency | 眼科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 167 | 第二批（2023年） | 46 | 恶性高热 | Malignant hyperthermia | 耳鼻喉及其他 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 168 | 第二批（2023年） | 47 | 恶性胸膜间皮瘤 | Malignant pleural mesothelioma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 169 | 第二批（2023年） | 48 | 黑色素瘤 | Melanoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 170 | 第二批（2023年） | 49 | 异染性脑白质营养不良 | Metachromatic leukodystrophy | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 171 | 第二批（2023年） | 50 | 单基因非综合征性肥胖 | Monogenic non-syndromic obesity | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 172 | 第二批（2023年） | 51 | 多发性内分泌腺瘤病 | Multiple endocrine neoplasia | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 173 | 第二批（2023年） | 52 | 发作性睡病 | Narcolepsy | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 174 | 第二批（2023年） | 53 | 神经母细胞瘤 | Neuroblastoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 175 | 第二批（2023年） | 54 | 神经纤维瘤病 | Neurofibromatosis | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 176 | 第二批（2023年） | 55 | 神经元蜡样脂褐质沉积症 | Neuronal ceroid lipofuscinosis | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 177 | 第二批（2023年） | 56 | 神经营养性角膜炎 | Neurotrophic keratitis | 眼科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 178 | 第二批（2023年） | 57 | 骨肉瘤 | Osteosarcoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 179 | 第二批（2023年） | 58 | 天疱疮 | Pemphigus | 皮肤与结缔组织疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 180 | 第二批（2023年） | 59 | 新生儿持续肺动脉高压 | Persistent pulmonary hypertension of the newborn | 心血管系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 181 | 第二批（2023年） | 60 | 嗜铬细胞瘤 | Pheochromocytoma | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 182 | 第二批（2023年） | 61 | PIK3CA相关过度生长综合征 | PIK3CA-related overgrowth syndrome | 多系统综合征与发育异常 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 183 | 第二批（2023年） | 62 | 真性红细胞增多症 | Polycythaemia vera | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 184 | 第二批（2023年） | 63 | 原发性胆汁性胆管炎 | Primary biliary cholangitis | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 185 | 第二批（2023年） | 64 | 原发性生长激素缺乏症 | Primary growth hormone deficiency | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 186 | 第二批（2023年） | 65 | 原发性胰岛素样生长因子-1缺乏症 | Primary IGF1 deficiency | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 187 | 第二批（2023年） | 66 | 原发性免疫缺陷 | Primary immunodeficiency | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 188 | 第二批（2023年） | 67 | 原发性骨髓纤维化 | Primary myelofibrosis | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 189 | 第二批（2023年） | 68 | 原发性硬化性胆管炎 | Primary sclerosing cholangitis | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 190 | 第二批（2023年） | 69 | 进行性纤维化性间质性肺疾病 | Progressive fibrosing interstitial lung disease | 呼吸与胸科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 191 | 第二批（2023年） | 70 | 复发性心包炎 | Recurrent pericarditis | 心血管系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 192 | 第二批（2023年） | 71 | 早产儿视网膜病 | Retinopathy of prematurity | 眼科疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 193 | 第二批（2023年） | 72 | 雷特氏综合征 | Rett syndrome | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 194 | 第二批（2023年） | 73 | 短肠综合征 | Short bowel syndrome | 消化与肝胆系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 195 | 第二批（2023年） | 74 | 全身型幼年特发性关节炎 | Systemic juvenile idiopathic arthritis | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 196 | 第二批（2023年） | 75 | 系统性肥大细胞增多症 | Systemic mastocytosis | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 197 | 第二批（2023年） | 76 | 大动脉炎/多发性大动脉炎 | Takayasu arteritis | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 198 | 第二批（2023年） | 77 | 腱鞘巨细胞瘤/色素沉着绒毛结节性滑膜炎 | Tenosynovial giant cell tumor / Pigmented villonodular synovitis | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 199 | 第二批（2023年） | 78 | 地中海贫血（重型） | Thalassemia major | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 200 | 第二批（2023年） | 79 | 血栓性血小板减少性紫癜 | Thrombotic thrombocytopenic purpura | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 201 | 第二批（2023年） | 80 | 转甲状腺素蛋白淀粉样变性 | Transthyretin amyloidosis | 心血管系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 202 | 第二批（2023年） | 81 | 肿瘤坏死因子受体相关周期性综合征 | Tumor necrosis factor receptor-associated periodic syndrome | 风湿免疫与自身炎症性疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 203 | 第二批（2023年） | 82 | 肿瘤相关骨软化症 | Tumor-induced osteomalacia | 内分泌与遗传代谢病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 204 | 第二批（2023年） | 83 | 希佩尔-林道综合征 | Von Hippel-Lindau syndrome | 肿瘤与罕见实体瘤 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 205 | 第二批（2023年） | 84 | 血管性血友病Ⅲ型 | Von Willebrand disease type 3 | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 206 | 第二批（2023年） | 85 | 华氏巨球蛋白血症/淋巴浆细胞淋巴瘤 | Waldenström macroglobulinemia / Lymphoplasmacytic lymphoma | 血液与造血系统疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
| 207 | 第二批（2023年） | 86 | 韦斯特综合征/婴儿痉挛综合征 | West syndrome / Infantile spasms syndrome | 神经系统与神经肌肉疾病 | 见 `BACKLOG.md` §2.1–2.3（第二批 86 种） |
