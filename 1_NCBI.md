## Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg
***

**The purpose of these exercises is to introduce you to the NCBI, one of the most used biomedical and genomic databases.**

> Provide answers to questions that are marked with 'Q'.

Note: in case some of the webtools are not available, we provide you with the resulting images so you can answer the questions. However try to use your results as much as you can as they can slightly vary depending on when we generated the results.
   
***

<p><a href="https://commons.wikimedia.org/wiki/File:HIV-genome.png#/media/File:HIV-genome.png"><img src="https://upload.wikimedia.org/wikipedia/commons/c/c6/HIV-genome.png" alt="HIV-genome.png"  width=80%></a>
<br>
By Thomas Splettstoesser

## Biological background

HIV (Human Immunodeficiency Virus) is a lentivirus (a type of retrovirus), i.e. it has an RNA genome and replicates (copies itself) through a DNA intermediate. Its genome and proteins have been the subject of extensive research since the discovery of the virus in 1983. A complete virus particle comprises a viral envelope that encloses two copies of the single-stranded RNA genome and several enzymes. 


## Information Resources: NCBI

* Go to the [NCBI](https://www.ncbi.nlm.nih.gov/) database
* Enter ``HIV`` in the search field and see how many hits you get in the different databases

<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_2024.png)
</details>

>Q1. How many HIV entries do you have in the ``Gene`` database?

* Now search for ``NC_001802.1`` in the search field 
  
<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_id_2024.png)
</details>

>Q2. Why do you get so different results?

* Click on the ``Gene`` database

<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_gene_a_2024.png)
![](https://github.com/marceladavila/img/blob/main/ncbi_databases_gene_b_2024.png)
</details>


>Q3. How big is the HIV genome (how many nucleotides)? How many genes in total?

Let's look into the genomic structure

* Click on the ``gag-pol`` gene 
   * Under the ``Genomic context`` section
      * you can see how the genes are distributed across the HIV genome
      * In dark blue we see the ``gag-pol`` gene

<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_gag-pol_2024.png)
</details>


>Q4. There is a gene that overlaps with ``gag-pol``, which gene is it?


Under the ``Genomic regions, transcripts, and products`` section we have a more detailed representation of the genomic context. To simplify the view:
  
* In the viewer:
   * Within the ``Genes`` panel
      * Click on the ``Settings`` icon
      * Tick off ``Show annotated protein features`` 
      * Click ``Apply``

<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_genomic_Regions_2024.png)
</details>


In green we have the genes, while in red we have the proteins they encode for. 

* Zoom out all the way, until you see the entire genome

>Q5. Which genes have introns? How did you identify them? 

Now let's focus on the ``gag-pol`` protein

* In the right panel, under ``Related information``, click on ``Protein``
   * You will be redirected to the **Protein database**
   * You will get a list of potential hits to the ``gag-pol`` protein
* Click on ``Gag-Pol [Human immunodeficiency virus 1] (1435 aa protein)``
   * Detailed information about the protein will be displayed

The Gag-Pol protein is composed by different regions.

>Q6. How many regions belong to the ``Reverse transcriptase`` function of this protein? Which are their nucleotide positions. Hint: Read under ``region``

<details>
https://www.ncbi.nlm.nih.gov/protein/NP_057849.4
</details>

>Q7. Are there any 3D structures available for the ``gag-pol`` protein, how many? Hint: Look at the right panel.

_Note: At the end of the practical we will see in more detail one of these structures_

Let's visualize the functional domains that this protein has. 

* In the right panel, under ``Related information``, click on ``CDD Search Results``
   * You will be redirected to the **Conserved Domains database** 
   * You will be able to visualize the different parts of the ``gag-pol`` protein

<details>

![](https://github.com/marceladavila/img/blob/main/ncbi_databases_conserved_domains_2024.png)
</details>

>Q8. Which domains are found within the ``Reverse transcriptase`` region of the protein? Hint: Make use of the their genomic positions.


***

### [Next: Sequence bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki/2_Sequence_bioinformatics/)

### [Home: Intro2Bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki)

***

Created, 2019