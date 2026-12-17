# Comparative Analysis of the Hemoglobin Beta (HBB) Gene Across Species

## Summary
Comparison of the hemoglobin beta (HBB) mRNA sequences of five species using Python, Biopython, and NCBI data.

## Background
Hemoglobin beta is part of the protein that carries oxygen in red blood cells. Because it is essential, parts of the gene are conserved across species, while other parts change over time. Gene names differ between species (HBB in human, chimpanzee, and cow; Hbb-bs in mouse; HBBA in chicken).

## Objective
To find out how similar the HBB gene is across human, chimpanzee, mouse, cow, and chicken, and whether the similarity matches known evolutionary relationships.

## Data
Reference mRNA sequences were downloaded from NCBI (RefSeq) using the Entrez API.

| Species | Gene | Accession |
|---|---|---|
| Human | HBB | NM_000518.5 |
| Chimpanzee | HBB | XM_508242.5 (predicted) |
| Mouse | Hbb-bs | NM_001201391.1 |
| Cow | HBB | NM_173917.2 |
| Chicken | HBBA | NM_205489.3 |

## Methods
1. Retrieved sequences from NCBI with Biopython (Entrez).
2. Calculated sequence length and GC content.
3. Translated the mRNA to protein, starting at the first ATG codon because the mRNA contains a 5' UTR.
4. Calculated pairwise sequence identity using global alignment.
5. Visualized the results as a heatmap.
6. Built a neighbor-joining tree from the identity-based distances.

## Results

### Sequence identity heatmap
![Heatmap](data/results/identity_heatmap.png)

### Gene tree
![Tree](data/results/hbb_tree.png)

Human and chimpanzee were the most similar pair, and chicken was the most divergent sequence. Cow grouped near the primates.

Exact values are in `data/results/identity_matrix.csv` and `data/results/basic_stats.csv`.

## Limitations
- Only one gene and five species were used.
- Pairwise alignment was used instead of a multiple sequence alignment.
- Mouse did not group with the other mammals in the tree, likely because of fast divergence of the rodent Hbb-bs gene and the simple method used.
- The chimpanzee sequence is a computer-predicted (XM) record.

## Future work
- Multiple sequence alignment with MAFFT or Clustal Omega
- Protein-level comparison
- Add more species, including other primates and rodents
- Analyze the sickle cell mutation (HBB position 6)

## How to run
Open `analysis.ipynb` in Google Colab, or run:
```
pip install -r requirements.txt
```

## Tools
Python, Biopython, pandas, matplotlib, NCBI Entrez
