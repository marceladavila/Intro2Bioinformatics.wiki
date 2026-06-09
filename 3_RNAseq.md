## Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg
***

**The purpose of these exercises is to introduce you to the post-processing of RNA-seq data, in this case the differential expression analysis.**

> Provide answers to questions that are marked with 'Q'.

## The Data
<img src="https://github.com/marceladavila/Intro2Bioinformatics/blob/master/sandfly-fever-13188_0.jpg" width="50%"/><img src="https://github.com/marceladavila/Intro2Bioinformatics/blob/master/article_river_51d0d060163111eb85a7916f38af8834-Figure-1.png" width="50%"/>
<hr>

Leishmaniasis is a disease caused by protozoan parasites of the genus Leishmania and spread by the bite of certain types of sandflies. Samples from infected and healthy individuals were sequenced. You can find the article of this study [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446). 

* The raw data (``fastq`` files) was downloaded from the [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) database, under the study ``ERP016409``. 

These are the samples used:
	
| Run Accession | Type                   | ID    |
|---------------|------------------------|-------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |

* These samples were mapped towards the human genome 
* Gene counts were generated with ``HTseq`` and stored in ``geneCounts.txt``. 

Download the file from [here](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/geneCounts.zip) and unzip it.

## Loading packages

There are many software packages for this, such as [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) and [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html). For today's exercise we will use DESeq2,  an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. DESeq2 uses the raw read counts per gene as input.

Start ``R/RStudio`` in your local computer.

Select your working directory (where you have the ``geneCounts.txt`` file) by clicking: 

```Session -> Set Working Directory -> Choose directory```

This is a copy/paste tutorial so we can focus on the interpretation of the results; however it is important to understand what each line is doing, so if you have any questions, just raise your hand!

Load the following libraries:

```r
# if (!require("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
# BiocManager::install("DESeq2")
library(DESeq2)

# BiocManager::install("EnhancedVolcano")
library(EnhancedVolcano)

# install.package("pheatmap")
library(pheatmap)

# install.packages("RColorBrewer")
library(RColorBrewer)

# install.packages('DT')
library(DT)

# install.packages("kableExtra")
library(kableExtra)

```
Let's define the metadata for our samples, this will set the colors to be displayed in our graphs and define the grouping for the analysis:

```r
# Defining the sample names 
sampleNames <- c("Ctrl1", "Ctrl2", "Ctrl3", "Ctrl4", "Ctrl5", "VL1", "VL2", "VL3")

# Defining the sample grouping
conditionNames <- data.frame(condition = c(rep("Ctrl",5), rep("VL",3)))

# Defining the Control and the Visceral Leishmaniasis group for plotting
annotation_col <- data.frame(Type = c(rep("Ctrl",5), rep("VL",3)))

# Defining the colors by group for plotting 
annotation_colors <- list(Type = c(Ctrl = "ADD_A_COLOR_HERE", 
                                   VL   = "ADD_A_COLOR_HERE"))

rownames(annotation_col) = sampleNames
```

Now we load the gene counts:

```r
# Reading the sample information 
counts <- read.table("geneCounts.txt", 
                     header    = TRUE, 
                     row.names = 1, 
                     sep       = "\t", 
                     as.is     = TRUE)
colnames(counts) <- sampleNames
head(counts)
```

<details>

```
                Ctrl1 Ctrl2 Ctrl3 Ctrl4 Ctrl5   VL1   VL2   VL3
ENSG00000000003    19    13    12     9    10     2     5     4
ENSG00000000419   470   368   273   205   281   398   378   714
ENSG00000000457   813   816   754   665   837   835   771   687
ENSG00000000460   213   180   112   110    94   233   225   209
ENSG00000000938 18215 28421 24508 24414 29163 28888 13267 24022
ENSG00000000971    26    30    91    57    61    47   121    57
```
</details>

And construct the main data object. The ``DESeqDataSetFromMatrix`` function constructs a DESeq2 data set object integrating the counts, the samples description and the experimental design:
 
```r
# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData = counts, 
                              colData   = conditionNames, 
                              design    =~ condition)
head(dds)
```

## Quality control and dimensional reduction

One of the first things that we need to do is to assess the overall similarity between the samples. We can create a PCA plot:

```r
# Data transformation
rld <- rlogTransformation(dds)

# Ploting PCA
plotPCA(rld)
```


Or we can look at the Euclidean distance:

```r
# Calculating distance among samples
sampleDist <- dist(t(assay(rld)))
sampleDistMtx <- as.matrix(sampleDist)
rownames(sampleDistMtx) <- sampleNames
colnames(sampleDistMtx) <- sampleNames

# Plotting the distances
# Select between Blues, Reds, Purples, Oranges or Greens
hmcol = colorRampPalette( rev(brewer.pal(9, "ADD_HERE_YOUR_COLOR")) )(100)

pheatmap(sampleDistMtx, 
         main              = "Sample distances", 
         fontsize_row      = 12, 
         annotation_col    = annotation_col, 
         annotation_colors = annotation_colors, 
         col = hmcol)
```


