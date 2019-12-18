**Prepare your data**

- Disease gene list

- Test (hold-out) set of disease genes _(optional)_

- Any user-provided or already supplied networks _(optional)_

- Any user-provided or already supplied extra features _(optional)_

1. 1)Map the genes of all pre-requisites to the index number of each gene provided in the file _our\_protein\_coding\_gene\_list\_20760genes\_all\_synonyms\_genenames\_indexed.tsv_. The disease gene list has the form of the entire protein coding gene list with 2 columns: (A) the index numbers of genes, and (b) the labels corresponding to the disease gene list (0 for non-included genes, 1 for disease genes). See _train\_node\_labels.tsv_as example.

In R:

Load the protein coding gene list &amp; the disease gene list of interest:

protein\_coding\_genes \&lt;- read.table(&quot;./_our\_protein\_coding\_gene\_list\_20760genes\_all\_synonyms\_genenames\_indexed.tsv_&quot;, header=TRUE, dec=&#39;.&#39;, sep=&quot;\t&quot;, quote=&quot;&quot;, stringsAsFactors = FALSE, row.names=NULL)

Disease\_gene\_list \&lt;- read.table(&quot;./target\_disease\_gene\_list.tsv&quot;, header=TRUE, dec=&#39;.&#39;, sep=&quot;\t&quot;, quote=&quot;&quot;, stringsAsFactors = FALSE, row.names=NULL)

Match the indexing of the protein coding gene list to the genes in your disease gene list of target (gene names have to be in HGCN (&quot;Gene&quot; column) or Ensemble (&quot;Gene\_ID&quot; column) format), remove rows of genes that were not matched, and keep only the column of the indexed nodes:

Disease\_gene\_list$node \&lt;- protein\_coding\_genes$index[match(Disease\_gene\_list $Gene,protein\_coding\_genes$Gene)]

Disease\_gene\_list \&lt;- Disease\_gene\_list[complete.cases(Disease\_gene\_list$Gene),]

Disease\_gene\_list[c(&quot;Gene\_ID&quot;,&quot;Gene&quot;,)])] \&lt;- NULL

2)Repeat mapping for the test (hold-out) set where applicable.

3)Repeat for the networks.

For user-provided networks that are in the form of 3 columns: Gene1, Gene2, weight. Supplied networks are prepared and ready to be used. Load your networks as above and match indexed genes to the 2 gene columns, set column names as &quot;src&quot;, &quot;dst&quot;, &quot;weight&quot;, and remove signed weights. Keep only rows where gene names have an index number.

Network1$src \&lt;- protein\_coding\_genes$index[match(Network1$Gene1,protein\_coding\_genes$Gene)]

Network1$dst \&lt;- protein\_coding\_genes$index[match(Network1$Gene2,protein\_coding\_genes$Gene)]

Network1[c(&quot;Gene1&quot;, &quot;Gene2&quot;)] \&lt;- NULL

names(Network1)\&lt;- c(&quot;weight&quot;, &quot;src&quot;, &quot;dst&quot;)

Network1\&lt;- Network1[,c(2,3,1)]

Network1[&#39;weight&#39;] \&lt;- gsub(&quot;^-&quot;,&quot;&quot;,Network1$weight)

Network1\&lt;- Network1 [complete.cases(Network1),]