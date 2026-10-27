## 1. Preparing Your CLIMB Workspace for Genome Annotation

We will continue working with the T7 genome assembled during Day 1. Run all relative-path commands from your personal workspace (`/shared/team/users/your_username`). The `INPUT_2026/` symbolic link provides access to the shared reads, while `Results/T7/` holds your own files.


💡 **Note:** To save time and computational resources during this workshop, we will use bioinformatics tools and Conda environments that have already been installed on CLIMB, rather than installing them individually. This allows us to focus on running the analyses and interpreting the results.

### 1.1. Return to your workspace

Open a Terminal in CLIMB JupyterLab. Replace `your_username` with your actual workspace name:

```bash
cd /shared/team/users/your_username
pwd
ls
```


### 1.2. Explore the results hierarchy

Before starting Day 2, let's explore the files and directories created during Day 1.

First, return to your workspace and list the results:

```bash
cd /shared/team/users/your_username

ls Results/T7/
```

We can use `find` to list the directories within our results folder:

```bash
find Results/T7/ -maxdepth 3 -type d
```

For a clearer view, we can use `tree`, which displays files and directories in a hierarchical structure.

**If `tree` is available in your active environment**, check its version (the preceding `find` command works without `tree`):

```bash
conda activate /shared/team/users/arezoo/conda/alignment_env

tree --version
```

Display the directory structure:

```bash
tree -L 3 Results/T7/

#OR

tree -L 4 Results/T7/
```


Your Day 1 workspace may resemble:

```text
Results/T7/
├── Assemblies/
│   ├── T7_shovill/
│   │   ├── contigs.fa
│   │   └── T7_final.fasta
│   ├── T7_flye/
│   │   └── assembly.fasta
│   └── T7_unicycler/
│       └── assembly.fasta
├── SeqFu/
├── fastp/
├── Kraken2/
│   ├── Illumina/
│   └── Nanopore/
├── MultiQC/
│   ├── Illumina/
│   └── Combined/
├── NanoPlot/
├── Filtlong/
└── PhageTerm/
```

> **Remember:** The contents of your `Results/T7/` directory depend on which Day 1 exercises you completed. Optional analysis folders may not be present.


💡 **What do the commands and options mean?**

| Command / option | Explanation |
|---|---|
| `pwd` | Displays your current working directory |
| `ls` | Lists files and directories |
| `find` | Searches for files or directories |
| `-maxdepth 3` | Limits the search to three directory levels |
| `-type d` | Displays directories only |
| `tree` | Displays files and directories as a hierarchy |
| `-L 3` | Limits the tree display to three levels |

> **Remember:** The contents of your `Results/T7/` directory depend on which Day 1 exercises you completed. Optional analysis folders may not be present.
>

### 1.3. Select the T7 genome for annotation

During Day 1, we assembled the T7 Illumina reads using Shovill and prepared a final FASTA for subsequent analysis. **Everyone will use the same file name for Day 2:**

`Results/T7/Assemblies/T7_shovill/T7_final.fasta`

First, return to your workspace, create the annotation output folder, and check that the selected genome exists:

```bash
cd /shared/team/users/your_username
mkdir -p Results/T7/Annotation

#copy your T7_final.fasta to Results/T7/Annotation
cp /your/path/T7_final.fasta  Results/T7/Annotation

ls -lh Results/T7/Annotation

#Output

Results/T7/Annotation/T7_final.fasta
```


All subsequent commands use this same relative path directly, so no additional shell variable is needed.

| Command / option | Explanation |
|---|---|
| `mkdir -p` | Creates the annotation directory if it does not already exist |
| `ls -lh` | Confirms that the file is present and displays its size |
| `grep '^>'` | Displays FASTA sequence headers so you can check how many sequences are present |
| `Results/T7/Assemblies/T7_shovill/T7_final.fasta` | Relative path to the Day 1 T7 genome in your workspace |

> **Important:** `T7_final.fasta` is the genome prepared during Day 1. There is **no need to extract `contig00001`, rename the FASTA using your initials, or create another copy** for Day 2. Check that the file contains the intended T7 sequence before annotation. If you open a new terminal or `tmux` session, return to your workspace before running the relative-path commands.


---
---

## 2. Understanding Open Reading Frames (ORFs) and Coding Sequences (CDSs)

The first step in identifying potential protein-coding genes is to locate **open reading frames (ORFs)**.

An ORF is a region of a nucleotide sequence that could potentially encode a protein. For this workshop, we will define an ORF as a stretch of DNA within a single reading frame that begins with a possible **start codon** and ends with an in-frame **stop codon**, without containing another in-frame stop codon.

In bacteria and many bacteriophages, common start codons include **ATG, GTG and TTG**, while the stop codons are **TAA, TAG and TGA**.

Because DNA is double-stranded and the nucleotide sequence can be read in three different frames on each strand, there are **six possible reading frames** in total.

However, **not every ORF represents a genuine protein-coding gene**. Some ORFs occur by chance, while others may overlap with neighbouring genes. Gene-prediction tools therefore consider additional evidence beyond start and stop codons when identifying likely coding sequences.

### 2.1. Exploring ORFs with NCBI ORFfinder

Before using an automated phage genome annotation pipeline, let's explore how potential ORFs are identified using [NCBI ORFfinder](https://www.ncbi.nlm.nih.gov/orffinder/).

We will use the **first 10,000 base pairs (bp)** of the T7 genome assembled from Illumina short reads using Shovill during Day 1.

> 💡 **Note:** The first 10,000 bp refer to the beginning of our assembled T7 sequence, which may not correspond to the biological start of the phage genome. This does not affect our aim of exploring ORFs, although genes crossing the selected region's boundaries may be incomplete.


#### Step 1 — Prepare the INPUT sequence

Our INPUT genome is the final T7 sequence prepared from the Shovill assembly during Day 1:

`Results/T7/Annotation/T7_final.fasta`

**Note:** All students use `T7_final.fasta` from their own workspace. It was prepared during Day 1 and should not be renamed for this exercise.


First, return to your workspace:

```bash
cd /shared/team/users/your_username
```

We will create a smaller FASTA file containing the first 10,000 bp of this genome.

Run:

```bash
{
  echo ">T7_first_10000bp"
  grep -v '^>' Results/T7/Annotation/T7_final.fasta | tr -d '\n\r' | head -c 10000
  echo
} > Results/T7/Annotation/T7_first_10000bp.fasta
```

This creates a new FASTA file without modifying the original T7 assembly. It assumes `Results/T7/Assemblies/T7_shovill/T7_final.fasta` contains the single selected T7 sequence from Day 1.

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `echo` | Prints text, here used to create a FASTA header and final newline |
| `grep -v '^>'` | Excludes FASTA header lines |
| `tr -d '\n\r'` | Removes line breaks from the nucleotide sequence |
| `head -c 10000` | Selects the first 10,000 characters |
| `>` | Redirects output to a new file |

**Check the extracted sequence**

Activate the Conda environment containing SeqFu:

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

Check the FASTA file:

```bash
seqfu stats Results/T7/Annotation/T7_first_10000bp.fasta
```

The output should report **one sequence containing 10,000 bp**.

You can also check its header:

```bash
grep '^>' Results/T7/Annotation/T7_first_10000bp.fasta
```

Expected output:

```text
>T7_first_10000bp
```

