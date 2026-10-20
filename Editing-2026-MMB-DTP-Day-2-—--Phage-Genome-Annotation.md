# 2026 MMB DTP — Day 2: Phage Genome Annotation


## 1. Preparing Your CLIMB Workspace for Genome Annotation

We will continue working with the T7 genome assembled during Day 1. First, confirm your workspace and locate the assembly you want to annotate.


💡 **Note:** To save time and computational resources during this workshop, we will use bioinformatics tools and Conda environments that have already been installed on CLIMB, rather than installing them individually. This allows us to focus on running the analyses and interpreting the results.

### 1.1. Return to your workspace

Open a Terminal in CLIMB JupyterLab. Replace `your_username` with your actual workspace name:

```bash
export WSUSER=/shared/team/users/your_username
cd "$WSUSER"
pwd
ls
```

### 1.2. Explore the results hierarchy

```bash
ls Results/T7/
find Results/T7/ -maxdepth 3 -type d
```

The second command lists directories up to three levels below `Results/T7/`. If `tree` is available, you can obtain a more visual display:

```bash
tree -L 3 Results/T7/
```

A completed Day 1 workspace may resemble:

```text
Results/T7/
├── Assembly/
│   ├── T7_shovill/
│   ├── T7_flye/
│   └── T7_unicycler/
├── fastp/
├── Filtered_Reads/
└── NanoPlot/
```
💡 Reminder: 

| Command/option | Meaning |
|---|---|
| `pwd` | Print working directory |
| `ls -lh` | List files with human-readable sizes |
| `find` | Search for files or directories |
| `-maxdepth 3` | Limit traversal to three levels below the starting directory |
| `-type d` | Match directories only |
| `tree -L 3` | Draw a three-level hierarchy, if `tree` is installed |

### 1.3. Select the T7 genome

For the main exercise we will use the **short-read (Illumina) Shovill assembly**, after identifying the T7 contig. Your Day 1 FASTA name may differ from the tested example.

```bash
ls -lh Results/T7/Assembly/T7_shovill/
```

Set a variable to the **file you generated**:

```bash
export T7_GENOME="$WSUSER/Results/T7/Assembly/T7_shovill/T7_phage_AP.fasta"
ls -lh "$T7_GENOME"
grep '^>' "$T7_GENOME"
```

### 1.4. Activate the shared annotation environment

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
pharokka --version
```

The tested installation reports `pharokka v1.10.1`. The environment includes PHANOTATE, MMseqs2, PyHMMER-related functionality, and Pharokka Plotter. Conda activation **does not** install new tools. If you are in a different terminal or `tmux` session, reactivate the environment when needed.

### 1.5. Prepare output folders

```bash
mkdir -p Results/T7/Annotation
ls Results/T7/
```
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

#### Step 1 — Prepare the input sequence

Our input genome is the extracted T7 sequence from the Shovill assembly:

`Results/T7/Assembly/T7_shovill/T7_phage_AP.fasta`

First, return to your workspace:

```bash
cd "$WSUSER"
```

We will create a smaller FASTA file containing the first 10,000 bp of this genome.

Run:

```bash
{
  echo ">T7_first_10000bp"
  grep -v '^>' "$T7_GENOME" | tr -d '\n\r' | head -c 10000
  echo
} > Results/T7/Annotation/T7_first_10000bp.fasta
```

This creates a new FASTA file without modifying the original T7 assembly. It assumes `$T7_GENOME` refers to the single-sequence FASTA file selected in Section 1.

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
conda activate /shared/team/conda/rlwesya.mmb-dtp/qc_env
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

- ❓ What happens when you change the parameters?
- ❓ Do all the predicted ORFs meet our definition of an ORF?
- ❓ Can you identify overlapping ORFs or ORFs located on opposite DNA strands?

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

In the next section, we will use **Pharokka**, a phage-specific genome annotation pipeline that combines gene prediction with functional annotation, to investigate the coding sequences and potential protein functions in our assembled T7 genome.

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

Our input FASTA file is:

`Results/T7/Assembly/T7_shovill/T7_phage_AP.fasta`

First, return to your workspace:

```bash
cd "$WSUSER"
```

Run Pharokka:

```bash
pharokka run \
  -i "$T7_GENOME" \
  -o Results/T7/Annotation/T7_Pharokka \
  -d /shared/team/db/pharokka \
  -t 4 \
  -p T7
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `pharokka run` | Runs the Pharokka genome annotation pipeline |
| `-i "$T7_GENOME"` | Specifies the input T7 genome in FASTA format |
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

