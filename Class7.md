# Class 7: Machine Learning 1
Hideaki Yamamoto 200141254

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionality reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep, let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this, we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  0.18349554 -1.42301627  1.16030849  0.03336107  0.71399476  0.68759025
     [7]  0.92894708  0.56398424  0.60039772 -1.60876709

``` r
rnorm(1)
```

    [1] 1.441745

``` r
hist(rnorm(100000))
```

![](Class7_files/figure-commonmark/unnamed-chunk-3-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c(rnorm(30, mean=-3), rnorm(30, mean=+3))

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -1.4270974  3.3924573
     [2,] -2.3823596  2.8806880
     [3,] -1.7667664  3.7300125
     [4,] -2.5091898  2.9108070
     [5,] -4.2704228  2.6672494
     [6,] -3.3676452  2.4930461
     [7,] -2.5111140  3.3752037
     [8,] -2.5037421  2.9730735
     [9,] -3.3263566  3.4189241
    [10,] -3.8253084  1.8602480
    [11,] -1.2028233  2.8042221
    [12,] -2.7130590  4.2366569
    [13,] -2.5114711  2.9761627
    [14,] -3.9885107  4.1697676
    [15,] -2.0660609  2.9980962
    [16,] -3.3207674  2.3812372
    [17,] -2.3209198  3.8998145
    [18,] -4.3085931  3.5293903
    [19,] -3.2216267  3.3058354
    [20,] -4.2044839  3.4209142
    [21,] -2.4322517  1.0081392
    [22,] -3.4448941  4.3994597
    [23,] -1.3369606  3.5868829
    [24,] -2.2274960  0.4574126
    [25,] -2.8874349  2.7759962
    [26,] -2.1722780  1.7658967
    [27,] -2.3998078  3.6366313
    [28,] -2.1583232  1.8782412
    [29,] -4.9256708  1.4192468
    [30,] -4.7792782  3.3935727
    [31,]  3.3935727 -4.7792782
    [32,]  1.4192468 -4.9256708
    [33,]  1.8782412 -2.1583232
    [34,]  3.6366313 -2.3998078
    [35,]  1.7658967 -2.1722780
    [36,]  2.7759962 -2.8874349
    [37,]  0.4574126 -2.2274960
    [38,]  3.5868829 -1.3369606
    [39,]  4.3994597 -3.4448941
    [40,]  1.0081392 -2.4322517
    [41,]  3.4209142 -4.2044839
    [42,]  3.3058354 -3.2216267
    [43,]  3.5293903 -4.3085931
    [44,]  3.8998145 -2.3209198
    [45,]  2.3812372 -3.3207674
    [46,]  2.9980962 -2.0660609
    [47,]  4.1697676 -3.9885107
    [48,]  2.9761627 -2.5114711
    [49,]  4.2366569 -2.7130590
    [50,]  2.8042221 -1.2028233
    [51,]  1.8602480 -3.8253084
    [52,]  3.4189241 -3.3263566
    [53,]  2.9730735 -2.5037421
    [54,]  3.3752037 -2.5111140
    [55,]  2.4930461 -3.3676452
    [56,]  2.6672494 -4.2704228
    [57,]  2.9108070 -2.5091898
    [58,]  3.7300125 -1.7667664
    [59,]  2.8806880 -2.3823596
    [60,]  3.3924573 -1.4270974

``` r
rev(letters[1:5])
```

    [1] "e" "d" "c" "b" "a"

``` r
plot(x)
```

![](Class7_files/figure-commonmark/unnamed-chunk-6-1.png)

Now Let’s try `kmeans()` on this input data `x`

``` r
k <- kmeans(x,centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.924843 -2.883757
    2 -2.883757  2.924843

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 54.76295 54.76295
     (between_SS / total_SS =  90.2 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to get access to each
component result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$center
```

              x         y
    1  2.924843 -2.883757
    2 -2.883757  2.924843

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=k$cluster)
points(k$centers, col="blue",pch=15)
```

![](Class7_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4 <- kmeans(x,centers=4)
plot(x, col=k4$cluster)
points(k4$centers, col="blue",pch=15)
```

