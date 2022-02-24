## Routine surveillance - viral pathogen (e.g. SARS-CoV-2)

ReporTree is currently applied to generate weekly reports about SARS-CoV-2 variant circulation in Portugal (https://insaflu.insa.pt/covid19/). Below, we give some examples on how to rapidly generate key surveillance metrics taking as input metadata tables (tsv format) and rooted divergence (SNP) trees (newick format) provided for download in regular Nextstrain (auspice) builds, such as those maintained by the National Institute of Health Dr. Ricardo Jorge, Portugal (INSA) at https://insaflu.insa.pt/covid19/.


_Example using the INSA sequence dataset (“Nov2021-current”) collected from November 1st, 2021 to February 8th, 2022 ([downloaded on February 22nd, 2022](https://insaflu.insa.pt/covid19/))_  


NOTE: All input and output data used/generated in this example are available at [_examples/SARS-CoV-2/_](https://github.com/insapathogenomics/ReporTree/examples/SARS-CoV-2).


#### 1) Generation of an overview report with the **number of sequences, temporal** (first_seq_date,last_seq_date,timespan_days) and **geographic** (Health Region, division and location) **distribution**, and **national weekly relative frequencies** (representative sampling) **for each Pango lineage and Nextstrain Clade**:

```bash
python  reportree.py  -m nextstrain_ncov_PT_INSA_since_Nov2021_release_2022-02-22.tsv --columns_summary_report n_strain,first_seq_date,last_seq_date,timespan_days,n_Health_region,Health_region,division,n_division,n_location,lineage,clade_membership --metadata2report lineage,clade_membership,Health_region -f 'country == Portugal;Representative_sampling == Weekly' --frequency-matrix 'lineage,iso_week;clade_membership,iso_week' --count-matrix 'lineage,iso_week;clade_membership,iso_week' -out ReporTree_ncov_PT_lineage_clade_overview
```
 _NOTE: ‘iso_week’ is automatically inferred from the ‘date’ column_
 
_Example of a metadata summary report for Nextstrain clades:_

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155584598-6e1104fe-b489-4b16-9606-692557cfe62d.PNG>
</p>


_Example of output of the Nextstrain clade frequency per iso_week:_

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155568894-d4deea49-e653-4cfe-bb02-a53095d54194.PNG>
</p>


#### 2) Generation of reports on Pango **lineage/Nextstrain Clade weekly relative frequencies (and absolute sequence counts) at Regional level (representative sampling) for the last five ISO weeks** (2022-W02 to 2022-W06):   
 _NOTE: ‘iso_week’ is automatically inferred from the ‘date’ column_

```bash
python  reportree.py -m nextstrain_ncov_PT_INSA_since_Nov2021_release_2022-02-22.tsv --columns_summary_report n_strain,n_originating_lab --metadata2report Health_region,iso_week -f 'country == Portugal;Representative_sampling == Weekly;iso_week == 2022W02,2022W03,2022W04,2022W05,2022W06' --frequency-matrix 'lineage,Health_region:iso_week;clade_membership,Health_region:iso_week' --count-matrix 'lineage,Health_region:iso_week;clade_membership,Health_region:iso_week;Health_region,iso_week' -out ReporTree_ncov_PT_lineage_clade_reg_freq
```

_Example of output of the lineage frequency per iso_week at regional level:_

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155586130-fbe99536-f773-4475-9e14-8ae274395723.PNG>
</p>


#### 3) Identification of **genetic clusters at user-specified clustering methods and SNP thresholds and their characterization according to any epidemiologically/biologically relevant indicators included in metadata** (such as timespan, vaccination status, geography or number of S1 mutations):

```bash
python reportree.py -m nextstrain_ncov_PT_INSA_since_Nov2021_release_2022-02-22.tsv -t nextstrain_ncov_PT_INSA_since_Nov2021_release_2022-02-22.nwk --columns_summary_report n_strain,lineage,clade_membership,first_seq_date,last_seq_date,timespan_days,n_Health_region,Health_region,S1_mutations --metadata2report S1_mutations --method-threshold root_dist-25-69,avg_clade-1,max_clade-2 -out ReporTree_ncov_PT_get_clusters
```

_Example of output of the cluster metadata report:_

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155586944-79881b3f-d615-4f7e-b04e-8b2f1a3362cd.PNG>
</p>


Users can further interactively visualize and explore the ReporTree derived clusters by uploading the original newick tree (e.g. rooted SNP-scaled tree) together with the metadata table with additional columns comprising information on the genetic clusters (metadata_w_partitions.tsv) at [auspice.us](https://auspice.us) (the dataset is visualized client-side in the browser).

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155531947-552daa58-d3ea-4c4c-abaa-7b14c492a276.jpg>
</p>


### Outbreak detection - bacterial foodborne pathogen (e.g. _Listeria monocytogenes_)

ReporTree can facilitate the routine surveillance and outbreak investigation of bacterial pathogens, such as foodborne pathogens. Below, we provide a simple example of the usage of ReporTree to rapidly identify and characterize potential Listeriosis outbreaks. With a single command, ReporTree builds a MST from cgMLST data and **automatically extracts genetic clusters at three high resolution levels (<5, <8, <15 allelic differences)**, and provides comprehensive reports about the sample collection (e.g., ST sequence count/frequency per year, etc).  

_Example using a cgMLST allelic matrix (built using [Moura’s cgMLST schema](https://pubmed.ncbi.nlm.nih.gov/27723724/) and [chewBBACA](https://github.com/B-UMMI/chewBBACA/) allele calling) and artificially generated metadata._

NOTE: All input and output data used/generated in this example are available at [_examples/Listeria/_](https://github.com/insapathogenomics/ReporTree/examples/Listeria).

```bash
python  reportree.py -m Listeria_input_metadata.tsv -a Listeria_input_alleles.tsv --columns_summary_report n_sample,source,n_country,country,n_region,region,first_seq_date,last_seq_date,timespan_days,ST --metadata2report ST,source,iso_year -thr 5,8,15 --frequency-matrix 'ST,iso_year' --count-matrix 'ST,iso_year' --matrix-4-grapetree --mx-transpose -out Listeria_outbreak_level_example
```

In the partitions_summary.tsv table, ReporTree lists the identified clusters of highly closely related strains (e.g. clusters at <5 or <8 allelic differences) that may represent potential outbreaks, and their full characterization according to any user-defined metadata variable (e.g. country distribution, source type, timespan, ect.).

![listeria](https://user-images.githubusercontent.com/19263468/155588333-176eefe9-9791-495f-b077-031282124557.PNG)

Users can further interactively visualize and explore the ReporTree derived clusters by uploading the metadata table with additional columns comprising information on the genetic clusters (metadata_w_partitions.tsv) table together with the allele profile matrix (alleles_4_grapetree.tsv) using a local version of [GrapeTree](https://github.com/achtman-lab/GrapeTree) (the dataset is visualized client-side in the browser).

![Listeria_outbreak_level_example](https://user-images.githubusercontent.com/19263468/155554232-872944fa-a597-4fd5-9e7f-bb436387262f.svg)


## Large-scale genetic clustering and linkage to antibiotic resistance data (e.g. _Neisseria gonorrhoeae_)

To show how ReporTree can enhance genomics surveillance and quickly identify/characterize genetic clusters, here, we reproduce part of the extensive genomics analysis of the bacterial pathogen _Neisseria gonorrhoeae_ performed by [Pinto et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8208699/pdf/mgen-7-481.pdf) using a single command line. In this study, 3,791 _N. gonorrhoeae_ genomes from isolates collected across Europe were analyzed with a cgMLST approach. The input allele matrix can be found in [Zenodo](https://zenodo.org/record/3946223#.YhTKQy8qKrw) and the associated metadata in the [supplementary material 1](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000481/sidebyside).

NOTE: All output data generated in this example are available at [_examples/Neisseria/_](https://github.com/insapathogenomics/ReporTree/examples/Neisseria).

```bash
python reportree.py -m NG_metadata.tsv -a Allelic_profile_matrix_MScgMLST_822_loci_3791_isolates.tab --output NG_822 --method MSTree --n_proc 1 --matrix-4-grapetree --columns_summary_report n_sequence,first_seq_date,last_seq_date,timespan_days,country,n_country,MLST --partitions2report stability_regions -AdjW 0.99 -n 9 --metadata2report country
```

This command line outputs:
- List of regions of cluster stability

```bash
#Stability regions of the Adjusted Wallace coefficient for  NG_822_metrics.tsv 
#using a threshold of  0.99  and minimum number of required observations of  9
#block_id	first_partition	last_partition	len_block
block_8	MST-41x1.0->MST-40x1.0	MST-55x1.0->MST-54x1.0	15
block_14	MST-80x1.0->MST-79x1.0	MST-194x1.0->MST-193x1.0	115
block_17	MST-208x1.0->MST-207x1.0	MST-222x1.0->MST-221x1.0	15
block_19	MST-233x1.0->MST-232x1.0	MST-244x1.0->MST-243x1.0	12
block_20	MST-246x1.0->MST-245x1.0	MST-255x1.0->MST-254x1.0	10
block_21	MST-257x1.0->MST-256x1.0	MST-280x1.0->MST-279x1.0	24
block_23	MST-287x1.0->MST-286x1.0	MST-295x1.0->MST-294x1.0	9
block_26	MST-301x1.0->MST-300x1.0	MST-318x1.0->MST-317x1.0	18
block_29	MST-334x1.0->MST-333x1.0	MST-356x1.0->MST-355x1.0	23
block_31	MST-364x1.0->MST-363x1.0	MST-372x1.0->MST-371x1.0	9
block_34	MST-384x1.0->MST-383x1.0	MST-400x1.0->MST-399x1.0	17
block_35	MST-402x1.0->MST-401x1.0	MST-414x1.0->MST-413x1.0	13
block_36	MST-416x1.0->MST-415x1.0	MST-426x1.0->MST-425x1.0	11
block_41	MST-454x1.0->MST-453x1.0	MST-472x1.0->MST-471x1.0	19
```

- Updated metadata table with clustering information for the first partition of each stability region

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155590028-59e54e33-ad6d-46f1-a16d-281854750864.PNG>
</p>


_TIP: this table can be used for visualization with [GrapeTree](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6120633/) (corresponding to Figures 1a and 1b of [Pinto et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8208699/pdf/mgen-7-481.pdf))_

![Figure1](https://user-images.githubusercontent.com/19263468/155563046-9defa0b4-2507-426c-a7dc-510f91178d11.jpg)

- Summary report for the genetic clusters of the higher level of stability (Table 1 of [Pinto et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8208699/pdf/mgen-7-481.pdf))

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155590889-74ff001e-e0c2-47fb-8164-f63c345df88e.PNG>
</p>

- Summary report for the genetic clusters of the lower level of stability (Table 2 of [Pinto et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8208699/pdf/mgen-7-481.pdf))

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155591330-866c5730-7e0a-4d9b-acab-6c7c5757d3b5.PNG>
</p>

To include in these summary reports the distribution and occurrence of the genetic determinants involved in antimicrobial resistance, as shown in Figure 3 of [Pinto et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8208699/pdf/mgen-7-481.pdf), the command line described above just needed to comprise the name of the columns with this information in the '--columns_summary_report' argument.

```bash
python /Users/veronicamixao/Desktop/ReporTree/reportree.py -m NG_metadata.tsv -a Allelic_profile_matrix_MScgMLST_822_loci_3791_isolates.tab --output NG_822 --method MSTree --n_proc 1 --matrix-4-grapetree --columns_summary_report n_sequence,first_seq_date,last_seq_date,timespan_days,country,n_country,MLST,NG_MAST,NG_STAR,folP_228S,rpsJ_57M,ponA_421P,porB_type,porB_120K,porB_121D,porB_121N,rpoB_553N,pro_mtrR_35Adel,pro_mtrR_A38C,mtrR_45D,mtrR_A39T,mtrR_R44H,gyrA_91F,gyrA_95G,gyrA_95N,parC_86N,parC_87I,parC_87R,parC_88P,parC_91K,penA_311V,penA_312M,penA_316T,penA_483S,penA_501V,penA_542S,penA_545S,penA_551S,23SrRNA_A204G,23SrRNA_C2597T,16SrRNA_C1184T,tetM,blaTEM --partitions2report stability_regions -AdjW 0.99 -n 9 --metadata2report country
```

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155592703-207b48fd-5075-456d-9a7a-f6fb85cb9045.PNG>
</p>

<p align="center">
  <img src=https://user-images.githubusercontent.com/19263468/155592718-03131b9c-7a52-4178-b26a-21e9b2a43405.PNG>
</p>