You can also inspect the final lines of the log file:

```bash
tail -n 10 Results/T7/Annotation/T7_Pharokka/pharokka_*.log
```

💡 Pharokka generates several output files containing different types of annotation information.

Some important files include:

| File | Description |
|---|---|
| `T7.gbk` | Annotated genome in GenBank format, containing genomic features and functional annotations |
| `T7.gff` | Predicted genomic features and their coordinates |
| `T7_cds_final_merged_output.tsv` | Detailed annotation information for predicted CDSs |
| `T7_cds_functions.tsv` | Summary of CDS functional categories |
| `T7_length_gc_cds_density.tsv` | Genome length, GC content and coding density |
| `phanotate.faa` | Protein sequences predicted by PHANOTATE |
| `T7_top_hits_mash_inphared.tsv` | Closest database matches identified using Mash |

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

- ❓ How many coding sequences were predicted?
- ❓ How many proteins were assigned a putative function?
- ❓ How many remain classified as having unknown functions?
- ❓ What proportion of the genome is predicted to encode proteins?
- ❓ Why might some predicted proteins remain uncharacterised?

💡 **Key concept:** Automated genome annotation produces predictions based on computational evidence. A predicted CDS or assigned protein function is not necessarily experimentally validated.

---
---

## 4. Understanding and Visualising Genome Annotation Results

After annotating our T7 genome with Pharokka, we can explore the predicted coding sequences (CDSs), examine their potential functions and visualise how genes are organised across the genome.

Genome visualisation is particularly useful for identifying gene orientation, overlapping CDSs, regions containing hypothetical proteins and potential areas requiring further investigation.

### 4.1. Visualising the Genome with Pharokka Plotter

Pharokka includes a plotting function that generates a graphical representation of the annotated genome.The genome map displays predicted genes, their positions and orientations, and their assigned functional categories.The plotting function is included in our existing `annotation_tools` environment, so no additional installation is required.

If necessary, reactivate the environment:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

**Generate the T7 genome map:**

```bash
pharokka plot \
  -i "$T7_GENOME" \
  -o Results/T7/Annotation/T7_Pharokka \
  -p T7 \
  -n T7_genome_map \
  -t "Escherichia phage T7"
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `pharokka plot` | Generates a genome map from Pharokka annotation results |
| `-i "$T7_GENOME"` | Specifies the original T7 genome FASTA file |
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

For example, to display labels for hypothetical proteins:

```bash
pharokka plot \
  -i "$T7_GENOME" \
  -o Results/T7/Annotation/T7_Pharokka \
  -p T7 \
  -n T7_genome_map_hypotheticals \
  -t "T7 genome annotation including hypothetical proteins" \
  --label_hypotheticals
```

You can explore additional plotting options using:

```bash
pharokka plot --help
```

If Pharokka Plotter cannot locate the required annotation files automatically, it also accepts explicit `--gff` and `--genbank` arguments. These options are explained in the help menu.

💡 **Key concept:** Genome maps provide a useful overview of gene organisation, but they do not establish the accuracy of every predicted gene or functional assignment.

**Optional** ### 4.2. Exploring Annotated Genomes with UGENE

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

**Optional** ### 4.3. Checking the Orientation of the T7 Genome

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

**Optional** #### Step 2 — Compare the assembled genome with the reference

If you have downloaded the T7 reference genome during Day 1, you can use UGENE's **dotplot** feature to compare the assembled sequence with the reference.

The dotplot can help reveal whether the sequences are aligned in the same orientation or as reverse complements.

Alternatively, we can inspect the alignment results generated during Day 1 using Minimap2.

A reverse-complement alignment does not necessarily indicate an incorrect assembly. It may simply reflect how the assembler represented the nucleotide sequence.

**Optional** #### Step 3 — Understanding reverse complementation

If an assembled sequence is found to be in the reverse-complement orientation relative to the reference, SeqFu can generate its reverse complement.

First, activate the environment containing SeqFu:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/qc_env
```

