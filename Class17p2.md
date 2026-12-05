# Class 17 Part 2
Hideaki Yamamoto 200141254

> Q13. Read the provided file into R and determine the sample size for
> each genotype and the corresponding median expression levels for each
> genotype.

``` r
data <- read.table(
  "https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt",
  header = TRUE
)

table(data$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(data$exp, data$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

> Q14. Generate a boxplot with one box per genotype. What can you infer
> from the relative expression values between A/A and G/G? Does the SNP
> affect the expression of ORMDL3?

``` r
boxplot(
  exp ~ geno,
  data = data,
  xlab = "Genotype",
  ylab = "ORMDL3 Expression",
  main = "ORMDL3 Expression by rs8067378 Genotype"
)
```

![](Class17p2_files/figure-commonmark/unnamed-chunk-2-1.png)

ORMDL3 expression is highest in the A/A genotype, intermediate in A/G,
and lowest in G/G. Therefore, rs8067378 genotype is associated with
ORMDL3 expression. The A allele is associated with increased ORMDL3
expression, while the G allele is associated with decreased expression.