![](Class7_files/figure-commonmark/unnamed-chunk-12-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and pick the best
one:

``` r
ans <-NULL

for(i in 1:10) {
  #cat(i, "\n")
  km <- kmeans(x,centers=i)
  ans <- c(ans, (km$tot.withinss))
}
```

``` r
plot(ans, typ="o",
     xlab="Number of clusters",
     ylab="Total sum of Square Distance")
```

![](Class7_files/figure-commonmark/unnamed-chunk-14-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data. You must first build a
“distance matrix” from your data and pass this as input for `hclust()`

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class7_files/figure-commonmark/unnamed-chunk-16-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc,k=4)
```

     [1] 1 1 1 1 1 1 1 1 1 2 1 1 1 1 1 1 1 1 1 1 2 1 1 2 1 1 1 1 2 1 3 4 3 3 3 3 4 3
    [39] 3 4 3 3 3 3 3 3 3 3 3 3 4 3 3 3 3 3 3 3 3 3

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc,k=4)
#Homework
```

\##Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

> Q2. Which approach to solving the ‘row-names problem’ mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

I prefer using `read.csv(..., row.names = 1)` because it assigns the
first column as the row names when the data are imported, so there is no
need to manually remove the first column afterward. This approach is
more robust because rerunning the manual removal step, such as
`x <- x[,-1]`, could accidentally remove additional columns.

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class7_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class7_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
library(tidyr)

x_long <- x |>
  tibble::rownames_to_column("Food") |>
  pivot_longer(
    cols = -Food,
    names_to = "Country",
    values_to = "Consumption"
  )

dim(x_long)
```

    [1] 68  3

``` r
head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

``` r
library(ggplot2)
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](Class7_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q4. Changing what optional argument in the above ggplot() code results
> in a stacked barplot figure?

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "stack") +
  theme_bw()
```

![](Class7_files/figure-commonmark/unnamed-chunk-26-1.png)

### Pairs plots and heatmaps

One plot can be useful for relatively small datasets in a `pairs()`
plot.

> Q5: We can use the pairs() function to generate all pairwise plots for
> our countries. Can you make sense of the following code and resulting
> figure? What does it mean if a given point lies on the diagonal for a
> given plot?

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class7_files/figure-commonmark/unnamed-chunk-27-1.png)

The `pairs()` plot compares food consumption between every pair of
countries. Each point represents a food item. If a point lies on the
diagonal, it means that the two countries being compared consume the
same amount of that particular food item. Points farther from the
diagonal indicate larger differences in consumption between the two
countries.

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](Class7_files/figure-commonmark/unnamed-chunk-28-1.png)

> Q6. Based on the pairs and heatmap figures, which countries cluster
> together and what does this suggest about their food consumption
> patterns? Can you easily tell what the main differences between N.
> Ireland and the other countries of the UK in terms of this data-set?

England and Wales cluster most closely together, with Scotland also
showing relatively similar food consumption patterns. Northern Ireland
is the most distinct from the other countries. This suggests that
England, Wales, and Scotland have more similar overall food consumption
patterns, while Northern Ireland differs in several food categories.
However, it is difficult to determine exactly which foods are mainly
responsible for these differences from the pairs plot and heatmap alone,
which motivates the use of PCA to identify the major sources of
variation.

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp( t(x) )
```

We can see how well or PCA results are doing in terms of the *varance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot)

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](Class7_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class7_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
library(ggplot2)

ggplot(pca$x) +
  aes(PC1, PC2, label = rownames(pca$x)) +
  geom_point() +
  geom_text(
    aes(color = rownames(pca$x)),
    vjust = -0.5,
    show.legend = FALSE
  ) +
  scale_color_manual(values = c(
    "England" = "orange",
    "Wales" = "red",
    "Scotland" = "blue",
    "N.Ireland" = "darkgreen"
  )) +
  theme_bw()
```

![](Class7_files/figure-commonmark/unnamed-chunk-35-1.png)

## Digging deeper (variable loadings)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class7_files/figure-commonmark/unnamed-chunk-37-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

``` r
ggplot(pca$rotation) +
  aes(PC2, row.names(pca$rotation)) +
  geom_col()
```

![](Class7_files/figure-commonmark/unnamed-chunk-38-1.png)

The two food groups that contribute most prominently to PC2 are fresh
potatoes and soft drinks. They have large loadings in opposite
directions, so PC2 mainly distinguishes countries based on differences
in their consumption of fresh potatoes versus soft drinks.
