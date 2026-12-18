---
layout: page
title: Exploration of ABV & IBU of Beers
description: Exploration of ABV and IBU of Beers
img: assets/img/abvibubeer.png
importance: 3
category: work
---

ABV and IBU Exploration of Beers
================
2023-03-02

#### 1. How many breweries are present in each state?

#### Solution:

#### We can observe from the ordered bar plot the number of breweries that are present in each state.

    ## Warning: package 'tm' was built under R version 4.3.3

    ## Loading required package: NLP

    ## Warning: package 'NLP' was built under R version 4.3.1

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:plyr':
    ## 
    ##     arrange, count, desc, failwith, id, mutate, rename, summarise,
    ##     summarize

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ forcats   1.0.0     ✔ readr     2.1.4
    ## ✔ ggplot2   3.4.2     ✔ stringr   1.5.0
    ## ✔ lubridate 1.9.2     ✔ tibble    3.2.1
    ## ✔ purrr     1.0.1     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ ggplot2::annotate() masks NLP::annotate()
    ## ✖ dplyr::arrange()    masks plyr::arrange()
    ## ✖ purrr::compact()    masks plyr::compact()
    ## ✖ dplyr::count()      masks plyr::count()
    ## ✖ dplyr::desc()       masks plyr::desc()
    ## ✖ dplyr::failwith()   masks plyr::failwith()
    ## ✖ dplyr::filter()     masks stats::filter()
    ## ✖ purrr::flatten()    masks jsonlite::flatten()
    ## ✖ dplyr::id()         masks plyr::id()
    ## ✖ dplyr::lag()        masks stats::lag()
    ## ✖ dplyr::mutate()     masks plyr::mutate()
    ## ✖ dplyr::rename()     masks plyr::rename()
    ## ✖ dplyr::summarise()  masks plyr::summarise()
    ## ✖ dplyr::summarize()  masks plyr::summarize()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

    ## Warning: package 'plotly' was built under R version 4.3.2

    ## 
    ## Attaching package: 'plotly'
    ## 
    ## The following object is masked from 'package:ggplot2':
    ## 
    ##     last_plot
    ## 
    ## The following objects are masked from 'package:plyr':
    ## 
    ##     arrange, mutate, rename, summarise
    ## 
    ## The following object is masked from 'package:stats':
    ## 
    ##     filter
    ## 
    ## The following object is masked from 'package:graphics':
    ## 
    ##     layout

    ## Warning: package 'ggthemes' was built under R version 4.3.1

    ## Loading required package: lattice
    ## 
    ## Attaching package: 'caret'
    ## 
    ## The following object is masked from 'package:purrr':
    ## 
    ##     lift

    ## Warning: package 'usmap' was built under R version 4.3.3

