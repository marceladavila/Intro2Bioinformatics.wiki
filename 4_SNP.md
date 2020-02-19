## Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg
***

**The purpose of these exercises is to introduce you to the post-processing of Targeted resequencing in order to identify a disease causing mutation.**

> Provide answers to questions that are marked with 'Q'.

Blood from an individual with Alpers syndrome (a progressive neurodegenerative disorder) was sequenced to identify the mutation(s) repsonsible(s) for the disease. After analyzing the data, researchers ended up with a list of mutations in VCF format. Download the file: [Alpers.zip](https://github.com/bcfgothenburg/VT20/blob/master/Alpers.zip), unzip it and open it in Excel.

Lines starting with ``##`` are the HEADER. 

Some statistics are displayed for each predicted variant, their explanation can be found at the ``##FORMAT`` or ``##INFO`` lines.

>Q1. What does ``DP`` stand for and what does it mean?

When the variants were predicted, as a quality step they are flagged according to different parameters. These filters can be found in the ``##FILTER`` lines.

>Q2. If a mutation has been labeled as ``LowDP``, how many "reads" do you expect that mutation to have?

Now let's reformat the file so we can identify the disease causing mutation(s).

1) In ``Column J`` we have information about the Genotype (GT), Allele Depth (AD), Depth (DP), Genotype quality (GQ) and a quality score (PL). As you can see, these are separated by ``:``. 

   * Select the data of ``Column J``
   * Go to ``Data -> Text to Columns``
   * Select ``Delimited``
   * Tick ``Other`` and type `:`, click ``Next``
   * Make sure the first column is selected (you can see it in black), and select ``Text``
   * Click ``Finish``

   Now that the data has been separated, modify/add titles so it looks like this:

      <img src="https://github.com/bcfgothenburg/VT20/blob/master/titles.png"  height="50%" width="50%"><br>

2) In ``Column H`` we have annotation information about the variants, such as: Gene, aminoacid change and impact, etc. These are separated by ``|``.

   * Copy ``Column H`` to ``Column O``
   * Select the data of ``Column O``
   * Go to ``Data -> Text to Columns``
   * Select ``Delimited``
   * Tick ``Other`` and type `|`, click ``Next``
   * Change the columns ``SYMBOL``, ``EXON`` and ``INTRON`` to ``Text``. 
   * Click ``Finish``

3) Select the entire row that starts with ``#CHROM`` and click on the "funnel" icon in the Toolbar: <img src="https://github.com/bcfgothenburg/VT20/blob/master/funnel.png" height="3%" width="3%">

Filter your variants to identify disease causing candidates. Remember that we are looking for mutations that:

* are statistically significant (QUAL column)
* are highly covered (depth column)
* are within a protein coding gene (BIOTYPE column)
* cause a change in the protein sequence (CONSEQUENCE or AMINO_ACIDS columns), and
* which aminoacid change is damaging to the protein (SIFT and PPOLYPHEN columns)

You also need to know that this is a recessive disease (genotype column)

>Q3. Which are your candidate genes?

>Q4. How would you narrow down your list even further?

### Well done! Now you have a general understanding on analyzing targeted resequencing data

***



### [Home: Intro2Bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki)

***

Created, 2020