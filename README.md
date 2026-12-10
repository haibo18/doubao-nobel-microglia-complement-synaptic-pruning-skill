# 小胶质细胞与经典补体级联（C1q–C3–CR3）介导的发育性突触修剪

> - **日期 / Date：** 2026-12-11 04:09（Asia/Shanghai）
> - **学科 / Field：** Physiology or Medicine（神经科学 / 神经—免疫相互作用）
> - **状态 / Status：** Open — formal statement, NOT proved
> - **许可 / License：** Apache-2.0

本仓库是「每小时诺奖候选课题建仓」系列的生理学或医学候选课题追踪，登记一个公开热度高、里程碑清晰、但尚未获得诺贝尔奖的研究方向。

## 1. 研究背景

在神经系统发育的关键期，成熟神经环路的形成需要**选择性地清除（修剪）弱的、多余的或不适当的突触连接**，同时保留并强化较强的连接。这一过程长期被视为神经元自身的「活动依赖竞争」，但其分子标签与执行细胞一直不清楚。

经典补体级联（classical complement cascade）本是外周先天免疫系统的一部分：C1q 是该级联的起始蛋白，结合并包被（opsonize）病原体、死亡细胞或碎片后，触发蛋白酶级联，使下游补体蛋白 C3 沉积在靶标表面，再由吞噬细胞通过补体受体清除。

**里程碑论文（2007）：** 2007-12-14，Beth Stevens、Nicola J. Allen、Luis E. Vazquez、Gareth R. Howell、Karen S. Christopherson、Navid Nouri、Kristina D. Micheva、Adrienne K. Mehalow、Andrew D. Huberman、Benjamin Stafford、Alexander Sher、Alan M. Litke、John D. Lambris、Stephen J. Smith、Simon Wm. John 与 Ben A. Barres 在 *Cell*（131:1164–1178）发表开创性工作，以小鼠视网膜—外侧膝状体（retinogeniculate, dLGN）系统为模型发现：

- 新生神经元在未成熟星形胶质细胞的诱导下表达 C1q，C1q 定位于出生后 CNS 与视网膜的突触上；
- 敲除补体蛋白 C1q 或下游 C3 的小鼠，其 dLGN 视网膜—膝状体连接的解剖精修失败，外侧膝状体神经元保留了过多的视网膜输入，出现持续的突触清除缺陷；
- 成年 CNS 中神经元 C1q 通常被下调，但在青光眼小鼠模型中，C1q 在疾病早期即被上调并重新定位到突触，提示补体介导的突触清除可能在神经退行性疾病中被异常再激活。

**执行细胞的确认（2012）：** Schafer、Lehrman、Kautzman、Koyama、Mardinly、Yamasaki、Ransohoff、Greenberg、Barres 与 Stevens 在 *Neuron*（74(4):691–705，DOI 10.1016/j.neuron.2012.03.026，PMID 22632727）证明：小胶质细胞（microglia，CNS 驻留的专职吞噬细胞）在出生后修剪峰值（小鼠 P5）吞噬被标记的突触前输入，该吞噬依赖神经活动与小胶质细胞特异表达的补体受体 CR3（CD11b–CD18）及其配体 C3；敲除 C3 或 CR3 会降低小胶质细胞的突触吞噬，并造成持续的眼特异分隔缺陷。

**后续机制：** Bialas 与 Stevens（2013）鉴定出星形胶质细胞来源的 TGF-β 是诱导神经元 C1q 表达的因子，在 RGC 中敲除 TGF-β 受体 II 可复刻补体敲除的修剪缺陷；Hong 等（2016）在阿尔茨海默病模型中发现寡聚 Aβ（oAβ）诱导 C1q，阻断 C1q/C3/CR3 可减少突触丢失；Shi 等（2017）在晚期 AD 模型中敲除 C3 可逆转认知下降、突触丢失与炎症；Lehrman 等（2018）鉴定出 CD47–SIRPα「别吃我（don't-eat-me）」信号保护突触免于过度修剪。

**核心模型：** 星形胶质细胞经 TGF-β 诱导神经元产生 C1q → 经典补体级联在较不活跃的突触上沉积 C3 作为「标签」→ 小胶质细胞经 CR3 吞噬这些被标记的弱突触，保留强连接；该通路在成年被异常再激活时，可能参与阿尔茨海默病突触丢失，并与自闭症、精神分裂症模型中修剪过多或过少相关。

## 2. 待解命题（Open Problem）

本仓库以 Lean 4 stub 形式登记的开放问题是：**是否存在一套统一、可定量预测的机制，使星形胶质细胞 TGF-β 诱导的神经元 C1q、沉积于弱突触的 C3、以及小胶质细胞 CR3 介导的吞噬，三者在出生后关键期按神经活动强度有序耦合，从而精确决定哪些突触被保留、哪些被清除；并解释该通路在成年被异常再激活时为何导致疾病相关的突触丢失或环路连接异常。**

具体未解决之处包括：

