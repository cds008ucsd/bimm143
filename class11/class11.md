# Class 11: AlphaFold Analysis
Crystal Smith (TSN: 200266427)

## Background

We ran 3 AlphaFold2 predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
inform on model reliability

## 1. HIV-PR Monomer

``` r
list.files(path="HIV_monomer_94b5b_1/", 
           full.names = F, 
           pattern=".pdb")
```

    [1] "HIV_monomer_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files<- list.files(path="HIV_monomer_94b5b_1/", 
           full.names = T, 
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs<- pdbaln(pdb_files, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b_1//HIV_monomer_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
#pdbs
```

### RMSD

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

![](class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF

Calculate RMSF- how far apart each amino acid is accross all 5 AlphaFold
models

``` r
rf<- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue Conservation

``` r
aln_file <- list.files(path="HIV_monomer_94b5b_1/",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the `conserv()`
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, typ= "h")
```

![](class11_files/figure-commonmark/unnamed-chunk-9-1.png)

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

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
separate JSON format file in the results directory. We can use either:

``` r
#plot(m1.pdb$atom$b[m1.pdb$calpha], typ= "h")

plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
##The first 10 residues or so are not very reliable
```

## 2. HIV-PR Dimer

\###Read the AF models

``` r
list.files(path="HIV_dimer_23119/", 
           full.names = F, 
           pattern=".pdb")
```

    [1] "HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
pdb_files<- list.files(path="HIV_dimer_23119/", 
           full.names = T, 
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs<- pdbaln(pdb_files, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
#pdbs
```

### RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

Heatmap of the display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-15-1.png)

### RMSF

``` r
rf<- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](class11_files/figure-commonmark/unnamed-chunk-16-1.png)

### Residue Conservation

``` r
aln_file <- list.files(path="HIV_dimer_23119/",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ= "h")
```

![](class11_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99], sim[1:99]), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-21-1.png)

## 3. My Find-a-gene-project Sequence

Hypothetical protein \[Mycobacterium tuberculosis\] Sequence ID:
MBP0556450.1

### Read the AF Models

``` r
pdb_files<- list.files(path="hyp_protein_2e94b/", 
           full.names = T, 
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs<- pdbaln(pdb_files, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_001_alphafold2_ptm_model_5_seed_000.pdb
    hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb
    hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb
    hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_004_alphafold2_ptm_model_3_seed_000.pdb
    hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_001_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 2   name: hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 3   name: hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 4   name: hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_004_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 5   name: hyp_protein_2e94b//hyp_protein_2e94b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 72 non NA positions

Heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-25-1.png)

### RMSF

``` r
rf<- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](class11_files/figure-commonmark/unnamed-chunk-26-1.png)

### Residue Conservation

``` r
aln_file <- list.files(path="hyp_protein_2e94b/",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln)
```

``` r
plot(sim, typ= "h")
```

![](class11_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:72], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-31-1.png)
