Introduction

The goal of this bioinformatics analysis was to develop a workflow that utilized existing GSE high-throughput RNA sequencing datasets and find novel tumor-associated antigens for downstream analysis in cancer vaccine or CAR T cell treatment development. 

Methods

For this analysis, I used the GSE189175 dataset, consisting of single nucleus RNA sequencing from liver biopsies of 3 individuals with hepatocellular carcinoma (HCC) and fatty liver disease and matched adjacent tissue.

The GSE dataset consists of a 10x Genomics matrix, features, and barcode file.  
I labeled the cells with “hcc” or “normal” in my adata object, while understanding that some “normal” cells could be “hcc” or vice versa due to the sampling technique. I followed the main script [here](https://github.com/mousepixels/sanbomics_scripts/blob/main/Scanpy_intro_pp_clustering_markers.ipynb) for the quality control steps, including using scanpy to filter, select highly variable genes, and quality check the cells. Cells within the 2nd to 98th quantile were subsetted, and then normalizing and log-transforming the selected cells. PCA and UMAP plots to visualize the data.

To annotate the HCC condition, I used InferCNVPy, which is a Python implementation of InferCNV, which infers copy number variation to determine the malignancy of cells. I downloaded a gene length file from Biomart to map the genes to their correct positions within the chromosomes, and then ran InferCNVPy. From the resulting UMAPs generated, I selected the clusters that were most likely to be malignant cells, cluster 1 and 2\.

From these clusters I researched the highest expressed proteins and used the Protein Atlas and GTEx to determine if they could be likely TAA candidates. I searched for candidates that were expressed on the surface of the cell from clusters 1 and 2, which left me with APOE and STAB1.

APOE is a protein associated with lipid particles and functions in lipoprotein-mediated lipid transport between organs. APOE is highly expressed in both normal adrenal and liver cells, according to GTEx.

STAB1 is a transmembrane scavenger receptor and is expressed in normal sinusoidal endothelial cells of liver, spleen, and lymph node. While STAB1 is overexpressed in our HCC cells, it is also highly expressed in normally spleen cells.

To assess whether the TAA candidate is viable, it should be greatly overexpressed in tumor cells as compared to normal cells so during treatment normal cells are not targeted and killed. To assess this, I compared the median TPM for normal cells for both STAB1 and APOE. In the HCC condition, the TPM for APOE was 1944.741 and for STAB1 It was 193.764. In the normal condition, the TPM for APOE was 243.413 and for STAB1 it was 220.530. For APOE, there is an 8-fold increase in expression for the HCC condition versus the normal condition.

Results and Discussion

From these initial results, APOE appears as a possible TAA target for development of a cancer vaccine. However, as the data I used was from single nucleus experiments, I was unable to directly compare the TPM of the HCC cells in my dataset to the overall median of TPM. In order to further evaluate APOE as a TAA target, I would need to separate the APOE protein into smaller peptides and run predictions on peptide binding to MHC I ligands using NetMHCpan or MHCflurry. Then, the T Cell Prediction \- Class I IEDB tool could be used to predict immunogenicity. However, downstream wet lab experiments would still need to be run to verify the validity of these predictions.

