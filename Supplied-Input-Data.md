Supplied Input Data

## 1) Gene sets
- **Protein coding genes**  
our_protein_coding_gene_list_20760genes_all_synonyms_genenames_indexed.tsv 
Columns:  
Gene		all HGCN names matching the 20760 genes (Ensembl ID-based gene total)
Gene_ID	GRCh37 Ensembl gene stable ID of the 20760
index		0-20759, increasing number-coding of each Gene_ID

    Protein coding genes were extracted from GRCh37 Ensembl and HGCN genes, accessed on 19/7/2018. GRCh37 Ensembl gene stable IDs were filtered for protein coding genes (having a protein stable ID), and also for chromosomes 1 to 22, X, and Y. HGCN download included all protein coding genes and filtered for non-duplicated approved symbols, and for chromosomes 1 to 22, X, and Y. The Ensembl gene stable IDs were mapped to the approved HGCN gene names. We then added the Ensembl gene stable IDs for any synonymous gene names from our HGCN table that matched the Ensembl gene names. The resulting table (our_protein_coding_gene_list_20760genes_all_synonyms_genenames_indexed.tsv) contains the gene index number, gene names, Ensembl stable IDs, approved HGCN names with all synonyms (58748 HGCN gene names to 20760 protein coding Ensembl gene IDs) forming the list of our protein coding genes. We end up with our protein coding gene table of 20760 gene stable IDs. 
    The user can provide their own full list of genes, indexed anew, with the index respected in all other input data files (edgelists, disease and test set gene lists).

- **Disease gene list**  
labeled our_protein_coding_gene_list_20760genes_all_synonyms_genenames_indexed.tsv 
ex. train_node_labels.tsv: dummy disease gene list  
Columns:  
node: indexed gene name of the 20760 protein coding genes  
label: 1 or 0 according to whether it is on your disease gene list or not  

    Disease gene lists are filtered for the genes that exist in the protein coding gene list.

- **Test set gene list**  
labeled our_protein_coding_gene_list_20760genes_all_synonyms_genenames_indexed.tsv 
ex. test_node_labels.tsv: dummy disease gene list  
Columns:  
node: indexed gene name of the 20760 protein coding genes  
label: 1 or 0 according to whether it is on your test set gene list or not

    Test set gene lists are filtered for the genes that exist in the protein coding gene list.





## 2) Gene features
   Following the concept of incorporating as much relevant available data for the genes as possible into the learning process, Tiresias offers the option to add gene information not included in networks. Quantitative features are introduced as node attributes. The features provided are pLI scores, GERP scores, RVIS scores, dn/ds scores, gene age, in vivo essentiality of genes and gene damage index. 

## 3) Networks
- **Protein-Protein Interactions (PPI) network**  
 Based on the idea that molecular interactions can be physical or functional, with physical interactions coming from experiments with a proven binary interaction whereas functional interactions may be coming from homology or other experimental studies, Tiresias provides a PPI network of physical interaction experimentally validated. Tiresias PPI network is constructed from publicly available resources which were merged, filtered to remove duplicates, and then matched to the provided protein coding gene list of 20760 genes. This state-of-the-art PPI network was inspired from [Huang et al.](https://www.sciencedirect.com/science/article/pii/S2405471218300954?via%3Dihub#appsec2), where a protein-protein association network compendium was produced [Network Data Exchange](http://www.ndexbio.org/#/) . After filtering that very network compendium for protein-protein networks that include experimentally-based interactions and are in an edgelist form, we created our own PPI network that, in addition, includes an updated version of [Didier’s original update](github.com/gilles-didier/MolTi), and the [STRING](https://string-db.org/) experiments network filtered for only the high confidence (>700) interactions. In total, our PPI was created based on 25 databases for binary, experimental interactions, removing weights (all data accessed on 07.05.2019).

- **Co-expression network**  
Tiresias provides the [STRING database](https://string-db.org/) co-expression network, filtered for duplicates and for the genes existing in the protein coding gene list.

- **Regulatory networks**  
Regulatory networks signifying the transcription-factor-to-gene impact (TF->gene) were collected from three different sources: Marbach et al., Saha et al., and Sonawane et al.. The first comprehensive resource (Marbach) was explored for its 32 high-level tissue- and cell- specific networks, the second (Saha) for all 16 tissue-specific networks, and the third (Sonawane) for its 38 tissue-specific networks. All regulatory networks in Tiresias are directed and weighted networks. Saha and Sonawane networks also being signed, are turned into simply weighted and directed by removing the negative sign (-). We suggest to make a customized choice of input regulatory networks according to the disease of interest, and the affected tissues and cells of the targeted disease(s).