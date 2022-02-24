## ReporTree modular organization

ReporTree is implemented in python 3.6 and comprises four modules available in standalone mode that are orchestrated by _reportree.py_:
- _partitioning_grapetree.py_ (only run when an allele matrix is provided)   
This script reconstructs the minimum spanning tree of a user-provided cg/wgMLST allele-matrix using a modified version of [GrapeTree](https://github.com/insapathogenomics/GrapeTree), and cuts this tree at all (or any user-specified) thresholds. The resulting genetic clusters are reported in a single matrix file (partitions.tsv).

- _partitioning_treecluster.py_ (only run when a newick tree is provided)    
This script takes advantage of [TreeCluster](https://github.com/niemasd/TreeCluster) to cut a newick tree for all the user-specified clustering methods and respective thresholds. It then reports all the resulting genetic clusters in a partitions matrix file (partitions.tsv).

- _comparing_partitions_v2.py_ (only run when the user requests “stability regions”)    
This is a modified and automated version of [comparing_partitions.py](https://github.com/jacarrico/ComparingPartitions) that analyzes the cluster congruence between subsequent partitions of a given clustering method (using the Adjusted Wallace coefficient ([Carriço et al. 2006](https://journals.asm.org/doi/10.1128/JCM.02536-05); [Severiano et al. 2011](https://journals.asm.org/doi/10.1128/JCM.00624-11))) and identifies the stability regions based on a previously described approach ([Llarena et al. 2018](https://efsa.onlinelibrary.wiley.com/doi/abs/10.2903/sp.efsa.2018.EN-1498); [Barker et al. 2018](https://doi.org/10.1101/299347)). ReporTree then includes the minimum threshold of each “stability region” in the summary report.

- _metadata_report.py_      
This script takes a metadata table as input (.tsv) and provides a separated summary report for each variable specified by the user. If a partitions matrix file is also provided, this script includes the genetic clusters in a new metadata file (metadata_w_partitions.tsv) and creates a summary report of the metadata associated with each of the genetic clusters. Frequency and/or count matrices can also be produced.


![reportree](https://user-images.githubusercontent.com/19263468/154530356-f046c2d4-a648-43a5-a1d2-35eed1cad24c.png)