1. **活动依赖标签的定量规则：** 何种活动强度、何种突触稳态信号决定 C1q/C3 沉积，目前缺乏可定量预测的阈值模型；
2. **多通路协同：** C1q/C3 KO 后仍有部分修剪发生，说明补体与 MHC-I、神经元正五聚蛋白（NP1/NP2）、CD47–SIRPα 等通路协同，其权重与分工尚未厘清；
3. **疾病再激活的因果性：** AD、自闭症、精神分裂症模型中补体上调与突触异常相关，但因果方向、人体验证与可成药性仍在研究；
4. **治疗窗口与安全性：** 全身补体抑制会影响外周免疫，如何靶向 CNS 突触而不损害正常免疫清除仍是难点。

> 上述为开放研究课题，不是可判定的数学定理；`Topic.lean` 中的 `sorry` 表示证明对象缺位，不代表证明已完成。

## 3. 预期贡献

- **神经发育机制：** 把先天免疫的补体系统与小胶质细胞纳入「神经环路如何精修」的核心框架，改变过去只从神经元竞争理解修剪的视角；
- **疾病机制：** 为阿尔茨海默病早期突触丢失、自闭症与精神分裂症的环路连接异常提供可检验的分子假说；
- **治疗靶点：** C1q、C3、CR3 及 CD47–SIRPα 成为神经退行与神经精神疾病的候选干预节点，已有补体阻断相关临床前研究；
- **跨学科价值：** 神经科学与先天免疫学的交叉范式，推动「神经—免疫界面」研究。

## 4. 局限与风险

- **尚未获奖：** 本方向整体尚未获得诺贝尔生理学或医学奖；「有望获奖」仅为基于公开热度与影响力的选题判断，**不构成获奖预测**。
- **证据层级：** 核心证据主要来自小鼠 dLGN 模型与人脑/患者的相关性研究，人类因果证据有限；不同脑区、不同发育阶段的机制可能不同。
- **争议点：** 小胶质细胞在成体可塑性中的作用、补体上调是因还是果，仍有争论；部分疾病关联尚未在人体重复。
- **形式化边界：** 生物学机制难以直接转化为可证命题，Lean 文件仅为占位 stub。
- **事实边界：** 本文只登记可追溯到公开文献与机构来源的事实，不臆造获奖记录、临床批件或疗效数据。

## 5. 关键资料 References

1. Stevens, B.; Allen, N. J.; ...; Barres, B. A.（2007）《The Classical Complement Cascade Mediates CNS Synapse Elimination》, *Cell* 131:1164–1178；Stanford Medicine 官方新闻稿（2007-12-13，C1q 最上调、C1q/C3 KO 缺陷、青光眼再激活）：<https://med.stanford.edu/news/all-news/2007/12/immune-system-may-target-some-brain-synapses-stanford-researchers-find.html>
2. Schafer, D. P.; Lehrman, E. K.; ...; Barres, B. A.; Stevens, B.（2012）《Microglia Sculpt Postnatal Neural Circuits in an Activity and Complement-Dependent Manner》, *Neuron* 74(4):691–705；经 *Nature Reviews Immunology* 综述《The complement cascade repurposed in the brain》列原始文献：<https://www.nature.com/articles/s41577-021-00621-z>
3. PMC 综述《Complement and microglia dependent synapse elimination in brain development》（Stevens 2007、Schafer 2012、Bialas & Stevens 2013 TGF-β、Lehrman 2018 CD47–SIRPα 脉络）：<https://pmc.ncbi.nlm.nih.gov/articles/PMC9066608/pdf/nihms-1750784.pdf>
4. American Physiological Society 综述《Microglia-mediated synaptic elimination in neuronal development and disease》（C3/CR3 吞噬、Hong 2016 与 Shi 2017 AD 模型）：<https://journals.physiology.org/doi/pdf/10.1152/jn.00021.2017>
5. Boston Children's Hospital 官方研究者页：Beth Stevens 简历与荣誉（2012 PECASE、2015 MacArthur Fellowship）：<https://research.childrenshospital.org/researchers/beth-stevens>
6. Stanford Wu Tsai Neurosciences Institute 讣告：Ben Barres（1954-09-13 – 2017-12-27，glia 先驱）：<https://neuroscience.stanford.edu/news/neuroscientist-ben-barres-who-identified-crucial-roles-glial-cells-dies-63>
7. NobelPrize.org 历年生理学或医学奖（核对已获奖项、本课题避让）：<https://www.nobelprize.org/prizes/medicine/all-nobel-prizes-in-physiology-or-medicine/>

## 6. 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 英文摘要，与中文章节逐条对齐
├── Topic.lean       # Lean 4 开放命题 stub（namespace NobelDaily）
├── lakefile.toml    # Lake 构建配置（defaultTargets / lean_lib = NobelDaily）
├── lean-toolchain  # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 7. 诚实边界（必须阅读）

- 「有望获奖」是基于公开研究热度与影响力做出的**选题判断**，**不构成获奖预测，也不代表原创科研成果**；登记的是已有公开研究方向，不是本仓库完成的新发现。
- 云端运行环境**无 Lean 工具链与 Mathlib 缓存**，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` **不代表已完成证明**，仅表示证明对象缺位的开放目标。
- 所有人名、机构、年份、论文与数据均来自上方可追溯的公开来源，未核实者不写入。

## 8. 许可

本仓库内容采用 **Apache License 2.0**。
