<p align="center">
  <img width="300" height="180" src=https://user-images.githubusercontent.com/19263468/154529278-2447e132-c903-46ec-86ae-467c5c72b6c8.png>
</p>


# ReporTree

**Genomics-informed pathogen surveillance** strengthens public health decision-making, thus playing an important role in infectious diseases’ prevention and control. A pivotal outcome of genomics surveillance is the **identification of pathogen genetic clusters/lineages and their characterization in terms of geotemporal spread or linkage to clinical and demographic data**. This task usually relies on the visual exploration of (large) phylogenetic trees (e.g. Minimum Spanning Trees (MST) for bacteria or rooted SNP-based trees for viruses). As this may be a non-trivial, non-reproducible and time consuming task, we developed **ReporTree, a flexible pipeline that facilitates the detection of genetic clusters and their linkage to epidemiological data**. 


_ReporTree can help you to:_      
- obtain **genetic clusters at any threshold level(s)** of a tree, SNP or cg/wgMLST allele matrix, VCF files, sequence alignment, or distance matrix
- obtain **summary reports with the statistics/trends** (e.g., timespan, location, cluster/group composition, age distribution etc.) for the derived genetic clusters or for any other provided grouping variable (e.g., clade, lineage, ST, vaccination status, etc.)
- obtain **count/frequency matrices** for the derived genetic clusters or for any other provided grouping variable
- identify **regions of cluster stability** (i.e., threshold ranges in which cluster composition is similar), a key step for nomenclature design


In summary, ReporTree facilitates and accelerates the production of surveillance-oriented reports, thus contributing to a sustainable and efficient public health genomics-informed pathogen surveillance.

_Note: this tool relies on the usage of programs/modules of other developers. DO NOT FORGET TO ALSO [CITE](https://github.com/insapathogenomics/ReporTree/edit/main/README.md#citation) THEM!_

## News!

#### 2022.12.06 - ReporTree v1.1.0
This new version of ReporTree has new features:
- _New argument: '--pct_threshold'_    
Specific for analyses using GrapeTree. With this argument you can specify the threshold for cluster definition as the proportion of allelic/SNP differences in the final allelic schema size or number of informative positions. This option is particularly useful for dynamic wgMLST analyses.
- _New argument: '--pct-HC-threshold'_     
Similar to the previous one, but specific for analyses using Hierarchical Clustering.
- _New argument: '--root'_     
Specific for analyses using TreeCluster (i.e. tree as input). With this argument you can specify the name of a sample that should be used as outgroup to root your tree or root the tree at midpoint.

#### 2022.10.14 - release docker image insapathogenomics/reportree:1.0.1
This new docker image fixes a bug in the installation of snp-sites, which was affecting the alignment processing.   

#### 2022.09.21 - ReporTree v1.0.0
This is the first release of ReporTree. For those who have already been using this tool, we warn you that ReporTree has suffered a major update in the last few days and we highlight the:     
- _Change in the bahavior of the '-thr' argument_  
Until now, this was a threshold with an "exclusive" behavior, i.e., when specifying '-thr 7', samples at a distance < 7 would correspond to the same cluster. In the new version, the behavior of the this argument has been harmonized for all clustering options of ReporTree pipeline, and now this threshold presents an "inclusive" behavior in all of them, i.e. samples at a distance **<= 7** correspond to the same cluster.