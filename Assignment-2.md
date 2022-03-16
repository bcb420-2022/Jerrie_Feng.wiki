# Objective
* Read the A2 instructions
* Use normalized expression data that was created in A1 and rank genes according to differential expression
* Use ranked genes to perform thresholded over-representation analysis to highlight dominant themes in top set of genes

# Process
* Recall A1
    * The data I chose for A1 : [GSE135448](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE135448)
    * Load all the data necessary from A1 (these are files uploaded onto github, and also files that were exported out of A1).
    * Introduce the data/research paper. 
    * Re-generate the MDS plot from A1, and explain choice of factors in your model. Factors used was the 2 diet types conducted in the research paper. 
* Load the necessary packages.
* Conduct Differential Gene Expression analysis
    * The data was split into 2 groups: samples with low protein or high-protein diets as mentioned in the GEO. 
    * Created sample type table for generating models: had column of diet type (HP and LP).
    * Used ComplexHeatmap package to create initial heat map visualization of normalized data. The clustering was not clear - the sample groups were not clearly clustered accordingly. So, we will apply the model to have a better visualization of differentially expressed genes.
    * Performed edgeR analysis using Quasi-likelihood test. 
    * Re-created a new heatmap to visualize. 
* Created MA plots of top hits to visualize. 
* Conducted Thresholded over-representation analysis
    * Used edgeR results to perform tasks (threshold of 0.05).
    * Save thresholded gene lists as: upregulated_genes.txt, downregulated_genes.txt, all_DE_genes.txt
    * Used g:profiler annotation data tool to query those gene lists (Selected GO biological process, Reactome, and HPA, Benjamini–Hochberg FDR, 0.05 threldshold).

# Results
* Answers for the questions on Quercus A2 page were answered in the A2 file:
    * [A2 html file](https://github.com/bcb420-2022/Jerrie_Feng/blob/main/A2_jerriefeng.html)
    * [A2 Notebook](https://github.com/bcb420-2022/Jerrie_Feng/blob/main/A2_jerriefeng.Rmd)
* Overall, we can interpret that the over-representation results do match the results in the research paper. However, as explained in the A2 html file, the research paper is mainly focused on contrasting 2 diet types (HP and LP). They did not provide a control (regular diet), and because of that I was unable to compare the HP diet and LP diet separately (unable to get separate results for upregulated/downregulated per diet group) in order to compare how the effectiveness of diet compared to regular diet. Instead, I compared/contrasted the 2 diet types by keeping the HP/LP results in 1. 

# Conclusion
DE analysis and preliminary ORA will help with later assignments. This assignment helped me understand this process. The next steps would be to work on Data set Pathway and Network Analysis. 

# References
1. Xu C, Markova M, Seebeck N, Loft A, Hornemann S, Gantert T, Kabisch S, Herz K, Loske J, Ost M, Coleman V, Klauschen F, Rosenthal A, Lange V, Machann J, Klaus S, Grune T, Herzig S, Pivovarova-Ramich O, Pfeiffer AFH. High-protein diet more effectively reduces hepatic fat than low-protein diet despite lower autophagy and FGF21 levels. Liver Int. 2020 Dec;40(12):2982-2997. doi: 10.1111/liv.14596. Epub 2020 Jul 21. PMID: 32652799.
2. Bharanidharan R, Thirugnanasambantham K. Ibidhi R, Bang G, Jang SS, Baek YC, Kim KH, Moon Y. Effects of Dietary Protein Concentration on Lipid Metabolism Gene Expression and Fatty Acid Composition in 18–23-Month-Old Hanwoo Steers. Animals 2021, 11, 3378. https://doi.org/10.3390/ani11123378.
3. Boualga A, Bouchenak M, Belleville J. Low-protein diet prevents tissue lipoprotein lipase activity increase in growing rats. British Journal of Nutrition. 2000; 84(5), 663-671. doi:10.1017/S0007114500002002.
4. Ramos M, Morgan M. BiocManager. 2021. https://cran.r-project.org/web/packages/BiocManager/index.html.
5. Gu Z, Eils R, Schlesner M (2016). “Complex heatmaps reveal patterns and correlations in multidimensional genomic data.” Bioinformatics. https://jokergoo.github.io/ComplexHeatmap-reference/book/.
6. Robinson MD, McCarthy DJ, Smyth GK. “edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.” Bioinformatics, 26(1), 139-140. 2020. doi: 10.1093/bioinformatics/btp616.
