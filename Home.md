<p align="center">
  <img width="300" height="180" src=https://user-images.githubusercontent.com/19263468/154529278-2447e132-c903-46ec-86ae-467c5c72b6c8.png>
</p>


# ReporTree

**Genomics-informed pathogen surveillance** strengthens public health decision-making, thus playing an important role in infectious diseases’ prevention and control. A pivotal outcome of genomics surveillance is the **identification of pathogen genetic clusters/lineages and their characterization in terms of geotemporal spread or linkage to clinical and demographic data**. This task usually relies on the visual exploration of (large) phylogenetic trees (e.g. Minimum Spanning Trees (MST) for bacteria or rooted SNP-based trees for viruses). As this may be a non-trivial, non-reproducible and time consuming task, we developed **ReporTree, a flexible pipeline that facilitates the detection of genetic clusters and their linkage to epidemiological data**. 


_ReporTree can help you to:_      
- obtain **genetic clusters at any threshold level(s)** of a tree, SNP or cg/wgMLST allele matrix, VCF files, sequence alignment, or distance matrix
- obtain **summary reports with the statistics/trends** (e.g., timespan, location, cluster/group composition, age distribution etc.) for the derived genetic clusters or for any other provided grouping variable (e.g., clade, lineage, ST, vaccination status, etc.)
- obtain **count/frequency matrices** for the derived genetic clusters or for any other provided grouping variable
- identify the phylogenetic context of **samples of interest** through a zoom-in on their clusters and/or through an in-depth analysis with the closest related samples
- maintain **cluster nomenclature** between runs and generate **hierarchical codes** at your levels of interest  
- identify **regions of cluster stability** (i.e., threshold ranges in which cluster composition is similar), a key step for pathogen-specific nomenclature design


In summary, ReporTree facilitates and accelerates the production of surveillance-oriented reports, thus contributing to a sustainable and efficient public health genomics-informed pathogen surveillance.

_Note: this tool relies on the usage of programs/modules of other developers. DO NOT FORGET TO ALSO [CITE](https://github.com/insapathogenomics/ReporTree/edit/main/README.md#citation) THEM!_

## News!
#### 2023.04.06

ReporTree has two new important features:

- _"Cluster nomenclature system” (new arguments: ‘--nomenclature-file’ and ‘--nomenclature-code-levels’)_  
An important aspect for routine surveillance is the ability to monitor clusters over time. So, we implemented a "cluster nomenclature system" that maintains cluster names in subsequent ReporTree runs, and provides a sample nomenclature code that summarizes the clustering of each sample at the hierarchical levels indicated by the user.

- _New arguments: '--zoom-cluster-of-interest' and '--subtree-of-interest'_  
Thinking about species for which we apply a wgMLST/alignment-based approach approach (i.e. where the core and, consequently, sample distance is influenced by the dataset), we have implemented an automated dynamic approach that allows performing an additional run considering only the samples that belong to the same cluster as the sample(s) of interest at a given threshold (‘--zoom-cluster-of-interest’ argument). This will possibly increase the core, providing a higher resolution and confidence in the clustering results. Moreover, we also open the possibility to do this high-resolution analysis for the N closest samples to the sample of interest (‘--subtree-of-interest’ argument).
