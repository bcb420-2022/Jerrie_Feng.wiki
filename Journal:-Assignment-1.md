# Objective
* Read the A1 instructions
* Select a RNA-seq data set from GEO. 
* Assess data quality and clean data.
* Map data to HUGO gene symbols.
* Normalize the data.
* Interpret and document the process.

# Process
* Based on what was shown in class, used GEOmetadb R package to search GEO for dataset that matched specifications of the assignment.
    * The data I found was : [GSE135448](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE135448)
* The low counts were filtered out from the data set using edgeR.
    * The data was split into 2 groups: samples with low protein or high-protein diets as mentioned in the GEO. 
* Looked into HUGO symbols, turned out the data is already in HUGO format. I decided to check again, to see how many matches I get. 
* Normalized the datasets based on what was shown in class. I used calcNormFactors and DGEList.
* Plotted the data for exploratory data analysis. 
* Knit the RNotebook into HTML file. 

# Results
The data was cleaned and normalized based on what was shown in class. Based on the plots, I saw a significant difference between the cleaned and uncleaned data set. However, I did not see a significant difference between pre-normalization and post-normalization density plots. 
Also, when I checked the HUGO symbols, I found that not all the symbols were in the expected HUGO format. This was because some of the gene IDs were previously used HUGO symbols or spliced variations. I left it as it was since they are still searchable in the HUGO database. 

# Conclusion
The cleaning and normalization will help with the DE analysis later. This assignment helped me understand this process. The next steps would be to work on differential gene expression analysis. 

# References
Xu C, Markova M, Seebeck N, Loft A, Hornemann S, Gantert T, Kabisch S, Herz K, Loske J, Ost M, Coleman V, Klauschen F, Rosenthal A, Lange V, Machann J, Klaus S, Grune T, Herzig S, Pivovarova-Ramich O, Pfeiffer AFH. High-protein diet more effectively reduces hepatic fat than low-protein diet despite lower autophagy and FGF21 levels. Liver Int. 2020 Dec;40(12):2982-2997. doi: 10.1111/liv.14596. Epub 2020 Jul 21. PMID: 32652799.