>Q1. Is the clustering consistent with our different groups? 

Now we can proceed with the differential expression testing. The ``DESeq`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups

## Differential expression

```r
# DE test
dds <- DESeq(dds)
colnames(dds) <- sampleNames
head(dds)

# Extracting the results
res <- results(dds)
head(res)
```
>Q2. How many genes have you tested? use ``nrow(res)``

You can create a histogram of the padjusted and an MA-plot to inspect if there is any enrichment of DE genes:

```r
# Padjusted histogram
hist(res$padj, 
     breaks = 100, 
     col    = "ADD_YOUR_COLOR_HERE", 
     border = "ADD_YOUR_COLOR_HERE", 
     main   = "ADD_YOU_TITLE_HERE", 
     xlab   = "ADD_THE_X_AXIS_TITLE_HERE")

# MA-plot
plotMA(res, main = "VL_vs_Ctrl")
```

>Q3. What does the histogram tells you? What are the highest and lowest fold changes (approx) found in our dataset?

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an ``NA`` p-adj. Let's remove them:

```r
# checking how many genes have 
sum(is.na(res$padj))

# removing the NA padj
res <- res[ !is.na(res$padj), ]
```

>Q4. How many genes were removed?

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression):

```r
alfa = ADD_YOUR_THRESHOLD_HERE
res_sig <- res[ which(res$padj < alfa), ]
res_sig

datatable(as.matrix(res_sig))
```

>Q5. How many significant genes do you have?

To see the top 20 most upregulated genes:

```r
top = ADD_YOUR_THRESHOLD_HERE
print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing = TRUE),][1:top,]))

kbl(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing = TRUE),][1:top,]), 
    caption = "VL_vs_Ctrl Significant DE genes") %>%
        kable_classic(full_width = F, html_font = "Cambria")
```

>Q6. Make a note of the genes. Change the ``decreasing ``argument to ``FALSE``, what type of genes do you get? Make also a note of these genes.

It is also important to have a graphical representation of these results. A heat map of the significantly DE genes can be generated as follows:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[ rownames( assay(rld) ) %in% rownames(res_sig), ]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)
colnames(sig2heatmap_Mean) <- sampleNames

# Plotting
pheatmap(sig2heatmap_Mean, 
         main              = paste("VL_vs_Ctrl Significant DE genes (", alfa, ")", sep=" "), 
         annotation_col    = annotation_col, 
         annotation_colors = annotation_colors, 
         show_rownames     = FALSE)
```

>Q7. What can you conclude from the heatmap?

You can of course plot the top 20 most significant genes:

```r
# Selecting the top 20 genes based on adjusted pvalue
res_top <-res_sig[ order(res_sig$padj), ][ 1:top, ]

# Selecting the rlog-transformed counts of the DE genes
top2heatmap <- assay(rld)[ rownames(assay(rld)) %in% rownames(res_top), ]
colnames(top2heatmap) <- sampleNames

# Calculating the difference of the counts to the mean value
top2heatmap_Mean <- top2heatmap - rowMeans(top2heatmap)
colnames(top2heatmap_Mean) <- sampleNames

# Plotting
pheatmap(top2heatmap_Mean, 
         main              = paste("VL_vs_Ctrl Significant DE genes (", alfa, "-", top, "genes )", sep = " "),
         annotation_col    = annotation_col, 
         annotation_colors = annotation_colors)
```

>Q8. What can you conclude from this heatmap?  Are the plotted genes in your top 20 most up/down regulated present in this list? 

And all the genes at the same time:

```r
EnhancedVolcano(res,                                         # data to plot
                lab            = rownames(res),              # labels (protein name)
                x              = "log2FoldChange",           # value to plot in the X-axis
                y              = "pvalue",                   # value to plot in the Y-axis
                pCutoff        = ADD_YOUR_THRESHOLD_HERE,    # cut off for the pvalue
                FCcutoff       = ADD_YOUR_TRHESHOLD_HERE,    # cut off for the fold change
                title          = "ADD_YOUR_TITLE_HERE",      # Title of the plot
                subtitle       = NULL,                       # Remove subtitle to create more space for the plot
                caption        = NULL,                       # Remove caption to create more space for the plot
                legendPosition = "top",                      # Position the legend on top of the plot
                axisLabSize    = 11,                         # Set font size for axis labels
                labSize        = 2.8,                        # Set font size for protein labels
                )
```

***

### [Next: scRNAseq](https://github.com/marceladavila/Intro2Bioinformatics/wiki/4_scRNAseq)

### [Previous: Sequence bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki/2_Sequence_bioinformatics)

### [Home: Intro2Bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki)

***

Created, 2019