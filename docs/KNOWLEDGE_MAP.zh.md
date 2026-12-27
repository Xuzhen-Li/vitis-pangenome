# 知识地图

[English](KNOWLEDGE_MAP.md) · [首页](../README.zh.md)

本页是本仓库作为植物泛基因组知识库的概念入口，旨在梳理核心概念、按分析阶段对应软件工具，并以葡萄（*Vitis*）为例串联一条参考流程。各项条目均链接至[首页](../README.zh.md)方法目录的对应章节，每款工具在目录中均有独立条目、原始文献与链接。

本页凡引用文献的论述，均已核对原始论文的标题与摘要（两张转载图核对了全文），全部文献汇总于[本页引用的文献](#本页引用的文献)。未附文献引用的说明源自本仓库目录页，并已直接链接至对应位置。

## 目录

- [引导图](#引导图)
- [概念](#概念)
- [按分析步骤列出的软件](#按分析步骤列出的软件)
- [参考流程](#参考流程)
- [葡萄示例](#葡萄示例)
- [其他入口](#其他入口)
- [本页引用的文献](#本页引用的文献)

## 引导图

| # | 图 | 内容 | 来源与许可 |
|---|---|---|---|
| 1 | [结构变异类型](figures/guide/01_sv_types_dellacoletta2021_fig1.png) | 相对参考基因组画出的存在/缺失变异、拷贝数变异和染色体重排 | Della Coletta 等 2021，Genome Biology，图 1（[doi:10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8)），CC BY 4.0，原图未改动 |
| 2 | [线性参考与图谱泛基因组](figures/guide/02_linear_vs_graph_dellacoletta2021_fig3.png) | reads 比对到单一线性参考或图谱上，以及这对关联分析的影响 | Della Coletta 等 2021，Genome Biology，图 3（[doi:10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8)），CC BY 4.0，原图未改动 |
| 3 | [一张图里的几个概念](figures/guide/03_concepts_on_one_graph.png) | 单倍型路径；SNP、PAV、拷贝数和倒位形成的“泡”；核心/可变基因表 | 本仓库绘制的示意图（虚构数据），CC BY 4.0 |
| 4 | [参考流程](figures/guide/04_reference_route.png) | [参考流程](#参考流程)的各步，以及对应的目录章节和示例脚本 | 本仓库绘制的示意图，CC BY 4.0 |

图注以及绘制图 3、图 4 的脚本见 [`figures/guide/`](figures/guide/README.zh.md)。图中文字为英文。

![一张图里的几个概念](figures/guide/03_concepts_on_one_graph.png)

## 概念

### 泛基因组、核心基因与可变基因

泛基因组涵盖了某一物种或属内多个基因组的全部序列与基因集合，而非局限于单一参考组装。这一概念源于细菌基因组学：在 *Streptococcus agalactiae* 中，泛基因组被划分为所有分离株共有的核心基因组，以及由部分共有基因和菌株特有基因组成的可变基因组（Tettelin 等 2005）。

在栽培葡萄中，对 15 个品种的比较共鉴定出 55,662 个直系同源基因，其中 55.3% 属于可变基因；该研究同时指出，其归为核心的基因中约有 12.6% 在另一项研究中被划归可变基因（Pierre 等 2026）。由此可见，核心基因与可变基因的统计数量高度依赖基因注释模型和聚类方法。本仓库中，基因层面的有无与基因家族拷贝数收录于[目录第 7 节](../README.zh.md#section-7)，并附有来自 Pierre 等 2026 的图示，展示 15 个品种的核心、软核心、外壳及云基因分布：[`07_get_homologues_est_grape_w1600.jpg`](figures/catalog/07_get_homologues_est_grape_w1600.jpg)。

### 泛基因组图谱

泛基因组图谱将多个基因组整合于单一数据结构之中：保守共有序列合并为共用节点，多态性区域形成分支（即“泡”），每个基因组或单倍型则表现为贯穿图谱的一条路径。图模型可支持 reads 比对、变异检测、基因分型、可视化以及关联分析（Eizenga 等 2020）。由于单一线性参考在每个位点仅代表一种等位型，会干扰 reads 比对并引入参考偏差；变异图采用双向序列图结构，能够容纳倒位、重复等大尺度结构变异，而 vg 支持将 reads 直接比对至此类图谱（Garrison 等 2018）。

图谱亦可保留线性参考坐标系，minigraph 的数据模型便在表征多基因组的同时维系了线性参考坐标（Li 等 2020）。在常规分析中，泛基因组图谱多以 GFA 格式交换，ODGI 提供了面向 GFA 变异图的专用工具集，用于识别复杂区域、提取特定位点、清除假象、校验拓扑结构及开展可视化（Guarracino 等 2022）。不同构图工具的策略各有侧重：PGGB 基于全对全比对构建无参考偏倚的图谱，且不剔除复杂序列（Garrison 等 2024）；Minigraph-Cactus 则基于组装间的全基因组比对构图，同时保证输出图谱与现有比对和分型工具兼容（Hickey 等 2023）。本仓库将构图工具列于[第 2 节](../README.zh.md#section-2)，图谱格式与操作工具集列于[第 8 节](../README.zh.md#section-8)。

![泛基因组图的模型：de Bruijn 图、序列图与变异图，分别可构成有向无环图或双向图；以及图的构建与布局方式。](../figures/verified_20261224/SC01_du2025_fig1_pangenome_graph_models.jpg)

*泛基因组图的模型：de Bruijn 图、序列图与变异图，分别可构成有向无环图或双向图；以及图的构建与布局方式。* Du ZZ, He JB, Jiao WB (2025). Plant graph-based pangenomics: techniques, applications, and challenges. aBIOTECH 6, Fig. 1. [doi:10.1007/s42994-025-00206-7](https://doi.org/10.1007/s42994-025-00206-7) (PMC12237840)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

### 存在/缺失变异（PAV）

存在/缺失变异（PAV）指在部分基因组中存在而在另一些基因组中缺失的序列（图 1 左栏），属于结构变异的主要类型之一（Della Coletta 等 2021）。

分析时需严格区分两个层面。序列 PAV 直接在图谱上统计碱基、节点或窗口，例如 panacus 可基于 GFA 图谱计算核心基因组大小与泛基因组增长曲线（Parmigiani 等 2024）。基因 PAV 则关注注释基因模型的有无，例如 pangene 通过蛋白比对构建基因图，报告基因顺序、方向及拷贝数变化（Li 等 2024）。本仓库将序列 PAV 收录于[第 4 节 (a)](../README.zh.md#section-4)，基因 PAV 收录于[第 7 节](../README.zh.md#section-7)，目录中亦明确说明 panacus 的增长曲线反映的是序列层面而非基因层面的 PAV。

### 结构变异（SV）

结构变异涵盖存在/缺失变异、拷贝数变异以及倒位、易位等染色体重排（图 1；Della Coletta 等 2021）。染色体重排的意义不仅限于变异检出本身：SyRI 将基因组划分为共线区与重排区，正是因为重排区遵循不同的遗传规律（Goel 等 2019）。

变异合并策略同样会显著改变群体统计结果。Truvari 的评估表明，其他方法对 SV 的过度合并可使等位基因频率最高虚高 2.2 倍（English 等 2022）。本仓库将 SV 与转座元件插入检测工具列于[第 4 节 (b)](../README.zh.md#section-4)，共线性与全基因组比对工具列于[第 6 节](../README.zh.md#section-6)。

### 剂量与拷贝数变异（CNV）

拷贝数变异指某一基因组片段或基因在不同基因组间呈现拷贝数差异（图 1 中栏；Della Coletta 等 2021），而剂量则表示单个个体携带某一等位基因的拷贝数。葡萄是阐明这一区别的典型案例：在高度杂合的霞多丽基因组中，依据 SV 判断每七个基因即有一个处于半合子状态，且 SV 在无性繁殖谱系中以隐性杂合形式不断累积（Zhou 等 2019）。因此，二倍体的“有/无”编码往往可能对应单拷贝半合子，而非两份拷贝。

CNV 检测主要有两条技术路径。基于基因组组装，pangene 将基因拷贝数变化表示为基因图中的路径（Li 等 2024）；基于短读长数据，CNVnator 等读深方法可实现 CNV 的发现与分型，但 CNVnator 会遗漏由反转录转座元件产生的 CNV（Abyzov 等 2011）。本仓库将读深 CNV 与基因家族拷贝数工具列于[第 7 节](../README.zh.md#section-7)。首页[说明](../README.zh.md#说明)一节指出，本仓库目前尚未单设剂量分析流程，但[第 5 节](../README.zh.md#section-5)收录了可估计多倍体等位基因剂量的分型工具 Varigraph。

### 参考偏差

将测序 reads 比对至单一线性参考基因组会引入参考偏差，同时短读长在重复序列区域也难以准确分型（Ebler 等 2022）。源自参考基因组缺失序列的 reads 在单一线性组装上缺乏有效比对坐标（图 2A；图 3）。

Giraffe 等图谱比对工具专为在同时包含 SNP 与结构变异的多态区域中精准比对 reads 而设计（Sirén 等 2021）。由于图谱分型工具仅对图谱内已编码的位点进行分型（[第 5 节](../README.zh.md#section-5)），泛基因组图谱也只能消除其所含单倍型覆盖范围内的参考偏差。比对与分型工具收录于[第 5 节](../README.zh.md#section-5)。

![芒果中的参考偏倚：同一批读段分别用不同线性参考或泛基因组做变异检出时，覆盖度、SNP 等变异的分布会改变。数据来自芒果。](../figures/verified_20261224/TL07_ahmad2025_fig2_reference_bias_mango.jpg)

*芒果中的参考偏倚：同一批读段分别用不同线性参考或泛基因组做变异检出时，覆盖度、SNP 等变异的分布会改变。数据来自芒果。* Ahmad B, Su Y, Hao Y et al. (2025). Mango pangenome reveals dramatic impacts of reference bias on population genomic analyses. Horticulture Research 12, Figure 2. [doi:10.1093/hr/uhaf166](https://doi.org/10.1093/hr/uhaf166) (PMC12344551)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

### 图谱参考与线性参考

线性参考提供单一简洁的坐标系，而泛基因组图谱能够同时关联多条序列及多套坐标系；图谱最终是否会全面取代线性参考目前尚无定论（Eizenga 等 2020）。不过，图谱在关联分析中的实际增益已获多项研究证实。基于 Grapepan v1.0 图谱，将 SV 纳入 GWAS 使估计遗传力平均提升 22.78%，29 个性状中有 12 个呈现出显著的 SV 贡献（Liu 等 2024）。在栽培葡萄中，基于泛基因组图谱对三个性状开展 GWAS，共检出 32 个以 PN40024 线性参考无法捕获的位点，其中 20 个为新报道关联（Pierre 等 2026），直观体现了图 2 所展示的机制。

在实际应用中，图谱与线性流程仍呈互补关系。vg Giraffe 配合 vg call 以及 PanGenie 等图谱分型工具仅对图谱中已有的位点分型，不会发现新的等位基因，因此图谱未覆盖的 SNP 仍须以线性检测为基线（[第 5 节](../README.zh.md#section-5)）。此外，不同构图算法生成的图谱结构存在差异：一项在高粱中开展的标准化评估框架从完整性、重复程度与 SV 保真度等指标对 Minigraph、PGGB 和 Minigraph-Cactus 进行了系统比较（Kopalli 等 2025）。

## 按分析步骤列出的软件

只列主要工具；每一步更多的可替代工具和选用说明见链接的目录章节。

| 步骤 | 要回答的问题 | 主要工具（目录条目） | 目录 |
|---|---|---|---|
| 1. 组装 | 每个材料有没有两套分相单倍型？ | hifiasm，在分相组装图中保留所有单倍型（Cheng 等 2021）；Verkko；Hi-C 挂载用 YaHS 或 HapHiC | [第 1 节](../README.zh.md#section-1) |
| 1b. 组装质控 | 每套单倍型准确、完整吗？ | Merqury（k-mer 准确度、完整度和分相；Rhie 等 2020），BUSCO 或 compleasm | [第 3 节](../README.zh.md#section-3) |
| 2. 构建泛基因组图谱 | 要发现变异的图，还是用于比对的图？ | PGGB 构建全对全图谱（Garrison 等 2024）；Minigraph-Cactus 用全基因组比对构图，构好的图可用于现有的比对和分型工具（Hickey 等 2023；目录把它作为可直接用 Giraffe 的图谱）；minigraph 构建 SV 骨架（Li 等 2020）；nf-core/pangenome 在集群上运行 PGGB（Heumos 等 2024） | [第 2 节](../README.zh.md#section-2)、[第 13 节](../README.zh.md#section-13)、[双图谱](DUAL_GRAPH.md) |
| 2b. 图谱质控 | 检测前图谱可靠吗？ | odgi stats 与 validate（Guarracino 等 2022），panacus（Parmigiani 等 2024），图谱评估指标（Kopalli 等 2025） | [第 3 节](../README.zh.md#section-3) |
| 3. SV 检测 | 有哪些 SV 和 TE 插入？ | vg deconstruct（Garrison 等 2018），再用 vcfbub 和 vcfwave；组装之间用 SyRI（Goel 等 2019）；长读长用 Sniffles2（Smolka 等 2024）；用 Truvari 比较与合并（English 等 2022）；TE 插入用 GraffiTE | [第 4 节 (b)](../README.zh.md#section-4) |
| 4. PAV 检测 | 哪些序列、哪些基因有或无？ | 序列层面用 panacus 和 odgi pav；基因层面先用 Liftoff 或 miniprot 投射，再用 pangene（Li 等 2024）或 OrthoFinder；读深拷贝数用 CNVnator 或 cn.MOPS（Abyzov 等 2011） | [第 4 节 (a)](../README.zh.md#section-4)、[第 7 节](../README.zh.md#section-7) |
| 5. 图谱上的基因分型 | 群体中每个样本在已知位点上携带什么？ | vg Giraffe 加 vg call（Sirén 等 2021）；PanGenie（Ebler 等 2022）；身份核对用 KING 或 NgsRelate v2 | [第 5 节](../README.zh.md#section-5) |
| 6. 可视化 | 怎样展示一个位点或一整条染色体？ | 整条染色体用 odgi viz；单个位点用 BandageNG；vg 图谱用 SequenceTubeMap（Beyer 等 2019） | [第 9 节](../README.zh.md#section-9) |
| 7. 性状 | 图谱变异能解释性状或表达吗？ | 基于图谱基因型的 GWAS 与 eQTL 工具 | [第 10 节](../README.zh.md#section-10) |

各类分析情景所需的最低与推荐输入数据详见[数据需求](../README.zh.md#data-needs)。

## 参考流程

![参考流程](figures/guide/04_reference_route.png)

以下九步参考流程（图 4）与 [`pipeline/`](../pipeline/00_overview.md) 中的示例脚本一一对应。这些脚本旨在以简明代码演示各步操作，并非长期维护的软件包。

1. 分相组装（[第 1 节](../README.zh.md#section-1)）。葡萄栽培品种多为高度杂合的无性系，因此目录以每个材料的两套分相单倍型作为标准构图输入。按 PanSN 规范统一序列命名并评估序列分化度（脚本 `01`–`03`）。
2. 组装质控（[第 3 节](../README.zh.md#section-3)）。在单倍型进入构图前，逐一核查碱基准确度、基因空间完整度及端粒检出情况。
3. 构建图谱（[第 2 节](../README.zh.md#section-2)）。按染色体分别构图：面向变异发现采用 PGGB（脚本 `04`，起始参数 `-p 85 -s 10k`，沿用北美野生葡萄泛基因组设置；Cochetel 等 2023）；面向群体 Giraffe 比对采用 Minigraph-Cactus（脚本 `12`）；构建轻量级 SV 骨架则使用 minigraph（脚本 `13`）。同时维护发现图与比对图的策略见 [`DUAL_GRAPH.md`](DUAL_GRAPH.md)。
4. 图谱质控（[第 3 节](../README.zh.md#section-3)）。在开展变异检测前，先以 odgi 和 panacus 校验图谱拓扑并统计增长指标（脚本 `16`）。
5. 从图谱提取变异（[第 4 节](../README.zh.md#section-4)）。通过 vg deconstruct 拆解变异并完成 VCF 后处理（脚本 `05`、`07`、`09`），计算序列 PAV 与增长曲线（脚本 `06`），并辅以 SyRI 完成基于组装的 SV 交叉核验（脚本 `10`）。
6. 群体分型（[第 5 节](../README.zh.md#section-5)）。使用 vg Giraffe 配合 vg call（脚本 `14`）或 PanGenie（脚本 `15`）对重测序群体分型；分型前先核对样本身份，每个无性系仅保留一个代表样本。
7. 可选基因 PAV 与拷贝数分析（[第 7 节](../README.zh.md#section-7)）。结合由 [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation) 生成的基因模型，评估基因存在/缺失与拷贝数变异。
8. 可视化（[第 9 节](../README.zh.md#section-9)）。展示染色体尺度的图谱拓扑与关键变异位点。
9. 可选性状关联分析（[第 10 节](../README.zh.md#section-10)）。基于图谱基因型检验变异与表型或基因表达的关联。

各阶段的工具选型与决策节点详见 [`CATALOG.md` 中的流程图](CATALOG.md#workflow-2026-11-14-zh)。

## 葡萄示例

近期的葡萄属（*Vitis*）研究展示了泛基因组图谱在栽培品种与野生近缘种中的实际应用。Grapepan v1.0 整合了 18 套分相端粒到端粒组装与 11 套已发表组装，在 466 个重测序栽培品种中分型得到 236,449 个 SV，并为 29 个农艺性状定位了 148 个 QTL（Liu 等 2024）。在属级尺度上，*Vitis* 超级泛基因组汇集了 72 个材料（25 个野生、47 个栽培）的单倍型解析基因组，揭示出欧洲栽培品种的 TIR-NBARC-LRR 抗病基因库相对收缩，并通过 SV-eQTL 分析将 63 个以上的 SV 与霜霉病抗性关联起来（Guo 等 2025）。

驯化群体遗传学研究进一步表明，葡萄 SV 普遍承受强烈的纯化选择，尤以倒位和易位最为显著，同时勾勒出区分野生与栽培葡萄的基因组分化离群区，涵盖性别决定区与果色位点（Zhou 等 2019）。在野生资源方面，九个北美野生葡萄种已完成组装与分相，并基于两两全基因组比对构建了无参考偏倚的超级泛基因组（Cochetel 等 2023）；另一项针对 15 个栽培葡萄品种的泛基因组研究则证实了高共线性与广泛的可变基因含量，并验证了基于图谱的 GWAS 效力（Pierre 等 2026）。更多葡萄图谱、参考组装及公开群体数据收录于[第 12 节](../README.zh.md#section-12)，尚未在葡萄属中验证的前沿问题整理于[第 14 节](../README.zh.md#section-14)。

## 其他入口

- 完整方法目录见[首页](../README.zh.md)（[English](../README.md#contents)），各专题细目见首页末尾的[详细目录文件](../README.zh.md#详细目录文件)。
- 转载自文献的插图及署名信息见[图片来源](../README.zh.md#figure-credits)。
- 配套仓库涵盖转座元件库 [TE-Lib](https://github.com/Xuzhen-Li/TE-Lib)、基因结构模型 [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation) 以及基因名称、GO 与 KEGG 功能注释 [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation)。
- 许可条款详见 [`LICENSE`](../LICENSE) 与 [`NOTICE.zh.md`](../NOTICE.zh.md)。

## 本页引用的文献

| 简称 | 论文 | DOI |
|---|---|---|
| Abyzov 等 2011 | CNVnator: an approach to discover, genotype, and characterize typical and atypical CNVs from family and population genome sequencing. Genome Research | [10.1101/gr.114876.110](https://doi.org/10.1101/gr.114876.110) |
| Beyer 等 2019 | Sequence tube maps: making graph genomes intuitive to commuters. Bioinformatics | [10.1093/bioinformatics/btz597](https://doi.org/10.1093/bioinformatics/btz597) |
| Cheng 等 2021 | Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. Nature Methods | [10.1038/s41592-020-01056-5](https://doi.org/10.1038/s41592-020-01056-5) |
| Cochetel 等 2023 | A super-pangenome of the North American wild grape species. Genome Biology | [10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) |
| Della Coletta 等 2021 | How the pan-genome is changing crop genomics and improvement. Genome Biology | [10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8) |
| Ebler 等 2022 | Pangenome-based genome inference allows efficient and accurate genotyping across a wide spectrum of variant classes. Nature Genetics | [10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w) |
| Eizenga 等 2020 | Pangenome graphs. Annual Review of Genomics and Human Genetics | [10.1146/annurev-genom-120219-080406](https://doi.org/10.1146/annurev-genom-120219-080406) |
| English 等 2022 | Truvari: refined structural variant comparison preserves allelic diversity. Genome Biology | [10.1186/s13059-022-02840-6](https://doi.org/10.1186/s13059-022-02840-6) |
| Garrison 等 2018 | Variation graph toolkit improves read mapping by representing genetic variation in the reference. Nature Biotechnology | [10.1038/nbt.4227](https://doi.org/10.1038/nbt.4227) |
| Garrison 等 2024 | Building pangenome graphs. Nature Methods | [10.1038/s41592-024-02430-3](https://doi.org/10.1038/s41592-024-02430-3) |
| Goel 等 2019 | SyRI: finding genomic rearrangements and local sequence differences from whole-genome assemblies. Genome Biology | [10.1186/s13059-019-1911-0](https://doi.org/10.1186/s13059-019-1911-0) |
| Guarracino 等 2022 | ODGI: understanding pangenome graphs. Bioinformatics | [10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) |
| Guo 等 2025 | Super pangenome of *Vitis* empowers identification of downy mildew resistance genes for grapevine improvement. Nature Genetics | [10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7) |
| Heumos 等 2024 | Cluster-efficient pangenome graph construction with nf-core/pangenome. Bioinformatics | [10.1093/bioinformatics/btae609](https://doi.org/10.1093/bioinformatics/btae609) |
| Hickey 等 2023 | Pangenome graph construction from genome alignments with Minigraph-Cactus. Nature Biotechnology | [10.1038/s41587-023-01793-w](https://doi.org/10.1038/s41587-023-01793-w) |
| Kopalli 等 2025 | Toward a standardized framework for pangenome graph evaluation: assessing crop plant pangenome variation graph construction from multiple assemblies. GigaScience | [10.1093/gigascience/giaf121](https://doi.org/10.1093/gigascience/giaf121) |
| Li 等 2020 | The design and construction of reference pangenome graphs with minigraph. Genome Biology | [10.1186/s13059-020-02168-z](https://doi.org/10.1186/s13059-020-02168-z) |
| Li 等 2024 | Exploring gene content with pangene graphs. Bioinformatics | [10.1093/bioinformatics/btae456](https://doi.org/10.1093/bioinformatics/btae456) |
| Liu 等 2024 | Grapevine pangenome facilitates trait genetics and genomic breeding. Nature Genetics | [10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5) |
| Parmigiani 等 2024 | Panacus: fast and exact pangenome growth and core size estimation. Bioinformatics | [10.1093/bioinformatics/btae720](https://doi.org/10.1093/bioinformatics/btae720) |
| Pierre 等 2026 | Pangenomic analyses in the cultivated grapevine confirm high genomic collinearity and extensive dispensable gene content likely involved in adaptation. G3: Genes, Genomes, Genetics | [10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) |
| Rhie 等 2020 | Merqury: reference-free quality, completeness, and phasing assessment for genome assemblies. Genome Biology | [10.1186/s13059-020-02134-9](https://doi.org/10.1186/s13059-020-02134-9) |
| Sirén 等 2021 | Pangenomics enables genotyping of known structural variants in 5202 diverse genomes. Science | [10.1126/science.abg8871](https://doi.org/10.1126/science.abg8871) |
| Smolka 等 2024 | Detection of mosaic and population-level structural variants with Sniffles2. Nature Biotechnology | [10.1038/s41587-023-02024-y](https://doi.org/10.1038/s41587-023-02024-y) |
| Tettelin 等 2005 | Genome analysis of multiple pathogenic isolates of *Streptococcus agalactiae*: implications for the microbial "pan-genome". PNAS | [10.1073/pnas.0506758102](https://doi.org/10.1073/pnas.0506758102) |
| Zhou 等 2019 | The population genetics of structural variants in grapevine domestication. Nature Plants | [10.1038/s41477-019-0507-8](https://doi.org/10.1038/s41477-019-0507-8) |