#### US Heat map of the number of Breweries for each state

    ## # A tibble: 51 × 3
    ##    State num_Breweries region              
    ##    <chr>         <int> <chr>               
    ##  1 " AK"             7 alabama             
    ##  2 " AL"             3 alaska              
    ##  3 " AR"             2 arizona             
    ##  4 " AZ"            11 arkansas            
    ##  5 " CA"            39 california          
    ##  6 " CO"            47 colorado            
    ##  7 " CT"             8 connecticut         
    ##  8 " DC"             1 district of columbia
    ##  9 " DE"             2 delaware            
    ## 10 " FL"            15 florida             
    ## # ℹ 41 more rows

    ## [1] 51  3

    ## # A tibble: 6 × 2
    ##   num_Breweries region    
    ##           <int> <chr>     
    ## 1             7 alabama   
    ## 2             3 alaska    
    ## 3             2 arizona   
    ## 4            11 arkansas  
    ## 5            39 california
    ## 6            47 colorado

    ##        long      lat group order  region subregion
    ## 1 -87.46201 30.38968     1     1 alabama      <NA>
    ## 2 -87.48493 30.37249     1     2 alabama      <NA>
    ## 3 -87.52503 30.37249     1     3 alabama      <NA>
    ## 4 -87.53076 30.33239     1     4 alabama      <NA>
    ## 5 -87.57087 30.32665     1     5 alabama      <NA>
    ## 6 -87.58806 30.32665     1     6 alabama      <NA>

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

    ## # A tibble: 51 × 3
    ##    State num_Breweries region              
    ##    <chr>         <int> <chr>               
    ##  1 " AK"             7 alabama             
    ##  2 " AL"             3 alaska              
    ##  3 " AR"             2 arizona             
    ##  4 " AZ"            11 arkansas            
    ##  5 " CA"            39 california          
    ##  6 " CO"            47 colorado            
    ##  7 " CT"             8 connecticut         
    ##  8 " DC"             1 district of columbia
    ##  9 " DE"             2 delaware            
    ## 10 " FL"            15 florida             
    ## # ℹ 41 more rows

    ## [1] 51  3

    ## # A tibble: 6 × 2
    ##   num_Breweries region    
    ##           <int> <chr>     
    ## 1             7 alabama   
    ## 2             3 alaska    
    ## 3             2 arizona   
    ## 4            11 arkansas  
    ## 5            39 california
    ## 6            47 colorado

    ##        long      lat group order  region subregion
    ## 1 -87.46201 30.38968     1     1 alabama      <NA>
    ## 2 -87.48493 30.37249     1     2 alabama      <NA>
    ## 3 -87.52503 30.37249     1     3 alabama      <NA>
    ## 4 -87.53076 30.33239     1     4 alabama      <NA>
    ## 5 -87.57087 30.32665     1     5 alabama      <NA>
    ## 6 -87.58806 30.32665     1     6 alabama      <NA>

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->
\#### Bar Plot of Number of Breweries
![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

    ## [1] 47

    ## [1] 1

    ## # A tibble: 4 × 2
    ##   State num_Breweries
    ##   <chr>         <int>
    ## 1 " DC"             1
    ## 2 " ND"             1
    ## 3 " SD"             1
    ## 4 " WV"             1

    ## # A tibble: 1 × 2
    ##   State num_Breweries
    ##   <chr>         <int>
    ## 1 " CO"            47

    ## [1] 10.94118

#### 2. Merge beer data with the breweries data. Print the first 6 observations and the last six observations to check the merged file. (RMD only, this does not need to be included in the presentation or the deck.)

#### Solution

#### We merged the data and checked that the first 6 and last 6 observations matched up with the head and tail function. This match show that the Breweries and Beer data were merged correctly.

    ##                  Name Beer_ID   ABV IBU Brewery_id
    ## 1            Pub Beer    1436 0.050  NA        409
    ## 2         Devil's Cup    2265 0.066  NA        178
    ## 3 Rise of the Phoenix    2264 0.071  NA        178
    ## 4            Sinister    2263 0.090  NA        178
    ## 5       Sex and Candy    2262 0.075  NA        178
    ## 6        Black Exodus    2261 0.077  NA        178
    ##                            Style Ounces
    ## 1            American Pale Lager     12
    ## 2        American Pale Ale (APA)     12
    ## 3                   American IPA     12
    ## 4 American Double / Imperial IPA     12
    ## 5                   American IPA     12
    ## 6                  Oatmeal Stout     12

    ## [1] 558   4

    ## [1] 2410    7

    ## [1] "Brew_ID" "Name"    "City"    "State"

    ## [1] "Name"       "Beer_ID"    "ABV"        "IBU"        "Brewery_id"
    ## [6] "Style"      "Ounces"

    ## 'data.frame':    558 obs. of  4 variables:
    ##  $ Brew_ID: int  1 2 3 4 5 6 7 8 9 10 ...
    ##  $ Name   : chr  "NorthGate Brewing " "Against the Grain Brewery" "Jack's Abby Craft Lagers" "Mike Hess Brewing Company" ...
    ##  $ City   : chr  "Minneapolis" "Louisville" "Framingham" "San Diego" ...
    ##  $ State  : chr  " MN" " KY" " MA" " CA" ...

    ## 'data.frame':    2410 obs. of  7 variables:
    ##  $ Name      : chr  "Pub Beer" "Devil's Cup" "Rise of the Phoenix" "Sinister" ...
    ##  $ Beer_ID   : int  1436 2265 2264 2263 2262 2261 2260 2259 2258 2131 ...
    ##  $ ABV       : num  0.05 0.066 0.071 0.09 0.075 0.077 0.045 0.065 0.055 0.086 ...
    ##  $ IBU       : int  NA NA NA NA NA NA NA NA NA NA ...
    ##  $ Brewery_id: int  409 178 178 178 178 178 178 178 178 178 ...
    ##  $ Style     : chr  "American Pale Lager" "American Pale Ale (APA)" "American IPA" "American Double / Imperial IPA" ...
    ##  $ Ounces    : num  12 12 12 12 12 12 12 12 12 12 ...

    ##   Brew_ID             Name.x        City State        Name.y Beer_ID   ABV IBU
    ## 1       1 NorthGate Brewing  Minneapolis    MN       Pumpion    2689 0.060  38
    ## 2       1 NorthGate Brewing  Minneapolis    MN    Stronghold    2688 0.060  25
    ## 3       1 NorthGate Brewing  Minneapolis    MN   Parapet ESB    2687 0.056  47
    ## 4       1 NorthGate Brewing  Minneapolis    MN  Get Together    2692 0.045  50
    ## 5       1 NorthGate Brewing  Minneapolis    MN Maggie's Leap    2691 0.049  26
    ## 6       1 NorthGate Brewing  Minneapolis    MN    Wall's End    2690 0.048  19
    ##                                 Style Ounces
    ## 1                         Pumpkin Ale     16
    ## 2                     American Porter     16
    ## 3 Extra Special / Strong Bitter (ESB)     16
    ## 4                        American IPA     16
    ## 5                  Milk / Sweet Stout     16
    ## 6                   English Brown Ale     16

    ## [1] 2410   10

    ##  [1] "Brew_ID" "Name.x"  "City"    "State"   "Name.y"  "Beer_ID" "ABV"    
    ##  [8] "IBU"     "Style"   "Ounces"

    ## 'data.frame':    2410 obs. of  10 variables:
    ##  $ Brew_ID: int  1 1 1 1 1 1 2 2 2 2 ...
    ##  $ Name.x : chr  "NorthGate Brewing " "NorthGate Brewing " "NorthGate Brewing " "NorthGate Brewing " ...
    ##  $ City   : chr  "Minneapolis" "Minneapolis" "Minneapolis" "Minneapolis" ...
    ##  $ State  : chr  " MN" " MN" " MN" " MN" ...
    ##  $ Name.y : chr  "Pumpion" "Stronghold" "Parapet ESB" "Get Together" ...
    ##  $ Beer_ID: int  2689 2688 2687 2692 2691 2690 2683 2686 2685 2684 ...
    ##  $ ABV    : num  0.06 0.06 0.056 0.045 0.049 0.048 0.042 0.08 0.125 0.077 ...
    ##  $ IBU    : int  38 25 47 50 26 19 42 68 80 25 ...
    ##  $ Style  : chr  "Pumpkin Ale" "American Porter" "Extra Special / Strong Bitter (ESB)" "American IPA" ...
    ##  $ Ounces : num  16 16 16 16 16 16 16 16 16 16 ...

    ##   Brew_ID             Name.x        City State        Name.y Beer_ID   ABV IBU
    ## 1       1 NorthGate Brewing  Minneapolis    MN       Pumpion    2689 0.060  38
    ## 2       1 NorthGate Brewing  Minneapolis    MN    Stronghold    2688 0.060  25
    ## 3       1 NorthGate Brewing  Minneapolis    MN   Parapet ESB    2687 0.056  47
    ## 4       1 NorthGate Brewing  Minneapolis    MN  Get Together    2692 0.045  50
    ## 5       1 NorthGate Brewing  Minneapolis    MN Maggie's Leap    2691 0.049  26
    ## 6       1 NorthGate Brewing  Minneapolis    MN    Wall's End    2690 0.048  19
    ##                                 Style Ounces
    ## 1                         Pumpkin Ale     16
    ## 2                     American Porter     16
    ## 3 Extra Special / Strong Bitter (ESB)     16
    ## 4                        American IPA     16
    ## 5                  Milk / Sweet Stout     16
    ## 6                   English Brown Ale     16

    ##      Brew_ID                        Name.x          City State
    ## 2405     556         Ukiah Brewing Company         Ukiah    CA
    ## 2406     557       Butternuts Beer and Ale Garrattsville    NY
    ## 2407     557       Butternuts Beer and Ale Garrattsville    NY
    ## 2408     557       Butternuts Beer and Ale Garrattsville    NY
    ## 2409     557       Butternuts Beer and Ale Garrattsville    NY
    ## 2410     558 Sleeping Lady Brewing Company     Anchorage    AK
    ##                         Name.y Beer_ID   ABV IBU                   Style Ounces
    ## 2405             Pilsner Ukiah      98 0.055  NA         German Pilsener     12
    ## 2406         Porkslap Pale Ale      49 0.043  NA American Pale Ale (APA)     12
    ## 2407           Snapperhead IPA      51 0.068  NA            American IPA     12
    ## 2408         Moo Thunder Stout      50 0.049  NA      Milk / Sweet Stout     12
    ## 2409  Heinnieweisse Weissebier      52 0.049  NA              Hefeweizen     12
    ## 2410 Urban Wilderness Pale Ale      30 0.049  NA        English Pale Ale     12

#### 3. Address the missing values in each column.

#### Solution:

#### We addressed the missing values in each column found in our data. Specifically, we found that there were some missing values in the ABV and IBU columns for quite a few beers across different breweries. So, we wanted to see the missing ABV and IBU values to get an idea as to how those data points are spread across the beers overall.

#### We can see the missing ABV values spread out over the many present ones in this dataset. This gives us confidence that suggests that the data is missing completely at random, so we do not need to include those beers with missing values in our analysis.

#### We plotted the missing IBU values alongside the present IBU values and the scatter plot presents the missing values that are spread out randomly across the dataset. This is good news, because if the missing values were systematic, it could indicate errors in the data collection process. This random distribution suggests that the missing values is due to chance and not related to any specific characteristics of the different beers in style, state location, or the dataset. Overall, this insight provides us with confidence that the records aren’t missing due to any specific bias or systematic errors.

    ## [1] 2410   10

    ## [1] 1060

    ## 'data.frame':    2410 obs. of  10 variables:
    ##  $ Brew_ID: int  1 1 1 1 1 1 2 2 2 2 ...
    ##  $ Name.x : chr  "NorthGate Brewing " "NorthGate Brewing " "NorthGate Brewing " "NorthGate Brewing " ...
    ##  $ City   : chr  "Minneapolis" "Minneapolis" "Minneapolis" "Minneapolis" ...
    ##  $ State  : chr  " MN" " MN" " MN" " MN" ...
    ##  $ Name.y : chr  "Pumpion" "Stronghold" "Parapet ESB" "Get Together" ...
    ##  $ Beer_ID: int  2689 2688 2687 2692 2691 2690 2683 2686 2685 2684 ...
    ##  $ ABV    : num  0.06 0.06 0.056 0.045 0.049 0.048 0.042 0.08 0.125 0.077 ...
    ##  $ IBU    : int  38 25 47 50 26 19 42 68 80 25 ...
    ##  $ Style  : chr  "Pumpkin Ale" "American Porter" "Extra Special / Strong Bitter (ESB)" "American IPA" ...
    ##  $ Ounces : num  16 16 16 16 16 16 16 16 16 16 ...

    ## [1] 0

    ## [1] 0

    ## [1] 0

    ## [1] 0

    ## [1] 0

    ## [1] 0

    ## [1] 62

    ## [1] 998

    ## [1] 0

    ## [1] 0

    ## [1] 2410   10

    ## Warning in geom_point(size = 1, height = 0.5, width = 0.5, color = "red"):
    ## Ignoring unknown parameters: `height` and `width`

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

    ## Warning in geom_point(size = 1, height = 0.5, width = 0.5, color = "red"):
    ## Ignoring unknown parameters: `height` and `width`

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-5-2.png)<!-- -->

    ## [1] 2410   10

