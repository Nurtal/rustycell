# RsutyCell

"FastQC but in rust and for single cell"

-> Handle data preprocessing with a GUI and fast rust parser backend


## Doc
### Étapes expérimentales d’une manip scRNA-seq
#### Préparation de l’échantillon
On part d’un tissu ou d’une culture cellulaire. Dissociation en cellules uniques viables (digestion enzymatique, FACS, microfluidique).
Objectif : obtenir une suspension de cellules intactes, chacune isolée. Capture des cellules et encapsulation Selon la plateforme (ex. 10x Genomics Chromium), chaque cellule est encapsulée dans une microgoutte avec :
des billes recouvertes d’oligos spécifiques,
un code-barres unique par cellule (cell barcode),
et un code moléculaire unique (UMI, unique molecular identifier) par molécule d’ARN.
Chaque ARNm transcrit dans cette cellule sera donc étiqueté de deux manières :
par cellule (barcode),
par molécule (UMI, pour corriger les PCR duplicates).

#### Lyse & rétrotranscription
La cellule est lysée → l’ARNm est capturé par les oligos (via une queue poly-T).

Rétrotranscription en cDNA → PCR d’amplification.

Construction de librairie & séquençage

Le cDNA est fragmenté, adapté et préparé pour séquençage Illumina.

Résultat : fichiers de séquençage FASTQ avec les reads bruts.

### Étapes bio-informatiques (processing)

Alignement & comptage (Cell Ranger, STARsolo, Salmon Alevin, etc.)
À partir des FASTQ, le pipeline fait :

Démultiplexage par barcodes cellules.

Collapsing des UMI (élimine doublons PCR).

Alignement des reads sur un transcriptome de référence.

Comptage des transcrits → création d’une matrice gène-cellule.

### Fichiers générés à la fin
#### Fichiers bruts (séquenceurs)

*.fastq.gz

Chaque read avec son identifiant, la séquence, la qualité (Phred score).

Généralement en 2 ou 3 fichiers par cellule (ou par lane) :

Read 1 = barcode + UMI,

Read 2 = séquence transcript,

(Optionnel : Index reads).

#### Résultats du pipeline (ex : Cell Ranger de 10x Genomics)

Dossier type outs/filtered_feature_bc_matrix/ avec :

matrix.mtx → matrice creuse (sparse) : gènes × cellules.

features.tsv (ou genes.tsv) → liste des gènes, ID + nom.

barcodes.tsv → liste des cellules avec leurs barcodes uniques.

Ces trois fichiers ensemble constituent la matrice de comptage utilisée pour toutes les analyses downstream.

#### Fichiers de QC & rapports

Rapport HTML avec stats : nombre de cellules détectées, % mitochondrial, saturation de séquençage, etc.

Fichiers log.

#### Formats d’analyse downstream (Scanpy, Seurat, etc.)

.h5ad (Scanpy, Python) ou .rds (Seurat, R) : contiennent la matrice de comptage + toutes les métadonnées, normalisations, clustering, etc.

## En résumé

Expérimentalement : cellule → capture → barcoding + UMI → cDNA → séquençage.

Bio-informatique : FASTQ → alignement + comptage → matrice de comptage (gènes × cellules).

Fichiers clés en sortie :

fastq.gz (bruts du séquenceur),

matrix.mtx, features.tsv, barcodes.tsv (matrice filtrée),

puis formats analytiques (.h5ad, .rds) après QC/normalisation.
