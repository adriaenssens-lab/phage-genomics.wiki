# Phage genome annotation
For this practical session, you will need the complete genome is it was in the last step of the Day 1 tutorial, meaning 1 contig that is the complete genome, preferably in its correct orientation if it has defined ends. 


## 1️⃣ ORF calling
The first step in finding genes in genomes, is finding the Open Reading Frames (ORFs). There is currently no consensus on the definition of an ORF which can cause confusion. For the purposes of this training, an ORF is defined as a sequence of DNA in a single frame between a start codon and a stop codon. This means that each stretch of DNA can contain many different ORFs, many of which are nested within larger ORFs.  

### Optional exercise
Take the first 10,000 bp of your phage genome and use the NCBI tool [ORFfinder](https://www.ncbi.nlm.nih.gov/orffinder/) to delineate all possible ORFs in your genome.  
Use phage-appropriate parameters for the ORF length, genetic code and start codons.   
What happens when you change the parameters?  
Do the ORFs predicted here meet our definition of an ORF?
  
## 2️⃣ Assigning the Coding Sequences (CDSs)
A protein coding sequence is that section of the ORF delineated by a start codon and a stop codon. But for the CDS to encode actual proteins, there needs to be a bacterial ribosome-binding site (Shine Dalgarno sequence) upstream from the start codon. Look for the consensus sequence `AGGAGG`, or 4-mer or 5-mer permutations of this sequence, predicted in the majority of bacteriophages [(Krishnamurthy & Wang, 2018)](https://www.sciencedirect.com/science/article/pii/S0042682218300060).

Most annotation tools will combine the ORF calling and CDS calling in one tool, where the software makes the decisions for you. 

### Annotation with Pharokka
We will use the annotation tool [Pharokka](https://github.com/gbouras13/pharokka) which is our new favourite phage annotation tool. It is similar to prokka, a popular tool for bacterial genome annotation, but has gene callers, databases and annotations optimised for bacteriophages. 

We can install this programme easily with conda.   
```bash
#Create the environment
mamba create -n pharokka -c conda-forge -c bioconda pharokka

#Activate the environment
conda activate pharokka 
```
Pharokka uses specific databases to perform its annotations. We have already placed them in one of the folders, so you don't have to download a large file. The path is `/shared/team/db/pharokka/`. 

```bash
#Basic usage looks like this
pharokka.py -i <phage fasta file> -o <output directory> -d /shared/team/db/pharokka_db -t <threads> -g prodigal

#Invoke the help menu to look at all of the options
pharokka.py --help

#Ryan likes to modify -p and -l (especially when large numbers of genomes are concerned). It's also important to understand -g
``` 
Let's take some time looking at the output files!


## 3️⃣ Visualisation and optional manual curation

### Pharokka plotter
After annotating, we can visualise the annotations using pharokka_plotter.py

```bash
#Running the plotter
pharokka_plotter.py -i my_virus.fa -o my_virus_pharokka
```
`-i` corresponds to the fasta file and `-o` corresponds to the pharokka output directory we just made

Sometimes this script fails to properly find the input files. Instead of `-o` you may need to use `--gff` and `--genbank`

Can you customise the plot at all? For example, an informative title?

### Visualisation with UGene
I (Evelien) sometimes use [UniPro UGene](https://doc.ugene.net/wiki/display/UM38/Unipro+UGENE+User+Manual) for visualisation and data exploration. I am in no way affiliated with this programme, but do enjoy using it.  
  
#### Open the GenBank file
You may want to make a project specific for this workshop. Then open the `.gbk` file created by pharokka. This will automatically open 3 tracks in the UGene interface: the predicted features at the top, then a zoomed in track of the nucleotide sequence and the six translation frames with any annotations, and a list with features. 

#### Checking the orientation of the genome
If you haven't checked the orientation of the genome in a previous step, you can have a quick look with UGene. If there's a reference genome that has nucleotide similarity, you can use the dotplot feature. If you know what the first CDSs is and on what strand, you can also check those. Sometimes, opening the circularised genome has been an arbitrary decision taken by scientists a couple of decades ago, sometimes it's up to you. 

Here, we'll use the example of T4. The [2003 publication by Miller and colleagues](https://pubmed.ncbi.nlm.nih.gov/12626685/) describes: 
> Genes are listed sequentially as they appear in the GenBank file (accession no. AF158101), clockwise on the circular map (by convention) starting with the first base 5' of _rIIB_. 

Looking at TABLE 1 of that publication, we can see that _rIIB_ is encoded on the complementary strand. 

Now, we have to find the _rIIB_ gene, make sure that it in the reverse position (from right to left), find the start codon, take one base upstream and reopen the genome at that position. Once the correct coordinate is found, the genome can be reoriented using the `seqfu` suite of tools. 

```bash
# first I make the reverse complement, if it is necessary
seqfu rc T4.fasta > T4_rc.fasta

# then I am using the coordinate determined earlier to restart
seqfu rotate -i <integer> T4_rc.fasta > T4_rcr.fasta
```
If you've had to perform these actions, you will have to rerun pharokka to proceed to the next step. 

IMPORTANT: This method of reorienting the genome assumes that the assembly is otherwise correct and circular, i.e. no assembler-based repeats at the ends of the original contig and no missing sections. Use read mapping and - if necessary - PCR for verification. 


### [Optional] Curating the CDS annotations
⚠️ Download the latest `.gbk` file you made to your computer and open it in UGene as shown before. 

Take your time to scroll through the gene annotations in UGene. Zoom in to the predicted CDS so you can look for gaps. Verify that there aren't missing CDSs, by looking for unannotated stretches of sequence.   
Make a note of locations where regulatory features may be present, e.g in the 5' end of a genome with defined ends, or in the intergenic region between CDSs on opposite strands.

The changes you may make to CDS annotations can include:

* extending the CDS by choosing a different initiation codon
* reducing the size of the CDS by choosing a different initiation codon
* adding (a) small CDS(s) in an unannotated region



## 4️⃣ : Improving the functional annotations with Phold (maybe do this at the end of the day to run overnight. It's rapid with GPUs (~30 seconds) but it's very slow with CPU only and I assume we're all on CPU notebooks right now)

Once you have predicted the CDSs in your phage genome, you can refine and improve the functional annotations by using [Phold](https://github.com/gbouras13/phold). Phold is a powerful tool for predicting protein folds and performing structural homology searches, which can help annotate hypothetical proteins and those with no known function based on sequence similarity alone.

Phold works by identifying structural similarities between your phage proteins and known protein structures, providing additional functional information for hypothetical or poorly characterized genes.

```bash
# Create an environment and install Phold
mamba create -n phold -c conda-forge -c bioconda phold 

# Activate the environment
conda activate phold

#Usage requires the pharokka output as input
phold run -i my_phage_pharokka/my_phage.gbk  -o my_phage_phold -t 8 -d /shared/team/db/phold

#Having issues with finding the database? If so, can install it yourself using
phold install
```

Once this has finished, try running the `phold plot` function. It's similar to `pharokka_plotter.py`. You can then compare the two. Have any additional annotations been found?


  
## 5️⃣ Adding additional functional information

We can update the predictions manually by incorporating data from BLAST and from HMM searches. There are a couple of different ways of performing these searches:
1. Uploading your translated CDS sequences (.faa file) to [eggNOG mapper](http://eggnog-mapper.embl.de/). Choose "Proteins", upload your file and include your email address. No parameters need changing. This makes a useful excel or csv file for functional annotations of your sequences.
2. Using the BLAST interface of [NCBI](https://blast.ncbi.nlm.nih.gov/Blast.cgi). Make sure to limit your search to `viruses (taxid:10239)` or `Caudoviricetes (taxid:2731619)` for tailed phages, to reduce computational demands. The entire nucleotide or protein database can be used in cases where no homology is found, but might not yield a result. 
3. Using [HHPred](https://toolkit.tuebingen.mpg.de/tools/hhpred) or [HHBlits](https://toolkit.tuebingen.mpg.de/tools/hhblits) from the University of Tübingen Bioinformatics Toolkit
4. The [STEP3](https://step3.erc.monash.edu/) virion prediction tool from Monash University 

We can also add other information on features to the CDS annotations, such as prediction of transmembrane domains with [Phobius](https://phobius.sbc.su.se/), [TMHMM](https://services.healthtech.dtu.dk/services/TMHMM-2.0/), [DeepTMHMM](https://services.healthtech.dtu.dk/services/DeepTMHMM-1.0/) or signal peptides with [SignalP](https://services.healthtech.dtu.dk/service.php?SignalP-5.0). 

All changes can be made in UGene using the `add` button or the `edit` buttons to add new qualifiers, features or change the names. 

## 6️⃣ Regulatory elements
Regulatory elements do not have to be annotated in phage genomes for them to be deposited as complete genomes, but it is good practice to do so. 

### Terminators
We will use the programme [ARNold](http://rssf.i2bc.paris-saclay.fr/toolbox/arnold/index.php) to predict stem-loop structures that could represent rho-independent terminators. All you need to do is paste the nucleotide sequence of your phage genome in the webserver and click `Run`. 

The output is a simple text file with the stem-loop structure indicated in blue and red. You may want to narrow down the search results to 
    
* motifs found with both programmes
* motifs with a free energy lower than -10 kcal/mol
* motifs containing a poly-T tail
* motifs in intergenic regions
   
```bash
# Example output for phage T4
   3537  Rnamotif + CTTGAACAATAGCATGCTCATCATATTGGCGTGCaTATTTCTTAAAA -8.90
   4319  Rnamotif - TTTAAATAAAAGGCCTTCGGGCCTTTAGCTTTATG -7.30
   4320  Rnamotif + ATAAAGCTAAAGGCCCGAAGGCCTTTTATTTAAAA -6.40
   4931  Rnamotif + ATTTCTTTTCTTCGCCTTCGCGAAGGCGATATTTCTTACCG -9.40
   7093      Both + GTATTTGACATTGTCTGGAAATCAATTTCAGATGgTTTTTTCATTTG -5.50
  14821      Both - AATAAATTTAAGGACTCCTTCGGGAGTCCTTTTTCATTTAA -13.00
  14822      Both + TAAATGAAAAAGGACTCCCGAAGGAGTCCTTAAATTTATTCA NA
  15775  Rnamotif - TTTTATTACCTTTGATGGCATTAACAAGTGCCATTAATTTTTGTACCAT -8.40
  15831  Rnamotif + AGCTTTTACTATTTCTGCTATGGTAGGAATTTTACTCTGGA -4.80
  22200      Both - TTATCAGCGTGTAGGGGCAGTTTCTGCCCTTGaTATGTTTCCGAC -10.90
  23939      Both - GAATAAATCTAGGGACCTCCGGGTCCCTTTTTCACACAA -12.80
  27598  Rnamotif + AATCAGCAGCAGATTGGACAGCTGTCCAATCTTTTGAATACCA -11.30
  33712  Rnamotif - TAGGCATTTAGCTGGATATCATGGTTCAGTTTTATCTAAAA -4.70
``` 
Try it out for yourself. You can copy-paste the stem-loop sequence into the search field of UGene and use the `Add annotation` feature to include terminators. 

As far as we know, there are no tools looking for phage rho-dependent terminators. 

### Promoters
Promoters are tricky, because there can be multiple different promoter sequence motifs within one phage, e.g. early, middle & late, or phage-specific promoters recognised by the phage RNA polymerase (if it encodes one). If the bacterial promoter sequences are well characterised, you can use these. Otherwise, a pattern recognition search upstream of each CDSs works best to find new promoters. 
  
First, we'll need to extract the upstream sequences. We will use the script created by Andrea*

*Andrea's script vanished, so using one written by Ryan at 09:36 this morning (needs pharokka env, or other env with biopython to run) 
```bash
python /shared/team/masterclass/viral_genomics/scripts/getUpstreamFromGbk.py -i T4.gbk (or gbff) -o 100bp_upstream_T4_seqs.fa -l 100 
````

Then we can use the output file to search for patterns using [MEME](https://meme-suite.org/meme/). 
If all goes well, you will be able to find conserved ribosome binding site motifs and at least one putative promoter sequence. As with the terminators, you will now need to verify whether these promoters are logically situated given the location of the CDSs.  

## 7️⃣ Tidying up your GenBank file
### Adding source modifiers
A very important item on your to-do list for phage genomics, should be providing the correct metadata for each genome. This can be done by providing the necessary source modifiers in your GenBank file, or at the time of submission. A detailed overview of all the possible information to use and the correct qualifiers, can be found [on the INSDC website](https://www.insdc.org/documents/feature-table#7.3).

### Removing unwanted information from GenBank files
Prokka and other tools often add additional qualifiers to each of the features (genes, CDSs, tRNAs etc.) that are identified. There's a debate on whether that's "polluting the GenBank file" or being thorough in reporting information. We're not getting involved, as long as you don't add the additional information in the `/product` or `/gene` descriptions.   
  
Any of the qualifiers can be edited or removed manually in either UGene or a text editor. Here, we'll show a way to systematically delete a set of qualifiers using `grep` on the command line. 

```bash
# we want to get rid of all the lines starting with /inference
grep -v "/inference" PROKKA_T4.gbk > clean.gbk
```

## 8️⃣ Submission to INSDC

At this point, we're suggesting you check out the guidance by NCBI in the [The GenBank Submissions Handbook](https://www.ncbi.nlm.nih.gov/books/NBK51157/). We hope to update this with more practical tips and tricks soon. 

## :nine: Comparing Other Annotation Pipelines

While Pharokka is a phage-optimised tool, you may want to try other general annotation tools like Prokka and Bakta. Both of these tools are widely used for bacterial genomes but can also be used for phage genomes, providing alternative annotations for comparison.

**Option 1: Annotation with Prokka**

[Prokka](https://github.com/tseemann/prokka) is a popular tool for prokaryotic genome annotation and can be applied to bacteriophages. It uses a comprehensive set of databases and gene callers, and although it is not phage-specific, it can still provide useful annotations for phage genomes.

Prokka can be easily installed using conda:

```bash
mamba create -n prokka -c conda-forge -c bioconda -c defaults prokka
conda activate prokka

#The most basic usage looks like this...
prokka --outdir my_phage_prokka assemblies/my_phage.fa

#Inspect the output. Have many things been annotated? If not, try adding HMMs for a specific viral database
prokka --hmms /shared/team/db/PHROGs/all_phrogs.hmm --outdir my_phage_prokka assemblies/my_phage.fa

#Has that changed anything?
```

**Option 2: Annotation with Bakta**

Prokka has more recently been succeeded by [Bakta](https://github.com/oschwengers/bakta), another great and lightweight tool for annotating prokaryotic genomes.

Installation, again, is nice and simple.

```bash
mamba create -n bakta -c conda-forge -c bioconda bakta

conda activate bakta

#With basic usage looking like this...
bakta --db /shared/team/db/bakta/db --output my_phage_bakta assemblies/my_phage.fa

#Use the help menu again. Are there any parameters you want to change?
```

Compare the annotations of all the tools we've used. Which one do you think has worked best? Why?

## :one: :zero: Identifying ARGs and Virulence Factors with Abricate

[Abricate](https://github.com/tseemann/abricate) is a tool for detecting antimicrobial resistance genes (ARGs) and virulence factors by scanning nucleotide sequences against various databases. It’s widely used for bacterial and phage genomes to assess potential pathogenicity or resistance factors.

Install Abricate via conda:

```bash
mamba create -n abricate -c conda-forge -c bioconda abricate
conda activate abricate
```

Check everything is there:

```bash
abricate --check
abricate --list
```

And run abricate for ARGs and virulence factors (note that you may need to specify the db for virulence factors):

```bash
abricate my_phage.fa >abricate_results.tsv
```

## :one: :one: Visualising GenBank files with Clinker

[Clinker](https://github.com/gamcil/clinker) is a powerful tool for visualising and comparing GenBank files, enabling you to quickly identify synteny and structural similarities across phage genomes.

```bash
mamba create -n clinker -c conda-forge -c bioconda clinker-py
conda activate clinker
```

It can be used on multiple or individual GenBank format files as such:

```bash
#One file
clinker my_phage.gbff (or maybe gbk) -p my_plot.html

#Many files
clinker genbank_files_directory/*.gbff (or maybe gbk) -p comparison_plot.html
```

Maybe you can include the archetypal T4 and T7 in your comparisons? How similar are our lab phages to the reference genomes? [NC_000866](https://www.ncbi.nlm.nih.gov/nuccore/NC_000866.4) and [NC_001604](https://www.ncbi.nlm.nih.gov/nuccore/NC_001604.1). I've put their genbank files into: `/shared/team/db/reference_phages` so you can copy these files into your own directories for comparison (don't worry about annotating them, they should have the annotations already).

Maybe annotate and include one of the assemblies too? Do the Illumina and Nanopore T7 assemblies have the same predicted genes?

Another visualisation tool which Ryan likes (more recent) is [lovis4u](https://github.com/art-egorov/lovis4u). This is really useful for comparing conserved genome structures between related phages. Can be installed as such:

```bash
mamba create -n lovis4u -c conda-forge -c bioconda lovis4u
conda activate lovis4u
```

There's a nice [example-driven guide](https://art-egorov.github.io/lovis4u/ExampleDrivenGuide/cmd_guide/) in their documentation- can you follow one of these to make a nice plot of T4/T7? Maybe even compare different assemblies/annotations of the same genome? Are there differences...?