For example:

```bash
seqfu rc "$T7_GENOME" > Results/T7/Assembly/T7_shovill/T7_reverse_complement.fasta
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

## 5. Improving Functional Annotations with Phold — Advanced Optional

After predicting coding sequences (CDSs) and assigning potential protein functions using Pharokka, we can attempt to improve the annotations of proteins whose functions remain unknown.

[Phold](https://github.com/gbouras13/phold) is a bioinformatics tool that uses predicted protein structural information and structural similarity searches to help identify potential functions of bacteriophage proteins.

Unlike approaches that primarily rely on amino acid sequence similarity, Phold can detect relationships between proteins based on their predicted structural features, even when their sequences are relatively divergent.

This can be particularly useful for investigating **hypothetical proteins**, which are common in bacteriophage genomes.

💡 **Note:** Phold can use GPU acceleration to speed up its analyses. In this workshop, we will use the CPU-based approach. Although our T7 test completed in approximately two minutes, larger analyses may take longer. You may wish to start this optional activity towards the end of the workshop.

### 5.1. Introducing tmux: Keeping Analyses Running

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
cd "$WSUSER"
```

If `$WSUSER` is not defined inside tmux, replace it with your own workspace path:

```bash
cd /shared/team/users/your_username
```

💡 **Remember:** Your normal JupyterLab Terminal and your tmux session can have different active Conda environments. Always check which environment is active before running an analysis.

### 5.2. Running Phold on Our T7 Genome

Phold can use the annotated GenBank file generated by Pharokka as its input.

Our input file is:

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
| `-i` | Specifies the annotated GenBank input file |
| `-o` | Specifies the output directory |
| `-d` | Specifies the shared Phold database directory |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the output filename prefix |
| `--cpu` | Runs Phold using CPU resources rather than GPU acceleration |
| `--hyps` | Focuses the structural annotation analysis on hypothetical proteins |

Using `--hyps` allows us to concentrate on proteins for which Pharokka did not assign a confident functional annotation.

### 5.3. Detaching and Returning to Your tmux Session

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

### 5.4. Exploring the Phold Results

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

In our tested T7 analysis:

| Annotation result | Pharokka | After Phold |
|---|---:|---:|
| Predicted CDSs | 59 | 59 |
| CDSs with unknown functions | 24 | 21 |

Phold provided additional candidate functional assignments for three previously hypothetical proteins, including proteins with predicted similarity to:

- A Gp5.5-like host H-NS inhibitor
- An endonuclease
- A putative toxin–antitoxin-system inhibitor

These assignments are computational predictions and should not be interpreted as experimentally confirmed protein functions.

**Questions to consider:**

- ❓ Did Phold provide additional functional annotations compared with Pharokka?
- ❓ Which hypothetical proteins gained potential functional assignments?
- ❓ Why might structural similarity help identify proteins that sequence-based methods could not annotate?
- ❓ Does a structural match always establish the biological function of a protein?

💡 **Key concept:** Structure-informed annotation complements sequence-based annotation. Combining different types of evidence can improve our understanding of phage proteins, but experimental validation may still be required.

### 5.5. Optional: Visualising the Updated Annotations

Phold also provides a plotting function for visualising its annotation results.

Explore the available options using:

```bash
phold plot --help
```

Try generating a genome map based on the updated annotations and compare it with the map previously generated using Pharokka Plotter.

Can you identify any differences in the functional annotations?

---

## 5. Improving Functional Annotations with Phold — Advanced Optional

After predicting coding sequences (CDSs) and assigning potential protein functions using Pharokka, we can attempt to improve the annotations of proteins whose functions remain unknown.

