# Class 16
Hideaki Yamamoto 200141254

## Background

In this class we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a new instance we visit “https://awsed.ucsd.edu/”

> Q1 Can I build and connect to a AWS instance?

The connecection instructions fro the AWS webpage:

    chmod 400 "bimm143_hide0421.pem"
    ssh -i "bimm143_hide0421.pem" ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com

``` bash
KEY=/Users/hideaki/Downloads/bimm143_hide0421.pem
SERVER=ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com

echo $KEY $SERVER
```

    /Users/hideaki/Downloads/bimm143_hide0421.pem ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com

ssh -i \$KEY \$SERVER

First move or `cd` to where my keyfile is `cd ~/Downloads`

Check this cd worked `pwd`

Then run the `ssh` connection command:
`ssh -i "bimm143_hide0421.pem" ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will:

First move or `cd` to where my keyfile is `cd ~/Downloads`

Check this cd worked `pwd`

Then run the `ssh` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "bimm143_hide0421.pem" ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

scp -i \$KEY \$FILE NAME \$SERVER:.
`scp -i "bimm143_hide0421.pem" local.md  ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> torture.md?
> `scp -i "bimm143_hide0421.pem" local.md  ubuntu@ec2-35-88-218-8.us-west-2.compute.amazonaws.com:tourture.md`

------------------------------------------------------------------------

## Remember to STOP your AWS instance !!

-On <https://awsed.ucsd.edu/> -Find your running instance -Click
*Instance State* . \*Stop

# GitHub CoPilot Play

``` r
# Make a vector x with 1:5

x <- 1:5
```

Plot x

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# q: what is the definition of variance?
var(x)
```

    [1] 2.5

q: what is the definition of variance? variance is a statistical measure
that represents the degree of spread or dispersion of a set of values.

## Practice: Calculate GC content with Copilot

> Q. Write an R function called `gc_content()` with the help of Github
> Copilot

First make a test nucleotide sequence where I know what the answer
should be.

``` r
S1 <- "ATGC"
```

Now we can calculate the GC content of this sequence. The GC content is
the percentage of nucleotides in a DNA sequence that are either guanine
(G) or cytosine (C).

``` r
gc_content <- function(seq) {
  # Convert the sequence to uppercase to ensure consistency
  seq <- toupper(seq)
  
  # Count the number of G and C nucleotides
  gc_count <- sum(strsplit(seq, NULL)[[1]] %in% c("G", "C"))
  
  # Calculate the total length of the sequence
  total_length <- nchar(seq)
  
  # Calculate GC content as a percentage
  gc_percentage <- (gc_count / total_length) * 100
  
  return(gc_percentage)
}
```

Test our function with the test sequence:

``` r
gc_content(S1)
```

    [1] 50

Test on a longer sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGATAATGCGCAGCAGC"
nchar(s2)
```

    [1] 30

``` r
gc_content(s2)
```

    [1] 50
