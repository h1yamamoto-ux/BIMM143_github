# Class 9: Structural Bioinformatics (pt1)
Hideaki Yamamoto 200141254

## Background

The [PDB database](https://www.rcsb.org/3d-view/1IEP) is the main
repository of biomolecular structure information. Let’s have a look at
the composition of this database:

Visit PDB and click: Analyze -\> PDB Statistics -\> Experimental Method
-\> Summary

We can “scrape” data from this page with the **datapaste** package that
we can install from CRAN `install.packages("datapaste")`

Then “addins” -\> Paste as data.frame”:

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208193 37686 14866         407              267
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23
    7      90    37 261546

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
# Q1: Percentage of structures solved by X-Ray and EM

pdb$Xray[7] / pdb$Total[7] * 100
```

    [1] 79.60091

``` r
pdb$EM[7] / pdb$Total[7] * 100
```

    [1] 14.40894

> Q2: What proportion of structures in the PDB are protein?

``` r
prot.ind <- pdb$Molecular.Type == "Protein (only)"
pdb$Total[prot.ind]
```

    [1] 224104

``` r
total.ind <- pdb$Molecular.Type == "Total"
pdb$Total[total.ind]
```

    [1] 261546

``` r
pdb$Total[prot.ind] / pdb$Total[total.ind] * 100
```

    [1] 85.68435

> Q3. Type HIV in the PDB website search box on the home page and
> determine how many HIV-1 protease structures are in the current PDB?

There are 1,198 HIV protease structures in the current PDB.

## The Mol-Star viewer

> Q4. Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

Only the oxygen atom is shown because hydrogen atoms are generally too
small to be resolved in X-ray crystallography at this resolution.
Therefore, the positions of the hydrogen atoms are not included in the
structure, and each water molecule is represented by only its oxygen
atom.

> Q5. There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

The conserved water molecule in the HIV protease binding site is water
residue 308 (HOH 308).

This view is embedded into many newer bioinformatics databases including
the PDB and UniProt. The viewer is also accessible from its homepage:
https://molstar.org

> Q6. Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

![The HIV-Pr dimer bound to a drug molecule](1HSG.png)

HIV-Protease (or HIV-PR for short) is a critical HIV enzyme required for
virus replication. It is and Aspartal protease, which means it use Asp
amino acid residues to cleave proteins.

![The HIV-Pr dimer D25 and important water
highlighted](1HSG%20copy%202.png)

![Molecular surface display showing binding site/inhibitor
fit](1HSG%20copy%203.png)

## Bio3D in R

The **bio3d** package is for structural bioinformatics and allows us to
read structural data and perform bioinformatics analysis all within R
itself:

``` r
library(bio3d)

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdbseq(hiv)
```

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

> Q7. How many amino acid residues are there in this pdb object?

``` r
length(pdbseq(hiv))
```

    [1] 198

> Q8. Name one of the two non-protein residues?

``` r
unique(hiv$atom$resid[hiv$atom$type == "HETATM"])
```

    [1] "MK1" "HOH"

One of the two non-protein residues is MK1.

> Q9. How many protein chains are in this structure?

``` r
length(unique(hiv$atom$chain[hiv$atom$type == "ATOM"]))
```

    [1] 2

### Quick structure viz in R

We can use the new *bio3d.view* package to more easily view structures
quickly in R:

``` r
library(bio3dview)
view.pdb(hiv)
```

![](Class09_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
# Select our two ASP 25 amino acids
asp <- atom.select(hiv, resno=25)

# Draw them highlighted in Spacefill
view.pdb(hiv, 
         highlight = asp,
         highlight.style = "spacefill"
         )
```

![](Class09_files/figure-commonmark/unnamed-chunk-15-1.png)

## Predict the dynamics of ADK

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.012 seconds.
     Diagonalizing Hessian...   Done in 0.273 seconds.

``` r
plot(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-16-1.png)

Also make a little molecular moview (trajectory) for viewing in Mol-star

``` r
mktrj(m, file="adk_dynamics.pdb")
```

``` r
view.nma(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-18-1.png)

> Q10. Which of the packages above is found only on BioConductor and not
> CRAN?

msa is only found on BioConductor and not CRAN.

> Q11. Which of the above packages is not found on BioConductor or CRAN?

Bio3dview is not found on BioConductor or CRAN.

> Q12. True or False? Functions from the pak package can be used to
> install packages from GitHub and BitBucket?

True

> Q13. How many amino acids are in this sequence, i.e. how long is this
> sequence?

``` r
library(bio3d)

aa <- get.seq("1ake_A")
```

    Warning in get.seq("1ake_A"): Removing existing file: seqs.fasta

    Fetching... Please wait. Done.

``` r
aa
```

                 1        .         .         .         .         .         60 
    pdb|1AKE|A   MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
                 1        .         .         .         .         .         60 

                61        .         .         .         .         .         120 
    pdb|1AKE|A   DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDRI
                61        .         .         .         .         .         120 

               121        .         .         .         .         .         180 
    pdb|1AKE|A   VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
               121        .         .         .         .         .         180 

               181        .         .         .   214 
    pdb|1AKE|A   YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG
               181        .         .         .   214 

    Call:
      read.fasta(file = outfile)

    Class:
      fasta

    Alignment dimensions:
      1 sequence rows; 214 position columns (214 non-gap, 0 gap) 

    + attr: id, ali, call

``` r
length(aa$ali[1, ])
```

    [1] 214
