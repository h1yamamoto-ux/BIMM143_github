# Class 6: R functions
Hideaki Yamamoto 200141254

## Background

All functions in R have at least 3 things -a *name* (we pick that and
use it call the function) -input *arguments* (one or more comma
separated inputs that go insdie the brackets when we call the function)
-the *body* (the lines of R code that do the work of the function)

## A first function

Here we will create a function ‘add()’ to add numbers together.

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4, 7) should return 11. \[1 pt\]

``` r
add <- function(x,y=0) {
   x + y
}
```

Let’s test our new function

``` r
add(4, 7)
```

    [1] 11

``` r
add(10)
```

    [1] 10

``` r
add <- function(x, y=0, z=0) {
   x + y + z
}
```

``` r
add(10, 10, 100)
```

    [1] 120

> **Q1b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ). \[1 pt\]

``` r
add <- function(x,y=0) {
   sum(x,y)
}
```

``` r
add( c(4,7,10))
```

    [1] 21

``` r
add(4,7)
```

    [1] 11

**Q1c.** Finally, on your own (outside of class) create a third version
of your function that can add any number of inputs that the user
provides. For example, add(1, 2, 3,-4) should return 2. Hint: explore
the … (dots) argument or the base R function sum(). \[2 pts\]

For Homework!

# Add any number of inputs together

``` r
add <- function(...) {
  sum(...)
}
```

# Test the function

``` r
add(4, 7)
```

    [1] 11

``` r
add(c(4, 7, 10))
```

    [1] 21

``` r
add(1, 2, 3, -4)
```

    [1] 2

## A generate DNA function

Write a function `generate_dna()` that returns a random DNA sequence of
a length specified by the user.

**Q2a.** Your first version should return a multi-element vector of
single character nucleotides. For example `generate_dna(6)` might return
“A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`. Remember you can look up the help
page for any function by prefixing it with a question mark
(e.g. ?sample).

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I mmust give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1]  4 10  7  2

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotide sequences:

``` r
sample(x=c("C","A","T","G"), size =2, replace=TRUE)
```

    [1] "G" "T"

Cool! We have a working snipet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len) {
  sample(x=c("C","A","T","G"), size = len, replace=TRUE)
  }
```

``` r
generate_dna (100)
```

      [1] "C" "C" "A" "T" "A" "C" "A" "G" "G" "C" "C" "T" "G" "A" "T" "C" "C" "G"
     [19] "A" "A" "G" "T" "G" "G" "G" "T" "A" "T" "G" "A" "G" "A" "T" "G" "C" "G"
     [37] "A" "A" "G" "G" "A" "C" "A" "T" "G" "C" "G" "C" "C" "A" "T" "C" "T" "T"
     [55] "G" "T" "A" "C" "T" "A" "A" "G" "T" "T" "A" "T" "C" "T" "T" "A" "G" "G"
     [73] "C" "T" "G" "T" "G" "C" "A" "T" "A" "T" "A" "C" "C" "C" "G" "T" "G" "G"
     [91] "A" "A" "T" "G" "G" "G" "C" "T" "T" "T"

**Q2b.** Your second version should optionally be able to return either
a multi-element vector of single character nucleotides (as before) or a
single character string (not a vector of single letters but a singe
vector of multipleletters). For example “AAGGCTG”. \[1 pt\]

THe functions `paste()`, `paste0()`, and `if()` might be useful here…

``` r
paste(c("C","A","T","G"), collapse = "----")
```

    [1] "C----A----T----G"

``` r
flag <- TRUE
if(flag) {
  cat("Look at me! We are in here")
} else {
  cat("Noooooo!")
}
```

    Look at me! We are in here

Let’s combine these two things into our new improved function:

``` r
generate_dna <- function(len, collapse=FALSE) {
  #Multi-element nucleotide vector
  s <-sample(x=c("C","A","T","G"), size = len, replace=TRUE)
  
  
  if(collapse){
  #Make a single element vector
  s <- paste(s, collapse = "")
    #cat("You picked TRUE!!!")
  }
  return(s)
}
```

``` r
generate_dna(6, collapse = F)
```

    [1] "A" "C" "A" "T" "G" "C"

``` r
generate_dna(6, collapse = T)
```

    [1] "TAGCGC"

**Q2c.** Finally, create a final version of your function that prints
out a FASTA format sequence with an id line indicating the sequence
length.

``` r
len <- 90
paste(">length", len, sep="")
```

    [1] ">length90"

``` r
generate_dna <- function(len, fasta=FALSE) {
  #Multi-element nucleotide vector
  s <-sample(x=c("C","A","T","G"), size = len, replace=TRUE)
  
  
  if(fasta){
    #Make a single element vector
    s <- paste(s, collapse = "")
    
    #Add a FASTA >id line
    id <- paste(">length", len, sep="")
    s <- paste(id,s,sep="\n")
    cat(s)
  }
  return(s)
}
```

``` r
x <- generate_dna(10, fast=T)
```

    >length10
    GGTTGTCAGC

``` r
x 
```

    [1] ">length10\nGGTTGTCAGC"

## A new generate protein function

**Q3.** Write a function generate_protein() that returns a random
peptide/protein sequence of a length specified by the user. For example
generate_protein(6) might return “WQRTAG”.

``` r
## From page 1 of lab-sheet
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S","T", "W", "Y", "V")
```