#### 4. Compute the median alcohol content and international bitterness unit for each state. Plot a bar chart to compare.

#### Solution:

#### Moving on, we computed the median Alcohol By Volume or ABV. It is a standard measure used to indicate the alcoholic percentage in beverages. And the International Bitterness Units (IBU) measures the bitterness of the beer, which is primarily determined by the number of hops used during the brewing process. The IBU’s are used to provide a standardized scale for measuring bitterness from 0 (no bitterness) to over a 100 (extremely bitter). We showed this with two barplots for Median ABV and Median IBU respectively.

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-6-2.png)<!-- -->
\#### 5. Which state has the maximum alcoholic (ABV) beer? Which state
has the most bitter (IBU) beer?\
\#### Solution:\
\#### We can observe from the bar plots that Colorado has the highest
ABV beer and Oregon has the highest IBU.

    ## Maximum ABV value: 0.128

    ## [1] " CO"

    ## [1] " OR"

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-7-2.png)<!-- -->

#### 6. Comment on the summary statistics and distribution of the ABV variable.

#### Solution:

#### Here we can see a table of the summary statistics.

#### Observe that we have the minimum ABV level of 0% for non-alcoholic beers, a maximum ABV level of 12.8%, a Median ABV level of 5.6% and a Mean ABV level of 5.97%.

