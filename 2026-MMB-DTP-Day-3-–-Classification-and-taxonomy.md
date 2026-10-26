# 2026 MMB DTP — Day 3: Phage Classification and Taxonomy

## 1. Finding the Closest Relatives for Your Phage

### 1.1 Using taxMyPhage

As a first step, we can investigate whether our phage belongs to an existing species or genus using [taxMyPhage](https://phagecompass.ku.dk/). A command-line version is also available on [GitHub](https://github.com/amillard/tax_myPHAGE).

taxMyPhage compares double-stranded DNA bacteriophage genomes against reference genomes classified by the International Committee on Taxonomy of Viruses (ICTV).

The web server also provides genomic similarity results that can help us investigate the relationship between our phage and its closest classified relatives.

#### Try it Yourself!

1. Open the [taxMyPhage website](https://globeapp.ku.dk/sws/taxmyphage/).
2. Locate your assembled T7 genome in CLIMB: Example:`Results/T7/Assembly/T7_shovill/T7_phage_AP.fasta`.
3. Submit the genome FASTA sequence using the website's input options.
4. Run the analysis and examine the suggested classification.

**❓Questions to consider:**

- Which species and genus are suggested for our T7 genome?
- Which classified reference phages are most closely related?
- What genomic similarity evidence supports the assignment?

💡 **Remember:** taxMyPhage compares against ICTV-classified reference genomes, not every phage sequence deposited in NCBI. 

### 1.2 Using NCBI Virus Sequence Searches

When working with only a few phage genomes, particularly if you prefer web-based searches, we recommend [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/).

You can search for related phages using the `Search by sequence` function with either the whole genome (nucleotide search) or an individual protein sequence. The underlying algorithm is BLAST, which you may have encountered previously.

💡 **Tip:** What is Blast? Basic Local Alignment Search Tool) compares a DNA or protein sequence against sequences in a database to identify similar sequences, helping us find potential homologues and closely related phages.

💡 **Tip:** Start by searching with your assembled T7 genome. If the results show both high `% coverage` and `% identity`, you have likely identified close relatives. If few significant matches are found, searching with conserved protein sequences may help identify more distant relatives.

Once your search is complete, sort the results by `% coverage` (click on the column heading). This allows you to identify database sequences that align across the largest proportion of your query genome.

You should find that several of the closest matches are closely related to T7, potentially including isolates belonging to the same species.

From these results, select a representative set of closely related genomes for further investigation or download. We recommend selecting **no more than 15 genomes** for the next exercise.

⚠️ Selecting too many genomes may exceed the limits of the web-based analysis tools.


#### Tips

- Use Refine Search to narrow down the results.
- Filter by Sequence type → RefSeq to focus on curated reference records, rather than every available isolate.
- Use Select Columns to customise the information displayed in the results table.

#### Further Investigations within NCBI Virus

Once you have selected a subset of sequences, you can explore the `Align` and `Build phylogenetic tree` functions to investigate their relationships.

Remember that these analyses include the selected database sequences, **not automatically your own assembled T7 genome**.


### Using NCBI Virus Taxonomy Information

NCBI Virus can also be used to investigate the taxonomy of particular phage groups.

For example, search for the genus `Teseptimavirus`, which includes bacteriophage T7, and explore the available nucleotide sequences and reference genomes.

Try filtering the results to display **complete genomes** or **RefSeq records**.

**Questions to consider:**

- How many sequences are available for this genus?
- How many are complete genomes or RefSeq records?
- Why might the number of deposited sequences differ from the number of recognised species?

💡 **Remember:** NCBI sequence records and officially recognised ICTV taxa are not equivalent. Multiple isolates may belong to the same species.

### 1.3 Using ViPTree to Find Closest Relatives

If your BLAST searches identify few closely related genomes, you can alternatively submit your phage genome to the [ViPTree server](https://www.genome.jp/viptree/upload).

ViPTree compares the predicted proteins encoded by viral genomes using genome-wide amino acid similarity and places your phage within a reference-based viral proteomic tree. This can help identify evolutionary relationships that may not be apparent from nucleotide sequence comparisons alone.

#### Try It Yourself!

1. Open the [ViPTree web server](https://www.genome.jp/viptree/upload).
2. Upload your assembled T7 genome (`T7_phage_AP.fasta`).
3. Run the analysis and explore where your phage is placed relative to reference phages.

**Questions to consider:**

- Which phages cluster most closely with your T7 genome?
- Are these relationships consistent with your BLAST and taxMyPhage results?
- Can you identify the broader taxonomic group containing T7?

💡 **Tip:** ViPTree has several interactive features for exploring and downloading proteomic trees. Feel free to investigate these in your own time.

💡 **Remember:** A proteomic tree provides evidence of evolutionary relationships, but its topology alone does not establish an official taxonomic classification.

---

## 2. Assessment of Intergenomic Similarity

As discussed in the theory session, **intergenomic nucleotide similarity** is an important criterion for distinguishing bacteriophage species and genera.

For this exercise, we will use [VIRIDIC](https://rhea.icbm.uni-oldenburg.de/VIRIDIC/) (*Virus Intergenomic Distance Calculator*), developed by Cristina Moraru and colleagues.

VIRIDIC uses BLASTn-based comparisons to calculate pairwise genomic similarities between viruses. This allows us to investigate whether our phage is sufficiently similar to reference genomes to be considered part of an existing species or genus.

For many tailed bacteriophages, **95% intergenomic similarity** is commonly used as a species-level guideline, while **70%** is often used at the genus level. However, these thresholds are not universal, and taxonomic assignments should follow the criteria established for the relevant viral group.

### 2.1. Preparing the Genomes for VIRIDIC

To investigate our T7 genome, we first need a selection of closely related reference genomes from NCBI Virus, as explored in the previous section.

First, return to your CLIMB workspace, define the working-directory variable if needed, and create a directory for classification results:

```bash
export WSUSER=/shared/team/users/your_username
cd "$WSUSER"
mkdir -p Results/T7/Classification
```

Set the T7 genome path (adjust the filename if yours differs), then check that the file exists:

```bash
export T7_GENOME="$WSUSER/Results/T7/Assembly/T7_shovill/T7_phage_XX.fasta"  # Hint: XX is your initial!
ls -lh "$T7_GENOME"
```

If `$T7_GENOME` is not defined in your current terminal, set it again using the Shovill assembly:

```bash
export T7_GENOME="$WSUSER/Results/T7/Assembly/T7_shovill/T7_phage_XX.fasta"  # Hint: XX is your initial!
```

Download your selected T7-related reference genomes from **NCBI Virus** in FASTA format. We recommend selecting no more than 20 representative genomes for this exercise.

Save the downloaded multi-FASTA file in your classification directory as:

`Results/T7/Classification/T7_relatives.fasta`

❗ **Important:** Do not forget to include your **own assembled T7 genome** in the VIRIDIC analysis!

We can combine our genome with the downloaded reference sequences using the `cat` command:

```bash
cat "$T7_GENOME" \
  Results/T7/Classification/T7_relatives.fasta \
  > Results/T7/Classification/T7_viridic.fasta
```

The `cat` command joins the contents of the two FASTA files into a single multi-FASTA file without modifying the originals.

Check how many sequences are included:

```bash
grep -c '^>' Results/T7/Classification/T7_viridic.fasta
```

The number should equal your selected reference genomes **plus one**, representing our assembled T7 genome.

You can also examine the sequence identifiers:

```bash
grep '^>' Results/T7/Classification/T7_viridic.fasta
```

Make sure every sequence has a **unique FASTA identifier**, so that the genomes can be distinguished in the VIRIDIC results. For example, avoid including the same accession twice.

```bash
grep '^>' Results/T7/Classification/T7_viridic.fasta | cut -d ' ' -f 1 | sort | uniq -d
```

If this prints any identifiers, review your downloaded sequences before submitting.

### 2.2. Running VIRIDIC

1. Open the [VIRIDIC web server](https://rhea.icbm.uni-oldenburg.de/VIRIDIC/).
2. Create a new project.
3. Upload the combined FASTA file (`T7_viridic.fasta`).
4. Check that all sequences have been accepted.
5. Run the analysis and explore the results.

### 2.3. Interpreting the VIRIDIC Results

VIRIDIC generates a pairwise genomic similarity matrix and visualisations that allow us to examine relationships between the selected phage genomes.

A high similarity value suggests closely related genomes, whereas lower similarity values indicate greater genomic divergence.

You can also look for a precomputed T7 example in the [original Day 3 workshop repository](https://github.com/quadram-institute-bioscience/phage-annotation-workshop/tree/main/day_3), which you can explore if the web server is busy or you do not have enough time to complete the analysis.

**Questions to consider:**

- ❓ Which reference genome is most similar to our assembled T7 genome?
- ❓ Can you identify the approximate species and genus boundaries?
- ❓ Do the VIRIDIC results agree with those from taxMyPhage and NCBI Virus?
- ❓ Why is it important to include appropriate reference genomes when investigating taxonomic relationships?

💡 **Remember:** VIRIDIC provides evidence of genomic similarity, but assigning a phage to a species or genus also requires consideration of current ICTV taxonomy and other relevant biological and genomic evidence.

---

## 3. Preparing the Phylogenetic Analysis Environment

For the next part of the workshop, we will use three bioinformatics tools to construct phylogenetic trees:

| Tool | Purpose |
|---|---|
| [MAFFT](https://mafft.cbrc.jp/alignment/software/) | Performs multiple sequence alignment |
| [TrimAl](https://trimal.readthedocs.io/) | Removes poorly aligned regions from multiple sequence alignments |
| [IQ-TREE](https://iqtree.github.io/) | Constructs maximum-likelihood phylogenetic trees and assesses branch support |

💡 **Note:** To save installation time and disk space during the workshop, these tools have already been installed together in a Conda environment on CLIMB. You do not need to install them individually. 

Activate the environment:

```bash
conda activate /shared/team/users/arezoo/conda/taxon
```

Check the installed tools:

```bash
mafft --version
trimal -h
iqtree --version
```

The tested environment contains **MAFFT v7.526**, **TrimAl v1.5.rev1** and **IQ-TREE v3.1.4**.

💡 **Remember:** If you open a new terminal or tmux session, you may need to reactivate the Conda environment before running these programs.

---

## 4. Building a Marker Gene Tree

In this practical, we will find DNA polymerase homologues in NCBI Virus, extract the DNA polymerase predicted from our assembled T7 genome, align the proteins with MAFFT, trim the alignment with TrimAl and infer a maximum-likelihood tree using IQ-TREE. We will explore the resulting tree in iTOL in Section 6.

### 4.1. Collecting Conserved Genes with NCBI Virus

In the same way that we looked for genomic relatives, we can search for particular sets of conserved proteins and download them quite easily.

#### Search by Name

Using the example of T7, we've seen that it belongs to the genus *Teseptimavirus*. Now we can search for `Teseptimavirus` in [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/) and refine the protein results to find **DNA polymerase I** sequences.

For our practical, follow these steps:

1. Open [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/).
2. Under **Taxonomy Search**, enter `Teseptimavirus` and select the genus from the dropdown menu (`taxid:110456`).
3. On the results page, select the **Protein** tab.
4. In the left-hand **Refine Results** panel, expand **Genome Organization → Has Proteins**.
5. Enter `DNA polymerase` and select **DNA polymerase I** from the suggested protein names.
6. Select approximately **10–15 DNA polymerase sequences** from representative phages.
7. Download the selected proteins in **FASTA format**.

In our tested example, we selected 15 reference DNA polymerase sequences from different phages, including *Escherichia*, *Yersinia* and *Salmonella* phages.

💡 **Tip:** Avoid selecting many sequences from the same phage or numerous nearly identical isolates. A representative dataset is generally more informative than a very large collection of redundant sequences.

#### Search by Sequence

Alternatively, use the annotated genome to copy a suitable marker protein sequence and search for its homologues.

The choice of marker gene will depend on your phage. Use the [ICTV Taxonomy](https://ictv.global/taxonomy) resources, [ICTV Reports](https://ictv.global/report) or published manuscripts to determine which markers are most appropriate for the taxonomic group being investigated.

When in doubt, commonly investigated markers include **terminase large subunit (TerL)**, **major capsid protein** or **DNA polymerase**, provided that suitable homologues are available.

Use the protein sequence search function, refine your results to a manageable number of sequences (**fewer than 50**) with suitable outgroups where available, and download them in FASTA format.

💡 **Remember:** All sequences used for a marker-gene phylogeny should represent homologous proteins suitable for alignment.

### 4.2. Practical Exercise — Preparing Our T7 DNA Polymerase Dataset

Before building our phylogenetic tree, we need to combine the DNA polymerase sequences downloaded from NCBI Virus with the DNA polymerase predicted from our own assembled T7 genome.

#### Step 1 — Identify the T7 DNA Polymerase

First, return to your workspace and prepare the classification directory:

```bash
cd "$WSUSER"
mkdir -p Results/T7/Classification
```

Search the Pharokka annotation table for DNA polymerase:

```bash
grep -i 'DNA polymerase' \
  Results/T7/Annotation/T7_Pharokka/T7_cds_final_merged_output.tsv
```

In our tested T7 assembly, the DNA polymerase was identified as:

`BLWEMVFB_CDS_0015 — DNA polymerase I`

The amino acid sequences predicted by Pharokka are available in:

`Results/T7/Annotation/T7_Pharokka/phanotate.faa`

#### Step 2 — Extract Our DNA Polymerase Sequence

We can use `awk` to extract the selected protein from the FASTA file:

```bash
awk '
  /^>/ {
    keep = ($1 == ">BLWEMVFB_CDS_0015")
  }
  keep {print}
' Results/T7/Annotation/T7_Pharokka/phanotate.faa \
  > Results/T7/Classification/T7_DNA_polymerase_query.faa
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `awk` | Processes text files by identifying patterns and performing actions |
| `/^>/` | Recognises FASTA header lines beginning with `>` |
| `$1` | Refers to the first whitespace-separated field |
| `keep` | A variable used to retain the selected protein header and its sequence |
| `>` | Redirects output to a new file |

Check the extracted protein:

```bash
grep '^>' Results/T7/Classification/T7_DNA_polymerase_query.faa
```

Our tested T7 DNA polymerase contained **704 amino acids**.

💡 **Note:** CDS identifiers can differ between annotation runs, so make sure you extract the correct DNA polymerase from your own results.

#### Step 3 — Upload the Reference Proteins to CLIMB

Download the selected DNA polymerase protein sequences from NCBI Virus to your computer.

In CLIMB JupyterLab, navigate to:

`Results/T7/Classification/`

Upload the downloaded FASTA file using the JupyterLab file browser.

NCBI Virus may save the downloaded file as `sequences.fasta`.

Return to your CLIMB Terminal:

```bash
cd "$WSUSER/Results/T7/Classification"
```

Rename the downloaded file:

```bash
mv sequences.fasta T7_DNA_polymerase_relatives.faa
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `mv` | Moves or renames a file |
| `grep -c '^>'` | Counts FASTA sequence headers |
| `grep '^>'` | Displays FASTA sequence identifiers |

Check the downloaded sequences:

```bash
grep -c '^>' T7_DNA_polymerase_relatives.faa
grep '^>' T7_DNA_polymerase_relatives.faa
```

In our test, the downloaded file contained **15 reference DNA polymerase proteins**, including the T7 reference protein `NP_041982.1`.

#### Step 4 — Combine the Protein Sequences

❗ **Don't forget to include the protein from your own assembled T7 genome!**

Combine the downloaded reference proteins with our T7 DNA polymerase:

```bash
cat T7_DNA_polymerase_query.faa \
    T7_DNA_polymerase_relatives.faa \
    > T7_DNA_polymerase.fasta
```

Check the combined FASTA file:

```bash
# Count the sequences
grep -c '^>' T7_DNA_polymerase.fasta
# Check for duplicate sequence identifiers
grep '^>' T7_DNA_polymerase.fasta | cut -d ' ' -f 1 | sort | uniq -d
```

Our tested dataset contained **16 protein sequences**, with no duplicate identifiers. The reference T7 protein is included deliberately for comparison; it was identical to our query across the alignment.

💡 **Tip:** The `cat` command combines the contents of files. The `sort | uniq -d` pipeline helps identify sequence identifiers that appear more than once.

### 4.3. Multiple Sequence Alignment

The first step in building a phylogenetic tree is performing a **multiple sequence alignment (MSA)**. This allows us to compare homologous amino acid positions across different proteins.

There are many great alignment tools available. Today we will use [MAFFT version 7](https://doi.org/10.1093/molbev/mst010), already installed in our `taxon` Conda environment.

Activate the environment:

```bash
conda activate /shared/team/users/arezoo/conda/taxon
```

Make sure you are working in the correct directory:

```bash
cd "$WSUSER/Results/T7/Classification"
```

To access the help menu:

```bash
mafft --help
```

If you are unsure which alignment settings to use, MAFFT provides an automatic option:

```bash
mafft --auto T7_DNA_polymerase.fasta \
  > mafft_T7_DNA_polymerase.fasta
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `mafft` | Runs the multiple sequence alignment program |
| `--auto` | Automatically selects an alignment strategy |
| `T7_DNA_polymerase.fasta` | Input protein sequences |
| `>` | Saves the alignment to a new FASTA file |

💡 **Tip:** It is good practice to name your output files so that you remember what you did. For example, if the input is `T7_DNA_polymerase.fasta`, we can name the output `mafft_T7_DNA_polymerase.fasta`.

In our tested analysis, MAFFT aligned **16 proteins** and produced an alignment of **728 amino acid positions**, using the L-INS-i strategy.

### 4.4. Checking the MSA

There are several ways to visualise multiple sequence alignments.

We can take a quick look on the command line using:

```bash
less mafft_T7_DNA_polymerase.fasta
```

Press `Q` to exit `less`.

Alternatively, download the alignment and open it in [UGENE](https://ugene.net/) or [SeaView](https://doua.prabi.fr/software/seaview) to inspect the sequences more closely.

Look for sequences with unusually long insertions, missing regions or excessive gaps. If necessary, remove unsuitable sequences from the original FASTA file and repeat the alignment.

### 4.5. Trimming the Alignment

We will use [TrimAl](https://trimal.readthedocs.io/) to perform a quick automatic trimming of our MSA using the `gappyout` setting.

Trimming removes selected alignment columns that contain gaps or may be less reliable for phylogenetic analysis.

To access the help menu:

```bash
trimal -h
```

Run TrimAl:

```bash
trimal \
  -in mafft_T7_DNA_polymerase.fasta \
  -out mafft_gappyout_T7_DNA_polymerase.fasta \
  -gappyout
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `trimal` | Runs the alignment-trimming program |
| `-in` | Specifies the input multiple sequence alignment |
| `-out` | Specifies the trimmed alignment output file |
| `-gappyout` | Automatically selects columns to retain based on gap patterns |

### 4.6. Checking the Trimmed MSA

Check that the trimmed alignment contains all 16 proteins:

```bash
grep -c '^>' mafft_gappyout_T7_DNA_polymerase.fasta
```

You can also use TrimAl to investigate sequence identity:

```bash
# Before trimming
trimal -in mafft_T7_DNA_polymerase.fasta -sident
# After trimming
trimal -in mafft_gappyout_T7_DNA_polymerase.fasta -sident
```

In our test, the average pairwise sequence identity increased from **97.02% before trimming** to **97.58% after trimming**. This does not, by itself, establish that the trimmed alignment is better.

Our trimmed alignment contained **704 amino acid positions**.

Interestingly, our assembled T7 DNA polymerase (`BLWEMVFB_CDS_0015`) was **100% identical** to the NCBI T7 reference protein (`NP_041982.1`) across the aligned positions.

❓ **Check the MSA again in UGENE or SeaView.** What has changed? Is the alignment of sufficient quality to proceed with phylogenetic analysis?

💡 **Remember:** Trimming does not automatically improve an alignment. Removing too many positions may also remove useful phylogenetic information.

### 4.7. Tree Building

We will use the [IQ-TREE](https://iqtree.github.io/) suite to construct a **maximum-likelihood phylogenetic tree**.

IQ-TREE includes methods for selecting evolutionary models and evaluating the statistical support of inferred relationships.

Depending on which parameters you use, different methodological references may need to be cited when publishing a tree built with IQ-TREE.

In our `taxon` environment, we have **IQ-TREE v3.1.4**.

Run:

```bash
iqtree \
  -s mafft_gappyout_T7_DNA_polymerase.fasta \
  -m MFP \
  -B 1000 \
  -alrt 1000 \
  -T 4
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `iqtree` | Runs the IQ-TREE phylogenetic analysis program |
| `-s` | Specifies the input multiple sequence alignment |
| `-m MFP` | Uses ModelFinder Plus to select an appropriate substitution model |
| `-B 1000` | Performs 1,000 ultrafast bootstrap replicates to estimate branch support |
| `-alrt 1000` | Performs 1,000 SH-aLRT replicates to assess branch support |
| `-T 4` | Uses four CPU threads |

If everything runs successfully, IQ-TREE generates several output files:

| File extension | Description |
|---|---|
| `.iqtree` | Detailed analysis report, including model selection and tree statistics |
| `.log` | Record of the analysis |
| `.treefile` | Maximum-likelihood phylogenetic tree |
| `.contree` | Consensus tree containing support information |
| `.mldist` | Estimated evolutionary distances between sequences |

We suggest checking the `.iqtree` report first, because it provides details about the methods used and the inferred phylogeny.

For example:

```bash
grep -E 'Input data|Best-fit model|Model of substitution' \
  mafft_gappyout_T7_DNA_polymerase.fasta.iqtree
```

In our tested analysis, IQ-TREE reported:

```text
Input data: 16 sequences with 704 amino-acid sites
Best-fit model according to BIC: JTTDCMUT+G4
Model of substitution: JTTDCMUT+G4
```

The `JTTDCMUT+G4` model describes amino acid substitution patterns and allows evolutionary rates to vary among alignment sites.

The analysis also calculated **SH-aLRT and ultrafast bootstrap support values**, which we can examine when interpreting our phylogenetic tree.

💡 **Remember:** Statistical support values help us evaluate the reliability of particular branches, but they do not guarantee that the inferred evolutionary relationships are correct.

Once the analysis is complete, you can open the `.treefile` or `.contree` file in a phylogenetic tree viewer.

In Section 6, we will use **iTOL** to visualise our tree and investigate the relationships between our T7 DNA polymerase and its closest homologues.

---

##  Optional — 5. One-Click Trees with Phylogeny.fr 

If you don't have many sequences and want a quick look at what their phylogenetic tree might look like, we recommend [Phylogeny.fr One Click Mode](https://www.phylogeny.fr/analysis/one-click).

In One Click Mode, the software makes most of the decisions about multiple sequence alignment, alignment curation and tree-building methods for you. Simply upload a `.fasta` file containing your nucleotide or amino acid sequences, select an analysis mode and let the web server generate a phylogenetic tree.

The current workflow includes:

- Alignment: MAFFT
- Alignment curation: ClipKit (optional)
- Tree building: FastTree (Fast mode) or IQ-TREE (Accurate mode)
- Tree visualisation: Interactive tree viewer

### Try It Yourself!

1. Open [Phylogeny.fr One Click Mode](https://www.phylogeny.fr/analysis/one-click).
2. Upload the `T7_DNA_polymerase.fasta` file used in our previous exercise.
3. Select **Fast** or **Accurate** mode and run the analysis.
4. Compare the resulting tree with the one generated using MAFFT, TrimAl and IQ-TREE on CLIMB.

❓ Are the relationships between the phages consistent across the two trees?

💡 **Remember:** One-click tools are convenient for exploratory analyses, but it is still important to understand the methods used and assess the quality of the resulting tree.

---

## 6. Investigating Your Tree with iTOL

The [Interactive Tree of Life (iTOL)](https://itol.embl.de/) is a web-based tool commonly used to **visualise, explore and annotate phylogenetic trees**.


💡 **New to phylogenetic trees?**

Before exploring your tree in iTOL, take a few minutes to learn how to interpret evolutionary relationships:

- [Reading phylogenetic trees — EMBL-EBI](https://www.ebi.ac.uk/training/online/courses/introduction-to-phylogenetics/what-is-a-phylogeny/interpreting-patterns-of-relatedness/)
- [Phylogenetic trees — Khan Academy](https://www.khanacademy.org/science/biology/her/tree-of-life/a/phylogenetic-trees)

**Remember:** Two sequences appearing next to each other on a tree are not necessarily the closest relatives. Look at how their branches connect and, for a rooted tree, identify their most recent common ancestor. Branch lengths can also indicate the amount of evolutionary change when the tree is drawn to scale.

You can use the free version to explore your trees, although some features and storage options may require a subscription.

### Try It Yourself!

1. Open the [iTOL website](https://itol.embl.de/).
2. Download the `.contree` or `.treefile` generated by IQ-TREE from your CLIMB JupyterLab workspace.
3. Upload your tree file to iTOL.
4. Explore the available visualisation options, including tree layout, branch labels, node support values and rooting.

Try displaying your tree in different layouts and examining how closely related phages cluster together.

**Questions to consider:**

❓ Which phages form closely related groups?

❓ Which branches have strong statistical support?

❓ Does changing the tree layout affect the evolutionary relationships?

❓ Can you identify an appropriate outgroup to root your tree?

💡 **Remember:** Changing the visual layout of a tree does not change the inferred evolutionary relationships. However, rooting the tree affects how we interpret the direction of evolutionary relationships, so an appropriate outgroup or other rooting evidence is needed.

**🧠 Optional advanced challenge** — Explore outgroups: Our T7 DNA polymerase dataset contains closely related proteins from *Teseptimavirus* but no designated outgroup. Can you find a suitable homologous DNA polymerase from a related, more distant genus, repeat the MAFFT → TrimAl → IQ-TREE workflow, and compare the rooted and unrooted representations in iTOL? Select an outgroup that can still be aligned reliably with the ingroup.