💡 **Remember:** We are analysing only part of the assembled genome. An ORF extending beyond the selected 10,000 bp region may be incomplete.

#### Step 2 — Explore the sequence using NCBI ORFfinder

1. Open [NCBI ORFfinder](https://www.ncbi.nlm.nih.gov/orffinder/) in your web browser.
2. In the CLIMB JupyterLab file browser, locate `Results/T7/Annotation/T7_first_10000bp.fasta`.
3. Open the FASTA file and copy its contents, including the sequence header, into ORFfinder.
4. Select **genetic code 11 (Bacterial, Archaeal and Plant Plastid)**, appropriate for our T7 genome.
5. Examine the available settings for minimum ORF length and start-codon requirements.
6. Run ORFfinder to identify potential ORFs in the sequence.

ORFfinder displays predicted ORFs across the six reading frames, allowing us to examine their positions, lengths and orientations.

#### Step 3 — Investigate how parameters affect ORF prediction

Repeat the analysis after changing one parameter at a time, such as the minimum ORF length or start-codon requirements.

**Questions to consider:**

❓ What happens when you change the parameters?

❓ Do all the predicted ORFs meet our definition of an ORF?

❓ Can you identify overlapping ORFs or ORFs located on opposite DNA strands?


💡 **Key concept:** Identifying an ORF does not establish that it is a genuine gene. Some ORFs occur by chance, and additional evidence is needed to identify likely protein-coding regions.

### 2.2. From ORFs to Coding Sequences (CDSs)

A **coding sequence (CDS)** is a region of DNA predicted or identified as encoding a protein, typically extending from a translation start codon to a stop codon.

Although an ORF represents a potential protein-coding region, **not every ORF is a genuine CDS**. Predicted coding sequences may require further assessment to confirm their boundaries and biological relevance.

For a CDS to produce a protein, the host's translation machinery must recognise an appropriate translation-initiation site. In many bacteria and bacteriophages, this process is facilitated by a **ribosome-binding site (RBS)**, often containing a *Shine–Dalgarno (SD) sequence* located upstream of the start codon.

The commonly recognised Shine–Dalgarno consensus sequence is `AGGAGG`, although shorter and variant motifs may also occur. These sequences can provide supporting evidence for translation initiation, but **not all protein-coding genes require a recognisable Shine–Dalgarno sequence**, as alternative translation-initiation mechanisms also exist ([Krishnamurthy & Wang, 2018](https://www.sciencedirect.com/science/article/pii/S0042682218300060)).

This distinction is particularly important for bacteriophages, whose compact genomes often contain short, closely spaced or overlapping genes.

### 2.3. Predicting Protein-Coding Genes in Bacteriophages

Most automated genome annotation pipelines combine **ORF identification and CDS prediction**, using computational approaches to distinguish likely protein-coding regions from ORFs occurring by chance.

Gene-prediction tools may evaluate several features:

| Feature | What does it tell us? |
|---|---|
| **Start and stop codons** | Help define potential coding-region boundaries |
| **Coding potential** | Identifies nucleotide and codon-usage patterns associated with protein-coding sequences |
| **Gene length and organisation** | Helps assess the arrangement of predicted genes, including short or overlapping CDSs |
| **Translation-initiation signals** | May provide additional evidence supporting a predicted gene start, depending on the tool |

Several tools are available for predicting coding sequences:

| Tool | Description |
|---|---|
| [PHANOTATE](https://github.com/deprekate/PHANOTATE) | Developed specifically for bacteriophage genomes, including compact genomes with overlapping genes |
| [Prodigal](https://github.com/hyattpd/Prodigal) | A widely used prokaryotic gene-prediction tool that can also be applied to phage genomes |
| [Pyrodigal](https://github.com/althonos/pyrodigal) | A Python implementation of Prodigal, supporting additional gene-prediction workflows |

Different gene predictors may identify different numbers of CDSs, even when analysing the same genome. Therefore, **a larger number of predicted genes does not necessarily mean a more accurate annotation**.

It is also important to distinguish between two related processes:

- **Structural annotation** identifies genomic features, including the locations, boundaries and orientations of predicted coding sequences.
- **Functional annotation** attempts to assign biological roles to predicted proteins, often through comparisons with characterised sequences or protein families.

---
---
## 3. Automated Phage Genome Annotation with Pharokka

### 3.1. Introducing Pharokka

We will use [Pharokka](https://github.com/gbouras13/pharokka), a bioinformatics pipeline specifically developed for **bacteriophage genome annotation**.

Pharokka is similar in purpose to [Prokka](https://github.com/tseemann/prokka), a widely used genome annotation tool originally developed for bacteria. However, Pharokka incorporates gene predictors, reference databases and functional annotation approaches optimised for bacteriophages.

Pharokka combines several analytical steps, including:

- **Gene prediction** — Identifying potential protein-coding sequences using tools such as PHANOTATE.
- **Functional annotation** — Comparing predicted proteins with phage protein families in databases such as PHROGs.
- **Additional feature identification** — Searching for features such as tRNAs and CRISPR arrays, where applicable.
- **Genome annotation output** — Producing files containing predicted genes, functional assignments and genomic coordinates.

Pharokka uses [PHROGs](https://phrogs.lmge.uca.fr/), a database of *Prokaryotic Virus Remote Homologous Groups*, to help assign functions to predicted phage proteins.

Some coding sequences may remain annotated as **hypothetical proteins** because their biological functions cannot be confidently determined from the available evidence.

### 3.2. Activating the Pharokka Environment

💡 **Note:** To save time and computational resources during this workshop, we will use bioinformatics tools and Conda environments that have already been installed on CLIMB, rather than installing them individually.

Pharokka is available in the shared annotation environment.

If you have switched to another environment since Section 1, activate it again:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

Check the installed version:

```bash
pharokka --version
```

The shared environment was tested with **Pharokka v1.10.1**.

You can explore the available options using:

```bash
pharokka run --help
```

Pharokka also requires reference databases for functional annotation. These have already been downloaded and are available at:

`/shared/team/db/pharokka`

Therefore, **you do not need to download the databases separately**.

### 3.3. Annotating Our T7 Phage Genome

We will annotate the **T7 genome assembled from Illumina short reads using Shovill** during Day 1.

Our INPUT FASTA file is:

`Results/T7/Annotation/T7_final.fasta`

First, return to your workspace:

```bash
cd /shared/team/users/your_username
```

Run Pharokka:

```bash
pharokka run \
  -i Results/T7/Annotation/T7_final.fasta \
  -o Results/T7/Annotation/T7_Pharokka \
  -d /shared/team/db/pharokka \
  -t 4 \
  -p T7
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `pharokka run` | Runs the Pharokka genome annotation pipeline |
| `-i Results/T7/Assemblies/T7_shovill/T7_final.fasta` | Specifies the INPUT T7 genome in FASTA format |
| `-o` | Specifies the output directory |
| `-d` | Specifies the directory containing the Pharokka databases |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the prefix used to name output files |
| `-g` | Selects the gene predictor; the default is PHANOTATE for this analysis |

By default, Pharokka uses **PHANOTATE** to predict protein-coding genes in our T7 genome.

Other gene-prediction methods are available, including Prodigal and related approaches. We will discuss why different gene predictors may produce different results in an optional comparison exercise.

💡 **Remember:** The `\` character at the end of each command line tells Bash that the command continues on the next line.

⚠️ **Important:** Do not add the `--dnaapler` option for this exercise. This option can automatically reorient the assembled sequence, but T7 has a linear genome with defined biological termini. Genome orientation and physical genome ends should be considered separately.

Check that the output directory was created:

```bash
ls -lh Results/T7/Annotation/T7_Pharokka/
```

You can also check whether a log file was generated:

```bash
find Results/T7/Annotation/T7_Pharokka -maxdepth 1 -type f -name "*.log"
```

💡 Pharokka generates several output files containing different types of annotation information. **Some important files include:**


| File or extension | What does it contain? | What can we use it for? |
|---|---|---|
| `.gbk` | GenBank file containing the genome sequence, predicted genes and their annotations. | Visualising the annotated genome using **GenBankViz** or other genome browsers. |
| `.gff` | GFF3 file containing gene coordinates, orientations and annotations. | Genome visualisation and downstream genomic analysis. |
| `.faa` | FASTA file containing the **amino acid sequences** of predicted protein-coding genes (CDSs). | Protein similarity searches (BLASTp), functional analysis and protein phylogenetics. |
| `.ffn` | FASTA file containing the **nucleotide sequences** of predicted CDSs. | DNA sequence comparisons and nucleotide-based analyses. |
| `_cds_final_merged_output.tsv` | Combined functional annotation results, including PHROGs and other database matches. | Investigating predicted gene functions and identifying hypothetical proteins. |
| `_cds_functions.tsv` | Summary of predicted CDSs and their functional categories. | Understanding the overall functional composition of the phage genome. |
| `_length_gc_cds_density.tsv` | Genome length, GC content and coding density. | Examining basic genome characteristics. |
| `.tbl` | Feature table containing annotations formatted for NCBI submission. | Preparing genome submissions to GenBank. |
| `terL.faa` / `terL.ffn` | Amino acid or nucleotide sequences of predicted terminase large subunits, if identified. | Investigating phage evolutionary relationships using terminase sequences. |
| `.log` | Record of the annotation process and program messages. | Troubleshooting and checking whether the analysis completed successfully. |

**Remember:**

- **`.faa` = amino acid sequences (proteins).**
- **`.ffn` = nucleotide sequences of predicted genes (DNA).**
- **`.gbk` = genome sequence together with its annotations.**
- **`.tsv` = tab-separated table that can be opened in Excel or a text editor.**

> **Note:** Not every output will contain results. For example, `terL.faa` may be empty if no terminase large subunit was identified. Additional files may be generated depending on the Pharokka version and options used.

#### Try it Yourself!

1. Open your Pharokka output directory in CLIMB JupyterLab.
2. Identify the `.gbk`, `.faa`, `.ffn` and `.gff` files.
3. Open the `.faa` and `.ffn` files using the text editor. What differences can you see?
4. Open `_cds_final_merged_output.tsv` and examine the predicted gene functions.
5. Locate the `.gbk` file. We will use this file in the next exercise to visualise the annotated T7 genome using [GenBankViz](https://linsalrob.github.io/GenBankViz/).

Let's take some time to examine the output files!

First, display the genome statistics:

```bash
cat Results/T7/Annotation/T7_Pharokka/T7_length_gc_cds_density.tsv
```

Next, examine the functional annotation summary:

```bash
cat Results/T7/Annotation/T7_Pharokka/T7_cds_functions.tsv
```

Finally, count the predicted coding sequences in the GFF file:

```bash
awk -F '\t' '$3 == "CDS" {n++} END {print "Predicted CDS:", n+0}' \
  Results/T7/Annotation/T7_Pharokka/T7.gff
```

💡 During our test, Pharokka identified **59 predicted CDSs** in the 39,905 bp T7 assembly, including **24 CDSs classified as having unknown functions**.

Your results may differ if you use a different assembly or gene-prediction method.

**Optional: Questions to consider:**

❓ How many coding sequences were predicted?

❓ How many proteins were assigned a putative function?

❓ How many remain classified as having unknown functions?

❓ What proportion of the genome is predicted to encode proteins?

❓ Why might some predicted proteins remain uncharacterised?


💡 **Key concept:** Automated genome annotation produces predictions based on computational evidence. A predicted CDS or assigned protein function is not necessarily experimentally validated.


### :bulb: Alternative: Phage Annotation Using a Web Server

If you encounter problems running **Phold on CLIMB**, you can use the [Phage Annotation Server](https://phage-annotation.org/) instead.

This free, browser-based platform allows us to annotate bacteriophage genomes without installing additional software.

The server combines three complementary tools:

| Tool | Purpose |
| --- | --- |
| **Pharokka** | Predicts genes and assigns functions using phage-specific databases, including PHROGs. |
| **Phold** | Uses protein structure comparisons to identify possible functions that sequence-based methods may have missed. |
| **Phynteny** | Uses gene neighbourhood information to predict functions for genes that remain uncharacterised. |

The tools run sequentially: **Pharokka → Phold → Phynteny**.

#### Try it Yourself!

1. In CLIMB JupyterLab, navigate to your final assembled T7 genome:

   ```text
   Results/T7/Annotation/T7_final.fasta
   ```

2. Right-click `T7_final.fasta` and select **Download** to save it to your computer.

3. Open the [Phage Annotation Server](https://phage-annotation.org/) in your browser.

4. Upload your `T7_final.fasta` file, keep the default settings and submit the analysis.

5. Once completed, explore the annotation results and download the annotated **GenBank (.gbk)** file.

#### Questions to Consider

❓  How many coding sequences (CDSs) were identified?

❓  Which genes have known functions?

❓  Did Phold or Phynteny assign possible functions to previously uncharacterised proteins?

❓  Can you identify genes involved in DNA replication, genome packaging or phage assembly?



---
---
## 4. Understanding and Visualising Genome Annotation Results

After annotating our T7 genome with Pharokka, we can explore the predicted coding sequences (CDSs), examine their potential functions and visualise how genes are organised across the genome.

Genome visualisation is particularly useful for identifying gene orientation, overlapping CDSs, regions containing hypothetical proteins and potential areas requiring further investigation.



### 4.1. Visualising the Genome with Pharokka Plotter

Pharokka includes a plotting function that generates a graphical representation of the annotated genome. The genome map displays predicted genes, their positions and orientations, and their assigned functional categories. The plotting function is included in our existing `annotation_tools` environment, so no additional installation is required.

If necessary, reactivate the environment:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

**Generate the T7 genome map:**

```bash
pharokka plot \
  -i Results/T7/Annotation/T7_final.fasta \
  -o Results/T7/Annotation/T7_Pharokka \
  -p T7 \
  -n T7_genome_map \
  -t "Escherichia phage T7"
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `pharokka plot` | Generates a genome map from Pharokka annotation results |
| `-i Results/T7/Assemblies/T7_shovill/T7_final.fasta` | Specifies the original T7 genome FASTA file |
| `-o` | Specifies the directory containing the Pharokka annotation results |
| `-p T7` | Uses the same filename prefix as the Pharokka annotation |
| `-n T7_genome_map` | Specifies the name of the resulting plot |
| `-t` | Adds a descriptive title to the genome map |

Check that the plot was generated:

```bash
ls -lh Results/T7/Annotation/T7_Pharokka/*.png
```

💡 **Note:** During testing, Pharokka Plotter produced a warning concerning `min_range` and `max_range` in its GenBank parser. The warning did not prevent successful generation of the genome map.

#### Customising the genome map

We can modify the plot to make it more informative and easier to interpret.

For example, you can try a more informative title:

```bash
pharokka plot \
  -i Results/T7/Annotation/T7_final.fasta \
  -o Results/T7/Annotation/T7_Pharokka \
  -p T7 \
  -n T7_genome_map_custom \
  -t "T7 genome annotation and hypothetical proteins"
```

You can explore additional plotting options using:

```bash
pharokka plot --help
```

Use `pharokka plot --help` to examine further options. If the required annotation files cannot be found automatically, check the file paths and the arguments supported by the installed version.

💡 **Key concept:** Genome maps provide a useful overview of gene organisation, but they do not establish the accuracy of every predicted gene or functional assignment.

### 4.2. Visualising the Genome Annotations with GenBankViz

We can explore the predicted genes and their functions using GenBankViz, a free, browser-based genome visualisation tool.

GenBankViz does not require software installation, making it particularly useful for exploring genome annotations directly from your own computer.

**Website:** [GenBankViz](https://linsalrob.github.io/GenBankViz/)

💡  Try it Yourself!

### 4.3. Exploring Annotated Genomes with UGENE — **Optional**

[Unipro UGENE](https://ugene.net/) is a free, open-source bioinformatics application used to visualise and explore biological sequences and their annotations.

Unlike Pharokka Plotter, which generates a static genome map, UGENE provides an **interactive environment** for examining individual CDSs and other genomic features.

UGENE can display the nucleotide sequence, predicted annotations and translation reading frames, making it particularly useful for examining gene boundaries and investigating regions of interest.

#### Step 1 — Open the annotated genome

Pharokka generated an annotated GenBank file:

`Results/T7/Annotation/T7_Pharokka/T7.gbk`

Download this file from the CLIMB JupyterLab file browser to your computer.

💡 Optional: Visit the [UGENE website](https://ugene.net/) to download and install the application on your computer.

1. Open UGENE.
2. Create a new project for the workshop, if desired.
3. Open the downloaded `T7.gbk` file.
4. Explore the sequence and annotation views.

UGENE allows you to examine several types of information, including:

| View | What can we examine? |
|---|---|
| **Annotation view** | Predicted genomic features, including CDS locations and orientations |
| **Nucleotide sequence** | The DNA sequence underlying the annotated features |
| **Translation frames** | Potential protein translations across the six reading frames |
| **Feature list** | Annotation names, coordinates and associated information |

The arrangement of these views may vary depending on the version of UGENE and the selected display settings.

### 4.4. Checking the Orientation of the T7 Genome — Optional

Genome orientation is an important consideration when comparing newly assembled phage genomes with reference sequences.

During genome assembly, a DNA sequence may be reconstructed in either orientation. Therefore, an assembled genome may be represented as the **reverse complement** of its reference sequence, even when both represent the same underlying genome.

For this exercise, we will compare our assembled T7 genome with the reference sequence of [*Escherichia* phage T7 (NC_001604.1)](https://www.ncbi.nlm.nih.gov/nuccore/NC_001604.1).

#### Step 1 — Examine the annotated genome in UGENE

Open the `T7.gbk` file generated by Pharokka.

Examine the predicted coding sequences (CDSs) and their strand orientations.

**Questions to consider:**

- ❓ Are most predicted CDSs located on the forward (+) or reverse (−) strand?
- ❓ How does the direction of the predicted genes compare with the T7 reference genome?
- ❓ Does a difference in orientation necessarily indicate an assembly error?

#### Step 2 — Compare the Assembled Genome with the Reference (Optional)

If you have downloaded the T7 reference genome during Day 1, you can use UGENE's **dotplot** feature to compare the assembled sequence with the reference.

The dotplot can help reveal whether the sequences are aligned in the same orientation or as reverse complements.

Alternatively, we can inspect the alignment results generated during Day 1 using Minimap2.

A reverse-complement alignment does not necessarily indicate an incorrect assembly. It may simply reflect how the assembler represented the nucleotide sequence.

#### Step 3 — Understanding Reverse Complementation (Optional)

If an assembled sequence is found to be in the reverse-complement orientation relative to the reference, SeqFu can generate its reverse complement.

First, activate the environment containing SeqFu:

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

For example:

```bash
seqfu rc Results/T7/Annotation/T7_final.fasta > Results/T7/Assemblies/T7_shovill/T7_reverse_complement.fasta
```

This creates a new FASTA file without modifying the original assembly.

**What does `seqfu rc` do?**

It reverses the nucleotide sequence and replaces each base with its complementary nucleotide (A ↔ T and G ↔ C), producing the same double-stranded DNA sequence represented in the opposite orientation.

⚠️ **Important:** T7 has a **linear genome with terminal repeats and defined physical termini**. Reverse complementation changes how the sequence is represented but does not, by itself, identify or validate the biological genome ends.

Unlike circular genome sequences, the T7 genome should not be arbitrarily rotated to a new starting coordinate, as this could create an artificial junction.

If the genome sequence is reverse-complemented, any existing annotations must also be transformed or regenerated to reflect the new coordinates and strand orientations.

💡 **Key concept:** Genome orientation, sequence completeness and physical genome termini are related but distinct considerations. A genome may align in the reverse-complement orientation without being incorrectly assembled.

---
---
## 5. 🧠 Improving Functional Annotations with Phold — Advanced Optional

After predicting coding sequences (CDSs) and assigning potential protein functions using Pharokka, we can attempt to improve the annotations of proteins whose functions remain unknown.

[Phold](https://github.com/gbouras13/phold) is a bioinformatics tool that uses predicted protein structural information and structural similarity searches to help identify potential functions of bacteriophage proteins.

Unlike approaches that primarily rely on amino acid sequence similarity, Phold can detect relationships between proteins based on their predicted structural features, even when their sequences are relatively divergent.

This can be particularly useful for investigating **hypothetical proteins**, which are common in bacteriophage genomes.

💡 **Note:** Phold can use GPU acceleration to speed up its analyses. In this workshop, we will use the CPU-based approach. Although our T7 test completed in approximately two minutes, larger analyses may take longer. You may wish to start this optional activity towards the end of the workshop.

### 5.1. 🧠 Introducing tmux: Keeping Analyses Running

Some bioinformatics analyses take considerable time to complete. If you close your terminal or lose your connection to CLIMB, a process running directly in that terminal may be interrupted.

[tmux](https://github.com/tmux/tmux/wiki) is a terminal multiplexer that allows you to create persistent terminal sessions.

This means you can **disconnect from a terminal session without stopping the analysis** and return to it later.

#### Step 1 — Start a tmux session

In your CLIMB JupyterLab Terminal, run:

```bash
tmux new -s phold
```

This creates a new tmux session called `phold`.

You are now working inside the tmux session.

#### Step 2 — Activate the annotation environment

A new tmux session may not automatically use the same Conda environment as your original terminal.

Activate the shared annotation environment:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

Return to your workspace:

```bash
cd /shared/team/users/your_username
```

The same workspace command is used inside and outside `tmux` (replace `your_username` with your own username).

💡 **Remember:** Your normal JupyterLab Terminal and your tmux session can have different active Conda environments. Always check which environment is active before running an analysis.

### 5.2. 🧠 Running Phold on Our T7 Genome

Phold can use the annotated GenBank file generated by Pharokka as its INPUT.

Our INPUT file is:

`Results/T7/Annotation/T7_Pharokka/T7.gbk`

The shared Phold databases are already installed at:

`/shared/team/db/phold`

Therefore, no additional installation or database download is required.

Run the following command **inside your tmux session**:

```bash
phold run \
  -i Results/T7/Annotation/T7_Pharokka/T7.gbk \
  -o Results/T7/Annotation/T7_Phold \
  -d /shared/team/db/phold \
  -t 4 \
  -p T7 \
  --cpu \
  --hyps
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `phold run` | Runs the Phold functional annotation workflow |
| `-i` | Specifies the annotated GenBank INPUT file |
| `-o` | Specifies the output directory |
| `-d` | Specifies the shared Phold database directory |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the output filename prefix |
| `--cpu` | Runs Phold using CPU resources rather than GPU acceleration |
| `--hyps` | Focuses the structural annotation analysis on hypothetical proteins |

Using `--hyps` allows us to concentrate on proteins for which Pharokka did not assign a confident functional annotation.

### 5.3. 🧠 Detaching and Returning to Your tmux Session

While Phold is running, you can detach from tmux without terminating the analysis.

To detach, press:

**`Ctrl + B`**, release both keys, then press **`D`**.

You will return to your normal terminal, while the analysis continues inside tmux.

To see your existing sessions:

```bash
tmux ls
```

To return to the Phold session:

```bash
tmux attach -t phold
```

If the session is still running, you can inspect the progress of your analysis.

Once Phold has finished, you can exit the tmux session by typing:

```bash
exit
```

💡 **Important:** Detaching from tmux does not stop your analysis, but tmux cannot protect a job if the underlying CLIMB server or computational session itself is terminated.

### 5.4. 🧠 Exploring the Phold Results

Once Phold finishes, examine the output directory:

```bash
ls -lh Results/T7/Annotation/T7_Phold/
```

Phold produces updated annotation files and tables that can help us investigate possible functions for previously uncharacterised proteins.

Of particular interest are:

| File | Description |
|---|---|
| `T7_per_cds_predictions.tsv` | Structural annotation predictions for individual CDSs |
| `T7_all_cds_functions.tsv` | Functional annotation summary for the CDSs |
| `T7.gbk` | Updated annotated genome in GenBank format |

#### Comparing Pharokka and Phold

In our tested T7 analysis using the Day 1 genome:

| Annotation result | Pharokka | After Phold |
|---|---:|---:|
| Predicted CDSs | 59 | 59 |
| CDSs with unknown functions | 24 | 21 |

Phold provided additional candidate functional assignments for three previously hypothetical proteins, including proteins with predicted similarity to:

- A Gp5.5-like host H-NS inhibitor
- An endonuclease
- A putative toxin–antitoxin-system inhibitor

These assignments are computational predictions and should not be interpreted as experimentally confirmed protein functions.

### 5.5. 🧠 Visualising the Updated Annotations

Phold also provides a plotting function for visualising its annotation results.

Explore the available options using:

```bash
phold plot --help
```

Try generating a genome map based on the updated annotations and compare it with the map previously generated using Pharokka Plotter.

💡 Optional– Can you identify any differences in the functional annotations?

---
---
## 6. Adding Additional Functional Information — Optional

Although Pharokka and Phold provide functional annotations, some predicted proteins may remain classified as **hypothetical proteins** or have uncertain functions.

We can investigate these proteins further using additional sequence similarity searches, protein family comparisons and protein feature predictions.

### 6.1. Additional Functional Annotation Tools

| Tool | Purpose |
|---|---|
| [eggNOG-mapper](https://eggnog-mapper.cgmlab.org/) | Functional annotation of protein sequences using orthology information |
| [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) | Identifies similar nucleotide or protein sequences in reference databases |
| [HHpred](https://toolkit.tuebingen.mpg.de/tools/hhpred) / [HHblits](https://toolkit.tuebingen.mpg.de/tools/hhblits) | Detects distant protein relationships using profile-based searches |
| [STEP3](https://step3.erc.monash.edu/) | Predicts potential phage virion-associated proteins |
| [DeepTMHMM](https://dtu.biolib.com/DeepTMHMM) / [TMHMM](https://services.healthtech.dtu.dk/services/TMHMM-2.0/) / [Phobius](https://phobius.sbc.su.se/) | Predict transmembrane regions |
| [SignalP](https://services.healthtech.dtu.dk/services/SignalP-6.0/) | Predicts signal peptides |

### 6.2. **Optional Exercise** — Investigating Hypothetical Proteins

1. Select one or two hypothetical proteins from the Pharokka annotations.
2. Retrieve their amino acid sequences from the `.faa` output file.
3. Use **NCBI BLASTp**, **eggNOG-mapper** or **HHpred** to investigate their potential functions.
4. Compare the results with the original Pharokka annotations.

For BLASTp, you can initially restrict the search to **Viruses (taxid:10239)** or **Caudoviricetes (taxid:2731619)**, then broaden the search if necessary.

### 6.3. Optional Manual Annotation with UGENE

If you identify convincing evidence for a new functional assignment, you can use [UGENE](https://ugene.net/) to edit the corresponding CDS annotation in the `T7.gbk` file.

Record the supporting evidence, including database names, accession numbers and relevant similarity statistics. Save the updated GenBank file under a new name to preserve the original annotation.

💡 **Remember:** Computational predictions should not be treated as experimentally confirmed functions. Retain uncertain annotations where supporting evidence is insufficient.

---
---

## 7. Identifying Regulatory Elements

Regulatory elements do not have to be annotated in phage genomes for them to be deposited as complete genomes, but it is good practice to do so. 

### 7.1. Terminators

We will use the programme [ARNold](http://rssf.i2bc.paris-saclay.fr/toolbox/arnold/index.php) to predict stem-loop structures that could represent rho-independent terminators. All you need to do is paste the nucleotide sequence of your phage genome into the web server and click `Run`.

**💡 Alternative — If ARNold is not accessible**

You can use [TerminatorNet](https://cs.wellesley.edu/~btjaden/TermNet/), which uses a neural network to predict intrinsic (rho-independent) transcription terminators.

Simply paste your T7 genome sequence in FASTA format into the web server and run the analysis. For those interested in running the tool locally, see the [TerminatorNet GitHub repository](https://github.com/btjaden/TerminatorNet).

The output contains predicted stem-loop structures, their genomic positions, folding energies and prediction scores.

You may want to narrow down the search results to:

- motifs found by more than one prediction method
- motifs with a free energy lower than −10 kcal/mol
- motifs containing a poly-T tail
- motifs in intergenic regions

**Example — TerminatorNet predictions for phage T7**

We analysed our 39,905 bp T7 genome using TerminatorNet, which identified nine candidate intrinsic terminators. Some examples are shown below:

| Candidate | Position (bp) | Folding energy (kcal/mol) | Prediction score |
|---|---|---|---|
| TERM_2 | 11,406–11,429 | −12.9 | 0.881 |
| TERM_5 | 19,462–19,481 | −6.7 | 0.881 |
| TERM_8 | 23,239–23,274 | −15.4 | 0.559 |

**Questions to consider:**

❓ Which candidate has the most negative folding energy?

❓Does a more stable stem-loop always have a higher prediction score?

❓Are the predicted terminators located within coding sequences or in intergenic regions?


**Optional – Try it out for yourself** You can use [UGENE](https://ugene.net/) to locate the predicted terminators in the annotated genome and use the `Add annotation` feature to include candidate terminators.

Predicting phage transcription termination is challenging, particularly because host and phage RNA polymerases may recognise different termination signals. ARNold and TerminatorNet predictions are candidates, not experimentally validated terminators.


### 7.2. Promoters
Promoters can be difficult to predict because phages may use different promoter classes. In T7, early transcription uses the host *E. coli* RNA polymerase, whereas many later genes are transcribed by the phage-encoded T7 RNA polymerase. Their promoter motifs differ. When known motifs are unavailable, searching upstream sequences for recurring patterns can suggest candidate promoters, but a motif alone is not confirmation. 
  
First, we will extract sequences upstream of predicted CDSs using Ryan's script from the original workshop, which is available on CLIMB and requires Biopython.

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
cd /shared/team/users/your_username
python /shared/team/masterclass/viral_genomics/scripts/getUpstreamFromGbk.py \
  -i Results/T7/Annotation/T7_Pharokka/T7.gbk \
  -o Results/T7/Annotation/T7_100bp_upstream.fasta \
  -l 100
```

Check the extracted FASTA before uploading it:

```bash
ls -lh Results/T7/Annotation/T7_100bp_upstream.fasta
grep -c '^>' Results/T7/Annotation/T7_100bp_upstream.fasta
head -n 10 Results/T7/Annotation/T7_100bp_upstream.fasta
```

💡 **Note:** The script and its help menu have been confirmed on CLIMB, but the T7 extraction output still needs checking. The 100 bp upstream of an individual CDS may not contain its transcriptional promoter, especially if multiple CDSs share a transcript.

Then we can use the output file to search for patterns using [MEME](https://meme-suite.org/meme/). 
If all goes well, you will be able to find conserved ribosome binding site motifs and at least one putative promoter sequence. As with the terminators, you will now need to verify whether these promoters are logically situated given the location of the CDSs.  

---
---
## 8. Tidying Up Your GenBank File

### 8.1. Adding Source Modifiers

A very important item on your to-do list for phage genomics, should be providing the correct metadata for each genome. This can be done by providing the necessary source modifiers in your GenBank file, or at the time of submission. A detailed overview of all the possible information to use and the correct qualifiers, can be found [on the INSDC website](https://www.insdc.org/documents/feature-table#7.3).

### 8.2. Removing Unwanted Information from GenBank Files

Genome annotation tools such as Pharokka and Prokka may add additional information, known as **qualifiers**, to annotated features such as genes, CDSs and tRNAs.

These qualifiers can provide useful supporting information, but some may be unnecessary for the final annotation. The important thing is to keep the `/product` and `/gene` descriptions clear, concise and biologically meaningful.

Qualifiers can be edited or removed manually in UGENE or a text editor. Here, we will use `grep` to remove a specific qualifier from a GenBank file.

For example, to remove all lines containing the `/inference` qualifier:

```bash
grep -v '^[[:space:]]*/inference=' \
  Results/T7/Annotation/T7_Pharokka/T7.gbk \
  > Results/T7/Annotation/T7_clean.gbk
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `grep` | Searches for lines matching a specified pattern |
| `-v` | Selects lines that do **not** match the pattern |
| `^` | Matches the beginning of a line |
| `[[:space:]]*` | Matches zero or more whitespace characters |
| `/inference=` | Identifies the GenBank inference qualifier |
| `>` | Saves the filtered output to a new file |

Check whether any `/inference` qualifiers remain:

```bash
grep -n '^[[:space:]]*/inference=' Results/T7/Annotation/T7_clean.gbk
```

If no lines are returned, no matching qualifier lines remain.

💡 **Important:** The `/inference` qualifier records evidence supporting an annotation and can be valuable for database submissions. Removing it is only a demonstration of text filtering, **not a recommended routine cleaning step**. Keep the original GenBank file and remove qualifiers only when justified by the requirements of your analysis or submission.

---
---

## 9. Submission to INSDC

The International Nucleotide Sequence Database Collaboration (INSDC) consists of GenBank, ENA and DDBJ. Annotation and submission are related but distinct: a local `*.gbk` file generated by an annotation tool is **not automatically submission-ready**.

Review the [NCBI GenBank submission information](https://www.ncbi.nlm.nih.gov/genbank/submit/) and [ENA sequence submission guidance](https://www.ebi.ac.uk/ena/browser/submit) for up-to-date metadata, source features, topology, sequence and annotation requirements. The original Day 2 material directs students to submission guidance rather than requiring an actual submission during the practical. We retain that approach here.

**Discussion:** Which assembly would you submit, and what additional validation would you require first? How would you establish the genome's physical termini and avoid inadvertently reporting assembly artefacts?

---
---

## 10. Optional – Comparing Other Annotation Pipelines 

Pharokka is tailored to phages. The original workshop also introduces **Prokka** and **Bakta**; these tools are primarily developed for prokaryotic genomes. Prokka does offer a viral mode, while Bakta is better introduced here as a bacterial/archaeal annotation tool rather than part of the core T7 analysis.

### 10.1. Prokka comparison on the same T7 INPUT

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/prokka
prokka --version
prokka \
  --kingdom Viruses \
  --gcode 11 \
  --outdir Results/T7/Annotation/T7_Prokka_gcode11 \
  --prefix T7 \
  --cpus 4 \
  Results/T7/Assemblies/T7_shovill/T7_final.fasta
cat Results/T7/Annotation/T7_Prokka_gcode11/T7.txt
```

On the tested 39,905-bp short-read T7 INPUT, **Prokka (Prodigal) predicted 52 CDSs**, compared with **59** using Pharokka (PHANOTATE). Prokka's CDS count remained 52 when translation table 11 was specified. Different predictions are an opportunity to inspect evidence, not proof that more genes means a better annotation.

### 10.2. Where does Bakta fit?

[Bakta](https://github.com/oschwengers/bakta) is chiefly intended for **bacterial and archaeal genome annotation**. The shared CLIMB environment exists, but **we did not run a Bakta T7 annotation**. Students studying bacterial hosts may explore Bakta in a different, appropriate practical; it is not recommended as the main tool for this phage exercise.

---
---

## 11. Identifying ARGs and Virulence Factors with ABRicate

[ABRicate](https://github.com/tseemann/abricate) screens assembled nucleotide sequences for database matches to antimicrobial-resistance genes (ARGs) and selected virulence-associated sequences. Database and threshold choice strongly influence the results. We will compare two databases already available on CLIMB: **CARD** and **VFDB**.

### 11.1. Activate ABRicate and inspect databases

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/abricate
abricate --version
abricate --list
```

The tested installation was **ABRicate v1.0.1**, with CARD and VFDB database snapshots dated **14 January 2025**. Database versions may change.

### 11.2. Run CARD and VFDB screens

```bash
mkdir -p Results/T7/Annotation/T7_ABRicate

abricate --db card --threads 4 Results/T7/Assemblies/T7_shovill/T7_final.fasta \
  > Results/T7/Annotation/T7_ABRicate/T7_CARD.tsv

abricate --db vfdb --threads 4 Results/T7/Assemblies/T7_shovill/T7_final.fasta \
  > Results/T7/Annotation/T7_ABRicate/T7_VFDB.tsv
```

By default this installation uses minimum **80% nucleotide identity** and **80% coverage**. Inspect each report:

```bash
cat Results/T7/Annotation/T7_ABRicate/T7_CARD.tsv
cat Results/T7/Annotation/T7_ABRicate/T7_VFDB.tsv
```

The tested T7 assembly yielded **zero reported hits** in both databases; each TSV contained only a header. Database snapshots and thresholds determine what can be detected. This means **no matches passed the selected filters against these particular databases**, not that every potential phenotype or harmful function has been experimentally excluded.

An optional ABRicate summary can be generated with:

```bash
abricate --summary \
  Results/T7/Annotation/T7_ABRicate/T7_CARD.tsv \
  Results/T7/Annotation/T7_ABRicate/T7_VFDB.tsv \
  > Results/T7/Annotation/T7_ABRicate/T7_summary.tsv
```

Retain the individual reports to avoid losing the distinction between the screening databases.

---
---

## 12. Visualising GenBank Comparisons with Clinker 

[Clinker](https://github.com/gamcil/clinker) creates interactive comparisons of annotated genomic regions using GenBank files. It is useful for examining homologous genes and their organisation (synteny).

We tested Clinker on the **same T7 assembly annotated by two different pipelines**. This illustrates differences in annotation, **not differences between phage species**.

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/clinker
clinker --version
mkdir -p Results/T7/Annotation/T7_Clinker

clinker \
  Results/T7/Annotation/T7_Pharokka/T7.gbk \
  Results/T7/Annotation/T7_Prokka_gcode11/T7.gbk \
  -p Results/T7/Annotation/T7_Clinker/T7_annotation_comparison.html \
  -j 4
```

The tested output was a portable HTML file, `T7_annotation_comparison.html`, which can be downloaded from JupyterLab and opened in a local browser. Look for differences in CDS coverage and apparent gene boundaries. Clinker similarity links do not by themselves establish which prediction is correct.

---
---

## 🧠 Advanced Optional – 13. Annotating a Long-Read T7 Assembly 

**Aim:** Apply the same Pharokka workflow to the Nanopore **Flye** assembly and compare its annotation with the Illumina **Shovill** assembly.

### 13.1. Inspect the Flye FASTA

```bash
ls -lh Results/T7/Assemblies/T7_flye/assembly.fasta
grep '^>' Results/T7/Assemblies/T7_flye/assembly.fasta
```

The tested Flye file contained one sequence, `contig_1`, measuring **39,983 bp**. Confirm your own file before proceeding.

### 13.2. Annotate using the same database and predictor

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
pharokka run \
  -i Results/T7/Assemblies/T7_flye/assembly.fasta \
  -o Results/T7/Annotation/T7_Flye_Pharokka \
  -d /shared/team/db/pharokka \
  -t 4 \
  -p T7_Flye
```

### 13.3. Inspect and discuss

```bash
cat Results/T7/Annotation/T7_Flye_Pharokka/T7_Flye_length_gc_cds_density.tsv
cat Results/T7/Annotation/T7_Flye_Pharokka/T7_Flye_cds_functions.tsv
```

💡 **Hint:** Our tested Flye assembly produced **63 CDSs**, with **28 unknown-function** CDSs, a GC fraction of about **0.48**, and **94.75%** coding density. The short-read assembly produced **59 CDSs**, **24 unknown-function**, and **94.54%** coding density. Do the additional predictions indicate real genes, differing sequence boundaries, or possible assembly/sequence errors? Gene counts alone cannot answer this.

---
---

## 🧠 14. Comparing Annotations Across Three Assembly Strategies — Advanced Optional

**Aim:** Compare annotations of **Shovill (Illumina)**, **Flye (Nanopore)** and **Unicycler (hybrid)**, using the **same phage** rather than mixing different viral contigs. Students who have not completed all assemblies can examine the provided example results.

### 🧠 14.1. Check the Unicycler Assembly Before Comparing Gene Counts

```bash
grep '^>' Results/T7/Assemblies/T7_unicycler/assembly.fasta
```

In the tested workshop data the hybrid assembly contained **two sequences**:

| Unicycler contig | Length | Closest Pharokka/Mash reference match |
|---|---:|---|
| `1` | 39,778 bp | T7 (`NC_001604`; Mash 999/1000 matching hashes) |
| `2` | 5,386 bp | phiX174 (`CP004084`; Mash 994/1000 matching hashes) |

**Important:** A close Mash match supports identification but does not establish genome completeness or physical topology. Unicycler labelled both as circular; do not accept that as proof that linear T7 has a circular chromosome. The additional phiX174-like sequence must **not** be included in T7-only comparisons. Its origin in the sequencing data is not established by these results.

### 🧠 14.2. Extract the T7-Like Contig 

Run this Python snippet only if the T7-like sequence in your assembly is contig `1`. Otherwise, change the contig identifier after examining your own assembly.

```bash
python - <<'PY'
from pathlib import Path
source = Path('Results/T7/Assemblies/T7_unicycler/assembly.fasta')
target = Path('Results/T7/Assemblies/T7_unicycler/T7_hybrid.fasta')
selected = False
found = False
with source.open() as fin, target.open('w') as fout:
    for line in fin:
        if line.startswith('>'):
            selected = line[1:].split()[0] == '1'
            if selected:
                found = True
                fout.write('>T7_hybrid_contig\n')
        elif selected:
            fout.write(line)
if not found:
    target.unlink(missing_ok=True)
    raise SystemExit('Contig 1 was not found')
print('Saved:', target)
PY
```

With SeqFu available (for example in the shared `qc_env`), verify the extracted file:

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
seqfu stats Results/T7/Assemblies/T7_unicycler/T7_hybrid.fasta
```

Our extracted file was **one sequence of 39,778 bp**.

### 🧠 14.3. Inspect the Existing Hybrid Pharokka Annotation

The tested annotation was run on the **full, two-contig** Unicycler assembly:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
cat Results/T7/Annotation/T7_Unicycler_Pharokka/T7_Unicycler_length_gc_cds_density.tsv
cat Results/T7/Annotation/T7_Unicycler_Pharokka/T7_Unicycler_cds_functions.tsv
```

Pharokka predicted **58 CDSs** on T7-like contig `1` and **8 CDSs** on phiX174-like contig `2` (**66 across the entire file**). For a T7 comparison, use only the statistics and category counts for **contig `1`**. Alternatively, annotate the extracted `T7_hybrid.fasta` as a separate single-contig exercise (not required if the per-contig annotation is already available).

### 🧠 14.4. Generate a Reliable Three-Assembly Comparison Table

Check the FASTA header in `T7_final.fasta` and, if needed, update the Shovill contig identifier (`contig00001`) in the script below. The following Python script uses Pharokka's actual TSV files and selects the correct contig for each assembly, rather than accidentally mixing the first genome statistics row with the last contig's CDS counts. It saves a TSV summary suitable for opening in a spreadsheet.

> 💡  This exercise introduces a short Python script to automatically compare genome annotation results from three assembly methods. You do not need to understand every line of Python. Focus on how the script selects the correct T7 contigs, extracts annotation statistics and generates a comparison table.


```bash
python - <<'PY'
import csv
from pathlib import Path

root = Path('Results/T7/Annotation')
INPUTs = [
    ('Shovill (short reads)', 'T7_Pharokka', 'T7', 'contig00001'),  # Change if T7_final.fasta has another header
    ('Flye (long reads)', 'T7_Flye_Pharokka', 'T7_Flye', 'contig_1'),
    ('Unicycler (hybrid, T7 only)', 'T7_Unicycler_Pharokka', 'T7_Unicycler', '1'),
]

rows = []
for label, folder, prefix, contig in INPUTs:
    base = root / folder
    with (base / f'{prefix}_length_gc_cds_density.tsv').open() as fh:
        stats_rows = list(csv.DictReader(fh, delimiter='\t'))
    with (base / f'{prefix}_cds_functions.tsv').open() as fh:
        function_rows = list(csv.DictReader(fh, delimiter='\t'))

    stats = next((x for x in stats_rows if x['contig'] == contig), None)
    if stats is None:
        raise SystemExit(f'Missing contig {contig!r} in {folder} statistics')
    categories = {x['Description']: int(x['Count']) for x in function_rows
                  if x['contig'] == contig}
    if 'CDS' not in categories:
        raise SystemExit(f'Missing CDS count for {contig!r} in {folder}')
    rows.append({
        'Assembly': label,
        'Contig': contig,
        'Length_bp': stats['length'],
        'GC_percent': f"{float(stats['gc_perc']) * 100:.1f}",
        'CDS': categories['CDS'],
        'Unknown_function': categories.get('unknown function', 0),
        'Coding_density_percent': stats['cds_coding_density'],
    })

out = root / 'T7_three_assembly_annotation_summary.tsv'
with out.open('w', newline='') as fh:
    writer = csv.DictWriter(fh, fieldnames=rows[0].keys(), delimiter='\t')
    writer.writeheader()
    writer.writerows(rows)
print('Saved:', out)
for row in rows:
    print(f"{row['Assembly']}: {row['Length_bp']} bp, "
          f"{row['CDS']} CDS, {row['Unknown_function']} unknown")
PY
```

💡 **Hint:** The expected comparison for **our tested data** (not a universal benchmark) is:

| Feature | Shovill (short reads) | Flye (long reads) | Unicycler (hybrid, T7 contig) |
|---|---:|---:|---:|
| Genome length (bp) | 39,905 | 39,983 | 39,778 |
| GC (%) | 48.0 | 48.0 | 48.0 |
| Predicted CDSs | 59 | 63 | 58 |
| Unknown-function CDSs | 24 | 28 | 24 |
| CDS coding density (%) | 94.54 | 94.75 | 94.57 |



### 🧠 Advanced Optional Challenge — Annotating Bacteriophage T7 long-read (nanopore)


### 🧠 Advanced Optional Challenge — Annotating Bacteriophage T4 

Finished the T7 exercises and looking for an additional challenge? Try applying the annotation workflow to bacteriophage T4, which has a considerably larger and more complex genome than T7.

You can retrieve the reference genome from [NCBI (NC_000866.4)](https://www.ncbi.nlm.nih.gov/nuccore/NC_000866.4).

Using what you have learned:

1. Annotate the T4 genome using Pharokka.
2. Explore the predicted CDSs and functional categories.
3. Compare the annotation results with those obtained for T7.

**Questions to consider:**

❓ How does genome size influence the number of predicted CDSs?
❓ Are the proportions of hypothetical proteins similar?
❓ What additional challenges arise when annotating a larger phage genome?

💡 **Note:** This exercise is entirely optional and can be completed after the workshop.

# Bioinformatics Tools and Conda Environments — October 2026

The following bioinformatics tools are available in the shared CLIMB Conda environments for the phage genomics workshop.

Each table provides the **tool name, installed version, and Conda environment path**.

**:bulb:Updated SeqFu**

| Environment | Path | Main tools | Version |
|---|---|---|---|
| Sequence manipulation (`seqfu_env`) | `/shared/team/users/arezoo/conda/seqfu_env` | SeqFu | 1.30.3 |



## 1. Quality Control (QC)

**Environment:** `qc_env`

**Path:** `/shared/team/conda/evelien.mmb-dtp/qc_env`

| Tool | Version |
|---|---|
| SeqFu | 1.22.3 |
| fastp | 1.0.1 |
| Kraken2 | 2.1.6 |
| MultiQC | 1.32 |
| NanoPlot | 1.46.1 |
| Filtlong | 0.3.1 |
| BLAST | 2.17.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

## 2. Short-Read Genome Assembly

**Environment:** `shovill`

**Path:** `/shared/team/conda/evelien.mmb-dtp/shovill`

| Tool | Version |
|---|---|
| Shovill | 1.1.0 |
| SPAdes | 4.0.0 |
| MEGAHIT | 1.2.9 |
| BWA | 0.7.18 |
| SAMtools | 1.21 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/shovill
```

## 3. Hybrid Genome Assembly

**Environment:** `unicycler`

**Path:** `/shared/team/conda/evelien.mmb-dtp/unicycler`

| Tool | Version |
|---|---|
| Unicycler | 0.5.1 |
| SPAdes | 4.0.0 |
| BLAST | 2.5.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/unicycler
```

## 4. Long-Read Genome Assembly

**Environment:** `flye`

**Path:** `/shared/team/conda/evelien.mmb-dtp/flye`

| Tool | Version |
|---|---|
| Flye | 2.9.5 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/flye
```

## 5. Metagenomic Assembly

**Environment:** `megahit`

**Path:** `/shared/team/conda/evelien.mmb-dtp/megahit`

| Tool | Version |
|---|---|
| MEGAHIT | 1.0.3 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/megahit
```

## 6. Viral Genome Quality Assessment

**Environment:** `checkv`

**Path:** `/shared/team/conda/evelien.mmb-dtp/checkv`

| Tool | Version |
|---|---|
| CheckV | 1.0.3 |
| BLAST | 2.16.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/checkv
```

## 7. Automated Genome Assembly

**Environment:** `hybracterENV`

**Path:** `/shared/team/conda/evelien.mmb-dtp/hybracterENV`

| Tool | Version |
|---|---|
| Hybracter | 0.11.2 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/hybracterENV
```

## 8. Sequence Alignment and File Organisation

**Environment:** `alignment_env`

**Path:** conda activate /shared/team/users/arezoo/conda/alignment_env

| Tool | Version |
|---|---|
| minimap2 | 2.31 |
| tree | 2.3.2 |

**Check tool availability in your active environment:**

```bash
command -v minimap2
command -v tree
```

## 9. Phage Genome Orientation and Termini Analysis

### DNAapler

**Environment:** `annotation_tools`

**Path:** `/shared/team/conda/rlwesya.mmb-dtp/annotation_tools`

| Tool | Version |
|---|---|
| DNAapler | 1.4.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

### PhageTerm

**Environment:** `phageterm`

**Path:** `/shared/team/conda/evelien.mmb-dtp/phageterm`

| Tool | Version |
|---|---|
| PhageTerm | 1.0.11 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/phageterm
```

**Additional PhageTerm script:**

A separate PhageTerm 1.0.12 script is located at:

```text
/shared/team/users/arezoo/Tools/PhageTerm/phageterm-1.0.12/PhageTerm.py
```

---

## Important Notes

- **Activate the appropriate Conda environment** before running a bioinformatics tool.
- Different environments may contain different versions of the same tool (e.g., SPAdes, MEGAHIT and BLAST).
- Shared Conda environments are provided for the workshop. or **October 2026**.