#### Here we see a histogram of ABV values. Observe that there is a wide range of values for the ABV variable, with many of the value in the range of 4-7%. The distribution appears to be unimodal. Also notice the histogram is roughly symmetric except for the long right tail, which indicates that there are some beers with high ABV values that are considered outliers in this case a Colorado beer.

#### In general, the ABV variable shows a reasonable range and distribution of values for beer, with most of the beers having a relatively moderate alcohol content.

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ## 0.02700 0.05000 0.05700 0.05995 0.06800 0.12800

    ## [1] 0.01367314

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

#### 7. Is there an apparent relationship between the bitterness of the beer and its alcoholic content? Draw a scatter plot. Make your best judgment of a relationship and EXPLAIN your answer.

#### Solution:

#### Now we explored if there exist an apparent relationship between the bitterness of the beer and its alcoholic content. We can observe this relationship between the alcoholic content (ABV) and bitterness (IBU) of the beers.

#### The gray dots represent individual beers, and the red line represents a smoothed curve fit of the data.

#### Overall, there appears to be a slight positive relationship associated between ABV and IBU, but we can see a downward trend later since we account for an outlier that has a high ABV but lower IBU. As the alcoholic content of beer increases, so does its bitterness, as indicated by the general upward trend of the red curve. However, the relationship is not very strong, as there is quite a bit of variability in IBU values for any given ABV value. This suggests that while there is some relationship associated between ABV and IBU, other factors such as the type of beer, brewing methods, and ingredient choices are also important in determining the bitterness of a beer.

    ## `geom_smooth()` using formula = 'y ~ x'

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

