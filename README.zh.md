# vitis-pangenome

[English](README.md)

## 从这里开始

本仓库是一份植物泛基因组工具指南，涵盖变异图谱、存在/缺失变异（PAV）、结构变异（SV）、拷贝数变异以及图谱上的基因分型。仓库系统梳理核心概念，按分析步骤归类现有软件及其原始文献，并给出一条标准参考路线，全程以葡萄属（*Vitis*）作为贯通案例。[`pipeline/`](pipeline/00_overview.md) 目录中的脚本仅作各环节的简明参考代码，并非持续维护的软件包。

![澳大利亚维多利亚州莫宁顿半岛 Main Ridge Estate 葡萄园里成熟的黑比诺果穗。黑比诺（PN40024）是葡萄基因组学研究中一直沿用的参考品种。](figures/verified_20261224/PH01_pinot_noir_grapes_csiro.png)

*澳大利亚维多利亚州莫宁顿半岛 Main Ridge Estate 葡萄园里成熟的黑比诺果穗。黑比诺（PN40024）是葡萄基因组学研究中一直沿用的参考品种。* 摄影：CSIRO。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CSIRO_ScienceImage_1981_Pinot_Noir_grapes_at_the_Main_Ridge_Estate.jpg)。许可：[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)；由原始 MPO 文件转为 PNG（取第一幅图像），内容未改动。

