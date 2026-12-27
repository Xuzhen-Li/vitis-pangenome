# Knowledge map

[中文](KNOWLEDGE_MAP.zh.md) · [Home page](../README.md)

This page serves as the conceptual entry point to the repository as a plant pangenomics knowledge base. It outlines the core concepts, maps software tools to each stage of analysis, and traces a single reference workflow using grapevine (*Vitis*) as the worked example. Each entry links to the corresponding section of the methods catalogue on the [home page](../README.md), where individual tools are indexed with their primary publications and URLs.

Every literature-backed statement on this page has been verified against the cited publication (title and abstract, or full text for the two reproduced figures), with all references compiled under [Sources used on this page](#sources-used-on-this-page). Statements without a literature citation are drawn from and linked directly to the repository catalogue pages.

## Contents

- [Guide figures](#guide-figures)
- [Concepts](#concepts)
- [Tools by analysis step](#tools-by-analysis-step)
- [Reference workflow](#reference-workflow)
- [Grapevine as the worked example](#grapevine-as-the-worked-example)
- [Where else to look](#where-else-to-look)
- [Sources used on this page](#sources-used-on-this-page)

## Guide figures

| # | Figure | What it shows | Source and licence |
|---|---|---|---|
| 1 | [Structural variant types](figures/guide/01_sv_types_dellacoletta2021_fig1.png) | Presence/absence variation, copy-number variation and chromosomal rearrangements drawn against a reference | Della Coletta et al. 2021, Genome Biology, Fig. 1 ([doi:10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8)), CC BY 4.0, reproduced unchanged |
| 2 | [Linear reference versus graph pangenome](figures/guide/02_linear_vs_graph_dellacoletta2021_fig3.png) | Reads mapped to one linear reference or to a graph, and what that changes for association mapping | Della Coletta et al. 2021, Genome Biology, Fig. 3 ([doi:10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8)), CC BY 4.0, reproduced unchanged |
| 3 | [Concepts on one graph](figures/guide/03_concepts_on_one_graph.png) | Haplotype paths, bubbles for SNP, PAV, copy number and inversion, and a core/dispensable gene table | Schematic made for this repository (toy data), CC BY 4.0 |
| 4 | [Reference route](figures/guide/04_reference_route.png) | The steps of the [reference workflow](#reference-workflow) with catalogue sections and example scripts | Schematic made for this repository, CC BY 4.0 |

Captions and the script that generates figures 3 and 4 are provided in [`figures/guide/`](figures/guide/README.md).

![Concepts on one graph](figures/guide/03_concepts_on_one_graph.png)

## Concepts

### Pangenome, core and dispensable genes

A pangenome encompasses the complete repertoire of sequences and genes across multiple genomes of a species or genus rather than a single reference assembly. The concept originated in bacterial genomics, where the pan-genome of *Streptococcus agalactiae* was partitioned into a core genome shared by all isolates and a dispensable genome comprising partially shared and strain-specific genes (Tettelin et al. 2005).

In cultivated grapevine, a comparison of 15 varieties identified 55,662 orthologous genes, of which 55.3% appear dispensable; the same study noted that roughly 12.6% of genes it assigned to the core set had been classified as dispensable in an earlier analysis (Pierre et al. 2026). Core and dispensable counts are therefore sensitive to both gene annotation models and orthology clustering methods. Within this repository, gene-level presence and gene-family copy number are covered in [catalogue section 7](../README.md#section-7), accompanied by a figure from Pierre et al. 2026 illustrating core, soft-core, shell, and cloud genes across 15 varieties: [`07_get_homologues_est_grape_w1600.jpg`](figures/catalog/07_get_homologues_est_grape_w1600.jpg).

### Pangenome graphs

A pangenome graph encodes multiple genomes within a single unified data structure: shared sequence collapses into shared nodes, polymorphic regions form branching bubbles, and each genome or haplotype is represented as a path through the graph. Graph representations support read alignment, variant calling, genotyping, visualization, and association mapping (Eizenga et al. 2020). Because a linear reference captures only one allele at each locus, it distorts read mapping and introduces reference bias. Variation graphs address this by using bidirected sequence graphs capable of representing large structural variants such as inversions and duplications, with vg providing read mapping directly onto these structures (Garrison et al. 2018).

Graphs can also retain linear reference coordinates; minigraph was designed specifically as a graph data model that represents multiple genomes while preserving the linear reference coordinate system (Li et al. 2020). In practice, pangenome graphs are typically exchanged in GFA format, and ODGI provides a dedicated toolkit for GFA variation graphs to detect complex regions, extract loci, remove artefacts, validate topology, and visualize graph structure (Guarracino et al. 2022). Construction strategies differ in their starting assumptions: PGGB builds reference-free graphs from all-to-all alignments without excluding complex sequence (Garrison et al. 2024), whereas Minigraph-Cactus constructs graphs from whole-genome assembly alignments while keeping the output compatible with existing mapping and genotyping tools (Hickey et al. 2023). In this repository, graph builders are catalogued in [section 2](../README.md#section-2), and graph formats and manipulation toolkits are listed in [section 8](../README.md#section-8).

![Pangenome graph models: de Bruijn graphs, sequence graphs and variant graphs, as directed acyclic graphs or bidirected graphs, and how a graph is built and laid out.](../figures/verified_20261224/SC01_du2025_fig1_pangenome_graph_models.jpg)

*Pangenome graph models: de Bruijn graphs, sequence graphs and variant graphs, as directed acyclic graphs or bidirected graphs, and how a graph is built and laid out.* Du ZZ, He JB, Jiao WB (2025). Plant graph-based pangenomics: techniques, applications, and challenges. aBIOTECH 6, Fig. 1. [doi:10.1007/s42994-025-00206-7](https://doi.org/10.1007/s42994-025-00206-7) (PMC12237840). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); reproduced unchanged.

### Presence/absence variation (PAV)

Presence/absence variation (PAV) refers to genomic sequence present in some individuals and absent in others (figure 1, left panel) and constitutes one major class of structural variation (Della Coletta et al. 2021).

Two analytical layers should be kept distinct. Sequence PAV quantifies bases, nodes, or genomic windows directly on the graph; panacus, for instance, computes core genome size and pangenome growth curves from a GFA graph (Parmigiani et al. 2024). Gene PAV evaluates whether annotated gene models are present; pangene builds a gene graph from protein alignments and reports gene order, orientation, and copy-number changes (Li et al. 2024). In this repository, sequence PAV is covered in [section 4a](../README.md#a-sequence-and-window-pav-growth-curves) and gene PAV in [section 7](../README.md#section-7), where the catalogue notes explicitly that panacus growth curves measure sequence-level rather than gene-level PAV.

### Structural variants (SV)

Structural variants encompass presence/absence variation, copy-number variation, and chromosomal rearrangements such as inversions and translocations (figure 1; Della Coletta et al. 2021). Rearrangements carry evolutionary consequences beyond simple detection: SyRI partitions assemblies into syntenic and rearranged regions because rearranged segments follow distinct inheritance patterns (Goel et al. 2019).

Variant merging strategy also materially affects population estimates, as Truvari demonstrated that over-merging structural variants in alternative pipelines can inflate allele frequencies by up to 2.2-fold (English et al. 2022). In this repository, SV and transposable element insertion callers are indexed in [section 4b](../README.md#b-structural-variants-and-te-insertions), while whole-genome synteny and alignment tools are in [section 6](../README.md#section-6).

### Dosage and copy-number variation (CNV)

Copy-number variation occurs when a genomic segment or gene is present in differing copy numbers across genomes (figure 1, middle panel; Della Coletta et al. 2021), whereas dosage denotes the number of allele copies carried by a single individual. Grapevine illustrates the practical importance of this distinction: in the highly heterozygous Chardonnay genome, one in seven genes is hemizygous due to structural variants, and SVs accumulate as recessive heterozygotes in clonally propagated lineages (Zhou et al. 2019). A binary diploid presence/absence call can therefore mask a single-copy hemizygous state.

Two complementary detection routes exist. From whole-genome assemblies, pangene reports gene copy-number changes as paths through a gene graph (Li et al. 2024). From short-read data, read-depth callers such as CNVnator discover and genotype CNVs, although CNVnator fails to detect CNVs generated by retrotransposable elements (Abyzov et al. 2011). In this repository, read-depth CNV and gene-family copy number tools are listed in [section 7](../README.md#section-7). As noted in the [Notes](../README.md#notes) on the home page, no standalone dosage workflow is currently included, though Varigraph in [section 5](../README.md#section-5) is listed as a genotyper capable of estimating allele dosage in polyploids.

### Reference bias

Aligning sequencing reads to a single linear reference introduces reference bias, and short reads remain difficult to genotype accurately across repetitive regions (Ebler et al. 2022). Reads originating from non-reference sequence have no valid target coordinates on a single linear assembly (figure 2A; figure 3).

Graph-aware mappers such as Giraffe were developed to align reads accurately across polymorphic loci harboring both SNPs and structural variants (Sirén et al. 2021). Because graph genotypers type only alleles already encoded in the graph ([section 5](../README.md#section-5)), a pangenome graph eliminates reference bias only for variation represented among its constituent haplotypes. Mapping and genotyping tools are catalogued in [section 5](../README.md#section-5).

![Reference bias in mango: coverage, SNP and other variation landscapes change when the same reads are called against different linear references or the pangenome. Mango data.](../figures/verified_20261224/TL07_ahmad2025_fig2_reference_bias_mango.jpg)

*Reference bias in mango: coverage, SNP and other variation landscapes change when the same reads are called against different linear references or the pangenome. Mango data.* Ahmad B, Su Y, Hao Y et al. (2025). Mango pangenome reveals dramatic impacts of reference bias on population genomic analyses. Horticulture Research 12, Figure 2. [doi:10.1093/hr/uhaf166](https://doi.org/10.1093/hr/uhaf166) (PMC12344551). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); reproduced unchanged.

### Graph reference versus linear reference

A linear reference offers a single, straightforward coordinate system, whereas a pangenome graph relates multiple sequences and coordinate systems simultaneously; whether graphs will fully replace linear references remains an open question (Eizenga et al. 2020). Nevertheless, empirical gains in association mapping are well documented. Using the Grapepan v1.0 graph, incorporating SVs into GWAS increased estimated heritability by 22.78% on average, with 12 of 29 traits showing significant SV contributions (Liu et al. 2024). In cultivated grapevine, graph-based GWAS across three traits identified 32 loci missed when using the linear PN40024 reference, 20 of which were newly reported (Pierre et al. 2026), illustrating the principle shown in figure 2.

In practice, graph and linear workflows remain complementary. Graph genotypers such as vg Giraffe paired with vg call, or PanGenie, genotype sites already present in the graph without discovering novel alleles, so linear callers remain the baseline for SNPs absent from the graph ([section 5](../README.md#section-5)). Moreover, graph topology depends on the construction algorithm: a comparative evaluation of Minigraph, PGGB, and Minigraph-Cactus in sorghum assessed these differences using completeness, duplication, and SV-fidelity metrics (Kopalli et al. 2025).

## Tools by analysis step

Main tools only; every step lists more alternatives, with notes on when to pick which, in the linked catalogue section.

| Step | Question | Main tools (catalogue entries) | Catalogue |
|---|---|---|---|
| 1. Assembly | Do I have two phased haplotypes per accession? | hifiasm, which keeps all haplotypes in a phased assembly graph (Cheng et al. 2021); Verkko; Hi-C scaffolding with YaHS or HapHiC | [section 1](../README.md#section-1) |
| 1b. Assembly QC | Is each haplotype accurate and complete? | Merqury (k-mer accuracy, completeness and phasing; Rhie et al. 2020), BUSCO or compleasm | [section 3](../README.md#section-3) |
| 2. Pangenome graph construction | Which graph: discovery or mapping? | PGGB for an all-to-all graph (Garrison et al. 2024); Minigraph-Cactus, which builds the graph from whole-genome alignments and keeps it usable by current mapping and genotyping tools (Hickey et al. 2023; the catalogue uses it as the Giraffe-ready graph); minigraph for an SV backbone (Li et al. 2020); nf-core/pangenome runs PGGB on clusters (Heumos et al. 2024) | [section 2](../README.md#section-2), [section 13](../README.md#section-13), [dual graph](DUAL_GRAPH.md) |
| 2b. Graph QC | Is the graph sound before calling? | odgi stats and validate (Guarracino et al. 2022), panacus (Parmigiani et al. 2024), graph evaluation metrics (Kopalli et al. 2025) | [section 3](../README.md#section-3) |
| 3. SV calling | Which SVs and TE insertions are there? | vg deconstruct (Garrison et al. 2018), then vcfbub and vcfwave; SyRI between assemblies (Goel et al. 2019); Sniffles2 for long reads (Smolka et al. 2024); Truvari to compare and merge (English et al. 2022); GraffiTE for TE insertions | [section 4b](../README.md#b-structural-variants-and-te-insertions) |
| 4. PAV calling | Which sequence and which genes are present or absent? | panacus and odgi pav for sequence; Liftoff or miniprot projection, then pangene (Li et al. 2024) or OrthoFinder for genes; CNVnator or cn.MOPS for read-depth copy number (Abyzov et al. 2011) | [section 4a](../README.md#a-sequence-and-window-pav-growth-curves), [section 7](../README.md#section-7) |
| 5. Genotyping on graphs | What does each cohort sample carry at known sites? | vg Giraffe with vg call (Sirén et al. 2021); PanGenie (Ebler et al. 2022); KING or NgsRelate v2 for identity checks | [section 5](../README.md#section-5) |
| 6. Visualisation | How do I show a locus or a whole chromosome? | odgi viz for chromosome overviews; BandageNG for single loci; SequenceTubeMap for vg graphs (Beyer et al. 2019) | [section 9](../README.md#section-9) |
| 7. Traits | Do graph variants explain traits or expression? | GWAS and eQTL tools on graph genotypes | [section 10](../README.md#section-10) |

Minimum and recommended input datasets for each analysis scenario are detailed in [Data needed alongside the pangenome](../README.md#data-needs).

## Reference workflow

![Reference route](figures/guide/04_reference_route.png)

The nine-step route below (figure 4) corresponds to the example scripts in [`pipeline/`](../pipeline/00_overview.md), which serve as concise reference implementations rather than a maintained software package.

1. Phased assemblies ([section 1](../README.md#section-1)). Because grapevine cultivars are highly heterozygous clones, the catalogue treats two phased haplotypes per accession as the standard graph input. Standardize sequence headers to PanSN naming and assess pairwise divergence (scripts `01`–`03`).
2. Assembly QC ([section 3](../README.md#section-3)). Verify base accuracy, gene-space completeness, and telomere representation for every haplotype prior to graph construction.
3. Build the graph ([section 2](../README.md#section-2)). Construct chromosome-level graphs with PGGB for variant discovery (script `04`, starting from `-p 85 -s 10k`, the parameter set used for the North American *Vitis* pangenome; Cochetel et al. 2023), Minigraph-Cactus when mapping a cohort with Giraffe (script `12`), or minigraph for a lightweight SV backbone (script `13`). Maintaining both discovery and mapping graphs is detailed in [`DUAL_GRAPH.md`](DUAL_GRAPH.md).
4. Graph QC ([section 3](../README.md#section-3)). Validate graph topology and inspect growth statistics with odgi and panacus before variant calling (script `16`).
5. Variants from the graph ([section 4](../README.md#section-4)). Extract variants via vg deconstruct followed by VCF post-processing (scripts `05`, `07`, `09`), quantify sequence PAV and pangenome growth (script `06`), and cross-check assembly-level structural variants with SyRI (script `10`).
6. Genotype a cohort ([section 5](../README.md#section-5)). Genotype resequencing cohorts using vg Giraffe with vg call (script `14`) or PanGenie (script `15`), after confirming sample identities and retaining one representative per clonal lineage.
7. Optional gene PAV and copy number ([section 7](../README.md#section-7)). Quantify gene presence/absence and copy-number variation using gene models generated with [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation).
8. Visualise ([section 9](../README.md#section-9)). Inspect chromosome-scale topology and focal variant loci.
9. Optional trait association ([section 10](../README.md#section-10)). Test graph-derived genotypes for phenotypic and expression associations.

A decision chart summarizing tool choices and branch points at each stage is provided in [`CATALOG.md`](CATALOG.md#workflow-2026-11-14).

## Grapevine as the worked example

Recent *Vitis* studies illustrate how pangenome graphs operate across cultivated varieties and wild relatives. Grapepan v1.0 integrates 18 phased telomere-to-telomere assemblies with 11 published assemblies, genotyping 236,449 SVs across 466 resequenced cultivars and identifying 148 QTL for 29 traits (Liu et al. 2024). At the genus scale, the *Vitis* super-pangenome combines haplotype-resolved genomes of 72 accessions (25 wild and 47 cultivated), revealing a contracted repertoire of TIR-NBARC-LRR resistance genes in European cultivars and linking over 63 SVs to downy mildew resistance through SV-eQTL analysis (Guo et al. 2025).

Population-genetic analyses of domestication further show that grapevine SVs experience strong purifying selection, particularly inversions and translocations, and define genomic outlier regions distinguishing wild from cultivated accessions, including the sex-determination region and the berry colour locus (Zhou et al. 2019). Complementing cultivated panels, nine North American wild grape species have been assembled, phased, and integrated into a reference-unbiased super-pangenome built from pairwise whole-genome alignments (Cochetel et al. 2023), while a 15-variety cultivated grapevine pangenome confirmed high collinearity alongside extensive dispensable gene content and demonstrated graph-based GWAS (Pierre et al. 2026). Additional grapevine graphs, reference assemblies, and public panels are listed in [section 12](../README.md#section-12), and open research questions not yet tested in *Vitis* are collected in [section 14](../README.md#section-14).

## Where else to look

- The complete methods catalogue is on the [home page](../README.md#contents) ([中文](../README.zh.md#目录)), with topic-specific files indexed under [Detailed catalog files](../README.md#detailed-catalog-files).
- Reproduced figures and attribution details are listed in [Figure credits](../README.md#figure-credits).
- Companion repositories cover transposable element libraries in [TE-Lib](https://github.com/Xuzhen-Li/TE-Lib), gene models in [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation), and functional annotation (gene names, GO, and KEGG) in [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation).
- Licensing terms are documented in [`LICENSE`](../LICENSE) and [`NOTICE.md`](../NOTICE.md).

## Sources used on this page

| Short name | Paper | DOI |
|---|---|---|
| Abyzov et al. 2011 | CNVnator: an approach to discover, genotype, and characterize typical and atypical CNVs from family and population genome sequencing. Genome Research | [10.1101/gr.114876.110](https://doi.org/10.1101/gr.114876.110) |
| Beyer et al. 2019 | Sequence tube maps: making graph genomes intuitive to commuters. Bioinformatics | [10.1093/bioinformatics/btz597](https://doi.org/10.1093/bioinformatics/btz597) |
| Cheng et al. 2021 | Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. Nature Methods | [10.1038/s41592-020-01056-5](https://doi.org/10.1038/s41592-020-01056-5) |
| Cochetel et al. 2023 | A super-pangenome of the North American wild grape species. Genome Biology | [10.1186/s13059-023-03133-2](https://doi.org/10.1186/s13059-023-03133-2) |
| Della Coletta et al. 2021 | How the pan-genome is changing crop genomics and improvement. Genome Biology | [10.1186/s13059-020-02224-8](https://doi.org/10.1186/s13059-020-02224-8) |
| Ebler et al. 2022 | Pangenome-based genome inference allows efficient and accurate genotyping across a wide spectrum of variant classes. Nature Genetics | [10.1038/s41588-022-01043-w](https://doi.org/10.1038/s41588-022-01043-w) |
| Eizenga et al. 2020 | Pangenome graphs. Annual Review of Genomics and Human Genetics | [10.1146/annurev-genom-120219-080406](https://doi.org/10.1146/annurev-genom-120219-080406) |
| English et al. 2022 | Truvari: refined structural variant comparison preserves allelic diversity. Genome Biology | [10.1186/s13059-022-02840-6](https://doi.org/10.1186/s13059-022-02840-6) |
| Garrison et al. 2018 | Variation graph toolkit improves read mapping by representing genetic variation in the reference. Nature Biotechnology | [10.1038/nbt.4227](https://doi.org/10.1038/nbt.4227) |
| Garrison et al. 2024 | Building pangenome graphs. Nature Methods | [10.1038/s41592-024-02430-3](https://doi.org/10.1038/s41592-024-02430-3) |
| Goel et al. 2019 | SyRI: finding genomic rearrangements and local sequence differences from whole-genome assemblies. Genome Biology | [10.1186/s13059-019-1911-0](https://doi.org/10.1186/s13059-019-1911-0) |
| Guarracino et al. 2022 | ODGI: understanding pangenome graphs. Bioinformatics | [10.1093/bioinformatics/btac308](https://doi.org/10.1093/bioinformatics/btac308) |
| Guo et al. 2025 | Super pangenome of *Vitis* empowers identification of downy mildew resistance genes for grapevine improvement. Nature Genetics | [10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7) |
| Heumos et al. 2024 | Cluster-efficient pangenome graph construction with nf-core/pangenome. Bioinformatics | [10.1093/bioinformatics/btae609](https://doi.org/10.1093/bioinformatics/btae609) |
| Hickey et al. 2023 | Pangenome graph construction from genome alignments with Minigraph-Cactus. Nature Biotechnology | [10.1038/s41587-023-01793-w](https://doi.org/10.1038/s41587-023-01793-w) |
| Kopalli et al. 2025 | Toward a standardized framework for pangenome graph evaluation: assessing crop plant pangenome variation graph construction from multiple assemblies. GigaScience | [10.1093/gigascience/giaf121](https://doi.org/10.1093/gigascience/giaf121) |
| Li et al. 2020 | The design and construction of reference pangenome graphs with minigraph. Genome Biology | [10.1186/s13059-020-02168-z](https://doi.org/10.1186/s13059-020-02168-z) |
| Li et al. 2024 | Exploring gene content with pangene graphs. Bioinformatics | [10.1093/bioinformatics/btae456](https://doi.org/10.1093/bioinformatics/btae456) |
| Liu et al. 2024 | Grapevine pangenome facilitates trait genetics and genomic breeding. Nature Genetics | [10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5) |
| Parmigiani et al. 2024 | Panacus: fast and exact pangenome growth and core size estimation. Bioinformatics | [10.1093/bioinformatics/btae720](https://doi.org/10.1093/bioinformatics/btae720) |
| Pierre et al. 2026 | Pangenomic analyses in the cultivated grapevine confirm high genomic collinearity and extensive dispensable gene content likely involved in adaptation. G3: Genes, Genomes, Genetics | [10.1093/g3journal/jkag168](https://doi.org/10.1093/g3journal/jkag168) |
| Rhie et al. 2020 | Merqury: reference-free quality, completeness, and phasing assessment for genome assemblies. Genome Biology | [10.1186/s13059-020-02134-9](https://doi.org/10.1186/s13059-020-02134-9) |
| Sirén et al. 2021 | Pangenomics enables genotyping of known structural variants in 5202 diverse genomes. Science | [10.1126/science.abg8871](https://doi.org/10.1126/science.abg8871) |
| Smolka et al. 2024 | Detection of mosaic and population-level structural variants with Sniffles2. Nature Biotechnology | [10.1038/s41587-023-02024-y](https://doi.org/10.1038/s41587-023-02024-y) |
| Tettelin et al. 2005 | Genome analysis of multiple pathogenic isolates of *Streptococcus agalactiae*: implications for the microbial "pan-genome". PNAS | [10.1073/pnas.0506758102](https://doi.org/10.1073/pnas.0506758102) |
| Zhou et al. 2019 | The population genetics of structural variants in grapevine domestication. Nature Plants | [10.1038/s41477-019-0507-8](https://doi.org/10.1038/s41477-019-0507-8) |