#### 8.Budweiser would also like to investigate the difference with respect to IBU and ABV between IPAs (India Pale Ales) and other types of Ale (any beer with “Ale” in its name other than IPA). You decide to use KNN classification to investigate this relationship. Provide statistical evidence one way or the other. In addition, while you have decided to use KNN to investigate this relationship (KNN is required) you may also feel free to supplement your response to this question with any other methods or techniques you have learned. Creativity and alternative solutions are always encouraged.

#### Solution

#### Furthermore, we wanted to identify whether there is a relationship between a beer’s ABV and IBU values and its classification as an IPA or Ale. To answer this question, we used a machine learning technique called K-Nearest Neighbors to classify beers as either an IPA or Ale based on their ABV and IBU values. To do this, we first ran this analysis multiple times with different training and testing data sets and different values of k, which is the number of nearest neighbors used in the classification. Here we happened to see our best k value is 5 with an accuracy rate around 86%.

#### The confusion matrix here is a two by two table that summarizes the performance of a classification model by comparing its predictions to the actual labels in a test dataset. Here the rows correspond to the actual classifications and the columns correspond to the predicted classifications. Here we treat Ale as being the positive classification and IPA being the negative classification. The four possible outcomes are:

#### True positive (TP): The model correctly predicts Ale in this case when the actual is Ale. So, we have 133 beers correctly classified as Ale

#### positive (FP): The model predicts Ale when the actual is IPA. So, we have 31 beers incorrectly classified as Ale’s when they were really IPA’s (type 1 error)

#### False negative (FN): The model predicts IPA when the actual is ALE. So, we have 13 beers that are actually ALE’S but were predicted to be IPAs. (type 2 error)

#### And

#### True negative (TN): The model correctly predicts IPA in this case when the actual is IPA. So, we have 108 beers that are correctly classified as not being ALE’s.

#### We can observe that the statistic performance results of this KNN model accurately classifies a beer as an ALE or IPA with an 84 percent accuracy rate, which is pretty good. So, we are confident that this Machine learning KNN model is correctly classifying the beers based of the associated relationship of ABV and IBU.

