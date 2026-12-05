# Class 15
Hideaki Yamamoto 200141254

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

The \* is a wildcard that matches any sequence of characters. Here,
\*.faa.gz selects all files ending in .faa.gz, allowing gunzip to
decompress all matching files at once.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

Without \> mm-first.fa, the first 11 lines of mouse.1.protein.faa are
printed directly to the terminal (standard output) instead of being
saved to the file mm-first.fa.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

“\>\>” appends the output to the end of mm-first.fa rather than
overwriting the file. If the file already contains the two sequences,
running the command again with “\>\>” would add another copy of those
sequences.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

I would count the FASTA header lines using grep -c “^\>” mm-second.fa.
Because every FASTA sequence begins with a \> header, the resulting
count is the number of sequences in the file.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

> Q9. Finally, generate the following plot with associated trend line?

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.
