## Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg
***

**The purpose of these exercises is to introduce you to the NCBI, one of the most used biomedical and genomic databases.**

> Provide answers to questions that are marked with 'Q'.
   
HIV (Human Immunodeficiency Virus) is a lentivirus (a type of retrovirus), i.e. it has an RNA genome and replicates through a DNA intermediate. Let's investigate more about it.

## Information Resources: NCBI

* Go to the [NCBI](https://www.ncbi.nlm.nih.gov/) database
* Enter ``HIV`` in the search field and see how many hits you get in the different databases
* Under the ``Genomes`` section, click on the ``Genome`` database

>Q1. How many HIV entries do you have?

* Click on the ``Human immunodeficiency virus 1 overview``

>Q2. How big is the HIV genome (how many nucleotides)? 

>Q3. How many proteins in total does the virus produce (or encode)?

Let's look into the genomic structure

* In the right panel, under ``Related information``, click on ``Gene``
   * You will be redirected to the **Gene database**, where you will have information about the HIV genes.
* Under the ``Location`` column we see where in the genome the genes are located
   * There is one gene in the reverse strand.

>Q4. Which one is it and how can you tell?

* The ``gag-pol`` gene is essential for the virus as it:
   * Aids in the binding of the virus to the plasma membrane
   * Promotes protein-protein interactions
   * Recruits viral proteins
   * Packs genomic RNA 
   * Generates complementary DNA from viral RNA (reverse transcription)

* Click on the ``gag-pol`` gene under the  ``Genomic context`` section
   * you can see how the genes are distributed across the HIV genome
   * In red we see the ``gag-pol`` gene. 

>Q5. There is a gene that overlaps with ``gag-pol``, which gene is it?

Under the ``Genomic regions, transcripts, and products`` section we have a more detailed representation of the genomic context. To simplify the view:
  
* Within the ``Genes`` panel
   * Click on the ``Settings`` icon
   * Tick off ``Show annotated protein features`` 
   * Click ``Apply``

In green we have the genes, while in red we have the proteins they encode for. 

* Zoom out all the way, until you see the entire genome

>Q6. Which genes have introns? How did you identify them? 

Now let's focus on the ``gag-pol`` protein

* In the right panel, under ``Related information``, click on ``Protein``
   * You will be redirected to the **Protein database**
   * You will get a list of potential hits to the ``gag-pol`` protein
* Click on ``Gag-Pol [Human immunodeficiency virus 1] (1435 aa protein)``
   * Detailed information about the protein will be displayed

The Gag-Pol protein is composed by different regions, among them the ``p66`` and ``p51`` subunits.

>Q7. What is their location in the genome? Hint: Read under ``mat_pepetide``

>Q8. How are they different?

>Q9. Are there any 3D structures available for the ``gag-pol`` protein, how many? Hint: Look at the right panel.

_Note: At the end of the practical we will see in more detail one of these structures_

Let's visualize the functional domains that this protein has. 

* In the right panel, under ``Related information``, click on ``CDD Search Results``
   * You will be redirected to the **Conserved Domains database** 
   * You will be able to visualize the different parts of the ``gag-pol`` protein

>Q10. Which domain is found within the ``p66`` subunit but not in ``p51``? Hint: Make use of the their genomic positions.


***

### [Next: Sequence bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki/2_Sequence_bioinformatics/)

### [Home: Intro2Bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki)

***

Created, 2019