#### We can visualize the decision boundary for the KNN model, which is a straight line that separates the different types of beers based on their ABV and IBU values. The KNN model uses this boundary to classify new beers as either Ales or IPAs. In general, we can see that IPAs tend to have higher IBU and ABV ranges, but there seems to be also some overlap between the two groups. The decision boundary is set in such a way as to maximize the accuracy of the KNN model in classifying the beers

    ##   Brew_ID             Name.x        City State        Name.y Beer_ID   ABV IBU
    ## 1       1 NorthGate Brewing  Minneapolis    MN       Pumpion    2689 0.060  38
    ## 2       1 NorthGate Brewing  Minneapolis    MN    Stronghold    2688 0.060  25
    ## 3       1 NorthGate Brewing  Minneapolis    MN   Parapet ESB    2687 0.056  47
    ## 4       1 NorthGate Brewing  Minneapolis    MN  Get Together    2692 0.045  50
    ## 5       1 NorthGate Brewing  Minneapolis    MN Maggie's Leap    2691 0.049  26
    ## 6       1 NorthGate Brewing  Minneapolis    MN    Wall's End    2690 0.048  19
    ##                                 Style Ounces  IPAAle
    ## 1                         Pumpkin Ale     16     Ale
    ## 2                     American Porter     16  Porter
    ## 3 Extra Special / Strong Bitter (ESB)     16 Neither
    ## 4                        American IPA     16     IPA
    ## 5                  Milk / Sweet Stout     16   Stout
    ## 6                   English Brown Ale     16     Ale

    ##  [1] "Brew_ID" "Name.x"  "City"    "State"   "Name.y"  "Beer_ID" "ABV"    
    ##  [8] "IBU"     "Style"   "Ounces"  "IPAAle"

    ##  [1] 0.8465497 0.8397661 0.8520078 0.8550487 0.8646394 0.8627680 0.8579337
    ##  [8] 0.8555166 0.8524756 0.8482651 0.8472515 0.8467057 0.8466277 0.8445224
    ## [15] 0.8444444 0.8414815 0.8431189 0.8424951 0.8415595 0.8411696 0.8411696
    ## [22] 0.8417154 0.8421053 0.8422612 0.8422612

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

    ## [1] 0.8646394

    ## [1] 5

    ##                
    ## classifications Ale IPA Lager Neither Pilsner Porter Stout
    ##         Ale     133  13     0       0       0      0     0
    ##         IPA      31 108     0       0       0      0     0
    ##         Lager     0   0     0       0       0      0     0
    ##         Neither   0   0     0       0       0      0     0
    ##         Pilsner   0   0     0       0       0      0     0
    ##         Porter    0   0     0       0       0      0     0
    ##         Stout     0   0     0       0       0      0     0

    ## Confusion Matrix and Statistics
    ## 
    ##                
    ## classifications Ale IPA Lager Neither Pilsner Porter Stout
    ##         Ale     133  13     0       0       0      0     0
    ##         IPA      31 108     0       0       0      0     0
    ##         Lager     0   0     0       0       0      0     0
    ##         Neither   0   0     0       0       0      0     0
    ##         Pilsner   0   0     0       0       0      0     0
    ##         Porter    0   0     0       0       0      0     0
    ##         Stout     0   0     0       0       0      0     0
    ## 
    ## Overall Statistics
    ##                                           
    ##                Accuracy : 0.8456          
    ##                  95% CI : (0.7983, 0.8855)
    ##     No Information Rate : 0.5754          
    ##     P-Value [Acc > NIR] : < 2.2e-16       
    ##                                           
    ##                   Kappa : 0.6901          
    ##                                           
    ##  Mcnemar's Test P-Value : NA              
    ## 
    ## Statistics by Class:
    ## 
    ##                      Class: Ale Class: IPA Class: Lager Class: Neither
    ## Sensitivity              0.8110     0.8926           NA             NA
    ## Specificity              0.8926     0.8110            1              1
    ## Pos Pred Value           0.9110     0.7770           NA             NA
    ## Neg Pred Value           0.7770     0.9110           NA             NA
    ## Prevalence               0.5754     0.4246            0              0
    ## Detection Rate           0.4667     0.3789            0              0
    ## Detection Prevalence     0.5123     0.4877            0              0
    ## Balanced Accuracy        0.8518     0.8518           NA             NA
    ##                      Class: Pilsner Class: Porter Class: Stout
    ## Sensitivity                      NA            NA           NA
    ## Specificity                       1             1            1
    ## Pos Pred Value                   NA            NA           NA
    ## Neg Pred Value                   NA            NA           NA
    ## Prevalence                        0             0            0
    ## Detection Rate                    0             0            0
    ## Detection Prevalence              0             0            0
    ## Balanced Accuracy                NA            NA           NA

    ## [1] 1412   11

    ## [1] IPA IPA Ale Ale IPA IPA IPA
    ## attr(,"prob")
    ## [1] 0.8000000 0.8333333 0.5000000 1.0000000 1.0000000 0.8000000 1.0000000
    ## Levels: Ale IPA Lager Neither Pilsner Porter Stout

    ## # A tibble: 2 × 7
    ##   IPAAle ABV.min ABV.med ABV.max IBU.min IBU.med IBU.max
    ##   <fct>    <dbl>   <dbl>   <dbl>   <int>   <dbl>   <int>
    ## 1 Ale      0.035  0.0545   0.099       4      30     115
    ## 2 IPA      0.038  0.068    0.099      30      70     138

    ##  (Intercept)          IBU 
    ## 0.0449022141 0.0003380218

    ## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ## ℹ Please use `linewidth` instead.
    ## This warning is displayed once every 8 hours.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-10-2.png)<!-- -->

    ## [1] 1412   11

    ## [1] 949  11

    ## [1] 0.8473333 0.8744054 0.8094740

    ## Confusion Matrix and Statistics
    ## 
    ##          
    ##           Ale IPA Lager Neither Pilsner Porter Stout
    ##   Ale     149  26     0       0       0      0     0
    ##   IPA      18  92     0       0       0      0     0
    ##   Lager     0   0     0       0       0      0     0
    ##   Neither   0   0     0       0       0      0     0
    ##   Pilsner   0   0     0       0       0      0     0
    ##   Porter    0   0     0       0       0      0     0
    ##   Stout     0   0     0       0       0      0     0
    ## 
    ## Overall Statistics
    ##                                           
    ##                Accuracy : 0.8456          
    ##                  95% CI : (0.7983, 0.8855)
    ##     No Information Rate : 0.586           
    ##     P-Value [Acc > NIR] : < 2.2e-16       
    ##                                           
    ##                   Kappa : 0.6786          
    ##                                           
    ##  Mcnemar's Test P-Value : NA              
    ## 
    ## Statistics by Class:
    ## 
    ##                      Class: Ale Class: IPA Class: Lager Class: Neither
    ## Sensitivity              0.8922     0.7797           NA             NA
    ## Specificity              0.7797     0.8922            1              1
    ## Pos Pred Value           0.8514     0.8364           NA             NA
    ## Neg Pred Value           0.8364     0.8514           NA             NA
    ## Prevalence               0.5860     0.4140            0              0
    ## Detection Rate           0.5228     0.3228            0              0
    ## Detection Prevalence     0.6140     0.3860            0              0
    ## Balanced Accuracy        0.8359     0.8359           NA             NA
    ##                      Class: Pilsner Class: Porter Class: Stout
    ## Sensitivity                      NA            NA           NA
    ## Specificity                       1             1            1
    ## Pos Pred Value                   NA            NA           NA
    ## Neg Pred Value                   NA            NA           NA
    ## Prevalence                        0             0            0
    ## Detection Rate                    0             0            0
    ## Detection Prevalence              0             0            0
    ## Balanced Accuracy                NA            NA           NA

    ## [1] 664  11

    ## [1] 285  11

#### 9. Knock their socks off! Find one other useful inference from the data that you feel Budweiser may be able to find value in. You must convince them why it is important and back up your conviction with appropriate statistical evidence.

#### Solution:

#### We can infer from this heat map that Budweiser could adjust their beer offerings to include more IPAs and ALEs, particularly those with high IBU values and average IBU respectively, to meet customer demand and capitalize on this popular beer style.

![](../ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->

### In conclusion, our study focused on identifying the number of breweries present in each state while also ensuring accurate data merging by matching the first and last six observations. Additionally, we addressed missing values and computed the median ABV and IBU for each state. By examining the summary statistics and distributions of the ABV variable, we were able to determine the state with the maximum ABV and IBU values. We also explored any potential relationship between bitterness and alcohol content, and investigated the differences between IPAs and other types of Ales in terms of IBU and ABV using KNN. Our data science findings provided us with the necessary insights to make important strategic decisions for Budweiser, and we made inferences to provide advice accordingly.
