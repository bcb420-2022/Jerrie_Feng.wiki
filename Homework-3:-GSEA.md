# Objective
* Perform a GSEA preranked analysis using the parameters given on Quercus
* Answer Quercus questions on results

Progress
* Installed GSEA  to access the 'Basic fields', the application must be in fullscreen
* Used lecture code to download March 2022 data from baderlab genesets
* Used the [file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) and baderlab geneset (gotten March 2022 with lecture code) with parameters of geneset size of 15-200, and gene set permutation.

# Result
1. Explain the reason for using each of the following parameters.
* The maximum/minimum geneset size are for having more significant and specific pathways. It is also to avoid too small values and too large genesets as they're not as informative cause of size. 
* The geneset permutation is for calculating enrichment scores for the genesets. Also because the file is ranked listed, and not phenotype list, we use permutation. 
* The baderlab geneset is used to help compare the ranked file input with detecting significantly enriched genesets. It only contains GO  biological process, no IEA and pathways because we are interested in the biological processes that are significant, and we don't want IEA annotations as they are determined manual (might not be accurate). 

2. What is the top gene set returned for the Mesenchymal sub type? 
     * Epithelial Mesenchymal transition (HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION	)
* What is its pvalue, ES, NES and FDR associated with it.
     * pvalue: 0.000, ES: 0.86, NES: 2.55, FDR: 0.000
* How many genes in its leading edge?
     * tags=56%, list=7%, signal=60%
* What is the top gene associated with this geneset.
     * FBN1

2. What is the top gene set returned for the Immunoreactive subtype? 
     * Interferon Alpha response (HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE)
* What is its pvalue, ES, NES and FDR associated with it.
     * pvalue: 0.000, ES: -0.86, NES: -2.91, FDR: 0.000
* How many genes in its leading edge?
     * tags=74%, list=8%, signal=80%
* What is the top gene associated with this geneset.
     * PROCR

# References
1. Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, Paulovich A, Pomeroy SL, Golub TR, Lander ES, Mesirov JP. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005 Oct 25;102(43):15545-50. doi: 10.1073/pnas.0506580102. Epub 2005 Sep 30. PMID: 16199517; PMCID: PMC1239896.
2. Bader G. baderlab. Bader Labs, University of Toronto. http://download.baderlab.org/EM_Genesets/. 