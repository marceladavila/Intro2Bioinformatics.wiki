## Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg
***

**The purpose of these exercises is to introduce you to common databases and procedures in bionformatics.**

> Provide answers to questions that are marked with 'Q'.
   
HIV (Human Immunodeficiency Virus) is a lentivirus (a type of retrovirus), i.e. it has an RNA genome and replicates through a DNA intermediate. Let's investigate more about it.

## Information Resources: NCBI

Go to the [NCBI](https://www.ncbi.nlm.nih.gov/) database. Enter ``HIV`` in the search field and see how many hits you get in the different databases. Click on the **Genome database**.

>Q. How many HIV entries do you have?

Click on the ``Human immunodeficiency virus 1 overview``.

>Q. How big is the HIV genome (how many nucleotides)? How many proteins in total can be encoded?

Let's look into the genomic structure. In the right panel, under ``Related information``, click on ``Gene``. You will be redirected to the **Gene database**, where you will have information about the HIV genes.

>Q. Is there any protein encoded in the reverse strand, which one?

Click on the ``gag-pol`` gene. Under the  ``Genomic context`` section, you can see how the genes are distributed across the HIV genome. In red we see the ``gag-pol`` gene. 

>Q. There is a gene that overlaps with ``gag-pol``, which gene is it?

Under the ``Genomic regions, transcripts, and products`` section we have a more detailed representation of the genomic context. In green we have the genes, while in red we have the proteins they encode for. Zoom out all the way, until you see the entire genome.

>Q. How long is the ``gag-pol`` gene and its protein? How about the ``env`` gene and its protein? Hint: Hover over the gene/protein.

>Q. Which is the smallest protein?

Now let's focus on the ``gag-pol`` protein, which is essential for the virus as it aids in the binding of the virus to the plasma membrane, promotes protein-protein interactions, recruits viral proteins, packs genomic RNA and generated complementary DNA from viral RNA (reverse transcription).

In the right panel, under ``Related information``, click on ``Protein``. You will be redirected to the **Protein database**. You will get a list of potential hits to the ``gag-pol`` protein. Select the correct entry (you can check the length of the protein for instance) and click on it. Detailed information about the protein will be displayed.

>Q. Which are the two subunits in charge of the reverse transcription? How are they different? Hint: Read under ``mat_pepetide``

Make a note on their location.

>Q. Are there any 3D structures available for the ``gag-pol`` protein, how many? Hint: Look at the right panel.

_Note: At the end of the practical we will see in more detail one of these structures_

Let's visualize the functional domains that this protein has. In the right panel, under "Related information", click on ``CDD Search Results``. You will be redirected to the **Conserved Domains database** and you will be able to visualize the different parts of the ``gag-pol`` protein. 

>Q. Which domains are found within the p66 subunit? Hint: Make us of the positions you make a note of.

## Sequence Bioinformatics

For many of the following exercises we will make use of programs that are part of the EMBOSS package (The European Molecular Biology Open Source Software Suite). Use any of these EMBOSS Explorer servers:

 * http://bio.biomedicine.gu.se/emboss
 * http://emboss.bioinformatics.nl/

If these are not available, look [here](http://emboss.sourceforge.net/servers/#explorer)

### Nucleotides to Open Reading Frames (ORF)


Protein synthesis (translation) always starts at the codon AUG (translated to M). Let's examine the complete nucleotide sequence of the HIV genome: [genome_dna.fa](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/genome_dna.fa). The EMBOSS program ``plotorf`` identifies open reading frames that start with such a codon and shows them graphically. Locate the program in one of the servers and run with default parameters. 

Compare the positions of the predicted ORFs (green rectangles) to the following proteins and identify the frame in which these proteins were translated:

| Protein name | Nucleotide positions | ORF (F1, F2,F3, R1, R2, R3)|
|--------------|----------------------|---|
| GAG          |    336...1838         |   | 
| POL          |   1631...4642         |   |
| ENV          |   5771...8341         |   |
| ASP          |   6919...7488         |   |

>Q. Do the predictions from ``plotorf`` correspond to the real encoded proteins? Hint: Remember the [table](https://www.ncbi.nlm.nih.gov/gene?LinkName=genome_gene&from_uid=10319) from the ``Gene database`` from NCBI

## Translation of nucleotide sequences

An mRNA molecule directs the synthesis of proteins. Each codon (=triplet, three base sequence) specifies an amino acid according to the genetic code. ``sixpack`` is another program from the EMBOSS package that translates a sequence into its six possible reading frames. Use the program to translate the mRNA of the GAG gene: [gag_mrna.fa](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/gag_mrna.fa), using default parameters.

The program will create two output files in the same page: ``outfile`` and ``outseq``.

Look at the amino acid sequences for the first 120 nucleotides in the sixpack ``outfile``

>Q. Is any of the reading frames likely to encode a protein? How could you tell?

This is the GAG protein, you should be able to locate it in the sixpack ``outseq``:

```
>Gag_protein gi|2801504|gb|AAC82593.1| Gag [Human immunodeficiency virus 1]
MGARASVLSGGELDRWEKIRLRPGGKKKYKLKHIVWASRELERFAVNPGLLETSEGCRQILGQLQPSLQT
GSEELRSLYNTVATLYCVHQRIEIKDTKEALDKIEEEQNKSKKKAQQAAADTGHSNQVSQNYPIVQNIQG
QMVHQAISPRTLNAWVKVVEEKAFSPEVIPMFSALSEGATPQDLNTMLNTVGGHQAAMQMLKETINEEAA
EWDRVHPVHAGPIAPGQMREPRGSDIAGTTSTLQEQIGWMTNNPPIPVGEIYKRWIILGLNKIVRMYSPT
SILDIRQGPKEPFRDYVDRFYKTLRAEQASQEVKNWMTETLLVQNANPDCKTILKALGPAATLEEMMTAC
QGVGGPGHKARVLAEAMSQVTNSATIMMQRGNFRNQRKIVKCFNCGKEGHTARNCRAPRKKGCWKCGKEG
HQMKDCTERQANFLGKIWPSYKGRPGNFLQSRPEPTAPPEESFRSGVETTTPPQKQEPIDKELYPLTSLR
SLFGNDPSSQ
```
>Q. How many other ORFs were predicted from the ``GAG mRNA``?

### BLAST and homologues to HIV proteins

Acquired Immune Deficiency Syndrome (AIDS) is caused by two closely related variants of Human Immunodeficiency Virus one (HIV-1) and Human Immunodeficiency Virus two (HIV-2). HIV-1 is responsible for the global pandemic, while HIV-2 has, until recently, been restricted to West Africa and appears to be less virulent in its effects. Viruses related to HIV have been found in many species of non-human primates (monkeys, apes, ...) and have been named Simian Immunodeficiency Virus, SIV.

To identify similar proteins in other organisms we use BLAST, which you can reach at [NCBI](https://blast.ncbi.nlm.nih.gov/Blast.cgi).

Use the [rev_prot.fa](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/rev_prot.fa) (the reverse transcriptase in HIV) and use it as query at the NCBI BLAST. Select ``Swissprot`` as database and run. 

Once it finished, go to the ``Graphic summary`` tab, there you can see the different hits found and their corresponding alignment score.

Go to the ``Taxonomy`` tab.

>Q. Are you able to find REV proteins from human (HIV-2) and monkey (SIV).

Now check the ``Alignment`` tab. You should find numerous hits that correspond to REV proteins from different HIV-1 isolates, that have good e-values (e-values smaller than 0.001). Compare some of this hits to the ones that have e-values greater than 0.001.

>Q. List some differences

### Multiple alignments - Origin of HIV

[env_prot.fa](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/env_prot.fa) has 13 different protein sequences from isolates of HIV1, HIV2, chimpanzee (SIVCZ) and macaque monkey (SIVM1 and SIVML).

Go to [ClustalO](http://www.ebi.ac.uk/Tools/msa/clustalo/), the web interface of a multiple sequence alignment program. Upload the ``env_prot.fa`` file. Check that you are selecting ``protein`` as format and run with default parameters.

Once you have the results, click on ``Show colors``.

Remember that a summary of conservation is given below the sequences. 

 * **\*** indicates positions which have a single, fully conserved residue
 * **:** indicates positions with strong functional conservation, and 
 * **.** indicates positions with weaker functional conservation.

>Q. Can you conclude anything from this alignment in terms of the relationship of the proteins?

Select ``Phylogenetic Tree``. You will see the phylogenetic tree (evolutionary order) of your sequences.

>Q. What does this tree tell us about the phylogenetic relationship of HIV-1, HIV-2 and SIV?

When you've thought about the problem, you can read this brief [explanation](http://www.cbs.dtu.dk/dtucourse/cookbooks/gorm/phd.malign.phylo/HIV-phylogeny.php)

### Multiple alignments - HIV drug resistance

A number of drugs against HIV have been developed. One example is AZT which acts as an inhibitor to the reverse transcriptase (RT) encoded by the HIV genome. AZT binds to the active site of the RT and as a result blocks its polymerase activity. However, the mutation frequency of the HIV genome is very high, and resistance to AZT develops easily. This typically occurs by changing amino acids close to the active site so that the affinity for AZT is reduced.

The [rt_isolates.fa](https://github.com/marceladavila/Intro2Bioinformatics/blob/master/rt_isolates.fa) file contains amino acid sequences of the RT from AZT resistant as well as sensitive strains. 

Use [ClustalO](http://www.ebi.ac.uk/Tools/msa/clustalo/) again and make a multiple alignment of the RT isolates.

Examine closely the alignment. You should be able to identify two amino acid positions that have been mutated in all the AZT resistant strains. These mutations are responsible of their resistance to the drug. 

>Q. What are these positions and what are the amino acid changes?

### HIV-1 RT structure

[This](https://www.youtube.com/watch?v=RO8MP3wMvqg) is an animation describing in a simple manner the life cycle of the HIV virus and explains how the virus may be battled through inhibition of critical mechanisms. And [this](https://www.youtube.com/watch?v=h7V1eVwxV_c) other video explains in more detail the mechanism of action for the Reverse Transcriptase (RT) inhibitors in HIV treatment.

Now let's identify the key elements that are targeted to generate treatments for an HIV infection and understand how the HIV virus responds by creating resistance to these drugs.

[1RTD](https://www.ncbi.nlm.nih.gov/Structure/pdb/1RTD) is an X-ray crystallography structure of HIV-1 RT in complex with DNA. Open the link, this will take you to the ``Structure database`` at NCBI.  In the ``Molecular Graphic`` window, you will find a link to ``full feature viewer``, follow the link.

Under ``Sequences and Annotations``, you will see all the different molecules of ``1RTD``:

Two proteins:
 * chainA in light gray (1RTD_A). 
 * chainB in yellow (1RTD_B).  

Two nucleotide sequences:
 * the DNA-RNA complex, in blue and pink respectively (1RTD_E and 1RTD_F)

And some chemicals:
 * Four magnesium ions in green (1RTD_MG, 1RTD_MG2,1RTD_MG2 and 1RTD_MG4) that are needed to stabilize the structural conformation
 * A thyamine (T), that will be incorporated to the DNA by this machinery

Look at the structure from different angles by dragging the mouse while pressing its left button.

Let's clean the structure. Select ``1RTD_A`` in the right panel and click on:

```
Style -> Proteins -> Hide
```

Do the same with ``1RTD_B``. You now can easily see the DNA-RNA complex together with the MG and T molecules.

Let's put back chainA. Select ``` and then:

```
Style -> Protein -> Ribbon
```

You can see how the DNA-RNA complex is sitting along the protein guiding it to incorporate the thyamine. Let's focus on the "hand". Select ``1RTD_A`` from the ``Sequences and Annotations`` window, then click on:

```
Style -> Protein -> Hide
```

To highlight the "hand":

```
Select -> Advanced
```

In the new window fill in with the following values:

```
Select: .A:1-324
Name:   polymerase 
```

Click on ``Save Selection to Defined Sets``. To view our defined sets, click ``Select -> Defined Sets``, a new window will appear with all the different molecules. Scroll down and select ``polymerase``, then:

```
Style -> Protein -> Ribbon
Color -> Unicolor -> Red
```

To highlight the "Thumb", under the ``Select -> Advanced``, create a new selection:

```
Select: .A:245-324
Name:   thumb
```

Click on ``Save Selection to Defined Sets``. Under the ``Select sets`` window, select ``thumb`` and then:

```
Color -> Unicolor -> Yellow
```

Rotate the figure until you see the hand as in the figure:

***
<img src="https://github.com/bcfgothenburg/VT18/blob/master/rt3.PNG" width="30%">.
***

Let's add some catalytical aspartates, that are critical for the polymerase function. Under the ``Select -> Advanced``, create a new selection:

```
Select: .A:110,185,186
Name:   aspartates
```

Click on ``Save Selection to Defined Sets``. Under the ``Select sets`` window, select ``aspartates`` and then:

```
Style -> Protein -> Sphere
Color -> Unicolor -> Cyan
```

And finally, a key tyrosine that stabilizes the template-primer with a hydrogen bond. Under the ``Select -> Advanced``, create a new selection:

```
Select: .A:183
Name:   tyrosine
```

Click on ``Save Selection to Defined Sets``. Under the ``Select sets`` window, select ``tyrosine`` and then:

```
Style -> Protein -> Sphere
Color -> Unicolor -> Gray
```

See how all these key elements are situated close to each other, coordinating the elongation of the DNA-RNA complex.

In a previous exercise, you aligned RT sequences from AZT resistant strains using ClustalO. You identified two residues that are mutated in all three AZT resistant isolates. Highlight these positions in the structure.

>Q. How could these mutations interfere in the treatment of HIV?


### Well done! Now you have a general understanding about some of the basic analysis in Sequence Bioinformatics


***

### [Next: RNAseq](https://github.com/marceladavila/Intro2Bioinformatics/wiki/3_RNAseq)

### [Previous: Information Resources](https://github.com/marceladavila/Intro2Bioinformatics/wiki/1_Information_resources)

### [Home: Intro2Bioinformatics](https://github.com/marceladavila/Intro2Bioinformatics/wiki)

***

Created, 2019