``` r
generate_protein <- function(len, fasta=FALSE) {
  
  #The 20 stranded amino-acids
  aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S","T", "W", "Y", "V")
  #Multi-element nucleotide vector
  s <-sample(x=aa, size = len, replace=TRUE)
  
  
  if(fasta){
    #Make a single element vector
    s <- paste(s, collapse = "")
    
    #Add a FASTA >id line
    id <- paste(">length", len, sep="")
    s <- paste(id,s,"\n", sep="\n")
    cat(s)
  }
  return(s)
}
```

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    CMTFKDTHLK

**Q4.** Adapt and use your `generate_protein()` function to generate a
series of random protein sequences ranging from 6 to 13 amino acids in
length (one sequence per length). Take advantage of the base R function
`for()` or `sapply()` so that you do not have to call
`generate_protein()` eight times by hand.

``` r
x <- generate_protein(6, fasta=T)
```

    >length6
    THGTDT

``` r
x <- generate_protein(7, fasta=T)
```

    >length7
    LVGWQNW

``` r
x <- generate_protein(8, fasta=T)
```

    >length8
    FSTQCTKM

``` r
x <- generate_protein(9, fasta=T)
```

    >length9
    MKIPQPHTW

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    IQRSMRFRQG

``` r
x <- generate_protein(11, fasta=T)
```

    >length11
    QHFLIEAQEEG

``` r
x <- generate_protein(12, fasta=T)
```

    >length12
    VSKNDPDNKRRH

``` r
x <- generate_protein(13, fasta=T)
```

    >length13
    LGNYYVDTLPFHI

We can do this with a `for()` loop. A `for()` loop iterates over element
of a sequence and executes

``` r
for(len in 6:13) {
  #cat(" length =", len,"\n")
  x <- generate_protein(len, fasta=T)
}
```

    >length6
    FCWPWG

    >length7
    KIFTLLS

    >length8
    SAMIGATF

    >length9
    CLKSHGESQ

    >length10
    SEQILYAIHF

    >length11
    IRQSKEMGAFG

    >length12
    WRQYQQHYKHFN

    >length13
    WEVTAYITSIWKW

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >length3
    KQF

    >length4
    GDYE

    >length5
    DGDHC

    >length6
    TQPRSM

    >length7
    IHCWITP

    >length8
    CEWSDMIC

    >length9
    CMFGMWGEF

    >length10
    GCTMTDWCQQ

    >length11
    IPLYWVGTLDV

    >length12
    RERVLRHNLRRC

    >length13
    AHTFSMFYPNISL

     [1] ">length3\nKQF\n\n"            ">length4\nGDYE\n\n"          
     [3] ">length5\nDGDHC\n\n"          ">length6\nTQPRSM\n\n"        
     [5] ">length7\nIHCWITP\n\n"        ">length8\nCEWSDMIC\n\n"      
     [7] ">length9\nCMFGMWGEF\n\n"      ">length10\nGCTMTDWCQQ\n\n"   
     [9] ">length11\nIPLYWVGTLDV\n\n"   ">length12\nRERVLRHNLRRC\n\n" 
    [11] ">length13\nAHTFSMFYPNISL\n\n"

\##BLASTp search against nr — are your peptides “unique in nature”?
**Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
single BLASTp search against the Non-redundant protein sequences (nr)
database at https://blast.ncbi.nlm.nih.gov/.For this question do not
restrict the organism (leave the Organism field blank so that the full
nr database is searched).

| Length | %cov | %ide  | Unique (Y/N) |
|--------|------|-------|--------------|
| 6      | 100  | 100   | N            |
| 7      | 100  | 100   | N            |
| 8      | 88   | 100   | Y            |
| 9      | 89   | 100   | Y            |
| 10     | 90   | 88.89 | Y            |
| 11     | 91   | 90.91 | Y            |
| 12     | 100  | 83.33 | Y            |
| 13     | 69   | 88.89 | Y            |

**Q5a.** At which sequence length do your randomly generated peptides
start to look “unique in nature” (i.e. no 100% coverage + 100% identity
hit)? \[1 pt\]

My randomly generated peptides start to look unique in nature at a
length of 8 amino acids. The 6- and 7-amino-acid peptides had hits with
both 100% coverage and 100% identity, while the 8-amino-acid peptide did
not.

**Q5b.** Speculate why very short random peptides are almost always
found in nr, while longer ones typically are not. Your answer should
refer both to the size of the sequence space (20𝐿 for a peptide of
length 𝐿) and to the size of the known protein universe. \[1 pt\]

Very short peptides have a relatively small sequence space, so the known
protein universe contains many opportunities for these short sequences
to occur by chance. As peptide length increases, the number of possible
sequences grows exponentially as (20^L), making it increasingly unlikely
that a randomly generated longer peptide will already exist in the nr
database.

**Q6.** In 3–6 sentences total and using your Q5 data and the reasoning
from Q5b, what do you think this minimum length is and why might it be a
bad design choice for the immune system to present very short peptides?
\[3 pt\]

Based on my Q5 results, a reasonable minimum peptide length for MHC
class II presentation would be around 8 amino acids, because this is
where my random peptides first began to look unique in nature. Very
short peptides have much smaller sequence spaces and are therefore much
more likely to occur in many different proteins by chance. If the immune
system presented these very short peptides, it would be difficult for T
cells to reliably distinguish foreign proteins from self proteins.
Presenting longer peptides provides more sequence information and
therefore allows more specific recognition of foreign antigens.