| 我想 | 去哪里 |
|---|---|
| 了解主要概念 | [知识地图：概念](docs/KNOWLEDGE_MAP.zh.md#概念) |
| 为某一步选工具 | [知识地图：按分析步骤列出的软件](docs/KNOWLEDGE_MAP.zh.md#按分析步骤列出的软件)，再看它链接的目录章节 |
| 从组装一路做到基因分型 | [知识地图：参考流程](docs/KNOWLEDGE_MAP.zh.md#参考流程) |
| 看葡萄的相关研究 | [知识地图：葡萄示例](docs/KNOWLEDGE_MAP.zh.md#葡萄示例)；[第 12 节](#section-12) |
| 查某项分析需要哪些数据 | [数据需求](#data-needs) |
| 看引导图 | [`docs/figures/guide/`](docs/figures/guide/README.zh.md) |
| 重用文字、图或代码 | [`LICENSE`](LICENSE)（代码，MIT）和 [`NOTICE.zh.md`](NOTICE.zh.md)（文字和图，CC BY 4.0） |

<img src="docs/figures/guide/03_concepts_on_one_graph.png" width="640" alt="示意图：四条单倍型路径穿过泛基因组图谱，图中有 SNP、存在/缺失、拷贝数和倒位形成的泡，以及核心/可变基因表">

以下按分析任务依次列出完整的方法目录。

本仓库聚焦 *Vitis* 泛基因组图谱、存在/缺失变异以及混合变异或剂量分析方法。

仓库内不含未发表的基因型或私有样本矩阵。

## 不包含的内容

- TE 库构建：[TE-Lib](https://github.com/Xuzhen-Li/TE-Lib)
- 纯质体：[grapevine-plastid](https://github.com/Xuzhen-Li/grapevine-plastid)
- 基因模型（坐标、GFF3、蛋白序列）：[gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation)
- GO / KEGG / 可读名称 / 结构域：[gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation)

本仓库的边界限定在泛基因组图谱、存在/缺失变异，以及对图谱中已有位点的基因分型。Giraffe + `vg call` 与 PanGenie 仅对图谱内既有的气泡位点分型，均不会发现图谱之外的新等位基因。

## 方法目录

本页按分析任务汇编了 2026-11 调研与 2026-11-14 更新收录的 371 项方法、工具与研究案例（工具 260、分析 74、设想 24、资源 12、格式 1）。其中 87 项增补于 2026-11-13，39 项增补于 2026-11-14，这些新增条目在 `docs/` 中尚未建立对应的详情行。2026-11-14 还将 7 条原有条目并入现有记录：6 个软件旧版本归并至最新版本，cactus-pangenome 并入 Minigraph-Cactus。默认分析路线仍以页末所列流程脚本为准，不受目录扩充影响。完整数据表与勘误见 `docs/` 目录下的明细文件。

**2026-11-14 更新。** 每节开头现均附有 **分组：** 导览，将条目按可替代（择一使用）、互补（联合使用）或按顺序（依次执行）归类，并附选型依据。列表中「A 或 B」表示备选其一，「A → B」表示固定先后顺序。同一软件的多个版本现合并为单一入口并以最新版本命名，旧版本仅在条目正文内说明。包含工具选型与分支判断的流程图见 [`docs/CATALOG.md`](docs/CATALOG.md#workflow-2026-11-14-zh)。

## 目录

1. [上游输入：分相组装](#section-1) (18)
2. [图谱构建](#section-2) (23)
3. [基因分型前的组装与图谱质控](#section-3) (25)
4. [变异发现：序列 PAV、结构变异和 TE 插入](#section-4) (35)
5. [群体基因分型与 reads 到图谱的比对](#section-5) (32)
6. [共线性、比对与比较图谱](#section-6) (15)
7. [图谱层面的基因有无与基因家族拷贝数](#section-7) (26)
8. [图谱分析、索引与格式](#section-8) (22)
9. [可视化](#section-9) (26)
10. [表达、QTL 与泛基因组 GWAS](#section-10) (39)
11. [演化、祖先成分与渗入](#section-11) (27)
12. [葡萄属泛基因组研究与公开资源](#section-12) (30)
13. [工作流与流程](#section-13) (8)
14. [尚未在葡萄属上验证的设想](#section-14) (21)
15. [其他植物泛基因组研究与综述](#section-15) (24)

- [数据需求：泛基因组还需要搭配什么数据](#data-needs)
- [图片来源](#figure-credits)

各章节与本仓库脚本的对应路线为：图谱构建（01–05、12–13）→ 图谱质控（16）→ 群体基因分型（08 sketch、14、15）→ 变异分类与后处理（07、09）→ 共线性核验（10）。脚本编号仅作文件标识，并不等同于运行先后顺序。

<a id="section-1"></a>
## 1. 上游输入：分相组装

用于图谱构建前完成从头单倍型分相组装、冗余单倍型清理及染色体级挂载的工具，包括 hifiasm、Verkko 和 purge_dups。

![15 个栽培葡萄品种与 PN40024 参考基因组的组装统计与共线性评估。](figures/verified_20261224/OA04_pierre2026_fig1_assembly_continuity_15_cultivars.png)

*15 个栽培葡萄品种与 PN40024 参考基因组的组装统计与共线性评估。* Pierre P, Bacilieri R, This P et al. (2026). Pangenomic analyses in the cultivated grapevine confirm high genomic collinearity and extensive dispensable gene content likely involved in adaptation. G3: Genes, Genomes, Genetics 16, Fig. 1. [doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) (PMC13535373)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；由 WebP 转为 PNG，内容未改动。

**需要**：用于单倍型组装的长读长数据（HiFi 和/或 ONT）；仅在需要将 contig 排序挂载到染色体级别时，才额外补充 Hi-C、遗传图谱或光学图谱。[按情景看数据需求](#data-needs)

**分组：**
- *单倍型组装*（可替代）：hifiasm、Verkko、Flye、NextDenovo。HiFi 数据默认选 hifiasm（支持 trio 或 Hi-C 分相）；具备超长 ONT 读长且目标为 T2T 组装时选 Verkko；仅在纯 ONT 数据条件下选用 Flye 或 NextDenovo。
- *分相辅助*（可替代）：Hi-C phasing with GreenHill、PhaseGrass、NOHIC。仅在缺失亲本 trio 数据时采用，完成后应核查分相切换错误。
- *去除冗余单倍型片段*（可替代）：purge_dups、Purge Haplotigs。严格限于塌缩的初级组装，切勿用于已经分相的单倍型。
- *挂载*（按顺序）：YaHS 或 HapHiC 或 ALLHiC 或 3D-DNA 或 ALLMAPS 或 RagTag、Juicebox Assembly Tools (JBAT)。先执行自动挂载：有 Hi-C 时用 YaHS 或区分等位基因的 HapHiC，有遗传图谱时用 ALLMAPS，仅在具备近缘参考基因组时用 RagTag；随后在 JBAT 中人工校核。
- *缺口与端粒*（互补）：quarTeT、GCI。在执行 PanSN 规范重命名前，确认缺口数量与染色体端粒完整性。

- **hifiasm** (工具)。将 HiFi reads 组装为分相单倍型 contig，同时支持 trio 与 Hi-C 分相模式。葡萄栽培品种属于高度杂合的无性系，每个材料的两套分相单倍型天然构成变异图谱的最佳输入。[doi:10.1038/s41592-020-01056-5](https://doi.org/10.1038/s41592-020-01056-5) · [link](https://github.com/chhylp123/hifiasm) · [详情](docs/PANGENOME_CATALOG.md#L40)
- **Verkko** (工具)。联合 HiFi 与超长 ONT 读长构建端粒到端粒（T2T）分相组装。通过完整解析着丝粒和长串连重复序列，避免图谱路径在组装缺口处断裂，这在葡萄 T2T 组装中已得到验证。[doi:10.1038/s41587-023-01662-6](https://doi.org/10.1038/s41587-023-01662-6) · [link](https://github.com/marbl/verkko) · [详情](docs/PANGENOME_CATALOG.md#L41)
- **quarTeT** (工具)。面向 T2T 组装的缺口填补及端粒、着丝粒重复识别工具包。该工具诞生于园艺作物基因组学场景，适合在建图前快速核查端粒与着丝粒的完整度。[doi:10.1093/hr/uhad127](https://doi.org/10.1093/hr/uhad127) · [link](https://github.com/aaranyue/quarTeT) · [详情](docs/PANGENOME_CATALOG.md#L42)
- **purge_dups** (工具)。依据测序深度从初级组装中识别并剔除冗余 haplotig 及虚假重叠。消除假重复可防止其在下游图谱中被误判为拷贝数变异或 PAV 信号。[doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025) · [link](https://github.com/dfguan/purge_dups) · [详情](docs/PANGENOME_CATALOG.md#L43)
- **NOHIC** (工具)。将植物 contig 直接挂载到从泛基因组图谱抽样生成的个性化参考上，无需依赖 Hi-C 数据。[preprint] 葡萄泛基因组图谱建成后，该策略有望以更低的测序成本完成新 *Vitis* 材料的挂载。[待确认: 未核对代码网址] [doi:10.64898/2026.03.17.712436](https://doi.org/10.64898/2026.03.17.712436) · [详情](docs/PANGENOME_CATALOG.md#L44)
- **GCI** (工具)。基因组连续性评估工具（Genome Continuity Inspector），直接依据读长比对为 T2T 组装打分。适合在建图前区分真正连续的 T2T 葡萄单倍型与仅靠填补拼接得到的组装。[doi:10.1093/bioinformatics/btae633](https://doi.org/10.1093/bioinformatics/btae633) · [link](https://github.com/yeeus/GCI) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs001)
- **RagTag** (工具)。提供基于参考基因组的挂载、补缺与错装校正功能。可将早期 contig 级别的 *Vitis* 组装提升至染色体尺度，以满足 PanSN 按染色体建图的输入要求。[doi:10.1186/s13059-022-02823-7](https://doi.org/10.1186/s13059-022-02823-7) · [link](https://github.com/malonge/RagTag) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs002)
- **Hi-C phasing with GreenHill** (工具)。基于 Hi-C 互作信号同步完成单倍型挂载与分相。在缺乏亲本测序数据时，可为葡萄材料提供实用的分相方案。[doi:10.1186/s13059-023-03006-8](https://doi.org/10.1186/s13059-023-03006-8) · [link](https://github.com/ShunOuchi/GreenHill) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs003)
- **PhaseGrass** (工具)。参考引导的分相流程，可生成染色体级单倍型分辨的二倍体组装。为葡萄栽培品种这类高杂合异交基因组提供了可行的分相路径。[doi:10.1038/s41467-025-66377-5](https://doi.org/10.1038/s41467-025-66377-5) · [link](https://github.com/Yutang-ETH/PhaseGrass) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs004)
- **Flye** (工具)。基于重复图的长读长组装软件，兼容 ONT 与 PacBio 读长。在缺少 HiFi 覆盖度时，常作为葡萄纯 ONT 数据的默认组装工具。[doi:10.1038/s41587-019-0072-8](https://doi.org/10.1038/s41587-019-0072-8) · [link](https://github.com/mikolmogorov/Flye)
- **NextDenovo** (工具)。面向高错误率长读长（ONT/CLR）的先纠错后组装工具，内存开销较低。国内多项栽培葡萄与野生 *Vitis* 物种的 ONT 基因组组装均采用了该工具。[doi:10.1186/s13059-024-03252-4](https://doi.org/10.1186/s13059-024-03252-4) · [link](https://github.com/Nextomics/NextDenovo)

  <img src="docs/figures/catalog/01_nextdenovo_human_assemblies.jpg" width="360" alt="NextDenovo：35 个人类基因组用 NextDenovo 与 Flye 组装的统计对比（Fig. 2）">

  <sub>**NextDenovo**：35 个人类基因组用 NextDenovo 与 Flye 组装的统计对比（Fig. 2）。数据：人类（非葡萄数据）。来源：Hu et al. 2024, Genome Biology, Fig. 2（[doi:10.1186/s13059-024-03252-4](https://doi.org/10.1186/s13059-024-03252-4)），CC BY。</sub>
- **YaHS** (工具)。高效的 Hi-C 挂载工具，可将 contig 排序、定向并拼接为染色体级假分子。适合在建图前对各条葡萄单倍型执行快速染色体挂载。[doi:10.1093/bioinformatics/btac808](https://doi.org/10.1093/bioinformatics/btac808) · [link](https://github.com/c-zhou/yahs)
- **HapHiC** (工具)。不依赖参考基因组的单倍型分相组装 Hi-C 挂载工具。尤其适合高杂合葡萄栽培品种与种间杂交砧木，两套单倍型需各自独立挂载。[doi:10.1038/s41477-024-01755-3](https://doi.org/10.1038/s41477-024-01755-3) · [link](https://github.com/zengxiaofei/HapHiC)
- **ALLHiC** (工具)。面向多倍体和高杂合基因组的等位区分 Hi-C 挂载软件。适用于多倍体 *Vitis* 或 *Muscadinia* 材料及早期葡萄组装。[doi:10.1038/s41477-019-0487-8](https://doi.org/10.1038/s41477-019-0487-8) · [link](https://github.com/tangerzhang/ALLHiC)
- **3D-DNA** (工具)。基于 Hi-C 信号的挂载与错接校正流程，配合 Juicebox 进行交互式人工审校。在葡萄染色体组装的手工精修中应用广泛。[doi:10.1126/science.aal3327](https://doi.org/10.1126/science.aal3327) · [link](https://github.com/aidenlab/3d-dna)
- **ALLMAPS** (工具)。整合遗传图谱、光学图谱与共线性图谱对 scaffold 进行排序和定向。葡萄积累了高密度遗传连锁图谱，可借助 ALLMAPS 核验或修正染色体顺序。[doi:10.1186/s13059-014-0573-1](https://doi.org/10.1186/s13059-014-0573-1) · [link](https://github.com/tanghaibao/jcvi)
- **Purge Haplotigs** (工具)。结合测序深度与共线性信息，从初级组装中重分配等位 contig。可作为 purge_dups 的替代选择，其原始论文即以葡萄（赤霞珠）组装作为测试案例 [待确认：措辞]。[doi:10.1186/s12859-018-2485-7](https://doi.org/10.1186/s12859-018-2485-7) · [link](https://bitbucket.org/mroachawri/purge_haplotigs)
- **Juicebox Assembly Tools (JBAT)** (工具)。交互式 Hi-C 接触图编辑器，用于修正自动挂载遗留的错接与方向倒置。常作为葡萄染色体在 PanSN 重命名前的人工质检环节。[preprint] [doi:10.1101/254797](https://doi.org/10.1101/254797) · [link](https://github.com/aidenlab/Juicebox)

<a id="section-2"></a>
## 2. 图谱构建

用于构建与分区泛基因组变异图谱及压缩 de Bruijn 图谱的算法与命名规范，包括 PGGB、Minigraph-Cactus 和 PanSN-spec。

![构建植物超级泛基因组的三条路线：map-to-pan、全基因组比对与基于图的策略。](figures/verified_20261224/SC03_he2025_fig2_super_pangenome_pipelines.jpg)

*构建植物超级泛基因组的三条路线：map-to-pan、全基因组比对与基于图的策略。* He W, Li X, Qian Q et al. (2025). The developments and prospects of plant super-pangenomes: demands, approaches, and applications. Plant Communications 6, Figure 2. [doi:10.1016/j.xplc.2024.101230](https://doi.org/10.1016/j.xplc.2024.101230) (PMC11897476)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

![minigraph 的算法：用 minimizer 种子和链式比对把序列比对到图上，以及逐个比对组装、补入缺失序列的增量建图过程。](figures/verified_20261224/TL01_li2020_fig2_minigraph_mapping_construction.jpg)

*minigraph 的算法：用 minimizer 种子和链式比对把序列比对到图上，以及逐个比对组装、补入缺失序列的增量建图过程。* Li H, Feng X, Chu C (2020). The design and construction of reference pangenome graphs with minigraph. Genome Biology 21, Fig. 2. [doi:10.1186/s13059-020-02168-z](https://doi.org/10.1186/s13059-020-02168-z) (PMC7568353)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

![五种建图方法在规模递增的人类泛基因组上画出的 HLA-E 位点；同一位点的表示方式会随建图方法而变。数据来自人类。](figures/verified_20261224/TL04_andreace2023_fig2_hla_e_five_graph_methods.jpg)

*五种建图方法在规模递增的人类泛基因组上画出的 HLA-E 位点；同一位点的表示方式会随建图方法而变。数据来自人类。* Andreace F, Lechat P, Dufresne Y et al. (2023). Comparing methods for constructing and representing human pangenome graphs. Genome Biology 24, Fig. 2. [doi:10.1186/s13059-023-03098-2](https://doi.org/10.1186/s13059-023-03098-2) (PMC10691155)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：遵循 PanSN 规范按染色体命名的单倍型 FASTA 文件。建图阶段不需要群体测序读长。对于已经分相的单倍型，应先核查残留的假重复（BUSCO Duplicated、Merqury），仅在确认存在未清除 haplotig 时再运行 purge_dups。[按情景看数据需求](#data-needs)

**分组：**
- *图谱构建（按目标选）*（可替代）：PGGB、Minigraph-Cactus、minigraph。需要无偏全对全发现图谱时选 PGGB；需要以参考为锚点、可直接用于 Giraffe 分型的图谱时选 Minigraph-Cactus；仅需轻量级 SV 骨架时选 minigraph。本仓库采用双图谱配置，同时保留 PGGB 与 MC。
- *PGGB 主链*（按顺序）：wfmash、seqwish、smoothxg、GFAffix。PGGB 内部依次执行的四个核心阶段。
- *smoothxg 内部的 POA 引擎*（可替代）：abPOA、SPOA。smoothxg 内部调用的偏序比对后端。
- *比对与隐式图辅助*（互补）：SweepGA、impg。属于 PGGB 主链之外的辅助工具：SweepGA 用于过滤全基因组比对，impg 则直接查询由成对比对构成的隐式图谱。
- *全基因组比对*（可替代）：Progressive Cactus、SibeliaZ、pgr-tk、AlfaPang。默认路线之外的多基因组比对与局域建图备选方案。
- *k-mer 与 de Bruijn 图*（可替代）：Bifrost、GGCAT、Cuttlefish 2、TwoPaCo、rust-mdbg。计算高效的着色 k-mer 图，适用于序列级 PAV 查询，不适用于 SV 基因分型。
- *约定*（互补）：PanSN-spec、Chromosome-level graph partitioning、Pangenome graph construction review (Plant)。PanSN 命名规范与按染色体分图是建图的前置约定。

- **PGGB** (工具)。基于全对全比对构建无参考偏倚的变异图谱（wfmash → seqwish → smoothxg → GFAffix）。是本仓库默认采用的发现图谱（脚本 04–05），Grapepan v1.0 亦采用了 PGGB。[doi:10.1038/s41592-024-02430-3](https://doi.org/10.1038/s41592-024-02430-3) · [link](https://github.com/pangenome/pggb) · [详情](docs/PANGENOME_CATALOG.md#L54)

  <img src="docs/figures/catalog/02_pggb_drb1_odgi_draw_w1600.png" width="360" alt="PGGB：用 DRB1-3123 测试集（12 条人类 HLA-DRB1 单倍型序列）构建的 PGGB 图谱的 odgi draw 二维布局">

  <sub>**PGGB**：用 DRB1-3123 测试集（12 条人类 HLA-DRB1 单倍型序列）构建的 PGGB 图谱的 odgi draw 二维布局。数据：人类（非葡萄数据）。来源：仓库 [pangenome/pggb](https://github.com/pangenome/pggb/blob/4225c6ce010553ef353c5ea13805e38c2016b503/docs/img/DRB1-3123.fa.gz.pggb-E-s5000-l15000-p80-n10-a0-K16-k8-w50000-j5000-e5000-I0-R0-N.smooth.chop.og.lay.draw_mqc.png)，MIT。</sub>
- **Minigraph-Cactus** (工具)。以参考基因组为锚点，结合 minigraph 的 SV 骨架与 Cactus 碱基级比对构建泛基因组图谱，并同步输出 vg/Giraffe 索引。可直接生成供 Giraffe 分型的图谱，已在 Grapepan v1.0 和栽培葡萄 G3 2026 研究中采用；通过 cactus-pangenome 单条命令即可一站式产出 GBZ、VCF 及索引（对应脚本 12）。[doi:10.1038/s41587-023-01793-w](https://doi.org/10.1038/s41587-023-01793-w) · [link](https://github.com/ComparativeGenomicsToolkit/cactus) · [详情](docs/PANGENOME_CATALOG.md#L55)

  <img src="docs/figures/catalog/02_minigraph_cactus_yeast_chrI_w1600.png" width="360" alt="Minigraph-Cactus：Minigraph-Cactus 酵母泛基因组教程图谱中 I 号染色体的 odgi draw 布局（真实酵母组装）">

  <sub>**Minigraph-Cactus**：Minigraph-Cactus 酵母泛基因组教程图谱中 I 号染色体的 odgi draw 布局（真实酵母组装）。数据：酿酒酵母（非葡萄数据）。来源：仓库 [ComparativeGenomicsToolkit/cactus](https://github.com/ComparativeGenomicsToolkit/cactus/blob/1abe7c3e822d58d6c274c51738cbeb927614d747/doc/yeast-pg-chrI.full.draw.png)，MIT。</sub>
- **minigraph** (工具)。基于组装序列增量构建 SV 级别的 rGFA 图谱，并支持将新序列直接比对至图谱。为大规模 *Vitis* 面板提供轻快的纯 SV 图谱，脚本 13 已按染色体调用。[doi:10.1186/s13059-020-02168-z](https://doi.org/10.1186/s13059-020-02168-z) · [link](https://github.com/lh3/minigraph) · [详情](docs/PANGENOME_CATALOG.md#L56)
- **wfmash** (工具)。结合 mashmap 种子定位与波前比对算法的全基因组全对全比对器，构成 PGGB 的首步比对阶段。其相似度阈值参数（`-p`）直接决定分化程度较高的野生 *Vitis* 物种能否顺利并入同一图谱。[link](https://github.com/waveygang/wfmash) · [详情](docs/PANGENOME_CATALOG.md#L57)
- **seqwish** (工具)。通过对成对比对中的碱基匹配求传递闭包，直接诱导生成变异图谱。作为 PGGB 的核心诱导引擎，其行为决定了葡萄重复序列区域的局部图谱复杂度。[link](https://github.com/pangenome/seqwish) · [详情](docs/PANGENOME_CATALOG.md#L58)
- **smoothxg** (工具)。对原始 seqwish 图谱执行局部偏序重比对（POA）与规范化，消除比对噪声。可在 *Vitis* 图谱变异检测前显著压缩虚假的小气泡。[link](https://github.com/pangenome/smoothxg) · [详情](docs/PANGENOME_CATALOG.md#L59)
- **GFAffix** (工具)。在保持路径拓扑不变的前提下折叠变异图谱中的共享前后缀。作为 PGGB 的终末规整步骤，可减小图谱体积并使后续变异分解更干净。[link](https://github.com/codialab/GFAffix) · [详情](docs/PANGENOME_CATALOG.md#L60)
- **impg** (工具)。将全对全比对视作隐式泛基因组图谱，无需构建完整图谱即可投影并提取任意同源位点。便于以低成本跨大量单倍型精细剖析葡萄的单个目标区域（如性别决定位点或果色位点）。[link](https://github.com/pangenome/impg) · [详情](docs/PANGENOME_CATALOG.md#L61)
- **AlfaPang** (工具)。免比对变异图谱构建器，旨在替代 PGGB 的前段耗时步骤。当 *Vitis* 面板扩展至数百条单倍型时，有望大幅压降计算成本。[doi:10.1186/s13015-025-00277-7](https://doi.org/10.1186/s13015-025-00277-7) · [link](https://github.com/AdamCicherski/AlfaPang) · [详情](docs/PANGENOME_CATALOG.md#L62)
- **Progressive Cactus** (工具)。可扩展至大量基因组的无参考多基因组比对器。适合跨越 *Vitis* 与 *Muscadinia* 的属级比较，应对序列分化超出变异图谱适用范围的情形。[doi:10.1038/s41586-020-2871-y](https://doi.org/10.1038/s41586-020-2871-y) · [link](https://github.com/ComparativeGenomicsToolkit/cactus) · [详情](docs/PANGENOME_CATALOG.md#L63)
- **pgr-tk** (工具)。构建 minimizer 锚定的序列图谱（MAP graphs）与主束（principal bundles），用于位点级泛基因组解析。尤其适合跨葡萄单倍型比较富含重复的抗病基因簇（如 NLR 位点）。[doi:10.1038/s41592-023-01914-y](https://doi.org/10.1038/s41592-023-01914-y) · [link](https://github.com/cschin/pgr-tk) · [详情](docs/PANGENOME_CATALOG.md#L64)
- **Bifrost** (工具)。面向大规模基因组集合的着色压缩 de Bruijn 图构建与查询工具。为 *Vitis* 面板提供免比对的 k-mer 图表示，支持 k-mer GWAS 与序列存在性查询。[doi:10.1186/s13059-020-02135-8](https://doi.org/10.1186/s13059-020-02135-8) · [link](https://github.com/pmelsted/bifrost) · [详情](docs/PANGENOME_CATALOG.md#L65)
- **GGCAT** (工具)。高通量压缩着色 de Bruijn 图构建器。可将 k-mer 图谱分析顺利扩展至大型重测序群体。[doi:10.1101/gr.277615.122](https://doi.org/10.1101/gr.277615.122) · [link](https://github.com/algbio/ggcat) · [详情](docs/PANGENOME_CATALOG.md#L66)
- **Cuttlefish 2** (工具)。低内存消耗的压缩 de Bruijn 图构建工具，可容纳大量参考基因组。为基于 k-mer 的关联分析提供轻量级图谱表示。[doi:10.1186/s13059-022-02743-6](https://doi.org/10.1186/s13059-022-02743-6) · [link](https://github.com/COMBINE-lab/cuttlefish) · [详情](docs/PANGENOME_CATALOG.md#L67)
- **Pangenome graph construction review (Plant)** (分析)。综述植物图谱泛基因组的构建、比对与分型方法及其现实局限，呈现了较新的植物领域方法全景。[doi:10.1007/s42994-025-00206-7](https://doi.org/10.1007/s42994-025-00206-7) · [详情](docs/PANGENOME_CATALOG.md#L68)
- **PanSN-spec** (设想)。泛基因组序列命名规范（`sample#haplotype#contig`）。脚本 01 已默认实施，确保 *Vitis* 单倍型在所有下游工具中保持清晰可溯源。[link](https://github.com/pangenome/PanSN-spec) · [详情](docs/PANGENOME_CATALOG.md#L69)
- **Chromosome-level graph partitioning** (设想)。按染色体或按 mash 群落分别构建子图，以约束内存峰值与运行耗时。葡萄具有 19 条高度共线性的染色体，天然适合按染色体分区建图。[doi:10.1093/bioinformatics/btae609](https://doi.org/10.1093/bioinformatics/btae609) · [link](https://github.com/nf-core/pangenome) · [详情](docs/PANGENOME_CATALOG.md#L70)
- **SweepGA** (工具)。结合平面扫描过滤与支架链式连接的全对全基因组比对器（FastGA/wfmash）。（年份为仓库创建年；未核对该论文）可滤除由转座子引发的跨染色体虚假比对，解决葡萄建图中的常见干扰。[link](https://github.com/pangenome/sweepga) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs005)
- **SibeliaZ** (工具)。在多套近缘基因组间快速识别局部共线性区块。可提供葡萄单倍型的共线性区块视图，但 SibeliaZ 本身并不构建泛基因组图谱，属于更贴近第 6 节思路的无图替代方案。[doi:10.1038/s41467-020-19777-8](https://doi.org/10.1038/s41467-020-19777-8) · [link](https://github.com/medvedevgroup/SibeliaZ) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs006)
- **abPOA** (工具)。采用自适应带状搜索的高速偏序比对（POA）库。在 PGGB 的 smoothxg 步骤中承担局部规整计算，针对葡萄调优 PGGB 参数时需了解其特性。[doi:10.1093/bioinformatics/btaa963](https://doi.org/10.1093/bioinformatics/btaa963) · [link](https://github.com/yangao07/abPOA)
- **SPOA** (工具)。基于 SIMD 指令加速的偏序比对库，是 smoothxg 可调用的另一套 POA 引擎，在葡萄 PGGB 图谱平滑中与 abPOA 承担相同职能。[doi:10.1101/gr.214270.116](https://doi.org/10.1101/gr.214270.116) · [link](https://github.com/rvaser/spoa)
- **TwoPaCo** (工具)。由多套完整基因组构建压缩 de Bruijn 图。无需序列比对即可将所有葡萄单倍型汇入 k-mer 级图谱开展比较。[doi:10.1093/bioinformatics/btw609](https://doi.org/10.1093/bioinformatics/btw609) · [link](https://github.com/medvedevgroup/TwoPaCo)
- **rust-mdbg** (工具)。在 minimizer 空间内构建 de Bruijn 图，组装与建图速度极快。可在普通笔记本级别硬件上对大批葡萄组装快速构建探索性图谱。[doi:10.1016/j.cels.2021.08.009](https://doi.org/10.1016/j.cels.2021.08.009) · [link](https://github.com/ekimb/rust-mdbg)

<a id="section-3"></a>
## 3. 基因分型前的组装与图谱质控

在开展群体基因分型之前，用于核查组装完整性、碱基准确度及图谱拓扑结构的评估工具与基准框架，包括 Merqury、Inspector 和 Truvari。

![用分阶段的杂种及其北美葡萄亲本物种评估图的灵敏度。](figures/verified_20261224/OA02_cochetel2023_fig3_graph_sensitivity_triploid_hybrids.jpg)

*用分阶段的杂种及其北美葡萄亲本物种评估图的灵敏度。* Cochetel N, Minio A, Guarracino A et al. (2023). A super-pangenome of the North American wild grape species. Genome Biology 24, Fig. 3. [doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) (PMC10729490)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

![PG-SCUnK 对牛、人、雀和葡萄的公开泛基因组图给出的评分，用三元图表示共享、单拷贝与缺失 k-mer 的比例。](figures/verified_20261224/TL06_cumer2025_fig2_pgscunk_ternary_grapevine.jpg)

*PG-SCUnK 对牛、人、雀和葡萄的公开泛基因组图给出的评分，用三元图表示共享、单拷贝与缺失 k-mer 的比例。* Cumer T, Milia S, Leonard AS et al. (2025). PG-SCUnK: measuring pangenome graph representativeness using single-copy and universal K-mers. BMC Bioinformatics 27, Fig. 2. [doi:10.1186/s12859-025-06355-2](https://doi.org/10.1186/s12859-025-06355-2) (PMC12859900)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：待检组装或图谱；若涉及 k-mer 谱分析或碱基准确度检验，还需配套提供原始组装读长。[按情景看数据需求](#data-needs)

**分组：**
- *组装准确度*（互补）：Merqury、Merfin、CRAQ、Inspector、Flagger、QUAST、gfastats。逐条单倍型用 Merqury 计算 QV，抛光后用 Merfin 核验，建图前以 Flagger 或 CRAQ 屏蔽不可靠区段。
- *完整性*（互补）：BUSCO、compleasm、OMArk、LAI、tidk。compleasm 可作高速版 BUSCO，LAI 评估重复区连续性，tidk 核查端粒序列。
- *读长与污染*（互补）：GenomeScope 2.0、Smudgeplot、KAT、BlobToolKit、skani。由原始读长估算倍性与杂合度，并用 skani 排查调包或标错的组装。
- *图谱质控与基准*（互补）：odgi stats / validate、gfatools、gretl、Truvari、vcfdist、Leave-one-out haplotype benchmark、Crop graph evaluation framework、Human graph method comparison。脚本 16 封装了 odgi + panacus，Truvari 与 vcfdist 用于比对图谱 VCF，留一法基准则用于评估分型准确度。

- **Merqury** (工具)。免参考、基于 k-mer 谱评估组装碱基质量值（QV）、完整度与单倍型分相质量。每条单倍型并入图谱前均应运行。[doi:10.1186/s13059-020-02134-9](https://doi.org/10.1186/s13059-020-02134-9) · [link](https://github.com/marbl/merqury) · [详情](docs/PANGENOME_CATALOG.md#L80)

  <img src="docs/figures/catalog/03_merqury_arabidopsis_spectra_cn.png" width="360" alt="Merqury：拟南芥 Col-0 × Cvi-0 F1 的 TrioCanu CLR Col-0 单倍型组装的 Merqury 拷贝数谱">

  <sub>**Merqury**：拟南芥 Col-0 × Cvi-0 F1 的 TrioCanu CLR Col-0 单倍型组装的 Merqury 拷贝数谱。数据：拟南芥（非葡萄数据）。来源：仓库 [marbl/merqury](https://github.com/marbl/merqury/blob/88f37c0f4dbb073001d194bcc5d5989a0b0527df/example/triocanu_clr.col.spectra-cn.fl.png)，公有领域（美国政府作品，NHGRI）。</sub>
- **BUSCO** (工具)。依托保守单拷贝直系同源基因评估基因空间完整度。是各条 *Vitis* 单倍型的常规质控门槛（Grapepan 报道约 98%）；谱系数据集现依托 OrthoDB v12（2024 年更新，doi:10.1093/nar/gkae987）。[doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) · [link](https://busco.ezlab.org/) · [详情](docs/PANGENOME_CATALOG.md#L81)
- **compleasm** (工具)。基于 miniprot 的高速 BUSCO 风格完整度评估工具。便于对数十条葡萄单倍型开展批量复检。[doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595) · [link](https://github.com/huangnengCSU/compleasm) · [详情](docs/PANGENOME_CATALOG.md#L82)
- **LAI** (工具)。长末端重复序列组装指数（LTR Assembly Index），用于衡量重复序列空间的连续性。葡萄基因组约 55–59% 为转座子，LAI 可在建图前提前暴露重复区组装薄弱的样本。[doi:10.1093/nar/gky730](https://doi.org/10.1093/nar/gky730) · [link](https://github.com/oushujun/LTR_retriever) · [详情](docs/PANGENOME_CATALOG.md#L83)
- **Inspector** (工具)。基于读长比对检测并校正组装错误。可截获结构性错装，防止其在图谱中被误判为真实 SV。[doi:10.1186/s13059-021-02527-4](https://doi.org/10.1186/s13059-021-02527-4) · [link](https://github.com/Maggi-Chen/Inspector) · [详情](docs/PANGENOME_CATALOG.md#L84)
- **CRAQ** (工具)。根据软剪切读长比对信号精准定位局部与结构性组装错误。可在单碱基分辨率下区分真实的 *Vitis* SV 与组装伪影。[doi:10.1038/s41467-023-42336-w](https://doi.org/10.1038/s41467-023-42336-w) · [link](https://github.com/JiaoLaboratory/CRAQ) · [详情](docs/PANGENOME_CATALOG.md#L85)
- **Flagger** (工具)。基于测序覆盖度标记二倍体组装中错误、虚假重复或塌缩区段的工具（HPRC）。适合在建图前屏蔽分相葡萄单倍型中的不可靠区间。[doi:10.1038/s41586-023-05896-x](https://doi.org/10.1038/s41586-023-05896-x) · [link](https://github.com/mobinasri/flagger) · [详情](docs/PANGENOME_CATALOG.md#L86)
- **Crop graph evaluation framework** (分析)。以完整度、冗余率与 SV 保真度等指标在作物数据上系统评测 minigraph、PGGB 和 Minigraph-Cactus。为选择和论证 *Vitis* 建图工具提供现成质控标准。[doi:10.1093/gigascience/giaf121](https://doi.org/10.1093/gigascience/giaf121) · [详情](docs/PANGENOME_CATALOG.md#L87)

  <img src="docs/figures/catalog/03_crop_graph_eval_sorghum.jpg" width="360" alt="Crop graph evaluation framework：用真实高粱组装构建的 Minigraph-Cactus、PGGB 和 Minigraph 图谱的特征与缺失基因（Figure 4）">

  <sub>**Crop graph evaluation framework**：用真实高粱组装构建的 Minigraph-Cactus、PGGB 和 Minigraph 图谱的特征与缺失基因（Figure 4）。数据：高粱（非葡萄数据）。来源：Kopalli et al. 2025, GigaScience, Figure 4（[doi:10.1093/gigascience/giaf121](https://doi.org/10.1093/gigascience/giaf121)），CC BY。</sub>
- **Human graph method comparison** (分析)。系统评估不同建图算法如何改变图谱拓扑结构及下游分析表现。有助于理解 PGGB 与 MC 图谱在气泡形态和总体规模上的差异。[doi:10.1186/s13059-023-03098-2](https://doi.org/10.1186/s13059-023-03098-2) · [详情](docs/PANGENOME_CATALOG.md#L88)
- **odgi stats / validate** (工具)。执行变异图谱统计、路径完整性校验与基于布局的拓扑质控。构成脚本 16 的质控主干，应在启动任何群体基因分型之前运行。[doi:10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) · [link](https://github.com/pangenome/odgi) · [详情](docs/PANGENOME_CATALOG.md#L89)
- **gfatools** (工具)。用于 GFA 与 rGFA 图谱格式转换与指标汇总。适合对 minigraph 输出执行快速合理性核查。[link](https://github.com/lh3/gfatools) · [详情](docs/PANGENOME_CATALOG.md#L90)
- **Truvari** (工具)。依据序列相似度比较、合并并评测 SV VCF 文件。可将图谱解析出的 SV 与组装层面的 SyRI 结果进行交叉评测。[doi:10.1186/s13059-022-02840-6](https://doi.org/10.1186/s13059-022-02840-6) · [link](https://github.com/ACEnglish/truvari) · [详情](docs/PANGENOME_CATALOG.md#L91)
- **vcfdist** (工具)。兼顾分相信息的小变异与结构变异联合评测工具。适用于在留出的 *Vitis* 单倍型上评估图谱基因分型准确度。[doi:10.1038/s41467-023-43876-x](https://doi.org/10.1038/s41467-023-43876-x) · [link](https://github.com/TimD1/vcfdist) · [详情](docs/PANGENOME_CATALOG.md#L92)
- **Leave-one-out haplotype benchmark** (设想)。从建图面板中剔除一个已组装样本，用其余样本建图并对该样本读长分型，再与留出组装对比。在缺乏独立真值集的情况下，这是评估 *Vitis* 图谱分型精度的标准方案。[doi:10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w) · [详情](docs/PANGENOME_CATALOG.md#L93)
- **gretl** (工具)。计算节点与路径相似度、自助法增长曲线及滑窗图谱指标。支持在窗口尺度上精细对比 PGGB 与 MC 葡萄图谱。[doi:10.1093/bioinformatics/btae755](https://doi.org/10.1093/bioinformatics/btae755) · [link](https://github.com/MoinSebi/gretl) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs007)
- **gfastats** (工具)。提供组装与图谱的标准化统计与基础序列操作。可在多套 *Vitis* 组装间产出统一口径的 N50 与缺口指标。[doi:10.1093/bioinformatics/btac460](https://doi.org/10.1093/bioinformatics/btac460) · [link](https://github.com/vgl-hub/gfastats) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs008)
- **skani** (工具)。基于稀疏链式匹配快速估算平均核苷酸一致性（ANI）。对于包含野生种的图谱面板，其成对相似度估算比 Mash 更为精确。[doi:10.1038/s41592-023-02018-3](https://doi.org/10.1038/s41592-023-02018-3) · [link](https://github.com/bluenote-1577/skani) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs009)
- **QUAST** (工具)。统计组装连续性，并在提供参考基因组时报告错装数量。常作每条葡萄单倍型入图前的第一道常规体检。[doi:10.1093/bioinformatics/btt086](https://doi.org/10.1093/bioinformatics/btt086) · [link](https://github.com/ablab/quast)
- **GenomeScope 2.0** (工具)。利用读长 k-mer 频谱估算基因组大小、杂合度与倍性。有助于在确定分相组装方案前先行评估葡萄品种的杂合水平。[doi:10.1038/s41467-020-14998-3](https://doi.org/10.1038/s41467-020-14998-3) · [link](https://github.com/tbenavi1/genomescope2.0)

  <img src="docs/figures/catalog/03_genomescope2_seabass_w1600.png" width="360" alt="GenomeScope 2.0：欧洲鲈鱼短读长的 GenomeScope 2.0 k-mer（k=21）分布与模型拟合（仓库示例 example1）">

  <sub>**GenomeScope 2.0**：欧洲鲈鱼短读长的 GenomeScope 2.0 k-mer（k=21）分布与模型拟合（仓库示例 example1）。数据：欧洲鲈鱼（非葡萄数据）。来源：仓库 [tbenavi1/genomescope2.0](https://github.com/tbenavi1/genomescope2.0/blob/8f25e3a25eaa691cdae474daf5cfe5416bfc60dc/user_data/example1/plot.png)，Apache-2.0。</sub>
- **Smudgeplot** (工具)。依据杂合 k-mer 对分布推断倍性。用于核实 *Vitis* 品种及砧木材料的二倍体或多倍体状态。[doi:10.1038/s41467-020-14998-3](https://doi.org/10.1038/s41467-020-14998-3) · [link](https://github.com/KamilSJaron/smudgeplot)

  <img src="docs/figures/catalog/03_smudgeplot_strawberry.jpg" width="360" alt="Smudgeplot：真实数据的 Smudgeplot：三倍体根结线虫 Meloidogyne floridensis 与八倍体草莓（Fig. 8）">

  <sub>**Smudgeplot**：真实数据的 Smudgeplot：三倍体根结线虫 Meloidogyne floridensis 与八倍体草莓（Fig. 8）。数据：根结线虫和栽培草莓（非葡萄数据）。来源：Ranallo-Benavidez et al. 2020, Nature Communications, Fig. 8（[doi:10.1038/s41467-020-14998-3](https://doi.org/10.1038/s41467-020-14998-3)），CC BY。</sub>
- **KAT** (工具)。对比测序读长与组装之间的 k-mer 谱，暴露缺失或虚假重复的序列。用于检验葡萄单倍型组装是否完整保留了两套等位序列，而非塌缩为单套。[doi:10.1093/bioinformatics/btw663](https://doi.org/10.1093/bioinformatics/btw663) · [link](https://github.com/EarlhamInst/KAT)
- **OMArk** (工具)。对照已知基因家族检查基因集的完整度及物种污染。与 BUSCO 互补，用于跨葡萄组装比较基因集质量（基因模型构建本身归属 gene-structure-annotation）。[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) · [link](https://github.com/DessimozLab/OMArk)
- **tidk** (工具)。沿组装序列扫描并绘制端粒重复阵列分布。可快速确认葡萄 T2T 单倍型每条染色体两端是否均具完整端粒。[doi:10.1093/bioinformatics/btaf049](https://doi.org/10.1093/bioinformatics/btaf049) · [link](https://github.com/tolkit/telomeric-identifier)
- **BlobToolKit** (工具)。联绘 contig 的 GC 含量、测序深度与物种归属以筛查外源污染。适合在建图前剔除葡萄组装中混入的真菌、细菌或细胞器 contig。[doi:10.1534/g3.119.400908](https://doi.org/10.1534/g3.119.400908) · [link](https://github.com/genomehubs/blobtoolkit)
- **Merfin** (工具)。借助读长 k-mer 过滤变异检测与抛光修订并评估组装 QV。用于核验抛光过程没有误删葡萄单倍型中真实的杂合位点。[doi:10.1038/s41592-022-01445-y](https://doi.org/10.1038/s41592-022-01445-y) · [link](https://github.com/arangrhie/merfin)

<a id="section-4"></a>
## 4. 变异发现：序列 PAV、结构变异和 TE 插入

用于检测序列存在/缺失变异（PAV）、结构变异（SV）以及转座元件（TE）插入多态性的检测工具与图谱分解方法，包括 panacus、vg deconstruct 和 GraffiTE。从头 TE 文库构建不属于本仓库范畴，相关流程维护在 `TE-Lib` 中。

![15 个栽培葡萄品种中泛 TE 家族的多样性、分布与组成。](figures/verified_20261224/OA05_pierre2026_fig3_pante_families_15_cultivars.png)

*15 个栽培葡萄品种中泛 TE 家族的多样性、分布与组成。* Pierre P, Bacilieri R, This P et al. (2026). Pangenomic analyses in the cultivated grapevine confirm high genomic collinearity and extensive dispensable gene content likely involved in adaptation. G3: Genes, Genomes, Genetics 16, Fig. 3. [doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) (PMC13535373)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；由 WebP 转为 PNG，内容未改动。

![缺失、插入、倒位和串联重复在读段深度、读段对、断裂读段和从头组装四类检测方法中留下的信号。](figures/verified_20261224/SC05_tattini2015_sv_signatures_detection_methods.png)

*缺失、插入、倒位和串联重复在读段深度、读段对、断裂读段和从头组装四类检测方法中留下的信号。* Lorenzo Tattini、Romina D'Aurizio、Alberto Magi，出自 Tattini et al. 2015, Frontiers in Bioengineering and Biotechnology, [doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092)。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；由 JPG 转为 PNG，内容未改动。

**需要**：开展序列 PAV 与 SV 检测需要图谱或分相组装；分析 TE 插入多态性时，还需配套使用 TE-Lib 中校核完备的 TE 文库。[按情景看数据需求](#data-needs)

**分组：**
- *序列 PAV 与增长曲线*（互补）：panacus、odgi pav、pangrowth、panagram、GraTools、PanK-Pipeline、Heaps law openness。4a 小节刻画序列或滑窗层面的有无状态，有别于基因层面的 PAV（见第 7 节）。
- *图谱分解*（按顺序）：vg deconstruct、vcfbub、vcfwave (vcflib)、collapse-bubble。依次执行 vg deconstruct → vcfbub → vcfwave，可获得规范化的图谱 VCF。
- *基于组装的 SV*（可替代）：SyRI、PAV (EichlerLab assembly variant caller)、SVIM-asm、dipcall、Assemblytics。逐条单倍型相对 PN_T2T 检测变异，其中 SyRI 还可进一步解析倒位与易位。
- *基于读长的 SV*（按顺序）：Sniffles2 或 cuteSV 或 SVision-pro 或 DeBreak 或 SVDSS 或 Delly 或 Manta、Jasmine 或 SURVIVOR。先按样本独立检测（长读长选 Sniffles2 群体模式或 cuteSV，短读长选 Delly 或 Manta），随后用 Jasmine 或 SURVIVOR 跨样本合并。
- *TE 插入*（可替代）：GraffiTE、McClintock 2、TEMP2。基于图谱开展 TE 分型选 GraffiTE；需要组合多个短读长检测器时选 McClintock 2。

### (a) 序列和窗口 PAV，以及增长曲线

序列或基因组滑窗尺度的存在/缺失变异及泛基因组增长曲线。此类指标度量序列空间的变化，并非基因水平 PAV。

- **panacus** (工具)。直接从变异图谱计算泛基因组增长曲线与核心区间规模（支持按碱基、节点或边统计）。脚本 06 调用该工具，统计口径为序列水平（bp）增长，而非基因 PAV。[doi:10.1093/bioinformatics/btae720](https://doi.org/10.1093/bioinformatics/btae720) · [link](https://github.com/codialab/panacus) · [详情](docs/PANGENOME_CATALOG.md#L105)

  <img src="docs/figures/catalog/04_panacus_hprc_chr22.png" width="360" alt="panacus：HPRC v1.0 PGGB 图谱 chr22 的 panacus 节点覆盖直方图与泛基因组增长曲线">

  <sub>**panacus**：HPRC v1.0 PGGB 图谱 chr22 的 panacus 节点覆盖直方图与泛基因组增长曲线。数据：人类（HPRC）（非葡萄数据）。来源：仓库 [marschall-lab/panacus](https://github.com/marschall-lab/panacus/blob/79ba82b01f7d44b22faada755f05464f045fbd20/docs/chr22.hprc-v1.0-pggb.histgrowth.node.png)，MIT。</sub>
- **odgi pav** (工具)。统计变异图谱中各条路径在指定 BED 窗口内的存在与缺失状态。用于量化葡萄单倍型的窗口级序列 PAV，需与基因 PAV 区分报告。[doi:10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) · [link](https://github.com/pangenome/odgi) · [详情](docs/PANGENOME_CATALOG.md#L106)
- **GraTools** (工具)。对 GFA 文件一次性建索引，随后提取子图、核心/可变区段比例以及类群特有片段。[preprint] 适合筛查野生与栽培葡萄、或鲜食与酿酒品种之间的类群特有序列。[doi:10.64898/2025.12.01.691558](https://doi.org/10.64898/2025.12.01.691558) · [link](https://gratools.readthedocs.io/) · [详情](docs/PANGENOME_CATALOG.md#L107)
- **Heaps law openness** (设想)。利用幂律模型拟合泛基因组增长曲线，以判断泛基因组呈开放型还是封闭型。适合解读 *Vitis* 的 panacus 曲线（属级超级泛基因组呈开放趋势，而 *V. vinifera* 种内已近封闭）。[doi:10.1016/j.mib.2008.09.006](https://doi.org/10.1016/j.mib.2008.09.006) · [详情](docs/PANGENOME_CATALOG.md#L108)
- **PanK-Pipeline** (工具)。将 k-mer 存在/缺失分型输出为 VCF，进而开展 PCA、群体结构及系统发育分析（以 *Brassica rapa* 为例）。属于序列级 PAV 而非基因 PAV。（年份为仓库创建年；未核对该论文）可在葡萄种质间实现免参考序列 PAV 分析。[link](https://github.com/caixu0518/PanK-Pipeline) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs010)
- **panagram** (工具)。基于 KMC k-mer 索引的免比对泛基因组浏览与分析工具，刻画序列级存在状态而非基因 PAV。（年份为仓库创建年；未核对该论文）支持沿葡萄染色体交互浏览 k-mer PAV 分布。[link](https://github.com/kjenike/panagram) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs011)
- **pangrowth** (工具)。分别从 k-mer 或基因家族层面估算泛基因组增长趋势与开放度。（年份为仓库创建年；未核对该论文）在 *Vitis* 研究中应分别报告 k-mer（序列）增长与基因家族增长，两者对应不同的生物学问题；基因家族增长归属第 7 节，切勿与 4a 节的序列/窗口 PAV 混为一谈。[link](https://github.com/gi-bielefeld/pangrowth) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs012)

### (b) 结构变异和 TE 插入

从变异图谱、分相组装或携带新等位基因的长读长比对中检出的结构变异与 TE 插入多态性。

- **vg deconstruct** (工具)。以指定参考路径为坐标系，将图谱气泡分解为 VCF 变异记录。对应脚本 05 中直接面向图谱的变异发现步骤。[doi:10.1038/nbt.4227](https://doi.org/10.1038/nbt.4227) · [link](https://github.com/vgteam/vg) · [详情](docs/PANGENOME_CATALOG.md#L114)

  <img src="docs/figures/catalog/04_vg_deconstruct_na_vitis.jpg" width="360" alt="vg deconstruct：从 9 个北美葡萄属物种（18 条单倍型）的 PGGB 超泛基因组图谱拆解出的变异：数量、大小分布与影响（Fig. 5）">

  <sub>**vg deconstruct**：从 9 个北美葡萄属物种（18 条单倍型）的 PGGB 超泛基因组图谱拆解出的变异：数量、大小分布与影响（Fig. 5）。数据：9 个北美葡萄属物种（葡萄数据）。来源：Cochetel et al. 2023, Genome Biology, Fig. 5（[doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2)），CC BY。</sub>
- **vcfbub** (工具)。从分解后的图谱 VCF 中滤除嵌套气泡与超大跨度气泡。在进入群体遗传分析前剥离兆碱基级的嵌套复杂位点。[link](https://github.com/pangenome/vcfbub) · [详情](docs/PANGENOME_CATALOG.md#L115)
- **vcfwave (vcflib)** (工具)。将图谱中复杂的多等位基因记录重新比对并拆解为基本的 SNP、indel 和 SV，使图谱 VCF 能够顺畅衔接常规葡萄群体遗传学软件。[doi:10.1371/journal.pcbi.1009123](https://doi.org/10.1371/journal.pcbi.1009123) · [link](https://github.com/vcflib/vcflib) · [详情](docs/PANGENOME_CATALOG.md#L116)
- **SyRI** (工具)。在两套染色体级组装之间识别共线性区块、大尺度重排与局部变异。脚本 10 调用该软件，提供独立于图谱的组装级 SV 参照集。[doi:10.1186/s13059-019-1911-0](https://doi.org/10.1186/s13059-019-1911-0) · [link](https://github.com/schneebergerlab/syri) · [详情](docs/PANGENOME_CATALOG.md#L117)
- **PAV (EichlerLab assembly variant caller)** (工具)。基于分相组装与参考基因组的比对，同步检出 SNV、indel、SV 与倒位。可为每条葡萄单倍型产出分相 SV 变异集，用于与图谱气泡交叉印证。[doi:10.1126/science.abf7117](https://doi.org/10.1126/science.abf7117) · [link](https://github.com/EichlerLab/pav) · [详情](docs/PANGENOME_CATALOG.md#L118)
- **SVIM-asm** (工具)。轻量级组装对参考 SV 检测工具。在处理大批量 *Vitis* 单倍型时，可作为 PAV（EichlerLab 组装变异检测工具）的快捷替代。[doi:10.1093/bioinformatics/btaa1034](https://doi.org/10.1093/bioinformatics/btaa1034) · [link](https://github.com/eldariont/svim-asm) · [详情](docs/PANGENOME_CATALOG.md#L119)
- **Sniffles2** (工具)。支持群体规模合并（SNF 文件）与嵌合型 SV 识别的长读长 SV 检测工具。适用于葡萄芽变克隆和自然群体的 HiFi/ONT 重测序数据。[doi:10.1038/s41587-023-02024-y](https://doi.org/10.1038/s41587-023-02024-y) · [link](https://github.com/fritzsedlazeck/Sniffles) · [详情](docs/PANGENOME_CATALOG.md#L120)
- **cuteSV** (工具)。基于特征信号聚类的高速长读长 SV 检测器。常与 Sniffles2 联合运行，在 *Vitis* 长读长数据中构建多软件一致集。[doi:10.1186/s13059-020-02107-y](https://doi.org/10.1186/s13059-020-02107-y) · [link](https://github.com/tjiangHIT/cuteSV) · [详情](docs/PANGENOME_CATALOG.md#L121)
- **SVision-pro** (工具)。基于神经网络从长读长中识别复杂、新生与体细胞 SV。适合发掘葡萄克隆间（如黑比诺品系）的体细胞结构变异。[doi:10.1038/s41587-024-02190-7](https://doi.org/10.1038/s41587-024-02190-7) · [link](https://github.com/songbowang125/SVision-pro) · [详情](docs/PANGENOME_CATALOG.md#L122)
- **Jasmine** (工具)。采用最小生成森林算法跨样本整合 SV 变异集。可将多个葡萄样本的独立检测结果汇总为非冗余 SV 目录。[doi:10.1038/s41592-022-01753-3](https://doi.org/10.1038/s41592-022-01753-3) · [link](https://github.com/mkirsche/Jasmine) · [详情](docs/PANGENOME_CATALOG.md#L123)
- **SURVIVOR** (工具)。提供 SV 模拟、跨样本合并与结果比对功能。作为经典的合并与共识工具，在植物 SV 研究中至今仍广为采用。[doi:10.1038/ncomms14061](https://doi.org/10.1038/ncomms14061) · [link](https://github.com/fritzsedlazeck/SURVIVOR) · [详情](docs/PANGENOME_CATALOG.md#L124)
- **SVarp** (工具)。从比对到泛基因组图谱的长读长中发掘图谱尚未收录的新 SV 等位基因。[preprint] 面向葡萄图谱实现真正的新变异发现，而非仅对已有气泡分型。[doi:10.1101/2024.02.18.580171](https://doi.org/10.1101/2024.02.18.580171) · [link](https://github.com/asylvz/SVarp) · [详情](docs/PANGENOME_CATALOG.md#L125)
- **SVPG** (工具)。依托单倍型分辨泛基因组参考从长读长检出 SV，并将新样本快速增补入图谱。[preprint] 无需重建整张图谱即可纳入新的 *Vitis* 种质。[doi:10.1101/2025.07.11.664486](https://doi.org/10.1101/2025.07.11.664486) · [link](https://github.com/coopsor/SVPG) · [详情](docs/PANGENOME_CATALOG.md#L126)
- **Swave** (工具)。结合深度学习与群体特征，直接从组装来源的泛基因组图谱解析简单和复杂 SV。在 PGGB 与 MC 葡萄图谱上的 SV 分类表现优于单纯气泡分解。[doi:10.1038/s41588-026-02538-6](https://doi.org/10.1038/s41588-026-02538-6) · [link](https://github.com/songbowang125/Swave) · [详情](docs/PANGENOME_CATALOG.md#L127)
- **GraffiTE** (工具)。从分相组装或长读长中检出多态性 TE 插入，进而构建 TE 变异图谱并分型（v1.1 扩展了甲基化支持，2026 预印本 10.64898/2026.11.06.764993）。TE 插入直接驱动多项葡萄关键农艺性状（如 *VvMybA1* 位点的 *Gret1*），该工具可产出按材料整理的多态 TE 目录。需注意它既不是 TE-Lib 中的从头建库流程，也不替代结构注释中基于可信 TE 文库的软屏蔽步骤。[doi:10.1101/2023.09.11.557209](https://doi.org/10.1101/2023.09.11.557209) · [link](https://github.com/cgroza/GraffiTE) · [详情](docs/PANGENOME_CATALOG.md#L128)
- **TE insertion polymorphisms from pangenome (rice)** (分析)。在水稻泛基因组尺度上建立 TE 插入多态性与耐寒性状的关联。可作将葡萄 TE-SV 关联至山葡萄（*V. amurensis*）等抗寒表型的研究范式。[doi:10.1038/s41467-025-62887-4](https://doi.org/10.1038/s41467-025-62887-4) · [详情](docs/PANGENOME_CATALOG.md#L129)
- **SV size and class taxonomy** (设想)。按变异类型（INS/DEL/INV/DUP/complex）、长度区间以及转座子或串联重复来源分层汇报 SV，而非合并给出单一总数。有助于避免在葡萄泛基因组汇总中混淆序列 PAV、SV 与基因 PAV。[doi:10.1126/science.abf7117](https://doi.org/10.1126/science.abf7117) · [详情](docs/PANGENOME_CATALOG.md#L130)
- **Inversions in pangenome graphs** (分析)。剖析倒位在变异图谱中的拓扑编码与检出行为。葡萄 SV 图谱在着丝粒周边普遍存在大量倒位，而常规图谱 VCF 往往难以准确表征。[doi:10.1093/nargab/lqag125](https://doi.org/10.1093/nargab/lqag125) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC13669635/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs013)
- **collapse-bubble** (工具)。在保留分相基因型的前提下，合并 Minigraph-Cactus VCF 同一气泡内的冗余 SV 等位基因。（年份为仓库创建年；未核对该论文）适合在构建葡萄 GWAS 标记集前清理 MC 分解出的 VCF。[link](https://github.com/Han-Cao/collapse-bubble) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs014)
- **Delly** (工具)。综合双端读段与断裂读段信号的短读长 SV 检测软件。在缺乏长读长数据时，可为大型短读长葡萄群体提供基础 SV 变异集。[doi:10.1093/bioinformatics/bts378](https://doi.org/10.1093/bioinformatics/bts378) · [link](https://github.com/dellytools/delly)
- **Manta** (工具)。高速短读长 SV 与中等长度 indel 检测器。在葡萄重测序数据中常与 Delly 取交集以提高特异性。[doi:10.1093/bioinformatics/btv710](https://doi.org/10.1093/bioinformatics/btv710) · [link](https://github.com/Illumina/manta)
- **DeBreak** (工具)。侧重精确断点定位的长读长 SV 检测软件。高精度的断点坐标便于将葡萄 SV 干净地归并至图谱气泡。[doi:10.1038/s41467-023-35996-1](https://doi.org/10.1038/s41467-023-35996-1) · [link](https://github.com/ChongLab/DeBreak)
- **SVDSS** (工具)。利用样本特有字符串从 HiFi 读长中检出复杂区域的 SV。专门应对葡萄高重复区间内传统比对法易漏检的问题。[doi:10.1038/s41592-022-01674-1](https://doi.org/10.1038/s41592-022-01674-1) · [link](https://github.com/Parsoa/SVDSS)
- **Assemblytics** (工具)。从全基因组组装比对中提取并统计结构变异分布。可快速给出单条葡萄单倍型相对 PN40024 的 SV 长度与类型汇总。[doi:10.1093/bioinformatics/btw369](https://doi.org/10.1093/bioinformatics/btw369) · [link](https://github.com/MariaNattestad/assemblytics)

  <img src="docs/figures/catalog/04_assemblytics_arabidopsis_w1600.png" width="360" alt="Assemblytics：仓库中拟南芥示例（组装对参考比对）的 Assemblytics 插入、缺失、重复与串联扩张/收缩大小分布">

  <sub>**Assemblytics**：仓库中拟南芥示例（组装对参考比对）的 Assemblytics 插入、缺失、重复与串联扩张/收缩大小分布。数据：拟南芥（非葡萄数据）。来源：仓库 [MariaNattestad/assemblytics](https://github.com/MariaNattestad/assemblytics/blob/7acd1acec5b4175ab71a7c885a6ddadec0e355ab/output_examples/arabidopsis/Arabidopsis_example.Assemblytics.size_distributions.all_variants.log_all_sizes.png)，MIT。</sub>
- **dipcall** (工具)。根据分相二倍体组装与参考基因组的比对直接检测变异。可为每份分相葡萄材料产出接近真值标准的变异集，用作图谱分型的评测基准。[doi:10.1038/s41592-018-0054-7](https://doi.org/10.1038/s41592-018-0054-7) · [link](https://github.com/lh3/dipcall)
- **McClintock 2** (工具)。在单一流程内并行调度并比较多种短读长 TE 插入检测工具。依托 TE-Lib 的文库，可在葡萄重测序群体中系统检出 TE 插入多态性。[doi:10.1186/s13100-023-00296-4](https://doi.org/10.1186/s13100-023-00296-4) · [link](https://github.com/bergmanlab/mcclintock)
- **TEMP2** (工具)。基于短读长同时识别生殖系与新发 TE 插入。配合 TE-Lib 文库，适合追踪葡萄芽变克隆之间的体细胞 TE 插入事件。[doi:10.1093/nar/gkab010](https://doi.org/10.1093/nar/gkab010) · [link](https://github.com/weng-lab/TEMP2)
- **DeepSomatic** (工具)。基于 DeepVariant 架构的深度学习体细胞 SNV 和 indel 检测器，兼容短读长与长读长。可作为检测同一品种不同克隆间体细胞突变的候选工具，但其肿瘤/正常配对框架需加以改造 [待确认：没有植物上的基准测试]。[preprint] [doi:10.1101/2024.08.16.608331](https://doi.org/10.1101/2024.08.16.608331) · [link](https://github.com/google/deepsomatic)

<a id="section-5"></a>
## 5. 群体基因分型与 reads 到图谱的比对

面向短读长与长读长的图谱比对工具及群体基因分型器，包括 vg Giraffe、vg call、PanGenie 和 GraphAligner。注意 Giraffe + vg call 与 PanGenie 仅对图谱内已有的位点分型，不会引入新的等位基因。

![vg 的结构变异基因分型：根据 snarl 各条路径上的读段覆盖度判定基因型，图中以杂合插入和纯合缺失为例，并给出模拟结果。](figures/verified_20261224/TL02_hickey2020_fig1_vg_snarl_sv_genotyping.jpg)

*vg 的结构变异基因分型：根据 snarl 各条路径上的读段覆盖度判定基因型，图中以杂合插入和纯合缺失为例，并给出模拟结果。* Hickey G, Heller D, Monlong J et al. (2020). Genotyping structural variants in pangenome graphs using the vg toolkit. Genome Biology 21, Fig. 1. [doi:10.1186/s13059-020-1941-7](https://doi.org/10.1186/s13059-020-1941-7) (PMC7017486)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：泛基因组图谱与群体测序读长。Giraffe + vg call 仅对图谱中已有的位点分型（`vg augment` 可用于发现新变异，但不属于本仓库默认流程）。PanGenie 基于短读长 k-mer 运行，要求输入已完成分相且按气泡分解的 VCF（如 Minigraph-Cactus 配合 vcfbub），不可直接读取 PGGB 的 GFA；长读长群体则应改用 GraphAligner 或 minigraph。[按情景看数据需求](#data-needs)

**分组：**
- *图谱已知位点分型*（可替代）：vg Giraffe → vg call、PanGenie、KAGE、BayesTyper、GraphTyper2、Paragraph、SVJedi-graph、Varigraph、Locityper、COSIGT、Plant graph genotyper benchmark + ensemble。默认采用 vg Giraffe → vg call（脚本 14）与 PanGenie（脚本 15），二者均只分型图谱中既有的位点。
- *长读长图谱比对*（可替代）：GraphAligner、GraphChainer、Haplotype-aware long-read alignment、Panmap、Moni-align、RecAlign。群体采用 HiFi 或 ONT 测序时选用，Giraffe 现也支持长读长比对。
- *线性检测*（可替代）：DeepVariant、Clair3、BCFtools、GATK HaplotypeCaller。用作相对 PN_T2T 的线性基线，并补全图谱之外的 SNP；SVTyper 是在线性参考上分型已知 SV 的独立步骤。
- *定相*（按顺序）：WhatsHap、SHAPEIT5 或 Beagle 5。先用 WhatsHap 从读长获得局部定相区块，再输入 SHAPEIT5 或 Beagle 5 完成群体统计定相。
- *低深度填补*（可替代）：GLIMPSE2、STITCH、Practical Haplotype Graph (PHG v2)。GLIMPSE2 与 PHG v2 依赖高深度定相样本构成的参考面板，缺乏参考面板的低深度家系则选用 STITCH。
- *分析前的身份质控*（可替代）：KING、NgsRelate v2。中高深度硬基因型用 KING，低深度数据基于基因型似然用 NgsRelate v2。进入 GWAS 或选择扫描前，每个无性系只保留一个代表样本，并剔除同物异名重复。

- **vg Giraffe** (工具)。面向 GBZ 泛基因组图谱的单倍型感知高速短读长比对器。脚本 14 用其将重测序葡萄群体比对至图谱；2025 年推出的长读长扩展（预印本，doi:10.1101/2025.09.29.678807）支持将 HiFi 和 ONT 葡萄读长比对到与短读长相同的图谱上。[doi:10.1126/science.abg8871](https://doi.org/10.1126/science.abg8871) · [link](https://github.com/vgteam/vg) · [详情](docs/PANGENOME_CATALOG.md#L140)
- **vg call** (工具)。在 vg pack 统计覆盖度之后，依据读长支持对图谱中已知气泡（SV 及小变异）执行基因分型。承担脚本 14 的群体分型步骤，仅覆盖图谱已有变异，不发现新等位基因。[doi:10.1186/s13059-020-1941-7](https://doi.org/10.1186/s13059-020-1941-7) · [link](https://github.com/vgteam/vg) · [详情](docs/PANGENOME_CATALOG.md#L142)
- **Haplotype sampling (personalized graphs)** (工具)。基于 k-mer 为每个待测样本抽选最相近的若干单倍型，在比对前构建个性化子图。当葡萄图谱收录大量高度分化的野生单倍型时，能明显提高比对精度。[doi:10.1038/s41592-024-02407-2](https://doi.org/10.1038/s41592-024-02407-2) · [link](https://github.com/vgteam/vg) · [详情](docs/PANGENOME_CATALOG.md#L143)
- **PanGenie** (工具)。免比对、基于 k-mer 隐马尔可夫模型（HMM）从短读长分型已知泛基因组变异。脚本 15 用其快速完成图谱 SV 的群体分型，在技术路线上与依赖读长比对的 Giraffe + vg call 形成对照。2026 年版本新增样本特异单倍型采样与稀有变异抛光功能，突破了原先 254 条单倍型的面板上限（预印本，doi:10.64898/2026.06.29.735275）。[待确认：打磨步骤是否会加入图谱外的等位基因] [doi:10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w) · [link](https://github.com/eblerjana/pangenie) · [详情](docs/PANGENOME_CATALOG.md#L144)

  <img src="docs/figures/catalog/05_pangenie_1000g.jpg" width="360" alt="PanGenie：200 个无亲缘关系的千人基因组样本的 PanGenie 分型：等位基因频率与杂合度等质控（Fig. 4）">

  <sub>**PanGenie**：200 个无亲缘关系的千人基因组样本的 PanGenie 分型：等位基因频率与杂合度等质控（Fig. 4）。数据：人类（千人基因组）（非葡萄数据）。来源：Ebler et al. 2022, Nature Genetics, Fig. 4（[doi:10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w)），CC BY。</sub>
- **Varigraph** (工具)。针对图谱上大小变异的 k-mer 分型器，原生支持多倍体等位基因剂量估计。已在植物基因组中完成构建与评测，适用于多倍体及杂交砧木材料。[doi:10.1016/j.molp.2025.08.001](https://doi.org/10.1016/j.molp.2025.08.001) · [link](https://github.com/JiaoLab2021/varigraph) · [详情](docs/PANGENOME_CATALOG.md#L146)
- **GraphAligner** (工具)。直接将长读长比对至序列图谱的通用比对器，常用于将长读长映射至 minigraph 葡萄图谱。[doi:10.1186/s13059-020-02157-2](https://doi.org/10.1186/s13059-020-02157-2) · [link](https://github.com/maickrau/GraphAligner) · [详情](docs/PANGENOME_CATALOG.md#L147)
- **Haplotype-aware long-read alignment** (工具)。在遵循单倍型路径约束的前提下实现长序列到图谱的比对（Minichain / 单倍型感知共线性链式比对），避免比对路径在不同葡萄单倍型间发生虚假跳接。[doi:10.1101/gr.279143.124](https://doi.org/10.1101/gr.279143.124) · [详情](docs/PANGENOME_CATALOG.md#L148)
- **BayesTyper** (工具)。基于 k-mer 模型的贝叶斯分型器，覆盖 SNV、indel 与 SV。作为早期 k-mer 分型代表工具，常作方法评测对照。[doi:10.1038/s41588-018-0145-5](https://doi.org/10.1038/s41588-018-0145-5) · [link](https://github.com/bioinformatics-centre/BayesTyper) · [详情](docs/PANGENOME_CATALOG.md#L149)
- **Paragraph** (工具)。借助局部序列图谱从短读长对已知 SV 分型，适合对经过整理的葡萄候选 SV 集合开展靶向分型。[doi:10.1186/s13059-019-1909-7](https://doi.org/10.1186/s13059-019-1909-7) · [link](https://github.com/Illumina/paragraph) · [详情](docs/PANGENOME_CATALOG.md#L150)
- **GraphTyper2** (工具)。基于局部泛基因组图谱的群体规模 SV 分型器，面向大型葡萄重测序面板的联合分型。[doi:10.1038/s41467-019-13341-9](https://doi.org/10.1038/s41467-019-13341-9) · [link](https://github.com/DecodeGenetics/graphtyper) · [详情](docs/PANGENOME_CATALOG.md#L151)
- **KAGE** (工具)。融合 k-mer 计数与群体等位基因频率先验的高速免比对分型工具，适合育种规模葡萄群体的低成本分型。[doi:10.1186/s13059-022-02771-2](https://doi.org/10.1186/s13059-022-02771-2) · [link](https://github.com/kage-genotyper/kage) · [详情](docs/PANGENOME_CATALOG.md#L152)
- **SVJedi-graph** (工具)。在包含相邻或重叠 SV 的变异图谱上利用长读长执行分型，适合借助 ONT 数据解析嵌套型葡萄 SV。[doi:10.1093/bioinformatics/btad237](https://doi.org/10.1093/bioinformatics/btad237) · [link](https://github.com/SandraLouise/SVJedi-graph) · [详情](docs/PANGENOME_CATALOG.md#L153)
- **COSIGT** (工具)。在 1–2x 极低覆盖度下，将样本读深向量与图谱单倍型匹配以分型复杂位点。适用于浅层重测序或古代葡萄种子 DNA 在结构复杂位点的分型。[doi:10.1186/s13059-026-04242-4](https://doi.org/10.1186/s13059-026-04242-4) · [link](https://github.com/davidebolo1993/cosigt) · [详情](docs/PANGENOME_CATALOG.md#L154)
- **Panmap** (工具)。在带突变注释的泛基因组上使用系统发育压缩 k-mer 索引，实现样本放置、比对与分型。[preprint] 提供了将新测序葡萄样本直接定位到单倍型系统发育树上的新思路。[doi:10.64898/2026.03.29.711974](https://doi.org/10.64898/2026.03.29.711974) · [link](https://github.com/amkram/panmap) · [详情](docs/PANGENOME_CATALOG.md#L155)
- **Locityper** (工具)。通过从参考面板中挑选最佳匹配的一对已知单倍型，利用短读长或长读长对复杂多态位点分型。适用于在已有单倍型面板范围内对 NLR 或其他高变葡萄位点做群体分型，不会发现新等位基因。[doi:10.1038/s41588-025-02362-4](https://doi.org/10.1038/s41588-025-02362-4) · [link](https://github.com/tprodanov/locityper) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs015)
- **GraphChainer** (工具)。用于长读长图谱比对的共线性链式比对算法，可提升长读长在重复区的定位精度。[doi:10.1093/bioinformatics/btad460](https://doi.org/10.1093/bioinformatics/btad460) · [link](https://github.com/algbio/GraphChainer) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs016)
- **RecAlign** (工具)。兼顾重组事件的长读长变异图谱比对器，适合处理葡萄重组后代中跨亲本单倍型切换的读长。[doi:10.1186/s12859-026-06640-8](https://doi.org/10.1186/s12859-026-06640-8) · [link](https://github.com/AlgoLab/rec_align_exps) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs017)
- **Moni-align** (工具)。基于基因组集合 r-index 的短读长比对器，可作为局部葡萄区域免建图泛基因组比对的替代方案。[doi:10.1101/gr.279858.124](https://doi.org/10.1101/gr.279858.124) · [link](https://github.com/maxrossi91/moni-align) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs018)
- **Plant graph genotyper benchmark + ensemble** (分析)。在植物基因组上系统评测 vg、GraphTyper2、BayesTyper、PanGenie 等分型器并提出集成流程，为基于植物（而非人类）实证数据选定葡萄分型方案提供依据。[doi:10.1186/s13059-024-03239-1](https://doi.org/10.1186/s13059-024-03239-1) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC11003132/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs019)

  <img src="docs/figures/catalog/05_plant_genotyper_benchmark_real.jpg" width="360" alt="Plant graph genotyper benchmark + ensemble：图谱分型工具在水稻、玉米和杏真实短读长上的分型表现（Fig. 6）">

  <sub>**Plant graph genotyper benchmark + ensemble**：图谱分型工具在水稻、玉米和杏真实短读长上的分型表现（Fig. 6）。数据：水稻、玉米和杏（非葡萄数据）。来源：Du et al. 2024, Genome Biology, Fig. 6（[doi:10.1186/s13059-024-03239-1](https://doi.org/10.1186/s13059-024-03239-1)），CC BY。</sub>
- **GLIMPSE2** (工具)。依托参考面板对低覆盖度测序数据执行定相与基因型填补。可将参考面板中已知的 SNP 和小 indel 位点填补进浅层测序葡萄群体，但仅限已知面板位点，不覆盖图谱结构变异。[doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3) · [link](https://github.com/odelaneau/GLIMPSE) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs020)
- **Practical Haplotype Graph (PHG v2)** (工具)。存储参考面板单倍型并将其填补至低覆盖度或低密度样本。适用于育种群体中低成本填补已知葡萄面板单倍型，同样仅限已知位点。[doi:10.1093/bioinformatics/btac410](https://doi.org/10.1093/bioinformatics/btac410) · [link](https://github.com/maize-genetics/phg_v2) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs021)
- **Beagle 5** (工具)。面向大型参考面板的基因型填补与统计定相软件。可利用图谱分型产出的线性 VCF 参考面板对低深度葡萄样本进行填补。[doi:10.1016/j.ajhg.2018.07.015](https://doi.org/10.1016/j.ajhg.2018.07.015) · [link](https://faculty.washington.edu/browning/beagle/beagle.html)
- **SHAPEIT5** (工具)。适用于大群体（含稀有变异）的高精度统计定相工具，可在图谱分型后对葡萄群体 VCF 定相。[doi:10.1038/s41588-023-01415-w](https://doi.org/10.1038/s41588-023-01415-w) · [link](https://github.com/odelaneau/shapeit5)
- **BCFtools** (工具)。VCF 与 BCF 格式变异检测、过滤、合并和规范化的基础工具集，承担葡萄群体 vg call 与 PanGenie 结果的日常清洗与规整。[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008) · [link](https://github.com/samtools/bcftools)
- **Clair3** (工具)。基于深度学习的长读长小变异检测器，用于从葡萄 ONT 或 HiFi 读长检出 SNP 和 indel，并与图谱分型结果对照。[doi:10.1038/s43588-022-00387-x](https://doi.org/10.1038/s43588-022-00387-x) · [link](https://github.com/HKU-BAL/Clair3)
- **DeepVariant** (工具)。支持短读长与长读长的深度学习 SNP 和 indel 检测工具。其泛基因组感知模式（预印本，doi:10.1101/2025.06.05.657102）将图谱单倍型纳入 pileup 以提升高分化区精度（已在人类数据评测，尚未在葡萄验证）；与 Giraffe + vg call 或 PanGenie 不同，它用于发现图谱中尚未包含的新 SNP 和 indel，而非对已有图谱气泡分型。[doi:10.1038/nbt.4235](https://doi.org/10.1038/nbt.4235) · [link](https://github.com/google/deepvariant)
- **SVTyper** (工具)。基于短读长的已知 SV 贝叶斯分型器，常在葡萄研究中用作线性参考上的已知 SV 分型对照。[doi:10.1038/nmeth.3505](https://doi.org/10.1038/nmeth.3505) · [link](https://github.com/hall-lab/svtyper)
- **WhatsHap** (工具)。基于读长的单倍型定相与读长单倍型标记工具。可对葡萄长读长定相并按单倍型打标签，支撑后续等位基因特异性分析。[doi:10.1101/085050](https://doi.org/10.1101/085050) · [link](https://github.com/whatshap/whatshap)
- **KING** (工具)。基于基因型稳健估算亲缘系数并识别重复样本。作为 GWAS 之前的首道身份质控，用于筛查同物异名、错标样本以及同一品种的克隆重复。[doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559) · [link](https://www.kingrelatedness.com/)
- **NgsRelate v2** (工具)。直接由基因型似然估算亲缘关系与近交系数，适用于低深度测序样本。适合在浅层重测序数据中核查葡萄系谱的亲子关系。[doi:10.1093/gigascience/giz034](https://doi.org/10.1093/gigascience/giz034) · [link](https://github.com/ANGSD/NgsRelate)
- **STITCH** (工具)。无需外部参考面板即可从低覆盖度测序数据完成基因型填补，契合浅层测序的葡萄育种家系（如 F1 或半同胞家系）。[doi:10.1038/ng.3594](https://doi.org/10.1038/ng.3594) · [link](https://github.com/rwdavies/STITCH)
- **GATK HaplotypeCaller** (工具)。在葡萄重测序群体中长期广泛使用的联合分型 SNP/indel 检测工具。可作图谱分型的线性基线，合并不同来源的公开葡萄面板时需排查批次效应。[preprint] [doi:10.1101/201178](https://doi.org/10.1101/201178) · [link](https://github.com/broadinstitute/gatk)

<a id="section-6"></a>
## 6. 共线性、比对与比较图谱

用于基因组间组装比较与共线性区块解析的全基因组比对和共线性工具，包括 minimap2、AnchorWave 和 GENESPACE。

![用 SyRI 绘制的共线性与重排图，比较山葡萄、T2T 级无核白（Thompson Seedless）基因组与圆叶葡萄 Noble 品种。](figures/verified_20261224/OA07_thompson_t2t2024_fig5_syri_synteny_rearrangements.jpg)

*用 SyRI 绘制的共线性与重排图，比较山葡萄、T2T 级无核白（Thompson Seedless）基因组与圆叶葡萄 Noble 品种。* Wang X, Tu M, Wang Y et al. (2024). Telomere-to-telomere and gap-free genome assembly of a susceptible grapevine species (Thompson Seedless) to facilitate grape functional genomics. Horticulture Research 11, Figure 5. [doi:10.1093/hr/uhad260](https://doi.org/10.1093/hr/uhad260) (PMC10822838)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：两套及以上的组装序列；执行基于基因的共线性分析（GENESPACE、JCVI）时，还需 gene-structure-annotation 提供的基因模型。在开展跨属 *Vitis*–*Muscadinia* 共线性比较时，须将 *Muscadinia* 的 chr7 与 chr20 同时映射至 *Vitis* chr7，切勿按染色体编号一对一配对。[按情景看数据需求](#data-needs)

**分组：**
- *基因组比对*（可替代）：minimap2、AnchorWave、MUMmer4、FastGA、LAST。近缘单倍型选用 minimap2；分歧较大或重排频繁的基因组选用 AnchorWave。
- *共线性*（可替代）：GENESPACE、JCVI / MCscan、MCScanX、WGDI、ntSynt、halSynteny、msyd、Mumemto。*Vitis* 属内基因级共线性选 GENESPACE，古多倍化分析选 WGDI，缺乏基因注释时选 ntSynt。
- *绘图*（互补）：plotsr、D-GENIES。绘制 SyRI 结果用 plotsr，快速生成点图核查用 D-GENIES。

- **minimap2** (工具)。通用的长序列与全基因组组装比对器，常用于生成供 SyRI 与点图使用的组装间比对。[doi:10.1093/bioinformatics/bty191](https://doi.org/10.1093/bioinformatics/bty191) · [link](https://github.com/lh3/minimap2) · [详情](docs/PANGENOME_CATALOG.md#L166)
- **AnchorWave** (工具)。以基因为锚点的全基因组比对器，对全基因组复制（WGD）与大尺度 SV 具备良好鲁棒性，可显著改善远缘 *Vitis* 物种与 *Muscadinia* 之间的比对连续性。[doi:10.1073/pnas.2113075119](https://doi.org/10.1073/pnas.2113075119) · [link](https://github.com/baoxingsong/AnchorWave) · [详情](docs/PANGENOME_CATALOG.md#L167)
- **plotsr** (工具)。跨多套染色体级组装绘制共线性与结构变异图谱，可直接由 SyRI 输出生成葡萄单倍型的核型尺度比较图。[doi:10.1093/bioinformatics/btac196](https://doi.org/10.1093/bioinformatics/btac196) · [link](https://github.com/schneebergerlab/plotsr) · [详情](docs/PANGENOME_CATALOG.md#L168)

  <img src="docs/figures/catalog/06_plotsr_arabidopsis_ampril_w1600.png" width="360" alt="plotsr：拟南芥 AMPRIL 材料对 Col-0 在 chr3 6.6–10 Mb 的 plotsr 共线性与 SV 图">

  <sub>**plotsr**：拟南芥 AMPRIL 材料对 Col-0 在 chr3 6.6–10 Mb 的 plotsr 共线性与 SV 图。数据：拟南芥（非葡萄数据）。来源：仓库 [schneebergerlab/plotsr](https://github.com/schneebergerlab/plotsr/blob/d2da00875c96a34dd758487f3967fa223228843d/example/ampril_col0_chr3_6600000_10000000.png)，MIT。</sub>
- **msyd** (工具)。基于成对 SyRI 结果执行多基因组共线性分解，在多条葡萄单倍型间区分核心共线性区与可变区。[待确认: 未核对该发表] [link](https://github.com/schneebergerlab/msyd) · [详情](docs/PANGENOME_CATALOG.md#L169)
- **ntSynt** (工具)。基于 minimizer 图映射的免比对多基因组共线性区块检测工具，可快速完成整个 *Vitis* 属级面板的共线性解析。[doi:10.1186/s12915-025-02455-w](https://doi.org/10.1186/s12915-025-02455-w) · [link](https://github.com/BirolLab/ntSynt) · [详情](docs/PANGENOME_CATALOG.md#L170)
- **GENESPACE** (工具)。结合共线性与直系同源约束的比较基因组框架，可输出河岸式共线性图（riparian plot）和泛基因集合，直观呈现葡萄单倍型及近缘物种的基因顺序演化。[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526) · [link](https://github.com/jtlovell/GENESPACE) · [详情](docs/PANGENOME_CATALOG.md#L171)

  <img src="docs/figures/catalog/06_genespace_grasses.jpg" width="360" alt="GENESPACE：8 个禾本科基因组间共线直系同源区段的 GENESPACE riparian 图，按水稻染色体着色（Figure 3）">

  <sub>**GENESPACE**：8 个禾本科基因组间共线直系同源区段的 GENESPACE riparian 图，按水稻染色体着色（Figure 3）。数据：8 个禾本科基因组（非葡萄数据）。来源：Lovell et al. 2022, eLife, Figure 3（[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)），CC BY。</sub>
- **JCVI / MCscan** (工具)。用于共线性分析、宏/微共线性绘图及比较基因组学的 Python 工具集，是绘制葡萄单倍型与近缘类群共线性点图及共线性连线图的常用工具。[doi:10.1002/imt2.211](https://doi.org/10.1002/imt2.211) · [link](https://github.com/tanghaibao/jcvi) · [详情](docs/PANGENOME_CATALOG.md#L172)
- **Mumemto** (工具)。在泛基因组范围内识别 multi-MUM，并可视化保守性、共线性及组装错误。可一次性对全部葡萄单倍型执行免比对共线性核查。[doi:10.1186/s13059-025-03644-0](https://doi.org/10.1186/s13059-025-03644-0) · [link](https://github.com/vikshiv/mumemto) · [详情](docs/PANGENOME_CATALOG.md#L173)

  <img src="docs/figures/catalog/06_mumemto_potato_w982.png" width="360" alt="Mumemto：马铃薯泛基因组组装的 Mumemto multi-MUM 共线性视图（组装来自 Cheng et al. 2025, Nature）">

  <sub>**Mumemto**：马铃薯泛基因组组装的 Mumemto multi-MUM 共线性视图（组装来自 Cheng et al. 2025, Nature）。数据：马铃薯（非葡萄数据）。来源：仓库 [vikshiv/mumemto](https://github.com/vikshiv/mumemto/blob/ec48f10535f463ce709fe4181bec76ca0c4577db/img/potato_syn.png)，GPL-3.0。</sub>
- **MUMmer4** (工具)。经典全基因组比对套件（`nucmer`）及配套工具。直接衔接 SyRI，仍是葡萄 SV 文献中的常规比对器。[doi:10.1371/journal.pcbi.1005944](https://doi.org/10.1371/journal.pcbi.1005944) · [link](https://github.com/mummer4/mummer) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs022)
- **FastGA** (工具)。高速基因组间比对器，输出 `.1aln` 格式供 sweepga 调用，可显著提速 50 条以上葡萄单倍型的全对全比对。[doi:10.1093/bioadv/vbaf238](https://doi.org/10.1093/bioadv/vbaf238) · [link](https://github.com/thegenemyers/FASTGA) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs023)
- **WGDI** (工具)。面向全基因组复制、共线性分析及祖先核型重建的工具包。适用于解析葡萄的真双子叶 gamma 三倍化事件并重建葡萄科祖先核型。[doi:10.1016/j.molp.2022.10.018](https://doi.org/10.1016/j.molp.2022.10.018) · [link](https://github.com/SunPengChuan/wgdi) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs024)
- **MCScanX** (工具)。综合基因坐标与 BLAST 同源关系识别共线性区块和共线基因对，支持葡萄单倍型间以及葡萄科跨物种基因级共线性比较。[doi:10.1093/nar/gkr1293](https://doi.org/10.1093/nar/gkr1293) · [link](https://github.com/wyp1125/MCScanX)
- **LAST** (工具)。采用自适应种子策略的基因组比对器，擅长处理高分化序列。在葡萄与远缘葡萄科或 *Muscadinia* 基因组比对时，灵敏度高于 minimap2。[doi:10.1101/gr.113985.110](https://doi.org/10.1101/gr.113985.110) · [link](https://gitlab.com/mcfrith/last)
- **D-GENIES** (工具)。面向大型基因组比对的交互式网页点图浏览器，便于对新产出的葡萄组装与 PN40024 进行快速目视核查。[doi:10.7717/peerj.4958](https://doi.org/10.7717/peerj.4958) · [link](https://github.com/genotoul-bioinfo/dgenies)
- **halSynteny** (工具)。直接从 HAL 多基因组比对提取保守共线性区块，可无缝对接葡萄 Progressive Cactus 或 Minigraph-Cactus 输出。 [doi:10.1093/gigascience/giaa047](https://doi.org/10.1093/gigascience/giaa047) · [link](https://github.com/ComparativeGenomicsToolkit/hal)

<a id="section-7"></a>
## 7. 图谱层面的基因有无与基因家族拷贝数

本节收录用于直系同源聚类、基因注释迁移，以及在泛基因组尺度追踪基因存在/缺失与家族拷贝数变化的工具，例如 OrthoFinder、pangene 与 Liftoff。内容仅限于图谱层面的基因有无和基因家族拷贝数分析，不涵盖从头基因结构注释。

![北美葡萄超级泛基因组的基因层面泛基因组建模：随基因组增加各类基因的数量变化，以及每个基因组的基因类别组成。](figures/verified_20261224/OA03_cochetel2023_fig4_gene_pangenome_modelling.jpg)

*北美葡萄超级泛基因组的基因层面泛基因组建模：随基因组增加各类基因的数量变化，以及每个基因组的基因类别组成。* Cochetel N, Minio A, Guarracino A et al. (2023). A super-pangenome of the North American wild grape species. Genome Biology 24, Fig. 4. [doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) (PMC10729490)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：泛基因组图谱或单倍型组装，配合来自 gene-structure-annotation 的基因模型或蛋白序列。本节工具不负责构建新的基因模型。[按情景看数据需求](#data-needs)

**分组：**
- *泛基因聚类*（可替代）：OrthoFinder 3、SonicParanoid2、Broccoli、GET_HOMOLOGUES-EST、Pandagma、pangene、PanTools (ploidy-aware)、GET_PANGENES。划分基因家族优先用 OrthoFinder，构建泛基因集可选用 pangene 或 Pandagma；以上流程均需由注释仓库提供基因模型。
- *投射到单倍型*（可替代）：miniprot、Liftoff、LiftOn、GrAnnoT + GrAPEx。将同一套参考注释映射至全部单倍型，以此区分真实的基因缺失与注释遗漏。
- *测序深度拷贝数*（可替代）：CNVnator、cn.MOPS、Control-FREEC、Hecaton。多样本群体分析适合选用 cn.MOPS，单个材料排查适合选用 Control-FREEC；mosdepth 仅负责计算这些工具上游所需的覆盖度。
- *NLR 泛基因库*（互补）：Pan-NLRome、NLR-Annotator、Melon pan-NLRome graph、NLR neighborhoods by graph traversal (Arabidopsis)。NLR 位点列表取自注释仓库，再按单倍型分别统计。
- *家族演化*（互补）：CAFE 5、DupGen_finder。在基因家族划定后，用于刻画家族扩张收缩与基因重复起源模式。

- **OrthoFinder 3** (工具)。跨基因组推断直系同源组与基因树；当前为第 3 版（2025 预印本），2019 年论文（doi:10.1186/s13059-019-1832-y）描述的是第 2 版。结合注释仓库提供的基因模型，可用于构建葡萄单倍型间的基因家族拷贝数矩阵。[doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860) · [link](https://github.com/OrthoFinder/OrthoFinder) · [详情](docs/PANGENOME_CATALOG.md#L183)
- **Pandagma** (工具)。融合共线性信息的泛基因与基因家族聚类流程，能够妥善处理全基因组复制（WGD）与染色体结构约束，适合为葡萄属内跨物种比较构建泛基因集合。[doi:10.1093/bioinformatics/btae526](https://doi.org/10.1093/bioinformatics/btae526) · [link](https://github.com/legumeinfo/pandagma) · [详情](docs/PANGENOME_CATALOG.md#L184)
- **pangene** (工具)。基于蛋白到基因组比对结果（miniprot）构建泛基因图谱，直观呈现基因排列顺序与拷贝数变化。无需重新完成全套基因组注释，即可在图谱层面开展基因有无与拷贝数分析。[doi:10.1093/bioinformatics/btae456](https://doi.org/10.1093/bioinformatics/btae456) · [link](https://github.com/lh3/pangene) · [详情](docs/PANGENOME_CATALOG.md#L185)

  <img src="docs/figures/catalog/07_pangene_human_hla.jpg" width="360" alt="pangene：人类单倍型在 HLA-DRB1 和 RHD 附近的 pangene 图，显示基因拷贝数变化（Figure 1）">

  <sub>**pangene**：人类单倍型在 HLA-DRB1 和 RHD 附近的 pangene 图，显示基因拷贝数变化（Figure 1）。数据：人类（非葡萄数据）。来源：Li et al. 2024, Bioinformatics, Figure 1（[doi:10.1093/bioinformatics/btae456](https://doi.org/10.1093/bioinformatics/btae456)），CC BY。</sub>
- **PanTools (ploidy-aware)** (工具)。基于图数据库架构的泛基因组分析平台，支持在单倍型内部及单倍型之间开展基因家族、共线性、重复与 Ka/Ks 演化分析。已在苹果与马铃薯的分相基因组上通过验证，适合处理葡萄的成对单倍型组装。[doi:10.1111/pbi.14545](https://doi.org/10.1111/pbi.14545) · [link](https://git.wur.nl/bioinformatics/pantools) · [详情](docs/PANGENOME_CATALOG.md#L186)

  <img src="docs/figures/catalog/07_pantools_potato.jpg" width="360" alt="PanTools (ploidy-aware)：四倍体马铃薯泛基因组的基因组成：按基因组和亚基因组划分的同源组（Figure 2）">

  <sub>**PanTools (ploidy-aware)**：四倍体马铃薯泛基因组的基因组成：按基因组和亚基因组划分的同源组（Figure 2）。数据：四倍体马铃薯（非葡萄数据）。来源：Jonkheer et al. 2025, Plant Biotechnology Journal, Figure 2（[doi:10.1111/pbi.14545](https://doi.org/10.1111/pbi.14545)），CC BY。</sub>
- **GET_HOMOLOGUES-EST** (工具)。面向植物基因组的核心、软核心与云基因聚类流程，可用于在多套葡萄基因注释间绘制简洁的基因水平核心/非必需增长曲线。[doi:10.3389/fpls.2017.00184](https://doi.org/10.3389/fpls.2017.00184) · [link](https://github.com/eead-csic-compbio/get_homologues) · [详情](docs/PANGENOME_CATALOG.md#L187)

  <img src="docs/figures/catalog/07_get_homologues_est_grape_w1600.jpg" width="360" alt="GET_HOMOLOGUES-EST：用 GET_HOMOLOGUES-EST 聚类的 15 个栽培葡萄品种的泛基因（core/soft-core/shell/cloud）组成变化（Fig. 2）">

  <sub>**GET_HOMOLOGUES-EST**：用 GET_HOMOLOGUES-EST 聚类的 15 个栽培葡萄品种的泛基因（core/soft-core/shell/cloud）组成变化（Fig. 2）。数据：15 个栽培葡萄品种（葡萄数据）。来源：Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 2（[doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)），CC BY。</sub>
- **SonicParanoid2** (工具)。融合机器学习与蛋白结构域架构图的高速直系同源推断工具，在纳入大量葡萄单倍型时能够更高效地生成基因家族拷贝数表。[doi:10.1186/s13059-024-03298-4](https://doi.org/10.1186/s13059-024-03298-4) · [link](https://gitlab.com/salvo981/sonicparanoid2) · [详情](docs/PANGENOME_CATALOG.md#L188)
- **miniprot** (工具)。高速的蛋白到基因组剪接比对工具，可将参考蛋白序列映射至每条葡萄单倍型，用于核查目标基因是否存在。[doi:10.1093/bioinformatics/btad014](https://doi.org/10.1093/bioinformatics/btad014) · [link](https://github.com/lh3/miniprot) · [详情](docs/PANGENOME_CATALOG.md#L189)
- **Liftoff** (工具)。在同一物种的不同基因组组装间迁移（lift）基因模型并报告额外拷贝。用于核验已有基因模型在各条单倍型中的存在与重复情况；新基因模型的构建仍归属 gene-structure-annotation。[doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016) · [link](https://github.com/agshumate/Liftoff) · [详情](docs/PANGENOME_CATALOG.md#L190)
- **LiftOn** (工具)。联合 DNA 序列与蛋白比对信息，进一步提升迁移后基因模型的准确性。可在序列分歧较大的葡萄位点上给出更可靠的存在/缺失与拷贝数判定；新基因模型的构建仍归属 gene-structure-annotation。[doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124) · [link](https://github.com/Kuanhao-Chao/LiftOn) · [详情](docs/PANGENOME_CATALOG.md#L191)
- **Pan-NLRome** (分析)。通过抗病基因富集测序，在 64 份拟南芥材料中系统刻画趋于饱和的 NLR 基因库，可作为构建 *Vitis* pan-NLRome 的方法范本。*Vitis* 超级泛基因组（doi:10.1038/s41588-025-02111-7）报道，欧洲栽培葡萄中编码 TIR-NBARC-LRR 结构域的 NLR 抗病基因（TNL 亚类）组成缩减，而非所有 NLR 亚类普遍减少。[待确认]：正文或 Extended Data Fig. 6 中全部亚类的 NLR 总数是否也存在类群差异，此处未作核对，因为正式发表的文章并非开放获取，且对投稿版 bioRxiv PDF 的脚本抓取返回了 HTTP 429。[doi:10.1016/j.cell.2019.07.038](https://doi.org/10.1016/j.cell.2019.07.038) · [详情](docs/PANGENOME_CATALOG.md#L192)
- **NLR-Annotator** (工具)。依据保守基序检索 NLR 位点，涵盖部分基因与假基因。NLR-Annotator 属于结构层面的基序位点识别工具（同样涵盖部分基因与假基因），新基因模型的构建仍归属 gene-structure-annotation；本目录仅借用其输出的位点列表，用于统计各单倍型上 NLR 位点的存在/缺失与拷贝数。[doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273) · [link](https://github.com/steuernb/NLR-Annotator) · [详情](docs/PANGENOME_CATALOG.md#L193)
- **Gene-level vs sequence-level PAV** (设想)。将序列/窗口 PAV、结构变异（SV）以及基因/基因家族 PAV 或拷贝数三个层面分开报告，避免在葡萄分析结果中误将 panacus 的碱基增长曲线表述为「基因 PAV」。[link](https://github.com/codialab/panacus) · [详情](docs/PANGENOME_CATALOG.md#L194)
- **Wheat k-mer gene catalog (PanSK)** (分析)。利用特有 k-mer 直接从原始测序 reads 推断基因家族的存在与否并开展关联分析。无需预先完成基因组组装，即可在葡萄材料中评估 NLR 或萜烯合酶家族的存在状态。[doi:10.1016/j.molp.2024.05.006](https://doi.org/10.1016/j.molp.2024.05.006) · [详情](docs/PANGENOME_CATALOG.md#L195)
- **GET_PANGENES** (工具)。基于全基因组比对将各组装中的共线性基因模型聚类为泛基因集合，可依托已有基因模型在葡萄单倍型间开展图谱与比对层面的基因 PAV 分析。[doi:10.1186/s13059-023-03071-z](https://doi.org/10.1186/s13059-023-03071-z) · [link](https://github.com/Ensembl/plant-scripts/tree/master/pangenes) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs025)
- **PanOryza pangene catalog** (分析)。在 16 个以上水稻基因组间建立稳定的泛基因编号体系，可作为构建与 Grapedia 编号衔接的稳定葡萄泛基因目录的参考模型。[doi:10.1101/gr.280790.125](https://doi.org/10.1101/gr.280790.125) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs026)
- **Melon pan-NLRome graph** (分析)。对 143 份材料的 NLR 区域进行适应性抽样组装，构建 PGGB 局部子图并开展节点与 k-mer 关联分析（GWAS）。可作为葡萄 *Rpv*/*Run* 等 NLR 抗病基因簇研究的流程模板，涵盖靶向长读长组装、位点子图构建与 NLR 等位基因计数。[doi:10.1093/hr/uhag399](https://doi.org/10.1093/hr/uhag399) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs027)
- **NLR neighborhoods by graph traversal (Arabidopsis)** (分析)。借助 odgi 在泛基因组图谱上遍历至共线性单拷贝锚点以界定 NLR 邻域，为在葡萄属中基于图谱界定 NLR 家族拷贝数区域提供了方法参照。[doi:10.1016/j.chom.2025.07.011](https://doi.org/10.1016/j.chom.2025.07.011) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs028)
- **CAFE 5** (工具)。在物种系统发育树上模拟基因家族的扩张与收缩，用于评估葡萄属各物种间的家族规模演化（如 NLR 与萜烯合酶家族）。[doi:10.1093/bioinformatics/btaa1022](https://doi.org/10.1093/bioinformatics/btaa1022) · [link](https://github.com/hahnlab/CAFE5)
- **Broccoli** (工具)。结合系统发育推断与网络聚类划分直系同源组，可作为葡萄基因家族划分中 OrthoFinder 的替代方案。[doi:10.1093/molbev/msaa159](https://doi.org/10.1093/molbev/msaa159) · [link](https://github.com/rderelle/Broccoli)
- **CNVnator** (工具)。基于测序深度信号从短读长数据中检测拷贝数变异（CNV），适用于在短读长葡萄重测序群体中评估基因区域拷贝数。[doi:10.1101/gr.114876.110](https://doi.org/10.1101/gr.114876.110) · [link](https://github.com/abyzovlab/CNVnator)
- **mosdepth** (工具)。高速计算 BAM/CRAM 文件的逐碱基与逐区域覆盖度，可依托覆盖度信号判定重测序葡萄材料中的基因存在与缺失。[doi:10.1093/bioinformatics/btx699](https://doi.org/10.1093/bioinformatics/btx699) · [link](https://github.com/brentp/mosdepth)
- **DupGen_finder** (工具)。按起源机制对重复基因进行分类（WGD、串联、邻近、转座与分散重复）。葡萄基因组保留了古老的 γ 三倍化事件，该工具可将其与基因家族内部的串联拷贝变化清晰区分。[doi:10.1186/s13059-019-1650-2](https://doi.org/10.1186/s13059-019-1650-2) · [link](https://github.com/qiao-xin/DupGen_finder)
- **Hecaton** (工具)。面向植物开发的短读长 CNV 检测工具，已在植物数据集上验证，适合应用于葡萄重测序数据。[待确认: 未找到代码网址] [doi:10.1186/s12864-019-6153-8](https://doi.org/10.1186/s12864-019-6153-8)
- **cn.MOPS** (工具)。联合多个样本的测序深度分布开展群体水平拷贝数变异检测，适合用于分析葡萄重测序群体中的基因家族拷贝数变化。[doi:10.1093/nar/gks003](https://doi.org/10.1093/nar/gks003) · [link](https://bioconductor.org/packages/cn.mops/)
- **Control-FREEC** (工具)。综合测序深度与 B 等位基因频率估计拷贝数和等位基因组成，可用于核查单个葡萄材料中的剂量变化与半合子区域。[doi:10.1093/bioinformatics/btr670](https://doi.org/10.1093/bioinformatics/btr670) · [link](https://github.com/BoevaLab/FREEC)
- **GrAnnoT + GrAPEx** (工具)。GrAnnoT 将参考基因注释转移至泛基因组图谱的各条路径；GrAPEx（2026 预印本，doi:10.64898/2026.09.28.754982）汇总每条单倍型的基因有无状态，可直接基于葡萄泛基因组图谱获取基因 PAV。[doi:10.24072/pcjournal.651](https://doi.org/10.24072/pcjournal.651) · [link](https://forge.ird.fr/diade/dynadiv/grannot)

<a id="section-8"></a>
## 8. 图谱分析、索引与格式

本节收录用于查询、索引与拆解泛基因组图谱的核心处理工具包、压缩索引结构及底层格式规范，涵盖 odgi、GBZ / GBWT 与 GFA specification。

![基于图的泛基因组构建：minigraph 与 Minigraph-Cactus 使用的 rGFA 格式和 GFA 格式的区别，以及从组装到图的步骤。](figures/verified_20261224/SC04_kaur2024_fig2_rgfa_vs_gfa_graph_formats.jpg)

*基于图的泛基因组构建：minigraph 与 Minigraph-Cactus 使用的 rGFA 格式和 GFA 格式的区别，以及从组装到图的步骤。* Kaur H, Shannon LM, Samac DA (2024). A stepwise guide for pangenome development in crop plants: an alfalfa (Medicago sativa) case study. BMC Genomics 25, Fig. 2. [doi:10.1186/s12864-024-10931-w](https://doi.org/10.1186/s12864-024-10931-w) (PMC11526573)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：泛基因组图谱本身（GFA / GBZ / GBWT）。除非进一步开展血统同源（IBD）等群体分析，通常无需额外的群体测序数据。[按情景看数据需求](#data-needs)

**分组：**
- *图谱工具包与格式*（互补）：odgi、vg toolkit、GBZ / GBWT、GFA specification、GfaPy、libbdsg / libhandlegraph、AGC。PGGB 构建的图谱通常以 odgi 为主力工具，Minigraph-Cactus（MC）图谱则主要配合 vg 与 GBZ。
- *气泡与 snarl*（互补）：BubbleGun、Snarl decomposition、Popping bubbles (arXiv)、Cataloging variants in pangenome graphs (pantree)。阐明图谱变异位点在基因分型之前如何界定与分解。
- *k-mer 索引*（可替代）：KMC 3、Fulgor、Themisto、SPUMONI 2、ropebwt3。无需序列比对即可判定序列归属并完成读段分类；Mash 给出的是基因组草图距离（脚本 03），不属于索引工具。
- *图谱上的覆盖度与应用*（互补）：gfainject、gafpack、Graph IBD with SVs (GIBD)、GRAFIMO、Billi。用于将比对结果或序列调控基序投射至图谱节点。

- **odgi** (工具)。面向变异图谱的排序、布局、子图提取、解缠与指标汇总工具包，是分析 PGGB 葡萄图谱的核心工具集。[doi:10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) · [link](https://github.com/pangenome/odgi) · [详情](docs/PANGENOME_CATALOG.md#L205)
- **GBZ / GBWT** (工具)。供 vg Giraffe 调用的压缩型、单倍型感知图谱存储格式，是脚本 14 中开展 Giraffe 图谱基因分型的必备输入格式。[doi:10.1093/bioinformatics/btac656](https://doi.org/10.1093/bioinformatics/btac656) · [link](https://github.com/jltsiren/gbwtgraph) · [详情](docs/PANGENOME_CATALOG.md#L206)
- **vg toolkit** (工具)。涵盖变异图谱构建、索引、比对与变异检测的综合工具包，构成脚本 08 与 14 的核心主干。[doi:10.1038/nbt.4227](https://doi.org/10.1038/nbt.4227) · [link](https://github.com/vgteam/vg) · [详情](docs/PANGENOME_CATALOG.md#L207)
- **BubbleGun** (工具)。用于检测泛基因组图谱中的气泡、超级气泡及其串联链，适合汇总葡萄图谱中的变异热点区域。[doi:10.1093/bioinformatics/btac448](https://doi.org/10.1093/bioinformatics/btac448) · [link](https://github.com/fawaz-dabbaghieh/bubble_gun) · [详情](docs/PANGENOME_CATALOG.md#L208)
- **Snarl decomposition** (设想)。围绕超级气泡、超气泡与 cactus 拓扑结构建立的图谱变异位点定义理论，有助于理解葡萄图谱经 vg deconstruct 导出 VCF 中的嵌套位点结构。[doi:10.1089/cmb.2017.0251](https://doi.org/10.1089/cmb.2017.0251) · [详情](docs/PANGENOME_CATALOG.md#L209)
- **AGC** (工具)。面向多套组装基因组集合的高压缩归档工具，支持高效随机访问，便于在多套葡萄单倍型间进行存储与分发。[doi:10.1093/bioinformatics/btad097](https://doi.org/10.1093/bioinformatics/btad097) · [link](https://github.com/refresh-bio/agc) · [详情](docs/PANGENOME_CATALOG.md#L210)
- **Mash** (工具)。基于 MinHash 算法快速估算基因组间距离；用于脚本 03，以确定 PGGB 的序列相似度阈值并划分同源群落。[doi:10.1186/s13059-016-0997-x](https://doi.org/10.1186/s13059-016-0997-x) · [link](https://github.com/marbl/Mash) · [详情](docs/PANGENOME_CATALOG.md#L211)
- **gfainject** (工具)。将比对至线性参考路径的 BAM 文件投射转换为图谱上的 GAF 比对记录，便于直接复用已有的葡萄 BAM 文件开展图谱覆盖度分析。[link](https://github.com/AndreaGuarracino/gfainject) · [详情](docs/PANGENOME_CATALOG.md#L212)
- **gafpack** (工具)。将 GAF 图谱比对结果汇总为节点覆盖度向量，生成可用于关联分析或拷贝数核查的节点水平覆盖度矩阵。[link](https://github.com/pangenome/gafpack) · [详情](docs/PANGENOME_CATALOG.md#L213)
- **Graph IBD with SVs (GIBD)** (工具)。基于 GBWT 索引检测血统同源（IBD）片段，并同步注释共享结构变异（SV）。[preprint] 适合在 SV 背景下解析葡萄栽培品种间的无性系来源与系谱关系。[doi:10.64898/2026.11.05.764670](https://doi.org/10.64898/2026.11.05.764670) · [详情](docs/PANGENOME_CATALOG.md#L214)
- **GRAFIMO** (工具)。在考虑单倍型路径的前提下，于变异图谱上扫描转录因子结合基序，可用于识别葡萄 SV 引发的启动子基序获得或丢失。[preprint] [doi:10.1101/2021.02.04.429752](https://doi.org/10.1101/2021.02.04.429752) · [link](https://github.com/pinellolab/GRAFIMO) · [详情](docs/PANGENOME_CATALOG.md#L215)
- **ropebwt3** (工具)。面向超大规模序列集合的 BWT 构建与 FM-index 检索工具。（年份为仓库创建年；未核对该论文）可在全部葡萄单倍型上执行精确匹配查询，例如检索标记 k-mer。[link](https://github.com/lh3/ropebwt3) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs029)
- **Billi** (工具)。面向大型泛基因组图谱的气泡与 snarl 检测算法（预印本）。[preprint] 气泡分解直接界定了后续进入基因分型的变异位点边界。[doi:10.1101/2025.11.21.689636](https://doi.org/10.1101/2025.11.21.689636) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs030)
- **Popping bubbles (arXiv)** (分析)。针对泛基因组图谱气泡结构的理论与算法分析（arXiv 预印本）。[preprint, arXiv 2410.20932] 为理解葡萄图谱中变异位点如何形式化界定提供背景参考。[link](https://arxiv.org/abs/2410.20932) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs031)
- **Cataloging variants in pangenome graphs (pantree)** (分析)。通过参考树定义图谱变异并输出 VCF 变异目录。[preprint] [期刊版在 Cell Genomics；journal DOI 待确认，此处给出预印本 DOI] 有助于在不同版本的葡萄图谱间保持一致的变异编号。[doi:10.1101/2025.08.04.668502](https://doi.org/10.1101/2025.08.04.668502) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs032)
- **GFA specification** (格式)。GFA 1/2 图形组装格式规范，涵盖编码单倍型步进的 W 行。（年份为仓库创建年；未核对该论文）这是本目录所有图谱工具通用的底层交换格式。[link](https://github.com/GFA-spec/GFA-spec) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs033)
- **GfaPy** (工具)。用于以 Python 读取、修改和写出 GFA1/GFA2 图谱文件的软件库，便于围绕葡萄图谱编写轻量处理脚本（如修改路径名或提取局部片段）。[doi:10.1093/bioinformatics/btx398](https://doi.org/10.1093/bioinformatics/btx398) · [link](https://github.com/ggonnella/gfapy)
- **KMC 3** (工具)。高速 k-mer 计数与集合运算工具，可用于葡萄样本的 k-mer 计数，支撑 k-mer PAV、GWAS 与图谱质控分析。[doi:10.1093/bioinformatics/btx304](https://doi.org/10.1093/bioinformatics/btx304) · [link](https://github.com/refresh-bio/KMC)
- **Fulgor** (工具)。面向多基因组集合的紧凑型彩色 k-mer 索引，无需序列比对即可快速查询一段序列分布在哪些葡萄单倍型中。[doi:10.1186/s13015-024-00251-9](https://doi.org/10.1186/s13015-024-00251-9) · [link](https://github.com/jermp/fulgor)
- **libbdsg / libhandlegraph** (工具)。vg 与 odgi 共同依托的动态变异图 C++ 底层库，适合在开发与 vg 格式兼容的葡萄图谱工具时作为基础依赖。[doi:10.1093/bioinformatics/btaa640](https://doi.org/10.1093/bioinformatics/btaa640) · [link](https://github.com/vgteam/libbdsg)
- **Themisto** (工具)。具备良好扩展性的彩色 k-mer 伪比对索引，可依据 k-mer 颜色归属将测序读段分配至对应的葡萄单倍型。[doi:10.1093/bioinformatics/btad233](https://doi.org/10.1093/bioinformatics/btad233) · [link](https://github.com/algbio/themisto)
- **SPUMONI 2** (工具)。基于 minimizer 摘要构建的压缩泛基因组索引，可实现快速读段分类，适合在比对前筛查读段源自葡萄属、病原菌还是圆叶葡萄。[doi:10.1186/s13059-023-02958-1](https://doi.org/10.1186/s13059-023-02958-1) · [link](https://github.com/oma219/spumoni)

<a id="section-9"></a>
## 9. 可视化

本节收录用于检视图谱拓扑、单倍型路径、跨基因组共线性与串联重复结构的浏览器及绘图工具，包括 BandageNG、SequenceTubeMap 与 odgi viz / draw。

![ODGI 对 90 个单倍型人类泛基因组中 MHC 与补体 C4 区域泛基因组图的可视化。数据来自人类。](figures/verified_20261224/TL03_guarracino2022_fig2_odgi_mhc_c4_visualization.jpg)

*ODGI 对 90 个单倍型人类泛基因组中 MHC 与补体 C4 区域泛基因组图的可视化。数据来自人类。* Guarracino A, Heumos S, Nahnsen S et al. (2022). ODGI: understanding pangenome graphs. Bioinformatics 38, Fig. 2. [doi:10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) (PMC9237687)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：泛基因组图谱和/或比对结果，可按需叠加基因注释、变异或甲基化等辅助轨道。[按情景看数据需求](#data-needs)

**分组：**
- *图谱拓扑查看*（可替代）：BandageNG、GfaViz、Gfaestus、strangepg、gfalook、odgi viz / draw、waragraph。查看单个局部候选位点宜用 BandageNG，整条染色体尺度的概览视图宜用 odgi viz。
- *路径与单倍型浏览器*（可替代）：SequenceTubeMap、VRPG、PangyPlot、PanGraphViewer、MoMI-G、Panache、PanVA、JBrowse 2、IGV。浏览 vg 图谱宜用 SequenceTubeMap，面向育种人员共享可交互视图则宜部署 JBrowse 2。
- *共线性与 SV 图*（可替代）：NGenomeSyn、GenomeSyn、ntSynt-viz、SVbyEye。用于绘制跨单倍型的发表级共线性与结构变异插图。
- *重复区点图*（可替代）：ModDotPlot、StainedGlass。专门展示 T2T 单倍型中的着丝粒与串联重复阵列。
- *基因组轨道图*（互补）：pyGenomeTracks、karyoploteR、Circos、TBtools-II。适用于不呈现图谱拓扑结构的常规线性或环形轨道绘图。

- **BandageNG** (工具)。Bandage（doi:10.1093/bioinformatics/btv383）的持续维护分支，强化了路径解析与 GFA 格式支持；检查单个葡萄位点的局部子图时，建议用其替代原版以兼容现代 GFA 路径格式。[link](https://github.com/asl/BandageNG) · [详情](docs/PANGENOME_CATALOG.md#L226)

  <img src="docs/figures/catalog/09_bandageng_grch38_mhc.png" width="360" alt="BandageNG：由 GRCh38 及其 alt 位点构建的 Minigraph-Cactus 图谱中 MHC 区域（部分）的 Bandage-NG 视图">

  <sub>**BandageNG**：由 GRCh38 及其 alt 位点构建的 Minigraph-Cactus 图谱中 MHC 区域（部分）的 Bandage-NG 视图。数据：人类（GRCh38）（非葡萄数据）。来源：仓库 [ComparativeGenomicsToolkit/cactus](https://github.com/ComparativeGenomicsToolkit/cactus/blob/1abe7c3e822d58d6c274c51738cbeb927614d747/doc/grch38-alt-pg-mhc.png)，MIT。</sub>
- **SequenceTubeMap** (工具)。以管线图形式呈现 vg 图谱中的单倍型路径与测序 reads，适合在候选 SV 位点直观展示葡萄单倍型结构及读段支持证据。[doi:10.1093/bioinformatics/btz597](https://doi.org/10.1093/bioinformatics/btz597) · [link](https://github.com/vgteam/sequenceTubeMap) · [详情](docs/PANGENOME_CATALOG.md#L227)
- **odgi viz / draw** (工具)。对图谱路径与空间布局进行一维和二维渲染，可用于绘制展示葡萄图谱多样性的整条染色体视图。[doi:10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) · [link](https://github.com/pangenome/odgi) · [详情](docs/PANGENOME_CATALOG.md#L228)

  <img src="docs/figures/catalog/09_odgi_viz_drb1.png" width="360" alt="odgi viz / draw：排序后的 DRB1-3123 图谱（人类 HLA-DRB1 单倍型）的 odgi viz 一维路径覆盖图">

  <sub>**odgi viz / draw**：排序后的 DRB1-3123 图谱（人类 HLA-DRB1 单倍型）的 odgi viz 一维路径覆盖图。数据：人类（非葡萄数据）。来源：仓库 [pangenome/odgi](https://github.com/pangenome/odgi/blob/fb43f0817d8f3b81ce854f111d6daed8c4c8cbf4/docs/img/DRB1-3123_sorted.png)，MIT。</sub>
- **VRPG** (工具)。将泛基因组图谱投射至线性参考坐标并附带注释轨道的网页浏览器，可在 PN40024 基因轨道旁对照浏览葡萄图谱变异。[doi:10.1101/gr.279461.124](https://doi.org/10.1101/gr.279461.124) · [link](https://github.com/codeatcg/VRPG) · [详情](docs/PANGENOME_CATALOG.md#L229)
- **PangyPlot** (工具)。结合线性导航与物理布局的泛基因组图谱浏览器。[preprint] 可为葡萄育种人员提供清晰易读的大型 SV 视图。[doi:10.1101/2025.10.31.684064](https://doi.org/10.1101/2025.10.31.684064) · [link](https://pangyplot.research.sickkids.ca/) · [详情](docs/PANGENOME_CATALOG.md#L230)
- **PanGraphViewer** (工具)。适用于 rGFA 或基于 VCF 构建图谱的桌面与网页查看器，支持叠加基因注释，便于在本地直观查看 minigraph 葡萄图谱。[preprint] [doi:10.1101/2023.03.30.534931](https://doi.org/10.1101/2023.03.30.534931) · [link](https://github.com/TF-Chan-Lab/panGraphViewer) · [详情](docs/PANGENOME_CATALOG.md#L231)
- **MoMI-G** (工具)。以结构变异为核心的多尺度基因组图谱浏览器，适用于构建面向葡萄的 SV 聚焦型可视化视图。[doi:10.1186/s12859-019-3145-2](https://doi.org/10.1186/s12859-019-3145-2) · [link](https://github.com/MoMI-G/MoMI-G) · [详情](docs/PANGENOME_CATALOG.md#L232)
- **Panache** (工具)。面向存在/缺失区块的线性化泛基因组浏览器（Wheat Panache；Brassica napus Panache 2026），适用于搭建葡萄泛基因组数据库的 PAV 区块浏览界面。[doi:10.1002/tpg2.20221](https://doi.org/10.1002/tpg2.20221) · [link](https://github.com/SouthGreenPlatform/panache) · [详情](docs/PANGENOME_CATALOG.md#L233)

  <img src="docs/figures/catalog/09_panache_banana_w726.png" width="360" alt="Panache：香蕉泛基因组的 Panache 有无视图（Rijzaani et al. 2021 数据）">

  <sub>**Panache**：香蕉泛基因组的 Panache 有无视图（Rijzaani et al. 2021 数据）。数据：香蕉（非葡萄数据）。来源：仓库 [SouthGreenPlatform/panache](https://github.com/SouthGreenPlatform/panache/blob/d003a516a40bbfb512e4ff0fed6162a2e8d87b57/imagesReadMe/panacheBanana_clipped.png)，MIT。</sub>
- **PanVA** (工具)。在同源基因群中结合系统发育树与样本元数据开展变异可视化分析。[preprint] 适合结合表型信息检视葡萄群体中的抗病基因等位基因。[doi:10.1101/2025.06.23.661080](https://doi.org/10.1101/2025.06.23.661080) · [link](https://github.com/PanBrowse/PanVA) · [详情](docs/PANGENOME_CATALOG.md#L234)
- **JBrowse 2** (工具)。内置共线性与多基因组比对视图的基因组浏览器；GrapeGenomics.com 已为葡萄属基因组部署了 JBrowse 2 实例。[doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z) · [link](https://jbrowse.org/jb2/) · [详情](docs/PANGENOME_CATALOG.md#L235)
- **ntSynt-viz** (工具)。基于 ntSynt 共线性区块在多套基因组间绘制色带图。[preprint] 可快速绘制覆盖整个葡萄属的共线性概览图。[doi:10.1101/2025.01.15.633221](https://doi.org/10.1101/2025.01.15.633221) · [link](https://github.com/BirolLab/ntSynt-viz) · [详情](docs/PANGENOME_CATALOG.md#L236)

  <img src="docs/figures/catalog/09_ntsynt_viz_great_apes_w1600.png" width="360" alt="ntSynt-viz：大猿类基因组组装间 ntSynt 共线性区块的 ntSynt-viz 条带图，附线粒体树">

  <sub>**ntSynt-viz**：大猿类基因组组装间 ntSynt 共线性区块的 ntSynt-viz 条带图，附线粒体树。数据：大猿类（非葡萄数据）。来源：仓库 [bcgsc/ntSynt-viz](https://github.com/bcgsc/ntSynt-viz/blob/9abc3078d42a695c7cbffed0d7d753e6817189d0/tests/great-apes_ribbon-plots.example1.png)，GPL-3.0。</sub>
- **GfaViz** (工具)。面向 GFA1/GFA2 格式的图谱可视化工具，适用于小型子图的快速作图。[doi:10.1093/bioinformatics/bty1046](https://doi.org/10.1093/bioinformatics/bty1046) · [link](https://github.com/ggonnella/gfaviz) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs034)
- **NGenomeSyn** (工具)。多基因组共线性绘图工具，可直接生成跨葡萄属物种的发表级共线性插图。[doi:10.1093/bioinformatics/btad121](https://doi.org/10.1093/bioinformatics/btad121) · [link](https://github.com/hewm2008/NGenomeSyn) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs035)
- **SVbyEye** (工具)。用于组装水平结构变异可视化的 R 包（miropeats 风格），适合在 *Rpv3* 或 *Run1* 等位点跨组装检视复杂 SV 结构。[doi:10.1093/bioinformatics/btaf332](https://doi.org/10.1093/bioinformatics/btaf332) · [link](https://github.com/daewoooo/SVbyEye) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs036)
- **ModDotPlot** (工具)。面向串联重复的高速序列一致性热图点图工具，适合比较不同葡萄单倍型上的着丝粒重复阵列。[doi:10.1093/bioinformatics/btae493](https://doi.org/10.1093/bioinformatics/btae493) · [link](https://github.com/marbl/ModDotPlot) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs037)

  <img src="docs/figures/catalog/09_moddotplot_arabidopsis_chr1_w1600.png" width="360" alt="ModDotPlot：拟南芥 Chr1 14–18 Mb（着丝粒区）的 ModDotPlot 自身一致性点图">

  <sub>**ModDotPlot**：拟南芥 Chr1 14–18 Mb（着丝粒区）的 ModDotPlot 自身一致性点图。数据：拟南芥（非葡萄数据）。来源：仓库 [marbl/ModDotPlot](https://github.com/marbl/ModDotPlot/blob/0be099ef3596473955dfb90b17a882dd95ee9dd9/images/Chr1_14000001-18000000_FULL.png)，MIT。</sub>
- **StainedGlass** (工具)。用于绘制串联重复区域序列一致性热图的分析工具，可为葡萄着丝粒与 rDNA 阵列提供互补视图。[doi:10.1093/bioinformatics/btac018](https://doi.org/10.1093/bioinformatics/btac018) · [link](https://github.com/mrvollger/StainedGlass) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs038)

  <img src="docs/figures/catalog/09_stainedglass_arabidopsis_cens_w1600.png" width="360" alt="StainedGlass：拟南芥 5 个着丝粒（Col-CEN 组装，Naish et al. 2021）的 StainedGlass 一致性热图">

  <sub>**StainedGlass**：拟南芥 5 个着丝粒（Col-CEN 组装，Naish et al. 2021）的 StainedGlass 一致性热图。数据：拟南芥（非葡萄数据）。来源：仓库 [vollgerlab/StainedGlass](https://github.com/vollgerlab/StainedGlass/blob/bcd23c73ad232caafc0262445b3141a165c4cb83/images/CENs_Arabidopsis.2000.10000.tri.TRUE__onecolorscale.TRUE__all.png)，MIT。</sub>
- **waragraph** (工具)。基于 GPU 加速的泛基因组图谱一维与二维查看器。（年份为仓库创建年；未核对该论文）支持交互式浏览整张图谱。[link](https://github.com/chfi/waragraph) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs039)
- **strangepg** (工具)。面向超大型 GFA 图谱的交互式查看器，支持粗粒化渲染与实时布局。（年份为仓库创建年；未核对该论文）适用于查看整条染色体的葡萄图谱。[link](https://github.com/qwx9/strangepg) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs040)
- **gfalook** (工具)。由 pangenome 组织维护的泛基因组图谱绘制工具（采用 odgi-viz 风格）。（年份为仓库创建年；未核对该论文）适合对 PGGB 葡萄图谱进行轻量级作图。[link](https://github.com/pangenome/gfalook) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs041)
- **IGV** (工具)。桌面端基因组浏览器，用于检视序列比对、变异位点与注释轨道；将结果投影至线性坐标后，可在葡萄 SV 与 PAV 位点逐条核验读段支持证据。[doi:10.1038/nbt.1754](https://doi.org/10.1038/nbt.1754) · [link](https://github.com/igvteam/igv)
- **Circos** (工具)。以环形布局展示基因组数据轨道与区段连线，适合绘制葡萄全基因组 SV 密度与共线性连线总览。[待确认: 核对时 circos.ca 无法访问] [doi:10.1101/gr.092759.109](https://doi.org/10.1101/gr.092759.109)
- **pyGenomeTracks** (工具)。基于 Python 绘制发表级多轨道基因组图，可将葡萄特定位点的覆盖度、基因模型与 SV 轨道叠加于同一图幅。[doi:10.1093/bioinformatics/btaa692](https://doi.org/10.1093/bioinformatics/btaa692) · [link](https://github.com/deeptools/pyGenomeTracks)

  <img src="docs/figures/catalog/09_pygenometracks_hic.png" width="360" alt="pyGenomeTracks：pyGenomeTracks 绘制的 Hi-C 加轨道图（黑腹果蝇 Hi-C，原图来自 Ramírez et al. 2018 Nat Commun）">

  <sub>**pyGenomeTracks**：pyGenomeTracks 绘制的 Hi-C 加轨道图（黑腹果蝇 Hi-C，原图来自 Ramírez et al. 2018 Nat Commun）。数据：黑腹果蝇（非葡萄数据）。来源：仓库 [deeptools/pyGenomeTracks](https://github.com/deeptools/pyGenomeTracks/blob/f25fcf1a48bb16a0afbd1cb95e9c5fed99d27fc7/docs/content/images/hic_example_nat_comm_small.png)，GPL-3.0；原图来自 Ramírez et al. 2018, Nature Communications（[doi:10.1038/s41467-017-02525-w](https://doi.org/10.1038/s41467-017-02525-w)，CC BY）。</sub>
- **karyoploteR** (工具)。基于 R/Bioconductor 的染色体核型绘图包，适合沿各条染色体绘制葡萄 PAV 或 SV 的密度分布图。[doi:10.1093/bioinformatics/btx346](https://doi.org/10.1093/bioinformatics/btx346) · [link](https://github.com/bernatgel/karyoploteR)
- **GenomeSyn** (工具)。用于绘制多基因组间共线性与结构变异的工具，适合展示多条葡萄单倍型的共线性与重排关系。[doi:10.1016/j.jgg.2022.03.013](https://doi.org/10.1016/j.jgg.2022.03.013) · [link](https://github.com/jmsong2/GenomeSyn)
- **TBtools-II** (工具)。面向生物学家的图形界面工具包，提供共线性、热图、环形图等多种绘图功能；TBtools-II 为当前版本（首篇 TBtools 论文见 doi:10.1016/j.molp.2020.06.009）。国内葡萄研究实验室使用广泛，无需编写脚本即可作图。[doi:10.1016/j.molp.2023.09.010](https://doi.org/10.1016/j.molp.2023.09.010) · [link](https://github.com/CJ-Chen/TBtools-II)
- **Gfaestus** (工具)。基于 GPU 加速的大型 GFA 图谱交互查看器，直接读取 odgi 布局，支持交互浏览整条染色体的葡萄 PGGB 图谱。（未找到论文）[link](https://github.com/chfi/gfaestus)

<a id="section-10"></a>
## 10. 表达、QTL 与泛基因组 GWAS

本节收录将泛基因组结构变异、图谱节点、k-mer、转录组及甲基化组与表型性状关联的分析方法与研究先例，包括 Grapepan v1.0 SV-GWAS、NodeGWAS 与 rpvg / spliced pangenome graphs。

![在 277 个葡萄品种的 GWAS 群体中，用泛基因组图分型得到的约 120 万个标记做主成分分析。](figures/verified_20261224/OA06_pierre2026_fig5_pca_277_cultivars_graph_markers.png)

*在 277 个葡萄品种的 GWAS 群体中，用泛基因组图分型得到的约 120 万个标记做主成分分析。* Pierre P, Bacilieri R, This P et al. (2026). Pangenomic analyses in the cultivated grapevine confirm high genomic collinearity and extensive dispensable gene content likely involved in adaptation. G3: Genes, Genomes, Genetics 16, Fig. 5. [doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) (PMC13535373)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；由 WebP 转为 PNG，内容未改动。

![图泛基因组研究的整体布局：图的草图、缺失遗传力的来源（不完全连锁不平衡、等位基因与位点异质性），以及育种应用（基因组选择、分子标记辅助选择、基因编辑）。数据来自番茄图泛基因组。](figures/verified_20261224/SC06_zhou2022_edfig1_graph_pangenome_breeding_layout.png)

*图泛基因组研究的整体布局：图的草图、缺失遗传力的来源（不完全连锁不平衡、等位基因与位点异质性），以及育种应用（基因组选择、分子标记辅助选择、基因编辑）。数据来自番茄图泛基因组。* Zhou Y, Zhang Z, Bao Z et al. (2022). Graph pangenome captures missing heritability and empowers tomato breeding. Nature 606, Extended Data Fig. 1. [doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9) (PMC9200638)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；从已发表原图裁出，其余内容未改动。

**需要**：GWAS 需要经过身份核验的图谱基因型与表型数据（每个无性系仅保留一份代表）；eQTL 分析须补充同一批基因型的 RNA-seq 数据；甲基化分析还需天然 5mC 信号（ONT 数据须保留 pod5/fast5 原始文件或 MM/ML 标签，HiFi 数据须保留动力学 kinetics 信息）或重亚硫酸盐测序读段。[按情景看数据需求](#data-needs)

**分组：**
- *图谱上的表达与表观（10a）*（互补）：tensorQTL、QTLtools、coloc、phASER、rpvg / spliced pangenome graphs、modkit、methylGrapher、methylation on graphs: panmethyl、Graph Peak Caller。基于图谱 SV 基因型开展 eQTL 定位宜选用 tensorQTL 或 QTLtools，杂合无性系中的等位基因特异性表达分析宜选用 phASER，检验 eQTL 与 GWAS 共定位信号宜选用 coloc。
- *图谱与 k-mer GWAS（10b）*（可替代）：GEMMA、GCTA、PLINK 2、GAPIT 3、rMVP、NodeGWAS、kmersGWAS、kGWASflow、PanKmer、kmdiff、pyseer、panGWAS (PHAC)。建议先在图谱基因型上运行混合线性模型（GEMMA、GAPIT），再利用 k-mer GWAS 捕获图谱中缺失的变异。
- *连锁图谱与家系 QTL（10b）*（按顺序）：Lep-MAP3、R/qtl2。针对葡萄 F1 杂交家系，先用 Lep-MAP3 分别构建双亲遗传图谱，再借助 R/qtl2 开展 QTL 扫描。
- *基因组预测（10b）*（可替代）：rrBLUP、BGLR、SV vs SNP genomic selection in rice、Pan-genome PAV in gene-bank genomic prediction。先以 rrBLUP 建立预测基线，再在 BGLR 中构建 SNP+SV 联合核模型。

- **Grapepan v1.0 SV-GWAS** (分析)。基于 29 条单倍型构建图谱泛基因组，并对 466 份材料完成图谱基因分型，证明结构变异为 29 个农艺性状提升了遗传力解释度并新检出多个 QTL，是葡萄属 SV-GWAS 与基因组预测的直接先例。[doi:10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5) · [详情](docs/PANGENOME_CATALOG.md#L246)
- **Vitis super-pangenome SV-eQTL** (分析)。基于 72 个单倍型分辨的葡萄属基因组，整合 SV-eQTL 与霜霉病侵染转录组数据，鉴定出 *VvLHT8* 及多个抗霜霉病位点，为解析葡萄抗病中 SV 与基因表达的因果联系提供了范例。[doi:10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7) · [详情](docs/PANGENOME_CATALOG.md#L247)
- **NodeGWAS** (工具)。将图谱比对转化为节点存在或计数矩阵开展关联分析，并将显著信号映射回线性参考坐标，适合在高度多样化或多倍体葡萄材料中直接基于图谱节点做关联扫描。[doi:10.1016/j.xplc.2026.101835](https://doi.org/10.1016/j.xplc.2026.101835) · [link](https://github.com/zhangyixing3/NodeGWAS) · [详情](docs/PANGENOME_CATALOG.md#L248)
- **kmersGWAS** (工具)。基于 k-mer 存在/缺失矩阵的无参考 GWAS 流程，可有效捕获常规葡萄 SNP GWAS 容易遗漏的结构变异与 PAV 效应。[doi:10.1038/s41588-020-0612-7](https://doi.org/10.1038/s41588-020-0612-7) · [link](https://github.com/voichek/kmersGWAS) · [详情](docs/PANGENOME_CATALOG.md#L249)
- **Graph meta-GWAS (rice)** (分析)。利用图谱推导的 PAV 标记对六个 GWAS 面板实施荟萃分析并显著增加检出 QTL 数量，展示了将多个葡萄 GWAS 面板整合至同一泛基因组图谱的可行路径。[doi:10.1038/s41467-025-58081-1](https://doi.org/10.1038/s41467-025-58081-1) · [详情](docs/PANGENOME_CATALOG.md#L250)
- **Potato PAV metabolite-GWAS** (分析)。将图谱推导的 SV PAV 与 1000 种以上马铃薯块茎代谢物进行关联分析，可作为葡萄浆果代谢物（如香气与花青素）SV-mGWAS 的研究模板。[doi:10.1016/j.molp.2025.01.017](https://doi.org/10.1016/j.molp.2025.01.017) · [详情](docs/PANGENOME_CATALOG.md#L251)
- **Brassica napus SV-eQTL** (分析)。结合图谱分型的 SV 与转录组数据鉴定大量顺式 SV-eQTL，其中相当比例由转座元件（TE）插入驱动；该分析框架可直接迁移至葡萄浆果或叶片表达研究。[doi:10.1007/s00122-025-04867-2](https://doi.org/10.1007/s00122-025-04867-2) · [详情](docs/PANGENOME_CATALOG.md#L252)
- **rpvg / spliced pangenome graphs** (工具)。在含剪接位点的泛基因组图谱上执行单倍型感知的转录本定量，适用于跨葡萄单倍型的等位基因特异性表达分析；该步骤不承担基因结构注释中的 RNA 证据功能。[doi:10.1038/s41592-022-01731-9](https://doi.org/10.1038/s41592-022-01731-9) · [link](https://github.com/jonassibbesen/rpvg) · [详情](docs/PANGENOME_CATALOG.md#L253)
- **Tomato super-pangenome heritability** (分析)。基于 32 个基因组构建图谱泛基因组，借助 SV 在 332 份番茄材料中找回缺失的遗传力，为将 SV 纳入葡萄数量性状模型提供了直接依据。[doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9) · [详情](docs/PANGENOME_CATALOG.md#L254)
- **Tomato SVs and expression** (分析)。在 100 份番茄材料中解析长读长 SV 如何调控基因剂量、表达水平与果实表型，是园艺作物中经典的 SV、表达与性状关联研究设计。[doi:10.1016/j.cell.2020.05.021](https://doi.org/10.1016/j.cell.2020.05.021) · [详情](docs/PANGENOME_CATALOG.md#L255)
- **Oat pangenome + pantranscriptome** (分析)。将泛基因组与多组织转录组整合以解析表达变异，可作为构建葡萄跨组织泛转录组的研究模板。[doi:10.1038/s41586-025-09676-7](https://doi.org/10.1038/s41586-025-09676-7) · [详情](docs/PANGENOME_CATALOG.md#L256)
- **methylGrapher** (工具)。将重亚硫酸盐甲基化测序数据直接比对至基因组图谱，可在葡萄 SV 与 TE 位点准确刻画甲基化状态，规避单一线性参考带来的比对偏倚。[doi:10.1093/nar/gkaf028](https://doi.org/10.1093/nar/gkaf028) · [link](https://github.com/twlab/methylGrapher) · [详情](docs/PANGENOME_CATALOG.md#L257)

### (a) 泛基因组上的表达与表观层

本小节聚焦泛基因组尺度的转录表达与表观遗传分析，不负责向 gene-structure-annotation 提供 RNA 注释证据，也不涵盖基因功能注释。

- **Graph Peak Caller** (工具)。直接在基因组图谱上执行 ChIP-seq 峰检测，适用于葡萄表观基因组学中涉及结构变异区域的结合峰识别。[doi:10.1371/journal.pcbi.1006731](https://doi.org/10.1371/journal.pcbi.1006731) · [link](https://github.com/uio-bmi/graph_peak_caller) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs042)

  <img src="docs/figures/catalog/10_graph_peak_caller_arabidopsis.jpg" width="360" alt="Graph Peak Caller：在拟南芥图谱参考（chr1）上检出的 ChIP-seq 峰，覆盖线性参考中没有的 SNP 和一个 indel（Fig 4）">

  <sub>**Graph Peak Caller**：在拟南芥图谱参考（chr1）上检出的 ChIP-seq 峰，覆盖线性参考中没有的 SNP 和一个 indel（Fig 4）。数据：拟南芥（非葡萄数据）。来源：Grytten et al. 2019, PLOS Computational Biology, Fig 4（[doi:10.1371/journal.pcbi.1006731](https://doi.org/10.1371/journal.pcbi.1006731)），CC BY。</sub>
- **methylation on graphs: panmethyl** (工具)。将长读长甲基化信号比对至 GFA 泛基因组图谱的 Nextflow 流程。（年份为仓库创建年；未核对该论文）便于利用 ONT 或 HiFi 数据检视非参考葡萄序列上的甲基化修饰。[link](https://github.com/cgroza/panmethyl) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs043)
- **modkit** (工具)。从 ONT BAM 文件中提取碱基修饰检测结果（5mC/6mA）。（年份为仓库创建年；未核对该论文）可直接复用基因组组装所用的 ONT 原始数据，同步获得单倍型分辨的甲基化图谱。[link](https://github.com/nanoporetech/modkit) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs044)
- **Phased epigenomics in a Vitis hybrid** (分析)。在葡萄家系三联体（trio）中基于分相图谱解析等位基因特异性甲基化，是葡萄属单倍型分辨表观基因组学的直接先例。[doi:10.1186/s13059-025-03858-2](https://doi.org/10.1186/s13059-025-03858-2) · [link](https://github.com/noecochetel/Epigenomics_Trio) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs045)

  <img src="docs/figures/catalog/10_phased_epigenomics_vitis.jpg" width="360" alt="Phased epigenomics in a Vitis hybrid：赤霞珠及其亲本的泛甲基化组：品种特异的亚硫酸氢盐数据投射到序列图上（Fig 2）">

  <sub>**Phased epigenomics in a Vitis hybrid**：赤霞珠及其亲本的泛甲基化组：品种特异的亚硫酸氢盐数据投射到序列图上（Fig 2）。数据：赤霞珠及其亲本（葡萄数据）。来源：Cochetel et al. 2025, Genome Biology, Fig 2（[doi:10.1186/s13059-025-03858-2](https://doi.org/10.1186/s13059-025-03858-2)），CC BY。</sub>
- **Clonal genome-methylome map in grapevine** (分析)。系统描绘葡萄无性系之间的体细胞 SV 与甲基化变异。鉴于葡萄采用无性繁殖，分析中必须将体细胞产生的 SV 与原有遗传杂合性明确区分。[doi:10.1186/s13059-026-04184-x](https://doi.org/10.1186/s13059-026-04184-x) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC13352677/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs046)
- **Barley pan-transcriptome** (分析)。基于 20 个基因型划分核心、壳与云转录本，可作为葡萄泛转录组表达层分类的参考模板；该流程不向 gene-structure-annotation 输出结构基因模型。[doi:10.1038/s41588-024-02069-y](https://doi.org/10.1038/s41588-024-02069-y) · [link](https://doi.org/10.1038/s41588-024-02069-y) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs047)
- **tensorQTL** (工具)。基于 GPU 加速的顺式与反式（cis/trans）eQTL 定位工具，适合联合图谱 SV 基因型与葡萄果实 RNA-seq 数据开展高效 eQTL 扫描。[doi:10.1186/s13059-019-1836-7](https://doi.org/10.1186/s13059-019-1836-7) · [link](https://github.com/broadinstitute/tensorqtl)
- **coloc** (工具)。基于贝叶斯框架检验两个关联信号是否共享同一因果变异，可用于评估葡萄 GWAS 显著位点与 eQTL 是否指向同一个 SV。[doi:10.1371/journal.pgen.1004383](https://doi.org/10.1371/journal.pgen.1004383) · [link](https://github.com/chr1swallace/coloc)
- **phASER** (工具)。利用 RNA-seq 读段对变异进行局部定相并定量单倍型水平表达，以图谱单倍型为定相参照，可解析杂合葡萄克隆中的等位基因特异性表达。[doi:10.1038/ncomms12817](https://doi.org/10.1038/ncomms12817) · [link](https://github.com/secastel/phaser)
- **QTLtools** (工具)。功能完备的分子 QTL 定位工具包，内置置换检验与条件分析模块，可与 tensorQTL 配合，基于图谱推导的 SV 基因型开展 eQTL 定位。[doi:10.1038/ncomms15452](https://doi.org/10.1038/ncomms15452) · [link](https://github.com/qtltools/qtltools)

### (b) QTL、泛基因组 GWAS 与基因组预测

本小节收录利用泛基因组图谱变异或 k-mer 开展全基因组关联分析、家系 QTL 定位及基因组预测的工具与案例。

- **kGWASflow** (工具)。集成了 GWAS 后定位映射步骤的 k-mer GWAS Snakemake 工作流，可直接部署用于葡萄群体面板的 k-mer 关联分析。[doi:10.1093/g3journal/jkad246](https://doi.org/10.1093/g3journal/jkad246) · [link](https://github.com/akcorut/kGWASflow) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs048)
- **PanKmer** (工具)。无参考的 k-mer 泛基因组索引、存在/缺失判定与关联分析工具，适合在葡萄群体中开展无参考 k-mer 关联扫描。其存在/缺失索引本质上属于序列水平 PAV（第 4a 节），既不等同于基因水平 PAV，也不属于第 5 节针对已知图谱位点的基因分型。[doi:10.1093/bioinformatics/btad621](https://doi.org/10.1093/bioinformatics/btad621) · [link](https://gitlab.com/salk-tm/pankmer) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs049)
- **kmdiff** (工具)。在校正群体结构的前提下执行组间差异 k-mer 检验，适合抗病与感病葡萄等病例/对照设计。[doi:10.1093/bioinformatics/btac689](https://doi.org/10.1093/bioinformatics/btac689) · [link](https://github.com/tlemane/kmdiff) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs050)
- **pyseer** (工具)。基于线性混合模型执行 k-mer、unitig 与 PAV 关联分析（源自微生物基因组学），其 unitig-GWAS 思路可迁移应用于葡萄 PAV 研究。[doi:10.1093/bioinformatics/bty539](https://doi.org/10.1093/bioinformatics/bty539) · [link](https://github.com/mgalardini/pyseer) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs051)

  <img src="docs/figures/catalog/10_pyseer_pneumo_penicillin.png" width="360" alt="pyseer：616 个肺炎链球菌基因组青霉素抗性 GWAS 的 pyseer 曼哈顿图（pyseer 教程）">

  <sub>**pyseer**：616 个肺炎链球菌基因组青霉素抗性 GWAS 的 pyseer 曼哈顿图（pyseer 教程）。数据：肺炎链球菌（非葡萄数据）。来源：仓库 [mgalardini/pyseer](https://github.com/mgalardini/pyseer/blob/65e0fbe30c8fce653431d154678321c460cda8cf/docs/pbp_manhattan.png)，Apache-2.0。</sub>
- **panGWAS (PHAC)** (工具)。基于 pyseer 构建的泛基因组范围多类型变异（SNP、PAV、SV）关联流程（源自微生物领域）。（年份为仓库创建年；未核对该论文）可为联合多类变异开展关联检验提供设计参考。[link](https://github.com/phac-nml/pangwas) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs052)
- **Cucumber graph pangenome in breeding** (分析)。解析育种历程中的 SV 动态变化，并将 SV 负荷引入基因组预测（预印本）。[preprint] 启发了以 SV 负荷作为葡萄育种品系预测因子的建模思路。[doi:10.1101/2025.07.17.665377](https://doi.org/10.1101/2025.07.17.665377) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs053)
- **SV vs SNP genomic selection in rice** (分析)。系统评估 SV 与 SNP 在基因组预测中的表现差异。经验表明仅使用 SV 的预测精度通常与 SNP 大致相当，因此在宣称葡萄基因组选择存在额外增益前须先作严格对照验证。[doi:10.1016/j.cj.2025.08.005](https://doi.org/10.1016/j.cj.2025.08.005) · [link](https://doi.org/10.1016/j.cj.2025.08.005) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs054)
- **Pan-genome PAV in gene-bank genomic prediction** (分析)。将 PAV 与低检出率 SNP 作为补充特征纳入基因组预测模型；鉴于葡萄种质资源圃的群体结构与基因库高度相似，该方法具备直接参考价值。[doi:10.1007/s00122-025-05080-x](https://doi.org/10.1007/s00122-025-05080-x) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC12594682/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs055)
- **GEMMA** (工具)。经典的线性混合模型关联分析软件，是利用图谱推导的 SNP、SV 与 PAV 基因型开展葡萄 GWAS 的主力 LMM 工具。[doi:10.1038/ng.2310](https://doi.org/10.1038/ng.2310) · [link](https://github.com/genetics-statistics/GEMMA)

  <img src="docs/figures/catalog/10_gemma_grape_berry_weight_w1600.jpg" width="360" alt="GEMMA：277 个葡萄品种果粒重的 GEMMA BSLMM GWAS：PN40024 线性参考与泛基因组图谱基因型对比（Fig. 6）">

  <sub>**GEMMA**：277 个葡萄品种果粒重的 GEMMA BSLMM GWAS：PN40024 线性参考与泛基因组图谱基因型对比（Fig. 6）。数据：277 个葡萄品种（葡萄数据）。来源：Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 6（[doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)），CC BY。</sub>
- **GCTA** (工具)。用于遗传力估计、GREML 方差分解与混合模型关联，可量化葡萄 SV 在现有 SNP 之外额外解释的表型方差比例。[doi:10.1016/j.ajhg.2010.11.011](https://doi.org/10.1016/j.ajhg.2010.11.011) · [link](https://github.com/jianyangqt/gcta)
- **PLINK 2** (工具)。高性能基因型数据处理、质控与关联分析工具，常用于葡萄 GWAS 前的基因型过滤、LD 修剪与主成分分析（PCA）。[doi:10.1186/s13742-015-0047-8](https://doi.org/10.1186/s13742-015-0047-8) · [link](https://github.com/chrchang/plink-ng)
- **GAPIT 3** (工具)。集成 MLM、FarmCPU、BLINK 等多模型关联算法与基因组预测模块的 R 包，在植物育种领域应用广泛，适合多模型交叉验证葡萄 GWAS 结果。[doi:10.1016/j.gpb.2021.08.005](https://doi.org/10.1016/j.gpb.2021.08.005) · [link](https://github.com/jiabowang/GAPIT)
- **rMVP** (工具)。内存占用低的 R 语言 GWAS 套件，内置曼哈顿图与 QQ 图绘制模块，适合包含 SV 与 PAV 标记的大型葡萄群体，输出图形可直接用于论文与报告。[doi:10.1016/j.gpb.2020.10.007](https://doi.org/10.1016/j.gpb.2020.10.007) · [link](https://github.com/xiaolei-lab/rMVP)
- **Lep-MAP3** (工具)。即便在低测序覆盖度条件下仍可依托高密度标记构建遗传连锁图谱，并原生支持异交 F1 家系，契合葡萄作图群体多为杂合 F1 杂交后代的特点。[doi:10.1093/bioinformatics/btx494](https://doi.org/10.1093/bioinformatics/btx494) · [link](https://sourceforge.net/projects/lep-map3/)
- **R/qtl2** (工具)。面向实验杂交与多亲本群体的 QTL 定位套件。处理葡萄异交 F1 群体时，通常需按双亲拆分为拟测交方式分析，或改用支持异交 CP 群体的专用工具 [待确认：R/qtl2 对异交 F1 的群体类型支持]。[doi:10.1534/genetics.118.301595](https://doi.org/10.1534/genetics.118.301595) · [link](https://github.com/rqtl/qtl2)
- **BGLR** (工具)。贝叶斯全基因组回归建模框架（支持 BayesA/B/C 与 RKHS 核模型），便于在葡萄育种值预测中系统比较纯 SNP 模型与 SNP+SV 联合核模型的表现。[doi:10.1534/genetics.114.164442](https://doi.org/10.1534/genetics.114.164442) · [link](https://github.com/gdlc/BGLR-R)
- **rrBLUP** (工具)。面向基因组选择的岭回归 BLUP 与核回归工具包，可在葡萄群体预测中作为引入复杂贝叶斯模型前的稳健基线。[doi:10.3835/plantgenome2011.08.0024](https://doi.org/10.3835/plantgenome2011.08.0024) · [link](https://cran.r-project.org/package=rrBLUP)

<a id="section-11"></a>
## 11. 演化、祖先成分与渗入

本节收录祖先重组图与树序列（ARG / tree sequence）推断工具（如 SINGER 与 tsinfer）、基因渗入检验工具（如 Dsuite），以及解析葡萄驯化历史与无性系分化的代表性研究。

**需要**：经过身份核验的群体基因型数据（每个无性系仅保留一份代表）；开展基因渗入检验须补充外类群；开展谱系（ARG / 树序列）推断还需分相单倍型与祖先等位基因信息。Dsuite 仅能标出候选渗入区段，无法单独区分渗入信号与自然选择效应。[按情景看数据需求](#data-needs)

**分组：**
- *群体结构与混合*（互补）：ADMIXTURE、PCAngsd、ADMIXTOOLS 2、TreeMix、Dsuite、Twisst。务必在去除克隆重复后运行；低测序深度样本宜采用 PCAngsd。
- *谱系与 ARG*（可替代）：tsinfer、SINGER、ARG-Needle、Relate。均以已定相的单倍型为输入；各工具是否要求已极化的祖先等位基因，须逐一核对 [待确认]。hap-ibd（检测 IBD 片段；需定相但不需极化）可与其互补，服务于系谱解析。
- *系统发育*（互补）：IQ-TREE 2、ASTRAL、Mashtree。用于构建物种树与单倍型演化树。
- *多样性、LD 与群体历史*（互补）：pixy、PopLDdecay、ANGSD、SMC++。pixy 要求输入包含不变位点的 all-sites VCF；而 vg deconstruct 导出的图谱 VCF 仅含变异位点，使用前须补齐不变位点或明确可检出区域。可用 PopLDdecay 界定 GWAS 候选窗口。
- *选择扫描*（互补）：selscan、RAiSD、XP-CLR。建议联合使用以交叉印证：XP-CLR 不要求极化等位基因，而 selscan（iHS）需要祖先等位基因极化。
- *葡萄先例*（互补）：Grapevine SV domestication、Grapevine clone diversification、Dual domestication of grapevine、NA Vitis wild introgression、Clonal diversity in grapevine (review)、Haplotype-aware phylogenomics。已发表的葡萄群体演化成果，可作为评估图谱新发现的对照基准。

- **Grapevine SV domestication** (分析)。从群体遗传学视角解析葡萄驯化过程中的结构变异与半合性，是对照检验泛基因组图谱发现的基础性葡萄属 SV 研究。[doi:10.1038/s41477-019-0507-8](https://doi.org/10.1038/s41477-019-0507-8) · [详情](docs/PANGENOME_CATALOG.md#L267)
- **Grapevine clone diversification** (分析)。系统揭示葡萄无性系间的体细胞 SV 与 SNV 分化，印证了围绕黑比诺（Pinot）、霞多丽（Chardonnay）等名优品种构建无性系层面图谱的必要性。[doi:10.1186/s12864-019-6211-2](https://doi.org/10.1186/s12864-019-6211-2) · [详情](docs/PANGENOME_CATALOG.md#L268)

  <img src="docs/figures/catalog/11_grape_clone_diversification.jpg" width="360" alt="Grapevine clone diversification：仙粉黛克隆选系基于 SNV 的 PCA 与亲缘关系（Fig. 3）">

  <sub>**Grapevine clone diversification**：仙粉黛克隆选系基于 SNV 的 PCA 与亲缘关系（Fig. 3）。数据：仙粉黛克隆（葡萄数据）。来源：Vondras et al. 2019, BMC Genomics, Fig. 3（[doi:10.1186/s12864-019-6211-2](https://doi.org/10.1186/s12864-019-6211-2)），CC BY。</sub>
- **SINGER** (工具)。面向数百个基因组的贝叶斯祖先重组图（ARG）推断算法，可用于追踪葡萄单倍型间的渗入区段与选择历史。[doi:10.1038/s41588-025-02317-9](https://doi.org/10.1038/s41588-025-02317-9) · [link](https://github.com/popgenmethods/SINGER) · [详情](docs/PANGENOME_CATALOG.md#L269)

  <img src="docs/figures/catalog/11_singer_african_arg.jpg" width="360" alt="SINGER：用 SINGER 推断的 5 个非洲千人基因组人群间基于 ARG 的溯祖时间分化（Fig. 5）">

  <sub>**SINGER**：用 SINGER 推断的 5 个非洲千人基因组人群间基于 ARG 的溯祖时间分化（Fig. 5）。数据：人类（千人基因组）（非葡萄数据）。来源：Deng et al. 2025, Nature Genetics, Fig. 5（[doi:10.1038/s41588-025-02317-9](https://doi.org/10.1038/s41588-025-02317-9)），CC BY。</sub>
- **tsinfer** (工具)。基于分相基因型数据的高扩展性树序列推断工具，能够以紧凑结构表征大型葡萄群体的全基因组谱系。[doi:10.1038/s41588-019-0483-y](https://doi.org/10.1038/s41588-019-0483-y) · [link](https://github.com/tskit-dev/tsinfer) · [详情](docs/PANGENOME_CATALOG.md#L270)
- **Twisst** (工具)。沿染色体对局部系统发育树进行拓扑加权，适合在单倍型尺度追踪 *V. vinifera* 与野生葡萄之间的基因渗入。[doi:10.1534/genetics.116.194720](https://doi.org/10.1534/genetics.116.194720) · [link](https://github.com/simonhmartin/twisst) · [详情](docs/PANGENOME_CATALOG.md#L271)

  <img src="docs/figures/catalog/11_twisst_heliconius.jpg" width="360" alt="Twisst：袖蝶全基因组的 Twisst 拓扑权重，显示翅斑位点的渗入（Figure 4）">

  <sub>**Twisst**：袖蝶全基因组的 Twisst 拓扑权重，显示翅斑位点的渗入（Figure 4）。数据：袖蝶（非葡萄数据）。来源：Martin et al. 2017, Genetics, Figure 4（[doi:10.1534/genetics.116.194720](https://doi.org/10.1534/genetics.116.194720)），CC BY。</sub>
- **Haplotype-aware phylogenomics** (设想)。将每条分相单倍型独立作为系统发育树梢，从而拆解无性系杂种中的杂交祖先来源；*Vitis* 超级泛基因组即采用此策略厘清葡萄的杂交演化史。[doi:10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7) · [详情](docs/PANGENOME_CATALOG.md#L272)
- **NA Vitis wild introgression** (分析)。北美野生葡萄超级泛基因组研究，涵盖序列图谱与基因层面分析；本仓库 PGGB 默认参数即源于此文，涉及材料也包含多种核心砧木近缘种。[doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) · [详情](docs/PANGENOME_CATALOG.md#L273)
- **ARG-Needle** (工具)。面向大规模群体的 ARG 推断与基于 ARG 的关联分析框架，可探索葡萄复杂性状的全谱系关联信号。[doi:10.1038/s41588-023-01379-x](https://doi.org/10.1038/s41588-023-01379-x) · [link](https://github.com/PalamaraLab/arg-needle) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs056)
- **Dsuite** (工具)。高速计算全基因组 ABBA-BABA（D 统计量与 f4 比例）工具，常用于检验野生种（如 *sylvestris* 与 *V. amurensis*）向栽培葡萄的基因渗入。[doi:10.1111/1755-0998.13265](https://doi.org/10.1111/1755-0998.13265) · [link](https://github.com/millanek/Dsuite) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs057)
- **Mashtree** (工具)。基于 Mash 遗传距离构建邻接系统树，适合在构建图谱前对输入基因组组装执行快速合理性核查。[doi:10.21105/joss.01762](https://doi.org/10.21105/joss.01762) · [link](https://github.com/lskatz/mashtree) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs058)
- **Dual domestication of grapevine** (分析)。基于 3525 份材料的葡萄驯化群体基因组学研究，为将泛基因组 SV 置于葡萄双起源驯化框架中解读提供了群体参照。[doi:10.1126/science.add8655](https://doi.org/10.1126/science.add8655) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs059)
- **Clonal diversity in grapevine (review)** (分析)。系统综述葡萄无性系中的体细胞变异及其育种应用，指出无性系尺度变异构成了葡萄特有的泛基因组层次。[doi:10.1007/s00122-025-04986-w](https://doi.org/10.1007/s00122-025-04986-w) · [link](https://link.springer.com/article/10.1007/s00122-025-04986-w) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs060)
- **ADMIXTURE** (工具)。基于最大似然模型利用 SNP 数据估算个体祖先成分，适用于剖析葡萄品种的野生/栽培及东/西方群体血统结构。[doi:10.1101/gr.094052.109](https://doi.org/10.1101/gr.094052.109) · [link](https://dalexander.github.io/admixture/)
- **IQ-TREE 2** (工具)。内置自动进化模型选择的最大似然系统发育重建工具，既可用于推断葡萄属物种树，也适合构建特定图谱位点的单倍型演化树。[doi:10.1093/molbev/msaa015](https://doi.org/10.1093/molbev/msaa015) · [link](https://github.com/iqtree/iqtree2)
- **SMC++** (工具)。联合多个未定相基因组推断有效群体大小动态，适合刻画野生与栽培葡萄群体的历史种群波动。[doi:10.1038/ng.3748](https://doi.org/10.1038/ng.3748) · [link](https://github.com/popgenmethods/smcpp)
- **TreeMix** (工具)。依据等位基因频率构建含迁移边的群体演化树，可与 Dsuite 配合检验葡萄群体间的历史基因流。[待确认: 未找到代码网址] [doi:10.1371/journal.pgen.1002967](https://doi.org/10.1371/journal.pgen.1002967)
- **selscan** (工具)。基于单倍型纯合度开展选择信号扫描（iHS、XP-EHH、nSL），适合在与葡萄驯化性状相关的 SV 与 PAV 邻域搜寻正选择足迹。[doi:10.1093/molbev/msu211](https://doi.org/10.1093/molbev/msu211) · [link](https://github.com/szpiech/selscan)
- **ASTRAL** (工具)。在不完全谱系分选（ILS）模型下由大量基因树汇总推断物种树，适合依托大量存在拓扑冲突的位点重建葡萄属物种树。[doi:10.1186/s12859-018-2129-y](https://doi.org/10.1186/s12859-018-2129-y) · [link](https://github.com/smirarab/ASTRAL)
- **RAiSD** (工具)。综合位点频谱、连锁不平衡与多样性下降等多重特征检测选择清除，可直接用于葡萄 SNP/SV 基因型数据集的全基因组扫描。[doi:10.1038/s42003-018-0085-8](https://doi.org/10.1038/s42003-018-0085-8) · [link](https://github.com/alachins/raisd)
- **ADMIXTOOLS 2** (工具)。基于 R 语言计算各类 f 统计量并拟合群体混合图，适合严格检验野生与栽培葡萄间复杂的混合演化模型。[doi:10.7554/eLife.85492](https://doi.org/10.7554/eLife.85492) · [link](https://github.com/uqrmaie1/admixtools)
- **Relate** (工具)。面向数千份样本推断全基因组谱系并估算等位基因起源年龄；输入数据须完成极化与定相，且葡萄无性系重复须提前去重。[doi:10.1038/s41588-019-0484-x](https://doi.org/10.1038/s41588-019-0484-x) · [link](https://myersgroup.github.io/relate/)
- **hap-ibd** (工具)。在定相数据中高速检出血统同源（IBD）区段，适合追踪葡萄品种及其亲本之间共享的单倍型区块。[doi:10.1016/j.ajhg.2020.02.010](https://doi.org/10.1016/j.ajhg.2020.02.010) · [link](https://github.com/browning-lab/hap-ibd)
- **PCAngsd** (工具)。直接基于基因型似然评估群体结构与混合比例，适用于难以可靠执行硬基因型判定的浅层重测序野生葡萄样本。[doi:10.1534/genetics.118.301336](https://doi.org/10.1534/genetics.118.301336) · [link](https://github.com/Rosemeis/pcangsd)
- **ANGSD** (工具)。基于基因型似然计算位点频谱（SFS）、核苷酸多样性（theta）与分化指数（Fst）等群体统计量，适合低深度或古代葡萄样本分析。[doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4) · [link](https://github.com/ANGSD/angsd)
- **pixy** (工具)。显式纳入不变位点以在存在缺失数据时无偏估算 pi 与 dxy，因此必须提供 all-sites VCF；鉴于 vg deconstruct 导出的图谱 VCF 仅含变异位点，运行前须补齐不变位点或可检出区间。[doi:10.1111/1755-0998.13326](https://doi.org/10.1111/1755-0998.13326) · [link](https://github.com/ksamuk/pixy)
- **PopLDdecay** (工具)。基于 VCF 高速计算连锁不平衡衰减曲线，可通过对比野生与栽培葡萄的 LD 衰减速率合理设定 GWAS 候选区间窗口。[doi:10.1093/bioinformatics/bty875](https://doi.org/10.1093/bioinformatics/bty875) · [link](https://github.com/BGI-shenzhen/PopLDdecay)
- **XP-CLR** (工具)。基于跨群体复合似然比检测选择清除信号，适用于野生与栽培葡萄间的驯化选择扫描，且无需对等位基因进行祖先极化。[doi:10.1101/gr.100545.109](https://doi.org/10.1101/gr.100545.109) · [link](https://github.com/hardingnj/xpclr)

<a id="section-12"></a>
## 12. 葡萄属泛基因组研究与公开资源

本节汇总已发表的葡萄属（*Vitis*）与圆叶葡萄属（*Muscadinia*）泛基因组数据集、代表性参考基因组组装、领域综述及公开门户数据库，涵盖 Grapepan v1.0、Vitis super-pangenome 与 PN_T2T reference。

![碗中采收的圆叶葡萄（Vitis rotundifolia，scuppernong 类型）果实。圆叶葡萄属于圆叶葡萄亚属（Muscadinia），常用于葡萄属内的比较。](figures/verified_20261224/PH02_vitis_rotundifolia_scuppernongs.jpg)

*碗中采收的圆叶葡萄（Vitis rotundifolia，scuppernong 类型）果实。圆叶葡萄属于圆叶葡萄亚属（Muscadinia），常用于葡萄属内的比较。* 摄影：Duckqueen1，2025 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Scuppernongs_-_Vitis_rotundifolia.jpg)。许可：[CC0](https://creativecommons.org/publicdomain/zero/1.0/)；原样转载，未改动。

![北美野生葡萄河岸葡萄（Vitis riparia）开花的枝条，它是北美超级泛基因组所用的九个物种之一。](figures/verified_20261224/PH03_vitis_riparia_flowers_usda.jpg)

*北美野生葡萄河岸葡萄（Vitis riparia）开花的枝条，它是北美超级泛基因组所用的九个物种之一。* 摄影：Bill Summers，美国农业部土壤保持局，1991 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Vitis_riparia_(USDA).jpg)。许可：[Public domain](https://creativecommons.org/publicdomain/mark/1.0/)；原样转载，未改动。

![东亚野生种山葡萄（Vitis amurensis）成熟的深蓝色果穗与叶片。](figures/verified_20261224/PH06_vitis_amurensis_ripe_grapes.jpg)

*东亚野生种山葡萄（Vitis amurensis）成熟的深蓝色果穗与叶片。* 摄影：Steffen Bauer SaatPilot。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Vitis_amurensis_%28Amur_grape%29%2C_ripe_dark_blue_grapes_%28SaatPilot%29.jpg)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

![德国 Ketscher Rheininsel 自然保护区内一株稀有的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。](figures/verified_20261224/PH07_vitis_sylvestris_wild_grape.png)

*德国 Ketscher Rheininsel 自然保护区内一株稀有的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。* 摄影：AnRo0002，2014 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:20140606Vitis_vinifera_subsp._sylvestris05.jpg)。许可：[CC0](https://creativecommons.org/publicdomain/zero/1.0/)；由原始 MPO 文件转为 PNG（取第一幅图像），内容未改动。

![用于构建超级泛基因组图的九个北美野生葡萄物种的叶片与花，附样本系统发育树。](figures/verified_20261224/OA01_cochetel2023_fig1_nine_north_american_vitis_leaves_flowers.jpg)

*用于构建超级泛基因组图的九个北美野生葡萄物种的叶片与花，附样本系统发育树。* Cochetel N, Minio A, Guarracino A et al. (2023). A super-pangenome of the North American wild grape species. Genome Biology 24, Fig. 1. [doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) (PMC10729490)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

![从基因组到超级泛基因组：驯化与育种使遗传多样性变窄，野生近缘种保留了超级泛基因组可以找回的多样性；附图为已发表植物泛基因组的时间线。](figures/verified_20261224/SC02_he2025_fig1_genome_to_super_pangenome.jpg)

*从基因组到超级泛基因组：驯化与育种使遗传多样性变窄，野生近缘种保留了超级泛基因组可以找回的多样性；附图为已发表植物泛基因组的时间线。* He W, Li X, Qian Q et al. (2025). The developments and prospects of plant super-pangenomes: demands, approaches, and applications. Plant Communications 6, Figure 1. [doi:10.1016/j.xplc.2024.101230](https://doi.org/10.1016/j.xplc.2024.101230) (PMC11897476)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：无需新增数据方案；直接复用本节列出的已发表葡萄属与圆叶葡萄属组装、图谱及群体面板。VIVC 仅用于查询品种名称与系谱，样本真实身份须通过基因型确认。纳入圆叶葡萄时，须将其 chr7 与 chr20 一并映射至葡萄属的 chr7。[按情景看数据需求](#data-needs)

**分组：**
- *葡萄属泛基因组与图谱*（互补）：Grapepan v1.0、Vitis super-pangenome、Cultivated grapevine pangenome (G3)、Vitis amurensis graph (Vampan)、NA Vitis super-pangenome、Muscadine Carlos assembly + pan-genome。可直接复用或继续扩展的现有公开图谱。
- *参考与品种组装*（互补）：PN_T2T reference、Cabernet Sauvignon FALCON-Unzip、Cabernet Sauvignon haplotype-resolved T2T、Muscadinia rotundifolia Trayshed diploid assembly、Munage haplotype-resolved assemblies、VitExpress + haplotype-resolved assembly、Börner rootstock (V. riparia × V. cinerea) assembly。适合纳入图谱的候选单倍型组装，其中 PN_T2T 充当坐标骨架。
- *群体与古代样本*（互补）：472 Vitis accessions resequencing、204 V. vinifera genomes (European wine grapes)、Evolutionary genomics of grape domestication、Palaeogenomics of French grapevine、Cultivated grape diversity with 10K SNPs。可在图谱上开展基因分型的公开测序读段，分型前务必先核验样本身份。
- *品种内的克隆多样性*（互补）：Chardonnay clonal population sequencing、Pinot blanc and gris as somatic mutants。为构建克隆层面群体面板提供参考样板（见第 14 节）。
- *门户与目录*（互补）：Grapedia、GrapeGenomics JBrowse、VIVC (Vitis International Variety Catalogue)、Pierre et al. data deposit。品种名称与系谱以 VIVC 为准，参考基因组与注释以 Grapedia 为入口。

- **Grapepan v1.0** (分析)。整合 18 条 T2T 单倍型与 11 个公开组装，同时发布 Minigraph-Cactus（MC）与 PGGB 图谱，是可直接复用的公开葡萄属泛基因组图谱。[doi:10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5) · [详情](docs/PANGENOME_CATALOG.md#L283)
- **Vitis super-pangenome** (分析)。覆盖 72 份材料（25 份野生种与 47 份栽培品种），配套基因组组装与注释已归档于 Zenodo，是目前规模最大的属级分相葡萄面板。[doi:10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7) · [link](https://doi.org/10.5281/zenodo.13982444) · [详情](docs/PANGENOME_CATALOG.md#L284)
- **Cultivated grapevine pangenome (G3)** (分析)。基于 15 个栽培品种组装构建，证实品种间基因组共线性高，同时约 55% 的直系同源基因为非必需基因，是近期专攻 *V. vinifera* 栽培种内比较的泛基因组资源。[doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) · [详情](docs/PANGENOME_CATALOG.md#L285)

  <img src="docs/figures/catalog/12_cultivated_grape_graph_growth_w1600.jpg" width="360" alt="Cultivated grapevine pangenome (G3)：15 个栽培葡萄品种加 PN40024 的 Minigraph-Cactus 图谱增长曲线（用 gretl 计算，Fig. 4）">

  <sub>**Cultivated grapevine pangenome (G3)**：15 个栽培葡萄品种加 PN40024 的 Minigraph-Cactus 图谱增长曲线（用 gretl 计算，Fig. 4）。数据：15 个栽培葡萄品种加 PN40024（葡萄数据）。来源：Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 4（[doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)），CC BY。</sub>
- **Vitis amurensis graph (Vampan)** (分析)。针对野生山葡萄构建的图谱泛基因组，将转座元件变异与气候适应性联系起来，为抗寒野生葡萄及 TE-SV 适应性研究提供了范本。[doi:10.1038/s41467-026-70026-w](https://doi.org/10.1038/s41467-026-70026-w) · [详情](docs/PANGENOME_CATALOG.md#L286)
- **NA Vitis super-pangenome** (分析)。覆盖九个北美葡萄属物种的超级泛基因组与在线浏览器，既是本仓库默认建图参数的出处，也是查询砧木野生种的常用入口。[doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) · [link](https://grapegenomics.com/pages/NA_Vitis_pangenome/index.php) · [详情](docs/PANGENOME_CATALOG.md#L287)

  <img src="docs/figures/catalog/12_na_vitis_superpangenome_graph.jpg" width="360" alt="NA Vitis super-pangenome：9 个北美葡萄属物种 PGGB 核苷酸级超泛基因组图谱的特性：压缩率及核心/可变/私有比例（Fig. 2）">

  <sub>**NA Vitis super-pangenome**：9 个北美葡萄属物种 PGGB 核苷酸级超泛基因组图谱的特性：压缩率及核心/可变/私有比例（Fig. 2）。数据：9 个北美葡萄属物种（葡萄数据）。来源：Cochetel et al. 2023, Genome Biology, Fig. 2（[doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2)），CC BY。</sub>
- **Grapedia** (工具)。葡萄研究社区维护的基因组与分析工具门户（整合参考基因组、Grape-RNA 与基因组浏览器），是获取公开葡萄属组装与注释的统一入口。[link](https://grapedia.org/) · [详情](docs/PANGENOME_CATALOG.md#L288)
- **GrapeGenomics JBrowse** (工具)。托管大量葡萄属基因组的 JBrowse 2 在线实例，便于直接浏览用于构图的各类葡萄组装。[link](https://www.grapegenomics.com/pages/jbrowse2.php) · [详情](docs/PANGENOME_CATALOG.md#L289)
- **Grapevine pangenome review (Horticulturae)** (分析)。综述单一参考基因组之外的 *V. vinifera* 遗传多样性及泛基因组架构，是近期专门面向葡萄泛基因组设计的综述文献。[doi:10.3390/horticulturae12060756](https://doi.org/10.3390/horticulturae12060756) · [详情](docs/PANGENOME_CATALOG.md#L290)
- **PN_T2T reference** (资源)。端粒到端粒（T2T）无缺口 PN40024 参考基因组（PN_T2T / v5），也是 Grapepan 与 Grapedia 采用的标准坐标骨架。该参考系的最早版本 12X 基因组（Jaillon 2007，doi:10.1038/nature06148）首次揭示了葡萄共线性三联体背后的古六倍化事件；PN40024.v4 拥有独立坐标系与注释体系，因此单独列为一条。[doi:10.1093/hr/uhad061](https://doi.org/10.1093/hr/uhad061) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs061)

  <img src="docs/figures/catalog/12_pn_t2t_overview.jpg" width="360" alt="PN_T2T reference：PN40024 无缺口 PN_T2T 组装与 12X.v0 的比较概览（Figure 1）">

  <sub>**PN_T2T reference**：PN40024 无缺口 PN_T2T 组装与 12X.v0 的比较概览（Figure 1）。数据：PN40024（葡萄数据）。来源：Shi et al. 2023, Horticulture Research, Figure 1（[doi:10.1093/hr/uhad061](https://doi.org/10.1093/hr/uhad061)），CC BY。</sub>
- **Pierre et al. data deposit** (资源)。公开发布 16 个栽培品种的单倍型组装、基因注释、TE 注释与泛基因组图谱。本目录仅取用其中的单倍型组装与图谱；基因注释归属两个注释仓库，TE 注释与 TE 文库归属 TE-Lib，本条目不作为本仓库的结构注释或 TE 建库方法。[doi:10.57745/ckd4h5](https://doi.org/10.57745/ckd4h5) · [link](https://doi.org/10.57745/ckd4h5) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs062)
- **Muscadinia rotundifolia Trayshed diploid assembly** (资源)。分相的圆叶葡萄 Trayshed 二倍体组装，揭示了 chr7/chr20 融合结构及抗病 R 基因扩增，是葡萄科超级泛基因组的重要外群，建图时须妥善处理核型差异。[doi:10.1093/g3journal/jkab033](https://doi.org/10.1093/g3journal/jkab033) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs063)
- **Muscadine Carlos assembly + pan-genome** (资源)。圆叶葡萄 Carlos 染色体水平组装及 4 个基因组的共线性泛基因组，揭示了 *vinifera* 中缺失的皮尔斯病抗性基因。[doi:10.1186/s12864-023-09514-y](https://doi.org/10.1186/s12864-023-09514-y) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC10357881/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs064)

  <img src="docs/figures/catalog/12_muscadine_carlos_collinearity.jpg" width="360" alt="Muscadine Carlos assembly + pan-genome：圆叶葡萄 Carlos、Trayshed 与 Noble 组装间的共线性及 rDNA/NOR 位置（Fig. 1）">

  <sub>**Muscadine Carlos assembly + pan-genome**：圆叶葡萄 Carlos、Trayshed 与 Noble 组装间的共线性及 rDNA/NOR 位置（Fig. 1）。数据：圆叶葡萄（葡萄数据）。来源：Huff et al. 2023, BMC Genomics, Fig. 1（[doi:10.1186/s12864-023-09514-y](https://doi.org/10.1186/s12864-023-09514-y)），CC BY。</sub>
- **Wild side of grape genomics (review)** (分析)。系统梳理 45 个野生葡萄基因组与泛基因组学进展，相当于现有野生葡萄属组装资源的索引地图。[doi:10.1016/j.tig.2024.04.014](https://doi.org/10.1016/j.tig.2024.04.014) · [link](https://doi.org/10.1016/j.tig.2024.04.014) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs065)
- **Grape family phylogenomics** (分析)。葡萄科染色体水平基因组与系统基因组学研究，涵盖结构变异对染色质 A/B 区室的影响，为葡萄属图谱提供科级外群及 SV 三维基因组视角。[doi:10.1038/s41477-026-02442-1](https://doi.org/10.1038/s41477-026-02442-1) · [link](https://www.nature.com/articles/s41477-026-02442-1) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs066)
- **Diploid phasing from draft (Minio et al.)** (工具)。从草图组装重建二倍体分相染色体的流程（HaploSync），适合将早期葡萄组装升级为分相单倍型。[doi:10.1093/g3journal/jkac143](https://doi.org/10.1093/g3journal/jkac143) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs067)
- **Grapevine sex determination** (分析)。解析葡萄属单倍型分辨的性别决定区域，这一已知富含结构变异的经典位点适合作为验证图谱表征能力的基准案例。[doi:10.1038/s41467-020-16700-z](https://doi.org/10.1038/s41467-020-16700-z) · [link](https://www.nature.com/articles/s41467-020-16700-z) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs068)

  <img src="docs/figures/catalog/12_grape_sex_sdr.jpg" width="360" alt="Grapevine sex determination：葡萄性别决定区雄、雌、两性单倍型对赤霞珠 chr2 的全序列比对（Fig. 2）">

  <sub>**Grapevine sex determination**：葡萄性别决定区雄、雌、两性单倍型对赤霞珠 chr2 的全序列比对（Fig. 2）。数据：葡萄（葡萄数据）。来源：Massonnet et al. 2020, Nature Communications, Fig. 2（[doi:10.1038/s41467-020-16700-z](https://doi.org/10.1038/s41467-020-16700-z)），CC BY。</sub>
- **VitExpress + haplotype-resolved assembly** (资源)。发布单倍型分辨的葡萄基因组组装并配套开放表达查询平台，便于快速检索落入图谱 SV 区域内基因的表达谱。[doi:10.1073/pnas.2403750121](https://doi.org/10.1073/pnas.2403750121) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC11161759/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs069)
- **Munage haplotype-resolved assemblies** (资源)。新疆古老栽培品种木纳格的单倍型分辨基因组，为葡萄泛基因组图谱补充中亚来源的遗传多样性。[doi:10.1093/hr/uhaf274](https://doi.org/10.1093/hr/uhaf274) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs070)

  <img src="docs/figures/catalog/12_munage_sweed.jpg" width="360" alt="Munage haplotype-resolved assemblies：木纳格葡萄的 SweeD 选择扫描与 PBS（Figure 4）">

  <sub>**Munage haplotype-resolved assemblies**：木纳格葡萄的 SweeD 选择扫描与 PBS（Figure 4）。数据：木纳格葡萄（葡萄数据）。来源：Zhong et al. 2025, Horticulture Research, Figure 4（[doi:10.1093/hr/uhaf274](https://doi.org/10.1093/hr/uhaf274)），CC BY。</sub>
- **PN40024.v4 reference** (资源)。早于 T2T v5 的改进版 PN40024 参考组装与注释（v4）；由于大量历史公开葡萄数据集仍沿用 v4 坐标，在向 PN_T2T 转换坐标时仍需参照该版本。[doi:10.1093/g3journal/jkad067](https://doi.org/10.1093/g3journal/jkad067)
- **Cabernet Sauvignon FALCON-Unzip** (资源)。采用 FALCON-Unzip 构建的赤霞珠分相二倍体组装，是早期代表性的分相葡萄品种基因组，直观呈现了单个无性系内部的两套单倍型差异。[doi:10.1038/nmeth.4035](https://doi.org/10.1038/nmeth.4035)
- **472 Vitis accessions resequencing** (分析)。对 472 份葡萄属材料开展重测序以解析遗传多样性与种群历史，构成了可在葡萄图谱上直接分型的大型短读长群体面板。[doi:10.1038/s41467-019-09135-8](https://doi.org/10.1038/s41467-019-09135-8)
- **VIVC (Vitis International Variety Catalogue)** (资源)。国际葡萄品种目录数据库，汇集品种名称、同物异名、系谱及 SSR 指纹信息；在将品种纳入图谱前应据此核查身份与系谱记录。[link](https://www.vivc.de/)
- **Chardonnay clonal population sequencing** (分析)。对多个霞多丽无性系测序并比对至新参考组装，系统解析体细胞变异与祖先近交特征，为设计克隆层面重测序面板提供了样板。[doi:10.1371/journal.pgen.1007807](https://doi.org/10.1371/journal.pgen.1007807)
- **Pinot blanc and gris as somatic mutants** (分析)。证实白比诺与灰比诺均由黑比诺经独立体细胞突变演化而来，是浆果色泽受体细胞结构变异调控的经典实证。[doi:10.1093/jxb/ers290](https://doi.org/10.1093/jxb/ers290)
- **Cabernet Sauvignon haplotype-resolved T2T** (分析)。赤霞珠的单倍型分辨无缺口 T2T 组装，为泛基因组图谱构建新增两条完整单倍型。[doi:10.1038/s41597-026-06910-3](https://doi.org/10.1038/s41597-026-06910-3)
- **Börner rootstock (V. riparia × V. cinerea) assembly** (分析)。抗病砧木 Börner 的部分分相基因组组装，为种间泛基因组图谱提供了重要砧木单倍型。[doi:10.3389/fpls.2020.00156](https://doi.org/10.3389/fpls.2020.00156)
- **204 V. vinifera genomes (European wine grapes)** (分析)。对 204 份欧洲酿酒葡萄重测序并追溯其演化起源，提供了可直接用于图谱基因分型的公开群体面板。[doi:10.1038/s41467-021-27487-y](https://doi.org/10.1038/s41467-021-27487-y)
- **Evolutionary genomics of grape domestication** (分析)。系统刻画栽培与野生葡萄的驯化瓶颈、有害变异负荷与选择格局，为基于图谱的选择扫描提供对照基线。[doi:10.1073/pnas.1709257114](https://doi.org/10.1073/pnas.1709257114)
- **Palaeogenomics of French grapevine** (分析)。将古代葡萄种子与现代品种对照分型，发现其中一粒与 Savagnin Blanc 匹配，证实该品种已延续无性繁殖数百年，为在葡萄泛基因组图谱中引入古 DNA 方法奠定了先例。[doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)
- **Cultivated grape diversity with 10K SNPs** (分析)。依托 10K SNP 芯片对大批栽培葡萄品种分型，厘清同物异名、亲本关系与群体结构，为开展图谱 GWAS 前提供可靠的身份与系谱参照。[doi:10.1371/journal.pone.0192540](https://doi.org/10.1371/journal.pone.0192540)

<a id="section-13"></a>
## 13. 工作流与流程

本节收录端到端的泛基因组图谱构建工作流与多样本自动化分析流程，包括 nf-core/pangenome、Pan1c 以及 Minigraph-Cactus 提供的 cactus-pangenome 工作流。

![nf-core/pangenome 工作流：从输入序列、PGGB 建图，到社区检测、变异检出和下游分析。](figures/verified_20261224/TL05_heumos2024_fig1_nfcore_pangenome_workflow.jpg)

*nf-core/pangenome 工作流：从输入序列、PGGB 建图，到社区检测、变异检出和下游分析。* Heumos S, Heuer ML, Hanssen F et al. (2024). Cluster-efficient pangenome graph construction with nf-core/pangenome. Bioinformatics 40, Figure 1. [doi:10.1093/bioinformatics/btae609](https://doi.org/10.1093/bioinformatics/btae609) (PMC11568064)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原样转载，未改动。

**需要**：输入要求与图谱构建步骤一致；若工作流同时涵盖下游变异检测，还须补充群体测序读段（参见第 2 节与第 5 节）。[按情景看数据需求](#data-needs)

**分组：**
- *图谱流程*（可替代）：nf-core/pangenome、Pan1c、HPRC release 2 graph workflow。nf-core/pangenome 负责编排运行 PGGB；Minigraph-Cactus（第 2 节）则可通过 cactus-pangenome 单条命令执行；二者分别对应本仓库的脚本 04 与脚本 12。
- *工作流引擎*（互补）：Snakemake、Nextflow、nf-core framework、Galaxy、Bioconda。建议依托 Bioconda 与容器环境严格锁定各项工具版本。

- **nf-core/pangenome** (工具)。用于在计算集群上高效编排运行 PGGB 工具链的 Nextflow 工作流，可直接替代或封装脚本 04–06 的执行逻辑。[doi:10.1093/bioinformatics/btae609](https://doi.org/10.1093/bioinformatics/btae609) · [link](https://github.com/nf-core/pangenome) · [详情](docs/PANGENOME_CATALOG.md#L301)
- **Pan1c** (工具)。面向染色体水平 PGGB 与 MC 图谱构建的 Snakemake 流程，内置质控指标与汇总报告。[preprint] 由植物研究团队开发，与按染色体并行构建葡萄图谱的架构高度契合。[doi:10.64898/2026.04.17.719212](https://doi.org/10.64898/2026.04.17.719212) · [link](https://forge.inrae.fr/genotoul-bioinfo/Pan1c/pan1c) · [详情](docs/PANGENOME_CATALOG.md#L302)
- **HPRC release 2 graph workflow** (工具)。HPRC 第 2 版公开建图方案，涵盖 wfmash 全比对、隐式图谱与变异导出，可作为面向持续扩容葡萄群体面板的大规模工程模板。其第 1 版草图泛基因组（doi:10.1038/s41586-023-05896-x）奠定了泛基因组图谱构建与基准评测的基本规范。[link](https://github.com/pangenome/HPRCv2) · [详情](docs/PANGENOME_CATALOG.md#L304)
- **Snakemake** (工具)。基于 Python 的流程管理系统，适合将本仓库的编号脚本封装为可复现的自动化分析流程。[doi:10.12688/f1000research.29032.2](https://doi.org/10.12688/f1000research.29032.2) · [link](https://github.com/snakemake/snakemake)
- **Nextflow** (工具)。面向高性能计算集群（HPC）与云平台的数据流驱动工作流引擎，用于在集群环境调度 nf-core/pangenome 等建图流程。[doi:10.1038/nbt.3820](https://doi.org/10.1038/nbt.3820) · [link](https://github.com/nextflow-io/nextflow)
- **nf-core framework** (资源)。Nextflow 工作流的社区工程规范与脚手架工具，若计划将葡萄分析流程迁移至 Nextflow，可直接沿用其标准模板。[doi:10.1038/s41587-020-0439-x](https://doi.org/10.1038/s41587-020-0439-x) · [link](https://github.com/nf-core/tools)
- **Bioconda** (资源)。收录数千款生物信息学软件的 Conda 分发频道，用于固定葡萄泛基因组流程中各项图谱工具的精确版本。[doi:10.1038/s41592-018-0046-7](https://doi.org/10.1038/s41592-018-0046-7) · [link](https://github.com/bioconda/bioconda-recipes)
- **Galaxy** (资源)。支持可复现分析的网页端生物信息平台，内置 vg 与 PGGB 等模块，便于不熟悉命令行的合作者复现葡萄建图步骤。[doi:10.1093/nar/gkac247](https://doi.org/10.1093/nar/gkac247) · [link](https://github.com/galaxyproject/galaxy)

<a id="section-14"></a>
## 14. 尚未在葡萄属上验证的设想

本节收录尚未在葡萄属中实证检验的前沿分析设想与基因组语言模型，包括 COSIGT on ancient grape seeds、Berry-colour locus graph (VvMybA1) 与 PlantCaduceus。

**需要**：视具体设想而定：例如古 DNA 或标本馆样本读段（COSIGT 在复杂位点需要 1–2× 深度，尚未在葡萄属中尝试）、同一品种多个无性系的两套单倍型组装，或果皮颜色等已知主效位点的表型记录。[按情景看数据需求](#data-needs)

**分组：**
- *已知位点图谱检验*（互补）：Berry-colour locus graph (VvMybA1)、Seedlessness locus graph (VviAGL11)、Muscat flavour locus graph (VvDXS)、Downy mildew Rpv3 haplotypes on the graph。任何新建葡萄图谱的首要基准检验：图谱路径能否准确区分决定已知农艺表型的等位基因。
- *克隆层面的问题*（互补）：Clone-level pangenome、Somatic variant calling across clones、Diploid genomes inferred on the graph。直指葡萄育种与种质的特有难题：单一品种下无性系众多，但针对无性系的专用高质量组装依然稀缺。
- *古代与降解 DNA*（互补）：COSIGT on ancient grape seeds、Graph mapping for degraded DNA。需配合第 12 节收录的古代葡萄样本数据。
- *DNA 语言模型*（可替代）：Pangenome foundation models、DeepGene、PlantCaduceus、AgroNT、GPN、Evo 2。用于探索图谱等位基因的变异效应预测打分，目前均尚未在葡萄属上开展验证。
- *图谱的其他用途*（互补）：Graph-node GWAS + eQTL fusion、Implicit-graph locus atlas、Personalized-graph scaffolding、Pan-proteome with predicted structures (barley abstract)、Variant-aware CRISPR off-target search (CRISPRme)、Tandem-repeat genotyping (TRGT)。属于探索性前沿方向，建议围绕明确的葡萄生物学问题择一推进。

- **COSIGT on ancient grape seeds** (设想)。在复杂结构变异位点上对考古出土的古代葡萄种子开展低覆盖度图谱基因分型，从而直接测定关键 SV 等位基因的驯化起源时间。[待确认: 未在葡萄属上尝试] [doi:10.1186/s13059-026-04242-4](https://doi.org/10.1186/s13059-026-04242-4) · [详情](docs/PANGENOME_CATALOG.md#L316)
- **Berry-colour locus graph (VvMybA1)** (设想)。围绕已知结构变异位点构建局部图谱（借助 impg 或 PGGB），例如控制浆果色泽的 *VvMybA1* 位点上的 *Gret1* 反转录转座子插入，从而在表型清晰的经典葡萄 SV 上校验图谱基因分型精度。[doi:10.1126/science.1095011](https://doi.org/10.1126/science.1095011) · [详情](docs/PANGENOME_CATALOG.md#L317)
- **Pangenome foundation models** (设想)。基于番茄泛基因组图谱节点训练的图谱条件化 DNA 语言模型（TomatoPGFM）。[preprint] 有望迁移用于评估葡萄 SV 的功能效应，目前尚未在葡萄属上测试。[doi:10.64898/2026.08.31.748176](https://doi.org/10.64898/2026.08.31.748176) · [详情](docs/PANGENOME_CATALOG.md#L318)
- **DeepGene** (工具)。引入泛基因组图谱表征的 Transformer 基因组基础模型，为在葡萄中探索图谱感知序列建模提供了参考路径。[doi:10.1109/tcbbio.2025.3614354](https://doi.org/10.1109/tcbbio.2025.3614354) · [详情](docs/PANGENOME_CATALOG.md#L319)
- **PlantCaduceus** (工具)。面向变异效应预测的跨物种植物 DNA 语言模型，可用于对葡萄图谱 GWAS 检出的 SV 与 SNP 候选位点进行优先级排序，但尚未在葡萄属上测试。[doi:10.1073/pnas.2421738122](https://doi.org/10.1073/pnas.2421738122) · [link](https://github.com/plantcad/plantcad) · [详情](docs/PANGENOME_CATALOG.md#L320)
- **AgroNT** (工具)。基于多种可食用植物基因组训练的 DNA 基础语言模型，潜在可用于评估葡萄变异的功能效应，目前尚未在葡萄属上验证。[doi:10.1038/s42003-024-06465-2](https://doi.org/10.1038/s42003-024-06465-2) · [link](https://github.com/instadeepai/nucleotide-transformer) · [详情](docs/PANGENOME_CATALOG.md#L321)
- **Graph-node GWAS + eQTL fusion** (设想)。在同一张泛基因组图谱上同步开展节点水平 GWAS 与 SV-eQTL 分析，将 Grapepan 的表型关联框架与超级泛基因组的表达定位策略结合，直接联通性状、结构变异与基因表达。[doi:10.1016/j.xplc.2026.101835](https://doi.org/10.1016/j.xplc.2026.101835) · [详情](docs/PANGENOME_CATALOG.md#L322)
- **Clone-level pangenome** (设想)。将同一栽培品种下若干无性系的两套单倍型同时纳入泛基因组图谱，以系统检出体细胞 SV；鉴于葡萄长期无性繁殖，体细胞 SV 往往直接影响克隆间的农艺性状分化。[doi:10.1186/s12864-019-6211-2](https://doi.org/10.1186/s12864-019-6211-2) · [详情](docs/PANGENOME_CATALOG.md#L323)
- **Implicit-graph locus atlas** (设想)。预先计算全部 NLR 与萜烯合酶基因簇的 impg 坐标投射，实现以候选位点为中心的按需浏览，免去反复重建全基因组图谱的开销。[link](https://github.com/pangenome/impg) · [详情](docs/PANGENOME_CATALOG.md#L324)
- **Personalized-graph scaffolding** (设想)。从泛基因组图谱中抽样合成个体化单倍型骨架，为新建葡萄组装完成染色体挂载，从而为育种品系节省 Hi-C 测序成本。[待确认] [doi:10.64898/2026.03.17.712436](https://doi.org/10.64898/2026.03.17.712436) · [详情](docs/PANGENOME_CATALOG.md#L325)
- **GPN** (工具)。面向无监督变异效应预测的 DNA 语言模型（最初基于拟南芥及十字花目基因组训练），或可用于对葡萄非编码区的图谱 SNP 与 indel 候选位点排序，尚未在葡萄属上测试。[doi:10.1073/pnas.2311219120](https://doi.org/10.1073/pnas.2311219120) · [link](https://github.com/songlab-cal/gpn) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs071)
- **Evo 2** (工具)。跨生命域的基因组尺度 DNA 语言模型。（年份为仓库创建年；未核对该论文）[待确认: 未核对论文 DOI] 可用于探索性的变异效应打分，尚未在葡萄属上验证 [待确认]。[link](https://github.com/ArcInstitute/evo2) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs072)
- **Pan-proteome with predicted structures (barley abstract)** (设想)。会议摘要报道了 76 个大麦基因型中的 856,971 种蛋白形式，并依据预测结构聚类。[会议摘要，非同行评审] 该思路可启发葡萄泛蛋白质组层的探索。“Predicted-structure clustering” 指按预测蛋白质三维结构进行聚类，而非基因结构注释；本条目仅源自会议摘要，未经同行评审。[link](https://ipk-bit.github.io/ib2026-abstract-book/abstracts/full-talks/144/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs073)
- **Variant-aware CRISPR off-target search (CRISPRme)** (设想)。在评估 CRISPR 脱靶风险时显式纳入群体变异与单倍型背景。设想将其应用于葡萄图谱单倍型，在全部品种背景而非仅限于 PN40024 上核查编辑向导的脱靶位点；原工具针对人类数据设计。[doi:10.1038/s41588-022-01257-y](https://doi.org/10.1038/s41588-022-01257-y) · [link](https://github.com/pinellolab/CRISPRme)
- **Graph mapping for degraded DNA** (设想)。将古 DNA 读段直接比对至变异图谱，以降低线性参考偏倚并改善 indel 检出效果。设想将考古或标本馆葡萄样本比对至葡萄泛基因组图谱，与针对古代种子的 COSIGT 策略形成互补。[doi:10.1186/s13059-020-02160-7](https://doi.org/10.1186/s13059-020-02160-7) · [link](https://github.com/vgteam/vg)
- **Tandem-repeat genotyping (TRGT)** (设想)。依托 HiFi 长读长对串联重复区域进行基因分型与可视化，设想用于精确比较同一品种不同葡萄克隆间的串联重复长度变化。[doi:10.1038/s41587-023-02057-3](https://doi.org/10.1038/s41587-023-02057-3) · [link](https://github.com/PacificBiosciences/trgt)
- **Seedlessness locus graph (VviAGL11)** (设想)。检验泛基因组图谱能否准确区分 *VviAGL11* 无核等位基因；该位点的错义突变是葡萄无核性状的主要遗传基础。[doi:10.1104/pp.18.00259](https://doi.org/10.1104/pp.18.00259)
- **Muscat flavour locus graph (VvDXS)** (设想)。检验泛基因组图谱能否在多品种群体中可靠分型决定玫瑰香（麝香）风味的 *VvDXS* K284N 等位基因。[doi:10.1093/jxb/err231](https://doi.org/10.1093/jxb/err231)
- **Downy mildew Rpv3 haplotypes on the graph** (设想)。将霜霉病抗性位点 *Rpv3* 的单倍型及其连锁 KASP 标记映射至图谱路径，评估育种标记在不同遗传背景间的通用性。[doi:10.1007/s10681-021-02952-3](https://doi.org/10.1007/s10681-021-02952-3)
- **Diploid genomes inferred on the graph** (设想)。基于泛基因组图谱由短读长直接推断新样本的两条单倍型，为不便逐一从头组装的葡萄无性系重构接近组装水准的二倍体序列。[preprint] [doi:10.1101/2025.11.26.690754](https://doi.org/10.1101/2025.11.26.690754)
- **Somatic variant calling across clones** (设想)。以同一品种的共享图谱为参照，检出各无性系特有的体细胞变异；DeepSomatic 等工具具备应用潜力，但尚缺乏在葡萄数据上的基准评估。[preprint] [doi:10.1101/2024.08.16.608331](https://doi.org/10.1101/2024.08.16.608331) · [link](https://github.com/google/deepsomatic)

<a id="section-15"></a>
## 15. 其他植物泛基因组研究与综述

本节收录代表性植物物种的泛基因组实证研究与方法学综述，包括 Rice super pan-genome、Maize 26 genomes (NAM) 与 Pangenome graphs review。

**需要**：非葡萄属数据方案，仅作为跨物种方法学与实验设计的先例参照。[按情景看数据需求](#data-needs)

**分组：**
- *综述*（互补）：Pangenome graphs review、Plant T2T methods review、What are we learning from plant pangenomes?、From structural pangenomes to functional panomics、Pangenomes for large/complex plant genomes、Complexity welcome (review)、Graph pangenomes in polyploid crops (review)。适合作为核心背景文献系统阅读。
- *无性繁殖与多年生果树*（互补）：Apple haplotype-resolved genomes (rootstock dwarfing)、Potato wild/cultivated genomes、Citrus pangenome (citric acid gene)。与葡萄在生物学特征和研究设计上最为接近，均具有高杂合度、无性繁殖或关注果实品质性状的特点；番茄遗传力图谱研究已收录于第 10 节。
- *作物图谱研究*（互补）：Rice super pan-genome、Rice pangenome reference (wild + cultivated)、Barley pangenome、Maize 26 genomes (NAM)、Soybean pan-genome、Wheat multiple genomes、Cucumber graph pan-genome、Eggplant graph pangenomes + pan-phenome、Sorghum pan-genome、Setaria graph pan-genome、Pea pan-genome、Pearl millet pangenome (heat tolerance)、Sunflower haplotype blocks、Arabidopsis 69 accessions。均具方法借鉴价值，阅读时宜重点留意各研究对杂合单倍型的处理策略。

- **Pangenome graphs review** (分析)。系统综述泛基因组图谱的数据模型、算法与工具生态，构成本文档的核心理论背景。[doi:10.1146/annurev-genom-120219-080406](https://doi.org/10.1146/annurev-genom-120219-080406) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs074)
- **Plant T2T methods review** (分析)。全面梳理植物端粒到端粒（T2T）组装技术与泛基因组应用进展，可作为葡萄属 T2T 图谱输入组装的质量标准参照。[doi:10.1038/s41588-024-01830-7](https://doi.org/10.1038/s41588-024-01830-7) · [link](https://www.nature.com/articles/s41588-024-01830-7) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs075)
- **Potato wild/cultivated genomes** (分析)。基于 44 个二倍体马铃薯基因组剖析无性繁殖作物中的结构变异与有害突变负荷，是与葡萄高度可比的无性繁殖高杂合作物对照。[doi:10.1038/s41586-022-04822-x](https://doi.org/10.1038/s41586-022-04822-x) · [link](https://www.nature.com/articles/s41586-022-04822-x) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs076)
- **Rice super pan-genome** (分析)。整合序列图谱的水稻超级泛基因组研究，示范了基于图谱开展群体 SV 基因分型的完整框架。[doi:10.1038/s41422-022-00685-z](https://doi.org/10.1038/s41422-022-00685-z) · [link](https://www.nature.com/articles/s41422-022-00685-z) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs077)
- **Barley pangenome** (分析)。基于 76 个大麦基因组刻画驯化历程中的结构变异，示范了按染色体拆分运行 minigraph 处理大型植物基因组的工程策略。[doi:10.1038/s41586-024-08187-1](https://doi.org/10.1038/s41586-024-08187-1) · [link](https://www.nature.com/articles/s41586-024-08187-1) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs078)
- **Arabidopsis 69 accessions** (分析)。涵盖物种代表性的 69 份拟南芥材料泛基因组，聚焦基因组结构保守性，示范了植物核心与非必需区间的划分方法。[doi:10.1038/s41588-024-01715-9](https://doi.org/10.1038/s41588-024-01715-9) · [link](https://www.nature.com/articles/s41588-024-01715-9) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs079)
- **Cucumber graph pan-genome** (分析)。解析农艺性状关联结构变异的黄瓜图谱泛基因组，为果实作物开展图谱 SV 与性状关联研究提供参考设计。[doi:10.1038/s41467-022-28362-0](https://doi.org/10.1038/s41467-022-28362-0) · [link](https://www.nature.com/articles/s41467-022-28362-0) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs080)
- **Maize 26 genomes (NAM)** (分析)。玉米 NAM 奠基系 26 个高质量基因组与泛基因分析，是泛基因分类体系及 PAV 研究的经典设计范本。[doi:10.1126/science.abg5289](https://doi.org/10.1126/science.abg5289) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs081)
- **Soybean pan-genome** (分析)。早期代表性的作物图谱泛基因组研究，示范了基于图形参考的大豆变异整合路径。[doi:10.1016/j.cell.2020.05.023](https://doi.org/10.1016/j.cell.2020.05.023) · [link](https://doi.org/10.1016/j.cell.2020.05.023) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs082)
- **Wheat multiple genomes** (分析)。基于 10 个以上小麦染色体水平基因组系统追踪外源基因渗入，为依托多组装定位渗入片段提供了范例。[doi:10.1038/s41586-020-2961-x](https://doi.org/10.1038/s41586-020-2961-x) · [link](https://www.nature.com/articles/s41586-020-2961-x) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs083)
- **Pearl millet pangenome (heat tolerance)** (分析)。鉴定与耐热性密切相关的泛基因组结构变异，为葡萄耐热与耐旱等非生物胁迫的 SV 解析提供了研究参照。[doi:10.1038/s41588-023-01302-4](https://doi.org/10.1038/s41588-023-01302-4) · [link](https://www.nature.com/articles/s41588-023-01302-4) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs084)
- **Apple haplotype-resolved genomes (rootstock dwarfing)** (分析)。利用近无缺口的单倍型分辨苹果基因组精细定位砧木诱导矮化位点；苹果与葡萄同属木本嫁接多年生果树，是葡萄属砧木泛基因组研究的直接模板。[doi:10.1038/s41588-024-01657-2](https://doi.org/10.1038/s41588-024-01657-2) · [link](https://www.nature.com/articles/s41588-024-01657-2) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs085)
- **Eggplant graph pangenomes + pan-phenome** (分析)。基于 40 套组装构建两张图谱泛基因组并整合 368 份材料的泛表型组，证实序列增长曲线保持开放而蛋白家族曲线趋于封闭；葡萄属泛基因组报告同样需要严格区分这两层尺度。[doi:10.1038/s41467-025-64866-1](https://doi.org/10.1038/s41467-025-64866-1) · [link](https://www.nature.com/articles/s41467-025-64866-1) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs086)
- **What are we learning from plant pangenomes?** (分析)。发表于《Annual Review of Plant Biology》的植物泛基因组核心发现综述，适合作为跨物种规律总结的背景读物。[doi:10.1146/annurev-arplant-090823-015358](https://doi.org/10.1146/annurev-arplant-090823-015358) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs087)
- **From structural pangenomes to functional panomics** (分析)。近期综述系统讨论图谱坐标、panNLRome、泛转录组与泛表观组，其中图谱坐标、panNLRome、转录组与表观组部分与本目录高度相关，但功能注释本身仍归属 gene-function-annotation；该综述覆盖范围宽于本目录。[doi:10.1093/molbev/msag087](https://doi.org/10.1093/molbev/msag087) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs088)
- **Pangenomes for large/complex plant genomes** (分析)。综述大型复杂植物基因组的图谱构建策略与存储表示格式，可为葡萄属泛基因组公开资源选定发布格式提供依据。[doi:10.1016/j.jare.2025.01.052](https://doi.org/10.1016/j.jare.2025.01.052) · [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC12684929/) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs089)
- **Complexity welcome (review)** (分析)。评述图谱泛基因组在植物群体基因组学中的应用前景，为葡萄属基于图谱的群体遗传学研究提供了清晰的概念框架。[doi:10.1017/qpb.2025.10028](https://doi.org/10.1017/qpb.2025.10028) · [link](https://www.cambridge.org/core/journals/quantitative-plant-biology/article/complexity-welcome-pangenome-graphs-for-comprehensive-population-genomics/B2DD25F2FD0B4CB91D238DFD2257E7FA) · [详情](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md#vs090)
- **Sorghum pan-genome** (分析)。栽培与野生高粱泛基因组研究，揭示了基因 PAV 及驯化伴随的基因丢失，其野生与栽培对照设计可直接类比野生葡萄与欧亚种比较。[doi:10.1038/s41477-021-00925-x](https://doi.org/10.1038/s41477-021-00925-x)
- **Sunflower haplotype blocks** (分析)。揭示野生向日葵中大片抑制重组的单倍型区块（多由染色体倒位维持）如何驱动生态型分化，可借鉴用于检验野生葡萄环境适应中的倒位与单倍型块。[doi:10.1038/s41586-020-2467-6](https://doi.org/10.1038/s41586-020-2467-6)
- **Setaria graph pan-genome** (分析)。谷子及其野生近缘种的图谱泛基因组与 SV-性状关联研究，其图谱构建接续 GWAS 的实验架构与本仓库的葡萄研究计划十分接近。[doi:10.1038/s41588-023-01423-w](https://doi.org/10.1038/s41588-023-01423-w)
- **Pea pan-genome** (分析)。升级豌豆参考基因组并构建泛基因组，整合 PAV 与群体演化分析，呈现了类似 PN40024 从 v4 升级至 T2T 再衔接泛基因组的典型路径。[doi:10.1038/s41588-022-01172-2](https://doi.org/10.1038/s41588-022-01172-2)
- **Rice pangenome reference (wild + cultivated)** (分析)。整合野生稻与栽培稻构建的公共泛基因组参考资源，示范了纳入野生近缘种的作物图形参考发布范式。[doi:10.1038/s41586-025-08883-6](https://doi.org/10.1038/s41586-025-08883-6) · [详情](docs/PANGENOME_CATALOG.md#L306)
- **Graph pangenomes in polyploid crops (review)** (分析)。评述从甘蔗到其他作物的复杂多倍体图谱泛基因组策略，对多倍体材料或种间杂交葡萄砧木的建图具有直接参考意义。[doi:10.1016/j.xplc.2026.101852](https://doi.org/10.1016/j.xplc.2026.101852) · [详情](docs/PANGENOME_CATALOG.md#L291)
- **Citrus pangenome (citric acid gene)** (分析)。柑橘亚科泛基因组锁定了调控果实酸度的关键基因；柑橘与葡萄同为无性繁殖多年生果树，在研究设计上高度相通。[doi:10.1038/s41588-023-01516-6](https://doi.org/10.1038/s41588-023-01516-6)

<a id="data-needs"></a>
## 数据需求：泛基因组还需要搭配什么数据

下文按分析情景逐项列出**最低数据**（缺少则无法启动分析）、**建议数据**（严格限于有明确文献出处的葡萄属或近缘植物设计）、**对应目录章节与工具**，以及**常见易错点**。文中「图谱」均指由单倍型组装构建的葡萄属泛基因组变异图（本仓库范围）。本仓库不涵盖的上游与配套任务分别归属三个兄弟仓库：转座元件（TE）库构建见 [TE-Lib](https://github.com/Xuzhen-Li/TE-Lib)，基因结构模型构建见 [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation)，基因命名、GO/KEGG 与蛋白结构域注释见 [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation)。

前文各节开头均附有一行「需要：」提示。各情景的展开说明（最低数据、建议数据、对应工具与易错点）以及仍标记 [待确认] 的细项，详见 [`docs/CATALOG.md`](docs/CATALOG.md#data-needs-zh)。下表中提及的「扩充」均指 2026-11-13 新补入本页的条目。

### 总表

| 情景 | 最低输入 | 建议补充（仅在有出处时写） | 目录章节 |
|---|---|---|---|
| 1. 只建图谱 | 分相单倍型组装，按染色体命名（PanSN）。对已经分相的单倍型，不要把 purge_dups 当作必需输入 | HiFi 单倍型；要做 T2T 再加超长 ONT；要把 contig 排到染色体上时再加 Hi-C 或遗传/光学图（第 1 节工具）。本仓库 PGGB 起点 `-p 85 -s 10k` 来自北美葡萄属流程（Cochetel 等，2023，doi:10.1186/s13059-023-03133-2）。Grapepan v1.0 用了 18 条 T2T 单倍型加 11 条公开组装（doi:10.1038/s41588-024-01967-5）；超泛基因组用了 72 份分相材料（野生 25、栽培 47；doi:10.1038/s41588-025-02111-7）。 | 1、2、3、8、13 |
| 2. 群体分型 / SV-GWAS | 图谱 + 群体短读长或长读长 + 表型（做 GWAS 时） | Grapepan v1.0 在 29 条单倍型的图上对 466 份材料分型，并检测 29 个性状（doi:10.1038/s41588-024-01967-5）。另有 472 份葡萄属短读长群体（doi:10.1038/s41467-019-09135-8）。 | 5、10(b)、8；关联工具在第 10 节及其扩充 |
| 3. eQTL / 表达-PAV | 图谱（或图上的基因型）+ 同一基因型（且已用基因型核过身份）的 RNA-seq（同一品种的不同植株可以，见情景 3） | 超泛基因组把 72 条单倍型的图与 SV-eQTL、霜霉菌接种后的转录组结合（doi:10.1038/s41588-025-02111-7）。RNA-seq 样本量在目录摘要中未写 [待确认]。 | 10(a)、10(b)、5、7 |
| 4. 基因有无 / 拷贝数 | 图谱或单倍型 FASTA + gene-structure-annotation 里的基因模型（GFF3 / 蛋白） | 把一套注释投射或聚类到全部单倍型上；第 4a 节的序列 PAV 和第 7 节的基因 PAV 要分开。 | 7、6；读深 CNV 工具为第 7 节扩充 |
| 5. 祖先成分 / 渗入 | 图上或线性参考上的群体基因型 + 外类群 | 用野生葡萄属和圆叶葡萄属做外类群；做树序列或 ARG 时需要分相单倍型。超泛基因组用单倍型系统发育分析 25 份野生 + 47 份栽培材料（doi:10.1038/s41588-025-02111-7）。北美葡萄属是野生/砧木先例（doi:10.1186/s13059-023-03133-2）。 | 11、5、12 |
| 6. 驯化 / 选择扫描 | 含野生和栽培样本的群体基因型（先做基因型身份核对和按克隆去重）；极化需要祖先等位（尽量用多个外类群或概率极化） | Dong 等 2023 将 3,525 份材料放入驯化框架（doi:10.1126/science.add8655）。Zhou 等 2019 是葡萄 SV 与半合子的基础研究（doi:10.1038/s41477-019-0507-8）。 | 11、5、4、10 |
| 7. 体细胞 / 无性系变异 | 同一品种多个克隆的深度测序，或每份都有两套单倍型 | 见克隆分化（doi:10.1186/s12864-019-6211-2）和克隆基因组-甲基化组（doi:10.1186/s13059-026-04184-x）的设计。克隆水平泛基因组（把同一品种多个克隆的两套单倍型放进一张图）列为第 14 节的设想。此处不给具体测序深度 [待确认]。 | 4、5、11、14、10(a) |
| 8. 甲基化 / 表观 SV | 图谱 + ONT/PacBio 的天然 5mC，或亚硫酸氢盐测序读长 | 分相、单倍型水平的甲基化；葡萄 trio 是直接先例（doi:10.1186/s13059-025-03858-2）。GraffiTE v1.1 还在 TE 插入上加入了甲基化（预印本 10.64898/2026.11.06.764993）。 | 10(a)、4、1 |
| 9. 三维 / Hi-C | contig 组装 + Hi-C 读长（或遗传图 / 光学图）用来排染色体 | 建图前每套单倍型都有 Hi-C，或用 Hi-C 模式分相（hifiasm / GreenHill）。目录所列 Hi-C 工具用于挂载和分相。本目录没有在图上调用染色质互作的方法。 | 1（及第 1 节扩充）；检查可用第 9 节 |
| 10. 系谱 / 重组 | 亲本–子代或其他已知系谱的基因型 | 用 trio 做分相；用已发表遗传图核染色体顺序；用 VIVC 查同义名和官方系谱。tsinfer 需要分相数据（doi:10.1038/s41588-019-0483-y）。 | 5、11、8、1、12 |
| 11. TE 插入多态 | 图谱或组装 / 长读长 + TE-Lib 中整理好的 TE 库 | 每份材料有长读长或单倍型组装；GraffiTE 建 TE 插入图并分型（doi:10.1101/2023.09.11.557209）。果皮颜色（VvMybA1 上的 Gret1）是经典葡萄例子（doi:10.1126/science.1095011）。 | 4、5、14（位点设想）；TE 库本身不在本仓库 |
| 12. 古 DNA 比对 | 图谱 + 考古或标本馆材料的短、损伤读长 | COSIGT 可在 1–2× 深度下对复杂位点分型（doi:10.1186/s13059-026-04242-4）。把它用在古代葡萄种子上，尚未在葡萄属上试过。损伤 DNA 比对到变异图是拟扩充条目，引用的证据是人类古 DNA 研究（doi:10.1186/s13059-020-02160-7），不是葡萄结果。 | 5（COSIGT）、14 |
| 13. 育种 / 标记设计 | 育种或种质群体在图上的基因型 + 表型；已有标记时还要对应位点的单倍型 | Grapepan v1.0 报告 SV 增加了遗传力和 QTL（doi:10.1038/s41588-024-01967-5）。软件 PHGv2（[maize-genetics/phg_v2](https://github.com/maize-genetics/phg_v2)；须记录版本或 commit 和访问日期；2026-11-13 核对）和 GLIMPSE2 可把面板中*已有*位点填充到低深度样本（见易错点）。PHG 方法论文（Bradbury 等，2022，doi:10.1093/bioinformatics/btac410）描述的是 PHG v1，未查到独立的 v2 DOI。先用基因型核对身份；VIVC 只用于名称和系谱，不能代替核对。 | 5、10(b)、12、14 |

### 共通易错点

- **只分型图里已有的位点。** 在本仓库的默认流程中，Giraffe 配合 `vg call` 以及 PanGenie 仅对图谱中已经编码的变异位点执行基因分型，不会凭空新增等位基因（详见目录第 5 节与本仓库 README）。任何新发 SV 必须先经组装比对或长读长检测工具（第 4 节）发现，再整合入图。`vg augment` 虽能将具备读段支持的变异写回图谱以支持新变异发现，但不属于本仓库的默认流程。PanGenie 依赖短读长 k-mer，要求输入由组装导出、已完成定相并拆分气泡的 VCF（通常由 Minigraph-Cactus 配合 vcfbub 生成），无法直接读取 PGGB 的 GFA 文件；长读长样本则应使用 GraphAligner 或 minigraph，不宜使用 PanGenie。
- **参考偏倚。** 仅将群体测序数据比对至 PN40024（无论是 12X、v4 还是 PN_T2T）必然遗漏该参考缺失的等位基因，这正是转向图谱基因分型的初衷。但若建图纳入的单倍型集合覆盖面过窄，或参考锚定算法丢弃了高度分歧的重复序列，图谱本身仍会残留参考偏倚。因此本仓库坚持双图策略：以 PGGB 开展变异全面盘点，以 Minigraph-Cactus 或 minigraph 支撑群体比对；植物泛基因组文献已提示 MC 与 minigraph 可能漏掉 PGGB 保留的高分歧重复区（见 `docs/DUAL_GRAPH.md`）。
- **无性系重复和基因型身份。** 栽培葡萄品种经由无性繁殖延续，种质资源圃中普遍存在同物异名、标签误植以及同一品种的多份克隆材料。在开展 GWAS、群体结构分析或选择扫描之前，务必先直接依据基因型数据核对身份并去重（例如利用 KING 亲缘系数或 IBS 矩阵），每个无性系仅保留一份代表。VIVC 仅用于品种名录与系谱释义，无法替代基因型检出误标或重复测序样本。本文不硬性规定亲缘或 IBS 截断阈值，具体阈值应锁定于项目 LOCK 文件中。反之，若研究目标正是体细胞变异或无性系性状分化，则同一品种的多份克隆属于实验设计本身而非冗余误差，但仍须将体细胞 SV 与原有遗传杂合性严格区分（参见克隆甲基化组研究，doi:10.1186/s13059-026-04184-x）。
- **半合子。** 葡萄基因组中相当比例的结构变异处于半合子状态（Zhou 等，2019，doi:10.1038/s41477-019-0507-8）。简单的二倍体基因型编码或二元化的「有/无」标签往往容易掩盖真实的半合子剂量状态并引发误判。
- **不要把序列 PAV 当成基因 PAV。** 第 4a 节（panacus 等工具）量化的是基因组序列或滑动窗口层面的存在与缺失；第 7 节统计的则是基因存在/缺失与基因家族拷贝数，后者必须以明确的基因结构模型为前提。
- **填充不是 SV 的通用捷径。** 目录勘误对 GLIMPSE2 的适用边界表述非常明确：该工具仅将参考面板中已知的 SNP 与小 indel 填充至浅层测序样本，并不面向图谱结构变异（doi:10.1038/s41588-023-01438-3）。PHGv2（[maize-genetics/phg_v2](https://github.com/maize-genetics/phg_v2)；使用时须记录版本号或 commit 哈希与访问日期，2026-11-13 核对）同样仅限填充面板内已知单倍型；其方法论文（Bradbury 等，2022，*Bioinformatics* 38(15):3698–3702，doi:10.1093/bioinformatics/btac410）描述的是 PHG v1，尚未查到独立的 v2 论文 DOI。Beagle 5 与 SHAPEIT5（第 5 节扩充）仅接受双等位 VCF 位点；尽管可将图谱 SV 拆解为双等位位点并经 vcfbub / vcfwave 去除嵌套变异后写入 VCF，但该路径在葡萄数据上的填充准确度尚未经过系统验证。
- **核型和倍性。** 圆叶葡萄（2n = 40）的 7 号与 20 号染色体共同对应真葡萄亚属（2n = 38）的一条 7 号染色体；Cochetel 等（2021，doi:10.1093/g3journal/jkab033）将其解释为葡萄属谱系中的一次染色体融合事件，并将融合点精确定位于赤霞珠与 PN40024 的 7 号染色体上。开展跨亚属建图或共线性分析时，必须将圆叶葡萄的 chr7 与 chr20 一并映射至葡萄属 chr7，切忌按染色体编号机械一对一配对（葡萄属仅有 19 条染色体，不存在 20 号染色体）。此外，部分杂交砧木与种质材料并非标准二倍体；本目录中支持多倍体等位基因剂量估计的工具为 Varigraph（doi:10.1016/j.molp.2025.08.001），本仓库目前尚未建立独立、经核验的拷贝数或剂量分析流程（见 README 说明）。
- **合并公开群体。** 直接拼接不同批次独立测序的公开群体（例如将 472 份短读长重测序面板与 Grapepan 的 466 份分型材料合并）极易引入测序批次效应与变异检出偏差。稳妥做法是将全部样本统一重新比对并在同一图谱上联合分型，随后按来源批次分别核查缺失率与杂合率分布。
- **极化。** tsinfer、iHS 及位点频率谱选择扫描均要求明确祖先等位基因，仅完成单倍型定相并不足够。由于圆叶葡萄作为外类群演化分歧较远，读段比对率偏低且重复区出错率更高，建议优先结合多个外类群或采用概率极化方法，并如实报告未能极化的位点比例。
- **本稿不给通用测序深度。** 除 COSIGT 在复杂位点明确标注 1–2× 覆盖度外，本说明不对 Giraffe、PanGenie 或克隆体细胞变异检测给出通用的全基因组测序（WGS）深度建议，具体测序深度设计请以所选工具的原文献基准为准 [若以后要补引，仍标待核对]。

## 分析流程

本流程参考三组已发表同行研究的实践整理而成，详见 [`pipeline/00_overview.md`](pipeline/00_overview.md)、[`docs/ATTRIBUTION.md`](docs/ATTRIBUTION.md) 与 [`docs/DUAL_GRAPH.md`](docs/DUAL_GRAPH.md)。

标注工具选型与关键决策节点的工作流程图（2026-11-14）见 [`docs/CATALOG.md#workflow-2026-11-14-zh`](docs/CATALOG.md#workflow-2026-11-14-zh)。

第 1–2 组参考实践涵盖 cannabis、potato、NA *Vitis*、Shuhua VCF 与 *Oryza* SyRI，对应脚本 `01` 至 `10`。

第 3 组参考实践涵盖 maize、wheat 与 barley 的 minigraph 流程，以及双图架构（PGGB + MC）接续 Giraffe / PanGenie 的基因分型路径，对应脚本 `12` 至 `16`。

各脚本职责概览（文件名与功能定义均与现有 README 及 `pipeline/00_overview.md` 保持一致）：

- `00_overview.md`：流程工作顺序
- `01_rename_pansn.py`：PanSN 重命名（供 PGGB 识别路径）
- `02_purge_split.sh`：清理冗余并拆分单倍型
- `03_mash_divergence.sh`：计算 Mash 分歧度
- `04_pggb_per_chr.sh`：按染色体运行 PGGB
- `05_variants.sh`：从 PGGB 图谱提取变异
- `06_panacus_pav.sh`：运行 panacus 统计 PAV
- `07_vcf_classify.sh`：VCF 变异分类
- `08_vg_genotype_sketch.sh`：vg sketch（旧比对路径）
- `09_vcf_postprocess.sh`：VCF 后处理
- `10_syri_pan_sv_merge.py`：SyRI pan-SV 合并（比对校验）
- `11_pointers.md`：流程指针说明
- `12_minigraph_cactus.sh`：运行 Minigraph-Cactus（MC，可供 Giraffe 调用）
- `13_minigraph_per_chr.sh`：按染色体运行 minigraph（轻量骨架图）
- `14_giraffe_call.sh`：Giraffe 比对与变异分型
- `15_pangenie_genotype.sh`：PanGenie 基因分型
- `16_graph_qc.sh`：图谱质控（基因分型前的 odgi + panacus 核查）

流程参数模板位于 [`config/example.env`](config/example.env)；默认 PGGB 参数 `-p 85 -s 10k` 参照 NA *Vitis* 流程设定。

```bash
cp config/example.env config/local.env
set -a && source config/local.env && set +a
```

## 说明

- 本目录不包含任何样本原始数据、个体基因型文件或未发表的基因组组装。
- 等位基因剂量分析未单独设节：本仓库目前尚未收录经核验的拷贝数或剂量分析方法；Varigraph（第 5 节）具备多倍体等位基因剂量估计能力，当前在目录中归入基因分型工具条目。
- *Vitis* 超级泛基因组的 Zenodo 数据归档号（doi:10.5281/zenodo.13982444）直接引自原论文；Zenodo 服务器拒绝了脚本化的自动链接核验。
- 期刊插图仅在版权许可明确允许的前提下转载（包括 CC BY 开放获取论文，以及采用 OSI 开源许可或属公有领域的仓库图像），每幅图的图注及下方「图片来源」总表均如实列明原始出处与许可协议；其余受限期刊图片一概不作转载，目录文件仅保留文献引注。
- 以下几类工具须明确区分边界，不宜混为一谈。Helixer（以及仅用于生成基因模型时的 TOGA）归属 gene-structure-annotation，本目录未予收录。Liftoff 与 LiftOn 已收录于第 7 节（V090 及相关条目）并附有明确边界说明；本目录既不将其排除，也不将其完全划归注释仓库。NLR-Annotator 对应条目 V093，本质上属于结构层的基序位点识别工具（涵盖部分基因与假基因），本目录仅借用其位点列表统计各单倍型的存在/缺失与拷贝数，基因结构模型构建仍留在 gene-structure-annotation；它既不构建也不迁移基因模型，亦非仅属于注释仓库。

<a id="figure-credits"></a>
## 图片来源

图片文件在 `docs/figures/catalog/`，均为软件或研究的真实输出；标「非葡萄」的图用的是其他物种的数据，只用来展示软件输出的样子。

| # | 文件 | 软件或研究 | 数据 | 来源 | 许可 |
|---:|---|---|---|---|---|
| 1 | [`01_nextdenovo_human_assemblies.jpg`](docs/figures/catalog/01_nextdenovo_human_assemblies.jpg) | NextDenovo | 人类（非葡萄） | Hu et al. 2024, Genome Biology, Fig. 2 ([doi:10.1186/s13059-024-03252-4](https://doi.org/10.1186/s13059-024-03252-4)) | CC BY |
| 2 | [`02_minigraph_cactus_yeast_chrI_w1600.png`](docs/figures/catalog/02_minigraph_cactus_yeast_chrI_w1600.png) | Minigraph-Cactus | 酿酒酵母（非葡萄） | [ComparativeGenomicsToolkit/cactus](https://github.com/ComparativeGenomicsToolkit/cactus/blob/1abe7c3e822d58d6c274c51738cbeb927614d747/doc/yeast-pg-chrI.full.draw.png) | MIT |
| 3 | [`02_pggb_drb1_odgi_draw_w1600.png`](docs/figures/catalog/02_pggb_drb1_odgi_draw_w1600.png) | PGGB | 人类（非葡萄） | [pangenome/pggb](https://github.com/pangenome/pggb/blob/4225c6ce010553ef353c5ea13805e38c2016b503/docs/img/DRB1-3123.fa.gz.pggb-E-s5000-l15000-p80-n10-a0-K16-k8-w50000-j5000-e5000-I0-R0-N.smooth.chop.og.lay.draw_mqc.png) | MIT |
| 4 | [`03_crop_graph_eval_sorghum.jpg`](docs/figures/catalog/03_crop_graph_eval_sorghum.jpg) | Crop graph evaluation framework | 高粱（非葡萄） | Kopalli et al. 2025, GigaScience, Figure 4 ([doi:10.1093/gigascience/giaf121](https://doi.org/10.1093/gigascience/giaf121)) | CC BY |
| 5 | [`03_genomescope2_seabass_w1600.png`](docs/figures/catalog/03_genomescope2_seabass_w1600.png) | GenomeScope 2.0 | 欧洲鲈鱼（非葡萄） | [tbenavi1/genomescope2.0](https://github.com/tbenavi1/genomescope2.0/blob/8f25e3a25eaa691cdae474daf5cfe5416bfc60dc/user_data/example1/plot.png) | Apache-2.0 |
| 6 | [`03_merqury_arabidopsis_spectra_cn.png`](docs/figures/catalog/03_merqury_arabidopsis_spectra_cn.png) | Merqury | 拟南芥（非葡萄） | [marbl/merqury](https://github.com/marbl/merqury/blob/88f37c0f4dbb073001d194bcc5d5989a0b0527df/example/triocanu_clr.col.spectra-cn.fl.png) | 公有领域（美国政府作品，NHGRI） |
| 7 | [`03_smudgeplot_strawberry.jpg`](docs/figures/catalog/03_smudgeplot_strawberry.jpg) | Smudgeplot | 根结线虫和栽培草莓（非葡萄） | Ranallo-Benavidez et al. 2020, Nature Communications, Fig. 8 ([doi:10.1038/s41467-020-14998-3](https://doi.org/10.1038/s41467-020-14998-3)) | CC BY |
| 8 | [`04_assemblytics_arabidopsis_w1600.png`](docs/figures/catalog/04_assemblytics_arabidopsis_w1600.png) | Assemblytics | 拟南芥（非葡萄） | [MariaNattestad/assemblytics](https://github.com/MariaNattestad/assemblytics/blob/7acd1acec5b4175ab71a7c885a6ddadec0e355ab/output_examples/arabidopsis/Arabidopsis_example.Assemblytics.size_distributions.all_variants.log_all_sizes.png) | MIT |
| 9 | [`04_panacus_hprc_chr22.png`](docs/figures/catalog/04_panacus_hprc_chr22.png) | panacus | 人类（HPRC）（非葡萄） | [marschall-lab/panacus](https://github.com/marschall-lab/panacus/blob/79ba82b01f7d44b22faada755f05464f045fbd20/docs/chr22.hprc-v1.0-pggb.histgrowth.node.png) | MIT |
| 10 | [`04_vg_deconstruct_na_vitis.jpg`](docs/figures/catalog/04_vg_deconstruct_na_vitis.jpg) | vg deconstruct | 9 个北美葡萄属物种（葡萄） | Cochetel et al. 2023, Genome Biology, Fig. 5 ([doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2)) | CC BY |
| 11 | [`05_pangenie_1000g.jpg`](docs/figures/catalog/05_pangenie_1000g.jpg) | PanGenie | 人类（千人基因组）（非葡萄） | Ebler et al. 2022, Nature Genetics, Fig. 4 ([doi:10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w)) | CC BY |
| 12 | [`05_plant_genotyper_benchmark_real.jpg`](docs/figures/catalog/05_plant_genotyper_benchmark_real.jpg) | Plant graph genotyper benchmark + ensemble | 水稻、玉米和杏（非葡萄） | Du et al. 2024, Genome Biology, Fig. 6 ([doi:10.1186/s13059-024-03239-1](https://doi.org/10.1186/s13059-024-03239-1)) | CC BY |
| 13 | [`06_genespace_grasses.jpg`](docs/figures/catalog/06_genespace_grasses.jpg) | GENESPACE | 8 个禾本科基因组（非葡萄） | Lovell et al. 2022, eLife, Figure 3 ([doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)) | CC BY |
| 14 | [`06_mumemto_potato_w982.png`](docs/figures/catalog/06_mumemto_potato_w982.png) | Mumemto | 马铃薯（非葡萄） | [vikshiv/mumemto](https://github.com/vikshiv/mumemto/blob/ec48f10535f463ce709fe4181bec76ca0c4577db/img/potato_syn.png) | GPL-3.0 |
| 15 | [`06_plotsr_arabidopsis_ampril_w1600.png`](docs/figures/catalog/06_plotsr_arabidopsis_ampril_w1600.png) | plotsr | 拟南芥（非葡萄） | [schneebergerlab/plotsr](https://github.com/schneebergerlab/plotsr/blob/d2da00875c96a34dd758487f3967fa223228843d/example/ampril_col0_chr3_6600000_10000000.png) | MIT |
| 16 | [`07_get_homologues_est_grape_w1600.jpg`](docs/figures/catalog/07_get_homologues_est_grape_w1600.jpg) | GET_HOMOLOGUES-EST | 15 个栽培葡萄品种（葡萄） | Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 2 ([doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)) | CC BY |
| 17 | [`07_pangene_human_hla.jpg`](docs/figures/catalog/07_pangene_human_hla.jpg) | pangene | 人类（非葡萄） | Li et al. 2024, Bioinformatics, Figure 1 ([doi:10.1093/bioinformatics/btae456](https://doi.org/10.1093/bioinformatics/btae456)) | CC BY |
| 18 | [`07_pantools_potato.jpg`](docs/figures/catalog/07_pantools_potato.jpg) | PanTools (ploidy-aware) | 四倍体马铃薯（非葡萄） | Jonkheer et al. 2025, Plant Biotechnology Journal, Figure 2 ([doi:10.1111/pbi.14545](https://doi.org/10.1111/pbi.14545)) | CC BY |
| 19 | [`09_bandageng_grch38_mhc.png`](docs/figures/catalog/09_bandageng_grch38_mhc.png) | BandageNG | 人类（GRCh38）（非葡萄） | [ComparativeGenomicsToolkit/cactus](https://github.com/ComparativeGenomicsToolkit/cactus/blob/1abe7c3e822d58d6c274c51738cbeb927614d747/doc/grch38-alt-pg-mhc.png) | MIT |
| 20 | [`09_moddotplot_arabidopsis_chr1_w1600.png`](docs/figures/catalog/09_moddotplot_arabidopsis_chr1_w1600.png) | ModDotPlot | 拟南芥（非葡萄） | [marbl/ModDotPlot](https://github.com/marbl/ModDotPlot/blob/0be099ef3596473955dfb90b17a882dd95ee9dd9/images/Chr1_14000001-18000000_FULL.png) | MIT |
| 21 | [`09_ntsynt_viz_great_apes_w1600.png`](docs/figures/catalog/09_ntsynt_viz_great_apes_w1600.png) | ntSynt-viz | 大猿类（非葡萄） | [bcgsc/ntSynt-viz](https://github.com/bcgsc/ntSynt-viz/blob/9abc3078d42a695c7cbffed0d7d753e6817189d0/tests/great-apes_ribbon-plots.example1.png) | GPL-3.0 |
| 22 | [`09_odgi_viz_drb1.png`](docs/figures/catalog/09_odgi_viz_drb1.png) | odgi viz / draw | 人类（非葡萄） | [pangenome/odgi](https://github.com/pangenome/odgi/blob/fb43f0817d8f3b81ce854f111d6daed8c4c8cbf4/docs/img/DRB1-3123_sorted.png) | MIT |
| 23 | [`09_panache_banana_w726.png`](docs/figures/catalog/09_panache_banana_w726.png) | Panache | 香蕉（非葡萄） | [SouthGreenPlatform/panache](https://github.com/SouthGreenPlatform/panache/blob/d003a516a40bbfb512e4ff0fed6162a2e8d87b57/imagesReadMe/panacheBanana_clipped.png) | MIT |
| 24 | [`09_pygenometracks_hic.png`](docs/figures/catalog/09_pygenometracks_hic.png) | pyGenomeTracks | 黑腹果蝇（非葡萄） | [deeptools/pyGenomeTracks](https://github.com/deeptools/pyGenomeTracks/blob/f25fcf1a48bb16a0afbd1cb95e9c5fed99d27fc7/docs/content/images/hic_example_nat_comm_small.png) ；原图 Ramírez et al. 2018（[doi](https://doi.org/10.1038/s41467-017-02525-w)） | GPL-3.0 |
| 25 | [`09_stainedglass_arabidopsis_cens_w1600.png`](docs/figures/catalog/09_stainedglass_arabidopsis_cens_w1600.png) | StainedGlass | 拟南芥（非葡萄） | [vollgerlab/StainedGlass](https://github.com/vollgerlab/StainedGlass/blob/bcd23c73ad232caafc0262445b3141a165c4cb83/images/CENs_Arabidopsis.2000.10000.tri.TRUE__onecolorscale.TRUE__all.png) | MIT |
| 26 | [`10_gemma_grape_berry_weight_w1600.jpg`](docs/figures/catalog/10_gemma_grape_berry_weight_w1600.jpg) | GEMMA | 277 个葡萄品种（葡萄） | Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 6 ([doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)) | CC BY |
| 27 | [`10_graph_peak_caller_arabidopsis.jpg`](docs/figures/catalog/10_graph_peak_caller_arabidopsis.jpg) | Graph Peak Caller | 拟南芥（非葡萄） | Grytten et al. 2019, PLOS Computational Biology, Fig 4 ([doi:10.1371/journal.pcbi.1006731](https://doi.org/10.1371/journal.pcbi.1006731)) | CC BY |
| 28 | [`10_phased_epigenomics_vitis.jpg`](docs/figures/catalog/10_phased_epigenomics_vitis.jpg) | Phased epigenomics in a Vitis hybrid | 赤霞珠及其亲本（葡萄） | Cochetel et al. 2025, Genome Biology, Fig 2 ([doi:10.1186/s13059-025-03858-2](https://doi.org/10.1186/s13059-025-03858-2)) | CC BY |
| 29 | [`10_pyseer_pneumo_penicillin.png`](docs/figures/catalog/10_pyseer_pneumo_penicillin.png) | pyseer | 肺炎链球菌（非葡萄） | [mgalardini/pyseer](https://github.com/mgalardini/pyseer/blob/65e0fbe30c8fce653431d154678321c460cda8cf/docs/pbp_manhattan.png) | Apache-2.0 |
| 30 | [`11_grape_clone_diversification.jpg`](docs/figures/catalog/11_grape_clone_diversification.jpg) | Grapevine clone diversification | 仙粉黛克隆（葡萄） | Vondras et al. 2019, BMC Genomics, Fig. 3 ([doi:10.1186/s12864-019-6211-2](https://doi.org/10.1186/s12864-019-6211-2)) | CC BY |
| 31 | [`11_singer_african_arg.jpg`](docs/figures/catalog/11_singer_african_arg.jpg) | SINGER | 人类（千人基因组）（非葡萄） | Deng et al. 2025, Nature Genetics, Fig. 5 ([doi:10.1038/s41588-025-02317-9](https://doi.org/10.1038/s41588-025-02317-9)) | CC BY |
| 32 | [`11_twisst_heliconius.jpg`](docs/figures/catalog/11_twisst_heliconius.jpg) | Twisst | 袖蝶（非葡萄） | Martin et al. 2017, Genetics, Figure 4 ([doi:10.1534/genetics.116.194720](https://doi.org/10.1534/genetics.116.194720)) | CC BY |
| 33 | [`12_cultivated_grape_graph_growth_w1600.jpg`](docs/figures/catalog/12_cultivated_grape_graph_growth_w1600.jpg) | Cultivated grapevine pangenome (G3) | 15 个栽培葡萄品种加 PN40024（葡萄） | Pierre et al. 2026, G3: Genes, Genomes, Genetics, Fig. 4 ([doi:10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168)) | CC BY |
| 34 | [`12_grape_sex_sdr.jpg`](docs/figures/catalog/12_grape_sex_sdr.jpg) | Grapevine sex determination | 葡萄（葡萄） | Massonnet et al. 2020, Nature Communications, Fig. 2 ([doi:10.1038/s41467-020-16700-z](https://doi.org/10.1038/s41467-020-16700-z)) | CC BY |
| 35 | [`12_munage_sweed.jpg`](docs/figures/catalog/12_munage_sweed.jpg) | Munage haplotype-resolved assemblies | 木纳格葡萄（葡萄） | Zhong et al. 2025, Horticulture Research, Figure 4 ([doi:10.1093/hr/uhaf274](https://doi.org/10.1093/hr/uhaf274)) | CC BY |
| 36 | [`12_muscadine_carlos_collinearity.jpg`](docs/figures/catalog/12_muscadine_carlos_collinearity.jpg) | Muscadine Carlos assembly + pan-genome | 圆叶葡萄（葡萄） | Huff et al. 2023, BMC Genomics, Fig. 1 ([doi:10.1186/s12864-023-09514-y](https://doi.org/10.1186/s12864-023-09514-y)) | CC BY |
| 37 | [`12_na_vitis_superpangenome_graph.jpg`](docs/figures/catalog/12_na_vitis_superpangenome_graph.jpg) | NA Vitis super-pangenome | 9 个北美葡萄属物种（葡萄） | Cochetel et al. 2023, Genome Biology, Fig. 2 ([doi:10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2)) | CC BY |
| 38 | [`12_pn_t2t_overview.jpg`](docs/figures/catalog/12_pn_t2t_overview.jpg) | PN_T2T reference | PN40024（葡萄） | Shi et al. 2023, Horticulture Research, Figure 1 ([doi:10.1093/hr/uhad061](https://doi.org/10.1093/hr/uhad061)) | CC BY |

## 详细目录文件

- 主目录（V001–V162）：[`docs/PANGENOME_CATALOG.md`](docs/PANGENOME_CATALOG.md)
- 补遗 1（VS001–VS090）：[`docs/PANGENOME_CATALOG_SUPPLEMENT_1.md`](docs/PANGENOME_CATALOG_SUPPLEMENT_1.md)
- 主目录勘误：[`docs/PANGENOME_CATALOG_ERRATUM.md`](docs/PANGENOME_CATALOG_ERRATUM.md)
- 补遗 1 勘误：[`docs/PANGENOME_CATALOG_SUPPLEMENT_1_ERRATUM.md`](docs/PANGENOME_CATALOG_SUPPLEMENT_1_ERRATUM.md)
- 数据需求各情景详细说明（英文与中文）：[`docs/CATALOG.md`](docs/CATALOG.md#data-needs-zh)

仓库内另保留较早的两份入口页及单行条目索引：[`docs/CATALOG.md`](docs/CATALOG.md)、[`docs/CATALOG_INDEX_2026-11.md`](docs/CATALOG_INDEX_2026-11.md)。

作者：李旭真，[ORCID](https://orcid.org/0000-0003-3670-6657)

基于上述资源可开展的开放研究方向（各项均附数据准备与完整分析步骤）见 [vitis-open-directions](https://github.com/Xuzhen-Li/vitis-open-directions)。
