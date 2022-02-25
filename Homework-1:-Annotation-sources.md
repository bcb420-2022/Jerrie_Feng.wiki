# Objective
Find an annotation data set for human genes and answer questions given on Quercus.

# Procedure
Searched on Google for various annotation databases for human genes. Recorded results in journal and answered the given questions. 

# Results
1. What sort of data is it? What sort of information does it offer us?

Molecular Signatures Database ([MSigDB](http://www.gsea-msigdb.org/gsea/msigdb/)) is a database of annotated gene sets for humans and other species. It is tailored towards providing gene sets for enrichment analysis methods, and it is used with GSEA software. MSigDB is divided into 9 major collections: H (hallmark gene sets), C1(positional gene sets), C2(curated gene sets), C3(regulatory target gene sets), C4(computational gene sets), C5(ontology gene sets), C6(oncogenic signature gene sets), C7(immunologic signature gene sets), C8(cell type signature gene sets). They are extracted from research publications, and set collections derived from specialized resources (ex: GO). 

2. When and where was it published? Was it published?

It was first published in 2005 with GSEA software. Since then, it has been constantly updating as shown [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3106198/#B13). 

3. Is this annotation set updated regularly or is it a static source?

It is updated regularly; these gene sets are obtained by both automatic computational and manual curation. The MSigDB database is often updated, as it was most recently updated in January 2022. When it was first published it contained 1325 sets, but with its recent update it now contains 6769 sets. 

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

It can be found on their [website](http://www.gsea-msigdb.org/gsea/msigdb/), and for further information check [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3106198/#B13). 

5. How is the data formatted and released? Does it exist in some sort of standard file format?

The gene sets in MSigDB are divided into the 9 collections mentioned above (Check it out [here](http://www.gsea-msigdb.org/gsea/msigdb/collections.jsp)). They are generally released as GMT file format (the standard). However, it is possible to obtain the data as NCBI (Entrez) Gene Identifiers, HUGO (HGNC) Gene Symbols, or XML file. 

6. What identifiers are associated with these annotations?

As input, enter a list of gene identifiers and specify the appropriate species. Ensembl Gene IDs, NCBI (Entrez) Gene IDs, HUGO Symbols, MGI IDs, and RGD Symbols are all accepted. The identifiers are case sensitive, transcript-level IDs aren't accepted, and some require the suffixes to be removed (ex: Ensembl IDs). For non-human species, it is recommended that identifiers are converted to HUGO symbols or NCBI Gene IDs.


# Conclusion
Overall MSigDB contains a rich set of annotations. 

# References
1. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. Molecular signatures database (MSigDB) 3.0. Bioinformatics. 2011;27(12):1739-1740. doi:10.1093/bioinformatics/btr260.
2. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. Molecular Signatures Database v7.5.1. Gene Set Enrichment Analysis. 2022;Broad Institute, Inc., Massachusetts Institute of Technology. http://www.gsea-msigdb.org/gsea/msigdb/. 