[Phold](https://github.com/gbouras13/phold) is a bioinformatics tool that uses predicted protein structural information and structural similarity searches to help identify potential functions of bacteriophage proteins.

Unlike approaches that primarily rely on amino acid sequence similarity, Phold can detect relationships between proteins based on their predicted structural features, even when their sequences are relatively divergent.

This can be particularly useful for investigating **hypothetical proteins**, which are common in bacteriophage genomes.

💡 **Note:** Phold can use GPU acceleration to speed up its analyses. In this workshop, we will use the CPU-based approach. Although our T7 test completed in approximately two minutes, larger analyses may take longer. You may wish to start this optional activity towards the end of the workshop.

### 5.1. Introducing tmux: Keeping Analyses Running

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
cd "$WSUSER"
```

If `$WSUSER` is not defined inside tmux, replace it with your own workspace path:

```bash
cd /shared/team/users/your_username
```

💡 **Remember:** Your normal JupyterLab Terminal and your tmux session can have different active Conda environments. Always check which environment is active before running an analysis.

### 5.2. Running Phold on Our T7 Genome

Phold can use the annotated GenBank file generated by Pharokka as its input.

Our input file is:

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
| `-i` | Specifies the annotated GenBank input file |
| `-o` | Specifies the output directory |
| `-d` | Specifies the shared Phold database directory |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the output filename prefix |
| `--cpu` | Runs Phold using CPU resources rather than GPU acceleration |
| `--hyps` | Focuses the structural annotation analysis on hypothetical proteins |

Using `--hyps` allows us to concentrate on proteins for which Pharokka did not assign a confident functional annotation.

### 5.3. Detaching and Returning to Your tmux Session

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

### 5.4. Exploring the Phold Results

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

In our tested T7 analysis:

| Annotation result | Pharokka | After Phold |
|---|---:|---:|
| Predicted CDSs | 59 | 59 |
| CDSs with unknown functions | 24 | 21 |

Phold provided additional candidate functional assignments for three previously hypothetical proteins, including proteins with predicted similarity to:

- A Gp5.5-like host H-NS inhibitor
- An endonuclease
- A putative toxin–antitoxin-system inhibitor

These assignments are computational predictions and should not be interpreted as experimentally confirmed protein functions.

**Questions to consider:**

- ❓ Did Phold provide additional functional annotations compared with Pharokka?
- ❓ Which hypothetical proteins gained potential functional assignments?
- ❓ Why might structural similarity help identify proteins that sequence-based methods could not annotate?
- ❓ Does a structural match always establish the biological function of a protein?

💡 **Key concept:** Structure-informed annotation complements sequence-based annotation. Combining different types of evidence can improve our understanding of phage proteins, but experimental validation may still be required.

### 5.5. Optional: Visualising the Updated Annotations

Phold also provides a plotting function for visualising its annotation results.

Explore the available options using:

```bash
phold plot --help
```

Try generating a genome map based on the updated annotations and compare it with the map previously generated using Pharokka Plotter.

Can you identify any differences in the functional annotations?

---

## 5. Improving Functional Annotations with Phold — Advanced Optional

After predicting coding sequences (CDSs) and assigning potential protein functions using Pharokka, we can attempt to improve the annotations of proteins whose functions remain unknown.

[Phold](https://github.com/gbouras13/phold) is a bioinformatics tool that uses predicted protein structural information and structural similarity searches to help identify potential functions of bacteriophage proteins.

Unlike approaches that primarily rely on amino acid sequence similarity, Phold can detect relationships between proteins based on their predicted structural features, even when their sequences are relatively divergent.

This can be particularly useful for investigating **hypothetical proteins**, which are common in bacteriophage genomes.

💡 **Note:** Phold can use GPU acceleration to speed up its analyses. In this workshop, we will use the CPU-based approach. Although our T7 test completed in approximately two minutes, larger analyses may take longer. You may wish to start this optional activity towards the end of the workshop.

### 5.1. Introducing tmux: Keeping Analyses Running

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
cd "$WSUSER"
```

If `$WSUSER` is not defined inside tmux, replace it with your own workspace path:

```bash
cd /shared/team/users/your_username
```

💡 **Remember:** Your normal JupyterLab Terminal and your tmux session can have different active Conda environments. Always check which environment is active before running an analysis.

### 5.2. Running Phold on Our T7 Genome

Phold can use the annotated GenBank file generated by Pharokka as its input.

Our input file is:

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
| `-i` | Specifies the annotated GenBank input file |
| `-o` | Specifies the output directory |
| `-d` | Specifies the shared Phold database directory |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the output filename prefix |
| `--cpu` | Runs Phold using CPU resources rather than GPU acceleration |
| `--hyps` | Focuses the structural annotation analysis on hypothetical proteins |

Using `--hyps` allows us to concentrate on proteins for which Pharokka did not assign a confident functional annotation.

### 5.3. Detaching and Returning to Your tmux Session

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

### 5.4. Exploring the Phold Results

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

In our tested T7 analysis:

| Annotation result | Pharokka | After Phold |
|---|---:|---:|
| Predicted CDSs | 59 | 59 |
| CDSs with unknown functions | 24 | 21 |

Phold provided additional candidate functional assignments for three previously hypothetical proteins, including proteins with predicted similarity to:

- A Gp5.5-like host H-NS inhibitor
- An endonuclease
- A putative toxin–antitoxin-system inhibitor

These assignments are computational predictions and should not be interpreted as experimentally confirmed protein functions.

**Questions to consider:**

- ❓ Did Phold provide additional functional annotations compared with Pharokka?
- ❓ Which hypothetical proteins gained potential functional assignments?
- ❓ Why might structural similarity help identify proteins that sequence-based methods could not annotate?
- ❓ Does a structural match always establish the biological function of a protein?

💡 **Key concept:** Structure-informed annotation complements sequence-based annotation. Combining different types of evidence can improve our understanding of phage proteins, but experimental validation may still be required.

### 5.5. Optional: Visualising the Updated Annotations

Phold also provides a plotting function for visualising its annotation results.

Explore the available options using:

```bash
phold plot --help
```

Try generating a genome map based on the updated annotations and compare it with the map previously generated using Pharokka Plotter.

Can you identify any differences in the functional annotations?

---
---

## 🧠 **Advanced Optional** 5. Improving Functional Annotations with Phold 

After predicting coding sequences (CDSs) and assigning potential protein functions using Pharokka, we can attempt to improve the annotations of proteins whose functions remain unknown.

[Phold](https://github.com/gbouras13/phold) is a bioinformatics tool that uses predicted protein structural information and structural similarity searches to help identify potential functions of bacteriophage proteins.

Unlike approaches that primarily rely on amino acid sequence similarity, Phold can detect relationships between proteins based on their predicted structural features, even when their sequences are relatively divergent.

This can be particularly useful for investigating **hypothetical proteins**, which are common in bacteriophage genomes.

💡 **Note:** Phold can use GPU acceleration to speed up its analyses. In this workshop, we will use the CPU-based approach. Although our T7 test completed in approximately two minutes, larger analyses may take longer. You may wish to start this optional activity towards the end of the workshop.

### 5.1. Introducing tmux: Keeping Analyses Running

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
cd "$WSUSER"
```

If `$WSUSER` is not defined inside tmux, replace it with your own workspace path:

```bash
cd /shared/team/users/your_username
```

💡 **Remember:** Your normal JupyterLab Terminal and your tmux session can have different active Conda environments. Always check which environment is active before running an analysis.

### 5.2. Running Phold on Our T7 Genome

Phold can use the annotated GenBank file generated by Pharokka as its input.

Our input file is:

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
| `-i` | Specifies the annotated GenBank input file |
| `-o` | Specifies the output directory |
| `-d` | Specifies the shared Phold database directory |
| `-t 4` | Uses four CPU threads |
| `-p T7` | Sets the output filename prefix |
| `--cpu` | Runs Phold using CPU resources rather than GPU acceleration |
| `--hyps` | Focuses the structural annotation analysis on hypothetical proteins |

Using `--hyps` allows us to concentrate on proteins for which Pharokka did not assign a confident functional annotation.

### 5.3. Detaching and Returning to Your tmux Session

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

### 5.4. Exploring the Phold Results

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

In our tested T7 analysis:

| Annotation result | Pharokka | After Phold |
|---|---:|---:|
| Predicted CDSs | 59 | 59 |
| CDSs with unknown functions | 24 | 21 |

Phold provided additional candidate functional assignments for three previously hypothetical proteins, including proteins with predicted similarity to:

- A Gp5.5-like host H-NS inhibitor
- An endonuclease
- A putative toxin–antitoxin-system inhibitor

These assignments are computational predictions and should not be interpreted as experimentally confirmed protein functions.

### 5.5. Optional: Visualising the Updated Annotations

Phold also provides a plotting function for visualising its annotation results.

Explore the available options using:

```bash
phold plot --help
```

Try generating a genome map based on the updated annotations and compare it with the map previously generated using Pharokka Plotter.

💡 Optional– Can you identify any differences in the functional annotations?

---
---
## 6. Adding Additional Functional Information — Optional Investigation

Automatic functional assignments may be incomplete. The original workshop suggested several complementary resources, which remain useful when a protein's predicted function is uncertain:

- [eggNOG-mapper](http://eggnog-mapper.embl.de/) — functional annotation of protein sequences; upload a `.faa` file and inspect the returned matches and descriptions.
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) — compare nucleotide or protein sequences with public databases; for a targeted search, consider limiting to viruses or tailed phages while recognising this may miss cellular homologues.
- [HHpred / MPI Bioinformatics Toolkit](https://toolkit.tuebingen.mpg.de/tools/hhpred) — remote-homology detection using profile comparisons.
- [DeepTMHMM](https://dtu.biolib.com/DeepTMHMM) — predicted transmembrane regions; [SignalP](https://services.healthtech.dtu.dk/services/SignalP-6.0/) — signal-peptide predictions.

The original workshop also mentions STEP3 virion-prediction and Phobius/TMHMM. These external services may change; confirm their availability before including them in a timed classroom exercise. Curated additions should include provenance (database, accession, evidence and date), not just a more confident-sounding product name.

---
---
## **🧠 Advanced Optional** 7. Identifying Regulatory Elements 

Functional annotation includes more than CDSs. Some phage genomes also contain promoters, transcription terminators and other regulatory signals; their presence and recognition mechanisms can differ between bacterial host and phage transcription systems.

### 7.1. Candidate transcription terminators

The original workshop uses the [ARNold terminator prediction server](http://rssf.i2bc.paris-saclay.fr/toolbox/arnold/) to search for putative intrinsic (rho-independent) terminators. When the server is available, paste a suitable nucleotide sequence and examine candidate hairpins, free-energy predictions, poly-U-associated sequence features and genomic context.

A predicted hairpin is **not proof of transcription termination**. Check whether candidate sites are positioned sensibly relative to annotated genes and promoter regions.

### 7.2. Candidate promoters and sequence motifs

Phages can use host and/or phage-encoded RNA polymerases. Therefore, one promoter consensus may not apply to every transcriptional class. The original workshop uses upstream sequence extraction followed by motif searches with [MEME Suite](https://meme-suite.org/meme/).

The shared workshop originally referenced:

```bash
python /shared/team/masterclass/viral_genomics/scripts/getUpstreamFromGbk.py \
  -i Results/T7/Annotation/T7_Pharokka/T7.gbk \
  -o Results/T7/Annotation/T7_100bp_upstream.fa \
  -l 100
```

**Not tested in this revision:** Check that this script exists and accepts these arguments before making this exercise compulsory. In a linear genome, upstream sequence must not wrap around the ends. For genes near the ends of a **linear** genome, upstream extraction must not wrap across the ends as though the genome were circular. Use [MEME](https://meme-suite.org/meme/tools/meme) to explore candidate motifs, then verify strand, location and biological plausibility.

---

## 8. Preparing and Tidying GenBank Files

### 8.1. Source information and genome metadata

An annotated genome is more useful when accompanied by accurate source metadata: host, isolation source, collection date, country or location where appropriate, sequencing and assembly methods, and supporting accession information. Use the current [INSDC](https://www.insdc.org/) and [NCBI GenBank submission guidance](https://www.ncbi.nlm.nih.gov/genbank/) to check which qualifiers are expected. Never invent missing source information.

### 8.2. Review feature descriptions and qualifiers

Open the GenBank file in a text viewer or UGENE and inspect features and qualifiers. Predictive qualifiers such as `/product` and `/inference` serve different purposes. Avoid unverified product names or casual deletion of provenance.

The original workshop demonstrated a `grep -v` command to remove selected qualifier lines. **Do not use indiscriminate line-deletion commands for submission-ready GenBank files**: they can remove evidence or accidentally alter structured multi-line fields. Instead, curate features deliberately and validate the exported record with an appropriate submission/format checker.

---

## 9. Submission to INSDC

The International Nucleotide Sequence Database Collaboration (INSDC) consists of GenBank, ENA and DDBJ. Annotation and submission are related but distinct: a local `*.gbk` file generated by an annotation tool is **not automatically submission-ready**.

Review the [NCBI GenBank submission information](https://www.ncbi.nlm.nih.gov/genbank/submit/) and [ENA sequence submission guidance](https://www.ebi.ac.uk/ena/browser/submit) for up-to-date metadata, source features, topology, sequence and annotation requirements. The original Day 2 material directs students to submission guidance rather than requiring an actual submission during the practical. We retain that approach here.

**Discussion:** Which assembly would you submit, and what additional validation would you require first? How would you establish the genome's physical termini and avoid inadvertently reporting assembly artefacts?

---

## 10. Comparing Other Annotation Pipelines — Optional

Pharokka is tailored to phages. The original workshop also introduces **Prokka** and **Bakta**; these tools are primarily developed for prokaryotic genomes. Prokka does offer a viral mode, while Bakta is better introduced here as a bacterial/archaeal annotation tool rather than part of the core T7 analysis.

### 10.1. Prokka comparison on the same T7 input

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/prokka
prokka --version
prokka \
  --kingdom Viruses \
  --gcode 11 \
  --outdir Results/T7/Annotation/T7_Prokka_gcode11 \
  --prefix T7 \
  --cpus 4 \
  "$T7_GENOME"
cat Results/T7/Annotation/T7_Prokka_gcode11/T7.txt
```

On the tested 39,905-bp short-read T7 input, **Prokka (Prodigal) predicted 52 CDSs**, compared with **59** using Pharokka (PHANOTATE). Prokka's CDS count remained 52 when translation table 11 was specified. Different predictions are an opportunity to inspect evidence, not proof that more genes means a better annotation.

### 10.2. Where does Bakta fit?

[Bakta](https://github.com/oschwengers/bakta) is chiefly intended for **bacterial and archaeal genome annotation**. The shared CLIMB environment exists, but **we did not run a Bakta T7 annotation**. Students studying bacterial hosts may explore Bakta in a different, appropriate practical; it is not recommended as the main tool for this phage exercise.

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

abricate --db card --threads 4 "$T7_GENOME" \
  > Results/T7/Annotation/T7_ABRicate/T7_CARD.tsv

abricate --db vfdb --threads 4 "$T7_GENOME" \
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

## 12. Visualising GenBank Comparisons with Clinker — Advanced Optional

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

The original workshop also mentions [LoVis4u](https://github.com/ArtInScience/LoVis4u) for comparative genomic visualisation. We have **not tested** LoVis4u in the current CLIMB environment; leave it as an additional reading/exploration option.

---

## **🧠 Advanced Optional** 13.Optional 1 — Annotating a Long-Read T7 Assembly

**Aim:** Apply the same Pharokka workflow to the Nanopore **Flye** assembly and compare its annotation with the Illumina **Shovill** assembly.

### 13.1. Inspect the Flye FASTA

```bash
ls -lh Results/T7/Assembly/T7_flye/assembly.fasta
grep '^>' Results/T7/Assembly/T7_flye/assembly.fasta
```

The tested Flye file contained one sequence, `contig_1`, measuring **39,983 bp**. Confirm your own file before proceeding.

### 13.2. Annotate using the same database and predictor

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
pharokka run \
  -i Results/T7/Assembly/T7_flye/assembly.fasta \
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

Our tested Flye assembly produced **63 CDSs**, with **28 unknown-function** CDSs, a GC fraction of about **0.48**, and **94.75%** coding density. The short-read assembly produced **59 CDSs**, **24 unknown-function**, and **94.54%** coding density. Do the additional predictions indicate real genes, differing sequence boundaries, or possible assembly/sequence errors? Gene counts alone cannot answer this.

---

**🧠 Advanced Optional** 14. Advanced Optional 2 — Comparing Annotations Across Three Assembly Strategies

**Aim:** Compare annotations of **Shovill (Illumina)**, **Flye (Nanopore)** and **Unicycler (hybrid)**, using the **same phage** rather than mixing different viral contigs. Students who have not completed all assemblies can examine the provided example results.

**🧠 Advanced Optional** 14.1. Check the Unicycler assembly *before* comparing gene counts

```bash
grep '^>' Results/T7/Assembly/T7_unicycler/assembly.fasta
```

In the tested workshop data the hybrid assembly contained **two sequences**:

| Unicycler contig | Length | Closest Pharokka/Mash reference match |
|---|---:|---|
| `1` | 39,778 bp | T7 (`NC_001604`; Mash 999/1000 matching hashes) |
| `2` | 5,386 bp | phiX174 (`CP004084`; Mash 994/1000 matching hashes) |

**Important:** A close Mash match supports identification but does not establish genome completeness or physical topology. Unicycler labelled both as circular; do not accept that as proof that linear T7 has a circular chromosome. The additional phiX174-like sequence must **not** be included in T7-only comparisons. Its origin in the sequencing data is not established by these results.

**🧠 Advanced Optional** 14.2. Extract the T7-like contig (tested example)

Run this Python snippet **only if** the T7-like sequence in your assembly is contig `1`. Otherwise, change the contig identifier after examining your own assembly.

```bash
python - <<'PY'
from pathlib import Path
source = Path('Results/T7/Assembly/T7_unicycler/assembly.fasta')
target = Path('Results/T7/Assembly/T7_unicycler/T7_hybrid.fasta')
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
conda activate /shared/team/conda/rlwesya.mmb-dtp/qc_env
seqfu stats Results/T7/Assembly/T7_unicycler/T7_hybrid.fasta
```

Our extracted file was **one sequence of 39,778 bp**.

**🧠 Advanced Optional** 14.3. Inspect the existing hybrid Pharokka annotation

The tested annotation was run on the **full, two-contig** Unicycler assembly:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
cat Results/T7/Annotation/T7_Unicycler_Pharokka/T7_Unicycler_length_gc_cds_density.tsv
cat Results/T7/Annotation/T7_Unicycler_Pharokka/T7_Unicycler_cds_functions.tsv
```

Pharokka predicted **58 CDSs** on T7-like contig `1` and **8 CDSs** on phiX174-like contig `2` (**66 across the entire file**). For a T7 comparison, use only the statistics and category counts for **contig `1`**. Alternatively, annotate the extracted `T7_hybrid.fasta` as a separate single-contig exercise (not required if the per-contig annotation is already available).

**🧠 Advanced Optional** 14.4. Generate a reliable three-assembly comparison table

The following Python script uses Pharokka's actual TSV files and **selects the correct contig for each assembly**, rather than accidentally mixing the first genome statistics row with the last contig's CDS counts. It saves a TSV summary suitable for opening in a spreadsheet.

```bash
python - <<'PY'
import csv
from pathlib import Path

root = Path('Results/T7/Annotation')
inputs = [
    ('Shovill (short reads)', 'T7_Pharokka', 'T7', 'contig00001'),
    ('Flye (long reads)', 'T7_Flye_Pharokka', 'T7_Flye', 'contig_1'),
    ('Unicycler (hybrid, T7 only)', 'T7_Unicycler_Pharokka', 'T7_Unicycler', '1'),
]

rows = []
for label, folder, prefix, contig in inputs:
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







