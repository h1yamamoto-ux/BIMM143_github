# Class 11: Alpha Folding Analysis
Hideaki Yamamoto 200141254

## Background

We ran 3 AlphaFold2 predictions,

-HIV-PR_monomer -HIV-PR_dimer -My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
infomr on model realibility

## 1. HIV-PR Monomer

### Read the 5 AF models

``` r
list.files(path="HIV_monomer_94b5b",
           full.names = F,
           pattern=".pdb")
```

    [1] "HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_monomer_94b5b",
           full.names = T,
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
#pdbs
```

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

and make a heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-5-1.png)

Calculate RMSF - how far apart each amino-acid is accross all 5
AlphaFold models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIV_monomer_94b5b",
                       pattern=".a3m$",
                        full.names = TRUE)
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF score (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “N-factor” col and in a
separate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdbs)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdbs): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-12-1.png)

## 2. HIV-PR Dimer

### Read the AF models

``` r
pdb_files_dimer <- list.files(path="HIV_dimer_23119",
                              full.names=TRUE,
                              pattern=".pdb$")

pdbs_dimer <- pdbaln(pdb_files_dimer, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000.pdb 

### RMSD

``` r
rd_dimer <- rmsd(pdbs_dimer, fit=T)
```

    Warning in rmsd(pdbs_dimer, fit = T): No indices provided, using the 198 non NA positions

``` r
library(pheatmap)

colnames(rd_dimer) <- paste0("m",1:5)
rownames(rd_dimer) <- paste0("m",1:5)
pheatmap(rd_dimer)
```

![](Class11_files/figure-commonmark/unnamed-chunk-15-1.png)

### RMSF

``` r
rf_dimer <- rmsf(pdbs_dimer$xyz)
plot.bio3d(rf_dimer)
```

![](Class11_files/figure-commonmark/unnamed-chunk-16-1.png)

### Residue Conservation

``` r
aln_file_dimer <- list.files(path="HIV_dimer_23119",
                       pattern=".a3m$",
                        full.names = TRUE)
aln_dimer <- read.fasta(aln_file_dimer[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln_dimer)
```

Plot this conservation result

``` r
plot(sim, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
con <- consensus(aln_dimer, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
length(sim)
```

    [1] 132

``` r
length(unique(m1.pdb$atom$resno))
```

    [1] 99

``` r
m2.pdb <- read.pdb(pdb_files_dimer[1])

nongap_dimer <- aln_dimer$ali[1, ] != "-"
sim_chain <- sim[nongap_dimer]

sim_chain <- sim_chain[1:99]

sim_dimer_full <- rep(sim_chain, 2)

length(sim_dimer_full)
```

    [1] 198

``` r
occ_dimer <- vec2resno(sim_dimer_full, m2.pdb$atom$resno)
write.pdb(m2.pdb,
          o=occ_dimer,
          file="dimer_conserv.pdb")
```

\###AF scores (pLDDT & PAE score plots)

``` r
plotb3(pdbs_dimer$b[1,], typ="l", lwd=2, sse=pdbs_dimer)
```

    Warning in plotb3(pdbs_dimer$b[1, ], typ = "l", lwd = 2, sse = pdbs_dimer):
    Length of input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs_dimer$b[2,], typ="l", col="red")
points(pdbs_dimer$b[3,], typ="l", col="blue")
points(pdbs_dimer$b[4,], typ="l", col="darkgreen")
points(pdbs_dimer$b[5,], typ="l", col="orange")

abline(v=99.5, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-24-1.png)

points(pdbs_dimer$b[2,], typ="l", col="red")
points(pdbs_dimer$b\[3,\], typ=“l”, col=“blue”)
points(pdbs_dimer$b[4,], typ="l", col="darkgreen")
points(pdbs_dimer$b\[5,\], typ=“l”, col=“orange”)

abline(v=99.5, col=“gray”)

## 3. My Find-A-Gene Sequence

## Read AF Models

``` r
pdb_files <- list.files(path="RBP4_findagene_3a828",
                        full.names=TRUE,
                        pattern=".pdb$")

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb
    RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 4   name: RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: RBP4_findagene_3a828/RBP4_findagene_3a828_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 176 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-27-1.png)

### RMSF

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-28-1.png)

### REsidue Conservation

``` r
aln_file <- list.files(path="RBP4_findagene_3a828",
                       pattern=".a3m$",
                       full.names=TRUE)

aln <- read.fasta(aln_file[1], to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [217] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"

``` r
length(sim)
```

    [1] 227

``` r
length(unique(m1.pdb$atom$resno))
```

    [1] 99

``` r
length(sim)
```

    [1] 227

``` r
length(unique(m1.pdb$atom$resno))
```

    [1] 99

``` r
dim(aln$ali)
```

    [1] 992 227

``` r
length(pdbseq(m1.pdb))
```

    [1] 99

``` r
m1.pdb <- read.pdb(pdb_files[1])

nongap <- aln$ali[1, ] != "-"
sim_query <- sim[nongap]

occ <- vec2resno(sim_query, m1.pdb$atom$resno)

write.pdb(m1.pdb, o=occ, file="FG_conserv.pdb")
```

\###AF scores (pLDDT & PAE score plots)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdbs)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdbs): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-37-1.png)
