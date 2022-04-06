# Objective
Recap previous assignments and take the ranked data created in Assignment 2 to perform non-thresholded pathway analysis. Then summarize and visualize gotten results using Cytoscape and Enrichment map.

# Progress
* Recap Assignment 1 & 2:
   * Assignment 1: Summarized the procedure of normalization and cleaning the data. Showed the density plots for pre-normalization and post-normalization. Refer to A1_BCB420.Rmd for more details. 
   * Assignment 2: Summarized the steps for differential expressed genes analysis with threshold methods. Also showed the results gotten from g:profiler. Refer to A2_jerriefeng.Rmd for more details.

* Non-thresholded Gene set Enrichment Analysis:
   * Load packages from A2. 
   * Download and used GSEA v4.2.2 (parameters of: 1000 permutations, no collapse of gene symbol, weighted Enrichrim statistic, size min-15 and max-200).
   * The parameters were similar to what was used g:profiler.
   * Compared the top genesets gotten from GSEA to g:profiler results (threshold methods from A2)

* Visualize your Gene set Enrichment Analysis in Cytoscape
   * Download Cytoscape, EnrichmentMap, AutoAnnotate, GeneMANIA, WordCloud and clusterMaker. These were all app extensions for Cytoscape that I used to better visualize and interpret results. 
   * I used the parameters of p-value at 0.05, FDR Q-value at 0.05, and similarity at 0.5.


# Results
*  Non-thresholded Gene set Enrichment Analysis
   * Comparing the threshold methods from A2 to the results from the enrichment, I saw that the results had some correlation but were not identical top hits.
   * The threshold methods (A2) gave very general results. So although the results from A3 aren't identical to the A2 ones, they can fall under the broad categories gotten from A2. 
   * For example, we see that "immune cytotoxicity immunity" from the enrichment results fall under the "immune system" results in threshold analysis. 
   * For more details: [A3 file](https://github.com/bcb420-2022/Jerrie_Feng/blob/main/A3_JerrieFeng.Rmd)

* Visualize your Gene set Enrichment Analysis in Cytoscape
   * For annotation, I first used the default MCL cluster algorithm. But because there was so many nodes/edges and the information was all cluttered, I altered it to make it more legible. I added themes and moved some nodes to make others visible. I then further chose a specific pathway to get a more in-depth visual/interpretation as the original was too cluttered. 

* The results gotten do support the results from paper. This is mainly seen in how the gene expression levels in where inflammatory genes, lipid biosynthesis...etc (ex: LPL, IRS1...etc) were significantly higher in LP group.


# Conclusion
Comparing the threshold methods from A2 to the results from the enrichment, I saw that the results had some correlation but were not identical top hits. As this is the last assignment, there are no next steps in terms of continuation of investigation with this dataset - However, a way to improve the results: I could have further changed the g:profiler scale so that it wouldn't had given such broad results. 

# References
1. Xu C, Markova M, Seebeck N, Loft A, Hornemann S, Gantert T, Kabisch S, Herz K, Loske J, Ost M, Coleman V, Klauschen F, Rosenthal A, Lange V, Machann J, Klaus S, Grune T, Herzig S, Pivovarova-Ramich O, Pfeiffer AFH. "High-protein diet more effectively reduces hepatic fat than low-protein diet despite lower autophagy and FGF21 levels". Liver Int. 2020 Dec;40(12):2982-2997. (2020). doi: 10.1111/liv.14596. Epub 2020 Jul 21. PMID: 32652799.

2. Subramanian A, Tamayo P, et al. "Gene set enrichment analysis". (2005);PNAS. https://www.pnas.org/content/102/43/15545.  

3. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. "Molecular signatures database (MSigDB) 3.0." Bioinformatics, Volume 27, Issue 12, June 2011, Pages 1739–1740. (2011). https://doi.org/10.1093/bioinformatics/btr260.

4. Reimand J, Isserlin R, Voisin V, et al. "Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap". Nat Protoc 14, 482–517. (2019). https://cytoscape.org/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/14.

5. Franz M, Rodriguez H, Lopes C, “GeneMANIA update 2018.” Nucleic acids research vol. 46,W1 (2018): W60-W64. doi:10.1093/nar/gky311.

6. Merico D, Isserlin R, Stueker O, Emili A, Bader GD. "Enrichment map: a network-based method for gene-set enrichment visualization and interpretation". PLoS One. 2010 Nov 15;5(11):e13984. doi: 10.1371/journal.pone.0013984. PMID: 21085593; PMCID: PMC2981572.

7. Morris, J.H., Apeltsin, L., Newman, A.M. et al. "clusterMaker: a multi-algorithm clustering plugin for Cytoscape". BMC Bioinformatics 12, 436 (2011). https://doi.org/10.1186/1471-2105-12-436. 

8. Oesper L, Merico D, Isserlin R, Bader GD. "WordCloud: a Cytoscape plugin to create a visual semantic summary of networks". Source Code Biol Med. (2011) Apr 7;6:7. doi: 10.1186/1751-0473-6-7. PMID: 21473782; PMCID: PMC3083346.

9. Kucera M, Isserlin R, Arkhangorodsky A, Bader GD. "AutoAnnotate: A Cytoscape app for summarizing networks with semantic annotations". F1000Res. 2016;5:1717. (2016). doi:10.12688/f1000research.9090.1. 
