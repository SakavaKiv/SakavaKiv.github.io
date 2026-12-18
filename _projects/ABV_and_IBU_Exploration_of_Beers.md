ABV and IBU Exploration of Beers
================
2023-03-02

\#1. How many breweries are present in each state?\
\#Solution:\
\#We can observe from the ordered bar plot the number of breweries that
are present in each state.

``` r
#libraries
library(tm) #text mining library provides the stopwords() function
```

    ## Warning: package 'tm' was built under R version 4.3.3

    ## Loading required package: NLP

    ## Warning: package 'NLP' was built under R version 4.3.1

``` r
library(tidyr)
library(plyr)
library(jsonlite)
library(dplyr)
```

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

``` r
library(tidyverse)
```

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

``` r
library(ggplot2)
library(stringr)
library(plotly)
```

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

``` r
library(ggthemes)
```

    ## Warning: package 'ggthemes' was built under R version 4.3.1

``` r
library(caret)
```

    ## Loading required package: lattice
    ## 
    ## Attaching package: 'caret'
    ## 
    ## The following object is masked from 'package:purrr':
    ## 
    ##     lift

``` r
library(class)
library(e1071)
library(usmap)
```

    ## Warning: package 'usmap' was built under R version 4.3.3

``` r
#The output of the "codebook" function will be a table that provides information about each variable in the dataset, including its name, label (if any), data type, number of missing values, and summary statistics such as mean, standard deviation, and quartile values.
#Codebook 
#library(memisc)
#codebook(Breweries)
#codebook(Beers)
#codebook(merged_data)

#import  data, merge and remove na values
Breweries = read.csv(file.choose(), header = TRUE)
Beers = read.csv(file.choose(), header = TRUE)
#merged_data <- merge(Breweries, Beers, by.x = "Brew_ID", by.y = "Brewery_id", all = TRUE)
#merged_data <- na.omit(merged_data)
#1411x11
#dim(merged_data)
#dim(Breweries)
#head(Breweries)
#how many states are in the usa, by googling we see that there are 50 states
```

\#US Heat map of the number of Breweries for each state

``` r
#alternative way to create US heat map, but does not knit for some reason
#library(usmap)
#US heat map of breweries 
#nationBrewPlot <- plot_usmap(data = statepop, values = 'breweriesState',labels=TRUE, color = "grey73") + scale_fill_continuous(low = "white", high = "red", name = "Brewery Count", label = scales::comma) + theme(legend.position = "bottom")+labs(title = "Total Brewery Count Per State")
#nationBrewPlot

library(dplyr)
library(plotly)
# group by state and count number of breweries for each state
Breweries_by_State <- Breweries %>%
  group_by(State) %>%
  dplyr::summarize(num_Breweries = n()) 

Breweries_by_State$region <- c("alabama", "alaska", "arizona", "arkansas", "california", 
                "colorado", "connecticut","district of columbia", "delaware", "florida", "georgia", 
                "hawaii", "idaho", "illinois", "indiana", "iowa", "kansas", 
                "kentucky", "louisiana", "maine", "maryland", "massachusetts", 
                "michigan", "minnesota", "mississippi", "missouri", "montana", 
                "nebraska", "nevada", "new hampshire", "new jersey", "new mexico", 
                "new york", "north carolina", "north dakota", "ohio", "oklahoma", 
                "oregon", "pennsylvania", "rhode island", "south carolina", "south dakota", 
                "tennessee", "texas", "utah", "vermont", "virginia", "washington", 
                "west virginia", "wisconsin", "wyoming")


Breweries_by_State
```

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

``` r
dim(Breweries_by_State)
```

    ## [1] 51  3

``` r
#drop that first column
Breweries_by_State = Breweries_by_State[-1]
head(Breweries_by_State)
```

    ## # A tibble: 6 × 2
    ##   num_Breweries region    
    ##           <int> <chr>     
    ## 1             7 alabama   
    ## 2             3 alaska    
    ## 3             2 arizona   
    ## 4            11 arkansas  
    ## 5            39 california
    ## 6            47 colorado

``` r
states <- map_data("state")
head(states)
```

    ##        long      lat group order  region subregion
    ## 1 -87.46201 30.38968     1     1 alabama      <NA>
    ## 2 -87.48493 30.37249     1     2 alabama      <NA>
    ## 3 -87.52503 30.37249     1     3 alabama      <NA>
    ## 4 -87.53076 30.33239     1     4 alabama      <NA>
    ## 5 -87.57087 30.32665     1     5 alabama      <NA>
    ## 6 -87.58806 30.32665     1     6 alabama      <NA>

``` r
#merge states and Breweries_by_State tables
#If all.x = TRUE, then all rows from the "x" data frame will be included in the output, even if there is no matching row in the "y" data frame. If all.x = FALSE (the default), then only the rows from the "x" data frame that have a match in the "y" data frame will be included in the output.
map.df <- merge(states,Breweries_by_State, by="region", all.x=T)
head(map.df)
```

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

``` r
#map.df
#order 
map.df <- map.df[order(map.df$order),]
head(map.df)
```

    ##    region      long      lat group order subregion num_Breweries
    ## 1 alabama -87.46201 30.38968     1     1      <NA>             7
    ## 2 alabama -87.48493 30.37249     1     2      <NA>             7
    ## 3 alabama -87.52503 30.37249     1     3      <NA>             7
    ## 4 alabama -87.53076 30.33239     1     4      <NA>             7
    ## 5 alabama -87.57087 30.32665     1     5      <NA>             7
    ## 6 alabama -87.58806 30.32665     1     6      <NA>             7

``` r
#plot Map
```

\#Bar Plot of Number of Breweries

``` r
#bar plot of the number of breweries by state in descending order from left to right
Breweries_by_State <- Breweries %>%
group_by(State) %>%
dplyr::summarize(num_Breweries = n()) 
gg <- Breweries_by_State %>% 
ggplot(aes(x = reorder(State, -num_Breweries), y = num_Breweries, fill = State)) +
geom_bar(stat = "identity") +
geom_text(aes(label = num_Breweries), vjust = -0.5, size = 3) +
xlab("State") +
ylab("Number of breweries") +
ggtitle("Total Brewery Count Per State") +
theme(axis.text.x = element_text(angle = 45, hjust = 0.5, size = 8), axis.text.y=element_text(size=13), text=element_text(size=20), legend.position = "none")
ggplotly(gg)
```

    ## PhantomJS not found. You can install it with webshot::install_phantomjs(). If it is installed, please make sure the phantomjs executable can be found via the PATH variable.

<div class="plotly html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-3622aab2c3e3aced0536" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-3622aab2c3e3aced0536">{"x":{"data":[{"orientation":"v","width":0.899999999999999,"base":0,"x":[24],"y":[7],"text":"reorder(State, -num_Breweries):  AK<br />num_Breweries:  7<br />State:  AK","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(248,118,109,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" AK","legendgroup":" AK","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[39],"y":[3],"text":"reorder(State, -num_Breweries):  AL<br />num_Breweries:  3<br />State:  AL","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(243,123,89,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" AL","legendgroup":" AL","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[44],"y":[2],"text":"reorder(State, -num_Breweries):  AR<br />num_Breweries:  2<br />State:  AR","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(238,128,66,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" AR","legendgroup":" AR","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[18],"y":[11],"text":"reorder(State, -num_Breweries):  AZ<br />num_Breweries: 11<br />State:  AZ","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(231,133,30,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" AZ","legendgroup":" AZ","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[2],"y":[39],"text":"reorder(State, -num_Breweries):  CA<br />num_Breweries: 39<br />State:  CA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(224,138,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" CA","legendgroup":" CA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[1],"y":[47],"text":"reorder(State, -num_Breweries):  CO<br />num_Breweries: 47<br />State:  CO","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(217,143,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" CO","legendgroup":" CO","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[23],"y":[8],"text":"reorder(State, -num_Breweries):  CT<br />num_Breweries:  8<br />State:  CT","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(208,148,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" CT","legendgroup":" CT","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[48],"y":[1],"text":"reorder(State, -num_Breweries):  DC<br />num_Breweries:  1<br />State:  DC","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(199,152,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" DC","legendgroup":" DC","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[45],"y":[2],"text":"reorder(State, -num_Breweries):  DE<br />num_Breweries:  2<br />State:  DE","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(189,157,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" DE","legendgroup":" DE","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[15],"y":[15],"text":"reorder(State, -num_Breweries):  FL<br />num_Breweries: 15<br />State:  FL","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(178,161,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" FL","legendgroup":" FL","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[25],"y":[7],"text":"reorder(State, -num_Breweries):  GA<br />num_Breweries:  7<br />State:  GA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(165,165,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" GA","legendgroup":" GA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[33],"y":[4],"text":"reorder(State, -num_Breweries):  HI<br />num_Breweries:  4<br />State:  HI","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(152,168,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" HI","legendgroup":" HI","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[28],"y":[5],"text":"reorder(State, -num_Breweries):  IA<br />num_Breweries:  5<br />State:  IA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(137,172,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" IA","legendgroup":" IA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[29],"y":[5],"text":"reorder(State, -num_Breweries):  ID<br />num_Breweries:  5<br />State:  ID","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(119,175,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" ID","legendgroup":" ID","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[12],"y":[18],"text":"reorder(State, -num_Breweries):  IL<br />num_Breweries: 18<br />State:  IL","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(98,178,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" IL","legendgroup":" IL","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[9],"y":[22],"text":"reorder(State, -num_Breweries):  IN<br />num_Breweries: 22<br />State:  IN","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(69,181,0,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" IN","legendgroup":" IN","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[40],"y":[3],"text":"reorder(State, -num_Breweries):  KS<br />num_Breweries:  3<br />State:  KS","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,183,9,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" KS","legendgroup":" KS","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[34],"y":[4],"text":"reorder(State, -num_Breweries):  KY<br />num_Breweries:  4<br />State:  KY","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,186,56,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" KY","legendgroup":" KY","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[30],"y":[5],"text":"reorder(State, -num_Breweries):  LA<br />num_Breweries:  5<br />State:  LA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,188,81,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" LA","legendgroup":" LA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[7],"y":[23],"text":"reorder(State, -num_Breweries):  MA<br />num_Breweries: 23<br />State:  MA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,189,101,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MA","legendgroup":" MA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[26],"y":[7],"text":"reorder(State, -num_Breweries):  MD<br />num_Breweries:  7<br />State:  MD","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,191,119,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MD","legendgroup":" MD","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[20],"y":[9],"text":"reorder(State, -num_Breweries):  ME<br />num_Breweries:  9<br />State:  ME","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,192,135,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" ME","legendgroup":" ME","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[3],"y":[32],"text":"reorder(State, -num_Breweries):  MI<br />num_Breweries: 32<br />State:  MI","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,192,150,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MI","legendgroup":" MI","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[17],"y":[12],"text":"reorder(State, -num_Breweries):  MN<br />num_Breweries: 12<br />State:  MN","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,193,164,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MN","legendgroup":" MN","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[21],"y":[9],"text":"reorder(State, -num_Breweries):  MO<br />num_Breweries:  9<br />State:  MO","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,192,178,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MO","legendgroup":" MO","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[46],"y":[2],"text":"reorder(State, -num_Breweries):  MS<br />num_Breweries:  2<br />State:  MS","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,192,190,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MS","legendgroup":" MS","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[22],"y":[9],"text":"reorder(State, -num_Breweries):  MT<br />num_Breweries:  9<br />State:  MT","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,190,202,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" MT","legendgroup":" MT","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[11],"y":[19],"text":"reorder(State, -num_Breweries):  NC<br />num_Breweries: 19<br />State:  NC","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,188,214,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NC","legendgroup":" NC","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[49],"y":[1],"text":"reorder(State, -num_Breweries):  ND<br />num_Breweries:  1<br />State:  ND","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,186,224,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" ND","legendgroup":" ND","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[31],"y":[5],"text":"reorder(State, -num_Breweries):  NE<br />num_Breweries:  5<br />State:  NE","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,183,233,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NE","legendgroup":" NE","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[41],"y":[3],"text":"reorder(State, -num_Breweries):  NH<br />num_Breweries:  3<br />State:  NH","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,179,242,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NH","legendgroup":" NH","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[42],"y":[3],"text":"reorder(State, -num_Breweries):  NJ<br />num_Breweries:  3<br />State:  NJ","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,174,249,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NJ","legendgroup":" NJ","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[35],"y":[4],"text":"reorder(State, -num_Breweries):  NM<br />num_Breweries:  4<br />State:  NM","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,169,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NM","legendgroup":" NM","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[47],"y":[2],"text":"reorder(State, -num_Breweries):  NV<br />num_Breweries:  2<br />State:  NV","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(41,163,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NV","legendgroup":" NV","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[13],"y":[16],"text":"reorder(State, -num_Breweries):  NY<br />num_Breweries: 16<br />State:  NY","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(97,156,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" NY","legendgroup":" NY","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[16],"y":[15],"text":"reorder(State, -num_Breweries):  OH<br />num_Breweries: 15<br />State:  OH","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(130,149,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" OH","legendgroup":" OH","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[27],"y":[6],"text":"reorder(State, -num_Breweries):  OK<br />num_Breweries:  6<br />State:  OK","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(156,141,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" OK","legendgroup":" OK","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[4],"y":[29],"text":"reorder(State, -num_Breweries):  OR<br />num_Breweries: 29<br />State:  OR","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(177,134,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" OR","legendgroup":" OR","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[6],"y":[25],"text":"reorder(State, -num_Breweries):  PA<br />num_Breweries: 25<br />State:  PA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(195,126,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" PA","legendgroup":" PA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000002,"base":0,"x":[32],"y":[5],"text":"reorder(State, -num_Breweries):  RI<br />num_Breweries:  5<br />State:  RI","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(210,119,255,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" RI","legendgroup":" RI","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[36],"y":[4],"text":"reorder(State, -num_Breweries):  SC<br />num_Breweries:  4<br />State:  SC","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(223,112,249,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" SC","legendgroup":" SC","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[50],"y":[1],"text":"reorder(State, -num_Breweries):  SD<br />num_Breweries:  1<br />State:  SD","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(233,106,241,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" SD","legendgroup":" SD","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[43],"y":[3],"text":"reorder(State, -num_Breweries):  TN<br />num_Breweries:  3<br />State:  TN","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(241,102,232,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" TN","legendgroup":" TN","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.9,"base":0,"x":[5],"y":[28],"text":"reorder(State, -num_Breweries):  TX<br />num_Breweries: 28<br />State:  TX","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(248,99,222,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" TX","legendgroup":" TX","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[37],"y":[4],"text":"reorder(State, -num_Breweries):  UT<br />num_Breweries:  4<br />State:  UT","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(252,97,211,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" UT","legendgroup":" UT","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[14],"y":[16],"text":"reorder(State, -num_Breweries):  VA<br />num_Breweries: 16<br />State:  VA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(255,97,199,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" VA","legendgroup":" VA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[19],"y":[10],"text":"reorder(State, -num_Breweries):  VT<br />num_Breweries: 10<br />State:  VT","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(255,98,186,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" VT","legendgroup":" VT","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[8],"y":[23],"text":"reorder(State, -num_Breweries):  WA<br />num_Breweries: 23<br />State:  WA","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(255,101,173,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" WA","legendgroup":" WA","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.899999999999999,"base":0,"x":[10],"y":[20],"text":"reorder(State, -num_Breweries):  WI<br />num_Breweries: 20<br />State:  WI","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(255,104,158,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" WI","legendgroup":" WI","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[51],"y":[1],"text":"reorder(State, -num_Breweries):  WV<br />num_Breweries:  1<br />State:  WV","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(255,109,143,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" WV","legendgroup":" WV","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"v","width":0.900000000000006,"base":0,"x":[38],"y":[4],"text":"reorder(State, -num_Breweries):  WY<br />num_Breweries:  4<br />State:  WY","type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(252,113,127,1)","line":{"width":1.88976377952756,"color":"transparent"}},"name":" WY","legendgroup":" WY","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[24],"y":[7],"text":7,"hovertext":"reorder(State, -num_Breweries):  AK<br />num_Breweries:  7<br />State:  AK<br />num_Breweries:  7","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" AK","legendgroup":" AK","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[39],"y":[3],"text":3,"hovertext":"reorder(State, -num_Breweries):  AL<br />num_Breweries:  3<br />State:  AL<br />num_Breweries:  3","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" AL","legendgroup":" AL","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[44],"y":[2],"text":2,"hovertext":"reorder(State, -num_Breweries):  AR<br />num_Breweries:  2<br />State:  AR<br />num_Breweries:  2","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" AR","legendgroup":" AR","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[18],"y":[11],"text":11,"hovertext":"reorder(State, -num_Breweries):  AZ<br />num_Breweries: 11<br />State:  AZ<br />num_Breweries: 11","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" AZ","legendgroup":" AZ","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[2],"y":[39],"text":39,"hovertext":"reorder(State, -num_Breweries):  CA<br />num_Breweries: 39<br />State:  CA<br />num_Breweries: 39","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" CA","legendgroup":" CA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[1],"y":[47],"text":47,"hovertext":"reorder(State, -num_Breweries):  CO<br />num_Breweries: 47<br />State:  CO<br />num_Breweries: 47","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" CO","legendgroup":" CO","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[23],"y":[8],"text":8,"hovertext":"reorder(State, -num_Breweries):  CT<br />num_Breweries:  8<br />State:  CT<br />num_Breweries:  8","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" CT","legendgroup":" CT","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[48],"y":[1],"text":1,"hovertext":"reorder(State, -num_Breweries):  DC<br />num_Breweries:  1<br />State:  DC<br />num_Breweries:  1","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" DC","legendgroup":" DC","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[45],"y":[2],"text":2,"hovertext":"reorder(State, -num_Breweries):  DE<br />num_Breweries:  2<br />State:  DE<br />num_Breweries:  2","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" DE","legendgroup":" DE","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[15],"y":[15],"text":15,"hovertext":"reorder(State, -num_Breweries):  FL<br />num_Breweries: 15<br />State:  FL<br />num_Breweries: 15","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" FL","legendgroup":" FL","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[25],"y":[7],"text":7,"hovertext":"reorder(State, -num_Breweries):  GA<br />num_Breweries:  7<br />State:  GA<br />num_Breweries:  7","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" GA","legendgroup":" GA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[33],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  HI<br />num_Breweries:  4<br />State:  HI<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" HI","legendgroup":" HI","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[28],"y":[5],"text":5,"hovertext":"reorder(State, -num_Breweries):  IA<br />num_Breweries:  5<br />State:  IA<br />num_Breweries:  5","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" IA","legendgroup":" IA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[29],"y":[5],"text":5,"hovertext":"reorder(State, -num_Breweries):  ID<br />num_Breweries:  5<br />State:  ID<br />num_Breweries:  5","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" ID","legendgroup":" ID","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[12],"y":[18],"text":18,"hovertext":"reorder(State, -num_Breweries):  IL<br />num_Breweries: 18<br />State:  IL<br />num_Breweries: 18","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" IL","legendgroup":" IL","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[9],"y":[22],"text":22,"hovertext":"reorder(State, -num_Breweries):  IN<br />num_Breweries: 22<br />State:  IN<br />num_Breweries: 22","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" IN","legendgroup":" IN","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[40],"y":[3],"text":3,"hovertext":"reorder(State, -num_Breweries):  KS<br />num_Breweries:  3<br />State:  KS<br />num_Breweries:  3","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" KS","legendgroup":" KS","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[34],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  KY<br />num_Breweries:  4<br />State:  KY<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" KY","legendgroup":" KY","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[30],"y":[5],"text":5,"hovertext":"reorder(State, -num_Breweries):  LA<br />num_Breweries:  5<br />State:  LA<br />num_Breweries:  5","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" LA","legendgroup":" LA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[7],"y":[23],"text":23,"hovertext":"reorder(State, -num_Breweries):  MA<br />num_Breweries: 23<br />State:  MA<br />num_Breweries: 23","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MA","legendgroup":" MA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[26],"y":[7],"text":7,"hovertext":"reorder(State, -num_Breweries):  MD<br />num_Breweries:  7<br />State:  MD<br />num_Breweries:  7","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MD","legendgroup":" MD","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[20],"y":[9],"text":9,"hovertext":"reorder(State, -num_Breweries):  ME<br />num_Breweries:  9<br />State:  ME<br />num_Breweries:  9","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" ME","legendgroup":" ME","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[3],"y":[32],"text":32,"hovertext":"reorder(State, -num_Breweries):  MI<br />num_Breweries: 32<br />State:  MI<br />num_Breweries: 32","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MI","legendgroup":" MI","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[17],"y":[12],"text":12,"hovertext":"reorder(State, -num_Breweries):  MN<br />num_Breweries: 12<br />State:  MN<br />num_Breweries: 12","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MN","legendgroup":" MN","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[21],"y":[9],"text":9,"hovertext":"reorder(State, -num_Breweries):  MO<br />num_Breweries:  9<br />State:  MO<br />num_Breweries:  9","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MO","legendgroup":" MO","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[46],"y":[2],"text":2,"hovertext":"reorder(State, -num_Breweries):  MS<br />num_Breweries:  2<br />State:  MS<br />num_Breweries:  2","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MS","legendgroup":" MS","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[22],"y":[9],"text":9,"hovertext":"reorder(State, -num_Breweries):  MT<br />num_Breweries:  9<br />State:  MT<br />num_Breweries:  9","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" MT","legendgroup":" MT","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[11],"y":[19],"text":19,"hovertext":"reorder(State, -num_Breweries):  NC<br />num_Breweries: 19<br />State:  NC<br />num_Breweries: 19","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NC","legendgroup":" NC","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[49],"y":[1],"text":1,"hovertext":"reorder(State, -num_Breweries):  ND<br />num_Breweries:  1<br />State:  ND<br />num_Breweries:  1","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" ND","legendgroup":" ND","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[31],"y":[5],"text":5,"hovertext":"reorder(State, -num_Breweries):  NE<br />num_Breweries:  5<br />State:  NE<br />num_Breweries:  5","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NE","legendgroup":" NE","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[41],"y":[3],"text":3,"hovertext":"reorder(State, -num_Breweries):  NH<br />num_Breweries:  3<br />State:  NH<br />num_Breweries:  3","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NH","legendgroup":" NH","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[42],"y":[3],"text":3,"hovertext":"reorder(State, -num_Breweries):  NJ<br />num_Breweries:  3<br />State:  NJ<br />num_Breweries:  3","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NJ","legendgroup":" NJ","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[35],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  NM<br />num_Breweries:  4<br />State:  NM<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NM","legendgroup":" NM","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[47],"y":[2],"text":2,"hovertext":"reorder(State, -num_Breweries):  NV<br />num_Breweries:  2<br />State:  NV<br />num_Breweries:  2","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NV","legendgroup":" NV","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[13],"y":[16],"text":16,"hovertext":"reorder(State, -num_Breweries):  NY<br />num_Breweries: 16<br />State:  NY<br />num_Breweries: 16","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" NY","legendgroup":" NY","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[16],"y":[15],"text":15,"hovertext":"reorder(State, -num_Breweries):  OH<br />num_Breweries: 15<br />State:  OH<br />num_Breweries: 15","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" OH","legendgroup":" OH","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[27],"y":[6],"text":6,"hovertext":"reorder(State, -num_Breweries):  OK<br />num_Breweries:  6<br />State:  OK<br />num_Breweries:  6","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" OK","legendgroup":" OK","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[4],"y":[29],"text":29,"hovertext":"reorder(State, -num_Breweries):  OR<br />num_Breweries: 29<br />State:  OR<br />num_Breweries: 29","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" OR","legendgroup":" OR","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[6],"y":[25],"text":25,"hovertext":"reorder(State, -num_Breweries):  PA<br />num_Breweries: 25<br />State:  PA<br />num_Breweries: 25","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" PA","legendgroup":" PA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[32],"y":[5],"text":5,"hovertext":"reorder(State, -num_Breweries):  RI<br />num_Breweries:  5<br />State:  RI<br />num_Breweries:  5","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" RI","legendgroup":" RI","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[36],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  SC<br />num_Breweries:  4<br />State:  SC<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" SC","legendgroup":" SC","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[50],"y":[1],"text":1,"hovertext":"reorder(State, -num_Breweries):  SD<br />num_Breweries:  1<br />State:  SD<br />num_Breweries:  1","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" SD","legendgroup":" SD","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[43],"y":[3],"text":3,"hovertext":"reorder(State, -num_Breweries):  TN<br />num_Breweries:  3<br />State:  TN<br />num_Breweries:  3","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" TN","legendgroup":" TN","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[5],"y":[28],"text":28,"hovertext":"reorder(State, -num_Breweries):  TX<br />num_Breweries: 28<br />State:  TX<br />num_Breweries: 28","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" TX","legendgroup":" TX","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[37],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  UT<br />num_Breweries:  4<br />State:  UT<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" UT","legendgroup":" UT","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[14],"y":[16],"text":16,"hovertext":"reorder(State, -num_Breweries):  VA<br />num_Breweries: 16<br />State:  VA<br />num_Breweries: 16","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" VA","legendgroup":" VA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[19],"y":[10],"text":10,"hovertext":"reorder(State, -num_Breweries):  VT<br />num_Breweries: 10<br />State:  VT<br />num_Breweries: 10","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" VT","legendgroup":" VT","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[8],"y":[23],"text":23,"hovertext":"reorder(State, -num_Breweries):  WA<br />num_Breweries: 23<br />State:  WA<br />num_Breweries: 23","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" WA","legendgroup":" WA","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[10],"y":[20],"text":20,"hovertext":"reorder(State, -num_Breweries):  WI<br />num_Breweries: 20<br />State:  WI<br />num_Breweries: 20","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" WI","legendgroup":" WI","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[51],"y":[1],"text":1,"hovertext":"reorder(State, -num_Breweries):  WV<br />num_Breweries:  1<br />State:  WV<br />num_Breweries:  1","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" WV","legendgroup":" WV","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"x":[38],"y":[4],"text":4,"hovertext":"reorder(State, -num_Breweries):  WY<br />num_Breweries:  4<br />State:  WY<br />num_Breweries:  4","textfont":{"size":11.3385826771654,"color":"rgba(0,0,0,1)"},"type":"scatter","mode":"text","hoveron":"points","name":" WY","legendgroup":" WY","showlegend":false,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null}],"layout":{"margin":{"t":58.1087588210876,"r":7.30593607305936,"b":51.0751349107513,"l":54.7945205479452},"plot_bgcolor":"rgba(235,235,235,1)","paper_bgcolor":"rgba(255,255,255,1)","font":{"color":"rgba(0,0,0,1)","family":"","size":26.5670402656704},"title":{"text":"Total Brewery Count Per State","font":{"color":"rgba(0,0,0,1)","family":"","size":31.8804483188045},"x":0,"xref":"paper"},"xaxis":{"domain":[0,1],"automargin":true,"type":"linear","autorange":false,"range":[0.4,51.6],"tickmode":"array","ticktext":[" CO"," CA"," MI"," OR"," TX"," PA"," MA"," WA"," IN"," WI"," NC"," IL"," NY"," VA"," FL"," OH"," MN"," AZ"," VT"," ME"," MO"," MT"," CT"," AK"," GA"," MD"," OK"," IA"," ID"," LA"," NE"," RI"," HI"," KY"," NM"," SC"," UT"," WY"," AL"," KS"," NH"," NJ"," TN"," AR"," DE"," MS"," NV"," DC"," ND"," SD"," WV"],"tickvals":[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51],"categoryorder":"array","categoryarray":[" CO"," CA"," MI"," OR"," TX"," PA"," MA"," WA"," IN"," WI"," NC"," IL"," NY"," VA"," FL"," OH"," MN"," AZ"," VT"," ME"," MO"," MT"," CT"," AK"," GA"," MD"," OK"," IA"," ID"," LA"," NE"," RI"," HI"," KY"," NM"," SC"," UT"," WY"," AL"," KS"," NH"," NJ"," TN"," AR"," DE"," MS"," NV"," DC"," ND"," SD"," WV"],"nticks":null,"ticks":"outside","tickcolor":"rgba(51,51,51,1)","ticklen":3.65296803652968,"tickwidth":0.66417600664176,"showticklabels":true,"tickfont":{"color":"rgba(77,77,77,1)","family":"","size":10.6268161062682},"tickangle":-45,"showline":false,"linecolor":null,"linewidth":0,"showgrid":true,"gridcolor":"rgba(255,255,255,1)","gridwidth":0.66417600664176,"zeroline":false,"anchor":"y","title":{"text":"State","font":{"color":"rgba(0,0,0,1)","family":"","size":26.5670402656704}},"hoverformat":".2f"},"yaxis":{"domain":[0,1],"automargin":true,"type":"linear","autorange":false,"range":[-2.35,49.35],"tickmode":"array","ticktext":["0","10","20","30","40"],"tickvals":[0,10,20,30,40],"categoryorder":"array","categoryarray":["0","10","20","30","40"],"nticks":null,"ticks":"outside","tickcolor":"rgba(51,51,51,1)","ticklen":3.65296803652968,"tickwidth":0.66417600664176,"showticklabels":true,"tickfont":{"color":"rgba(77,77,77,1)","family":"","size":17.2685761726858},"tickangle":-0,"showline":false,"linecolor":null,"linewidth":0,"showgrid":true,"gridcolor":"rgba(255,255,255,1)","gridwidth":0.66417600664176,"zeroline":false,"anchor":"x","title":{"text":"Number of breweries","font":{"color":"rgba(0,0,0,1)","family":"","size":26.5670402656704}},"hoverformat":".2f"},"shapes":[{"type":"rect","fillcolor":null,"line":{"color":null,"width":0,"linetype":[]},"yref":"paper","xref":"paper","x0":0,"x1":1,"y0":0,"y1":1}],"showlegend":false,"legend":{"bgcolor":"rgba(255,255,255,1)","bordercolor":"transparent","borderwidth":1.88976377952756,"font":{"color":"rgba(0,0,0,1)","family":"","size":21.2536322125363}},"hovermode":"closest","barmode":"relative"},"config":{"doubleClick":"reset","modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"source":"A","attrs":{"324c7b6227d2":{"x":{},"y":{},"fill":{},"type":"bar"},"324c26a1a19":{"x":{},"y":{},"fill":{},"label":{}}},"cur_data":"324c7b6227d2","visdat":{"324c7b6227d2":["function (y) ","x"],"324c26a1a19":["function (y) ","x"]},"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.2,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>

``` r
#max number of breweries
max_breweries <- max(Breweries_by_State$num_Breweries)
max_breweries
```

    ## [1] 47

``` r
#min number of breweries
min_breweries <- min(Breweries_by_State$num_Breweries)
min_breweries
```

    ## [1] 1

``` r
# Filter for states with only one brewery
one_brewery_states <- Breweries_by_State %>% 
filter(num_Breweries == 1)
# View the filtered data
print(one_brewery_states)
```

    ## # A tibble: 4 × 2
    ##   State num_Breweries
    ##   <chr>         <int>
    ## 1 " DC"             1
    ## 2 " ND"             1
    ## 3 " SD"             1
    ## 4 " WV"             1

``` r
# Filter for states with only one brewery
fortyseven_brewery_states <- Breweries_by_State %>% 
filter(num_Breweries == 47)

# View the filtered data
print(fortyseven_brewery_states)
```

    ## # A tibble: 1 × 2
    ##   State num_Breweries
    ##   <chr>         <int>
    ## 1 " CO"            47

``` r
#get mean number of Breweries for all states
mean(Breweries_by_State$num_Breweries)
```

    ## [1] 10.94118

``` r
#the mean number of breweries for states in the US are around 10.94 or 11
```

\#2. Merge beer data with the breweries data. Print the first 6
observations and the last six observations to check the merged file.
(RMD only, this does not need to be included in the presentation or the
deck.)\
\#Solution\
\#We merged the data and checked that the first 6 and last 6
observations matched up with the head and tail function. This match show
that the Breweries and Beer data were merged correctly.

``` r
#get a feel for data by returning first 6 rows
head(Beers)
```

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

``` r
#get dimension of the data via number of rows and number columns
dim(Breweries)
```

    ## [1] 558   4

``` r
dim(Beers)
```

    ## [1] 2410    7

``` r
#get names of columns
names(Breweries)
```

    ## [1] "Brew_ID" "Name"    "City"    "State"

``` r
names(Beers)
```

    ## [1] "Name"       "Beer_ID"    "ABV"        "IBU"        "Brewery_id"
    ## [6] "Style"      "Ounces"

``` r
#get data type of columns
str(Breweries)
```

    ## 'data.frame':    558 obs. of  4 variables:
    ##  $ Brew_ID: int  1 2 3 4 5 6 7 8 9 10 ...
    ##  $ Name   : chr  "NorthGate Brewing " "Against the Grain Brewery" "Jack's Abby Craft Lagers" "Mike Hess Brewing Company" ...
    ##  $ City   : chr  "Minneapolis" "Louisville" "Framingham" "San Diego" ...
    ##  $ State  : chr  " MN" " KY" " MA" " CA" ...

``` r
str(Beers)
```

    ## 'data.frame':    2410 obs. of  7 variables:
    ##  $ Name      : chr  "Pub Beer" "Devil's Cup" "Rise of the Phoenix" "Sinister" ...
    ##  $ Beer_ID   : int  1436 2265 2264 2263 2262 2261 2260 2259 2258 2131 ...
    ##  $ ABV       : num  0.05 0.066 0.071 0.09 0.075 0.077 0.045 0.065 0.055 0.086 ...
    ##  $ IBU       : int  NA NA NA NA NA NA NA NA NA NA ...
    ##  $ Brewery_id: int  409 178 178 178 178 178 178 178 178 178 ...
    ##  $ Style     : chr  "American Pale Lager" "American Pale Ale (APA)" "American IPA" "American Double / Imperial IPA" ...
    ##  $ Ounces    : num  12 12 12 12 12 12 12 12 12 12 ...

``` r
#merge the data by primary key Brew_ID, since Brewery_id is the same thing but a foreign key in Beers data frame
merged_data <- merge(Breweries, Beers, by.x = "Brew_ID", by.y = "Brewery_id", all = TRUE)
#get a feel for data by returning first 6 rows
head(merged_data)
```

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

``` r
#get dimension of the data via number of rows and number columns
#compare dimensions of the data frame so you can see how the data was merged
#Notice without removing the NA values we have 2410 rows (observations) we can see that there will be 10 columns instead of 11 since the merged data shares Breweries data set primary key Brew_ID 
dim(merged_data)
```

    ## [1] 2410   10

``` r
#get names of columns
names(merged_data)
```

    ##  [1] "Brew_ID" "Name.x"  "City"    "State"   "Name.y"  "Beer_ID" "ABV"    
    ##  [8] "IBU"     "Style"   "Ounces"

``` r
#get data type of columns
str(merged_data)
```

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

``` r
##first 6 rows and last 6 rows columns header match means our data merged correctly
# Print the first 6 observations of the merged data
head(merged_data, n = 6)
```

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

``` r
# Print the last 6 observations of the merged data
tail(merged_data, n = 6)
```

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

\#3. Address the missing values in each column.\
\#Solution:\
\#We addressed the missing values in each column found in our data.
Specifically, we found that there were some missing values in the ABV
and IBU columns for quite a few beers across different breweries. So, we
wanted to see the missing ABV and IBU values to get an idea as to how
those data points are spread across the beers overall.\
\#We can see the missing ABV values spread out over the many present
ones in this dataset. This gives us confidence that suggests that the
data is missing completely at random, so we do not need to include those
beers with missing values in our analysis.\
\#We plotted the missing IBU values alongside the present IBU values and
the scatter plot presents the missing values that are spread out
randomly across the dataset. This is good news, because if the missing
values were systematic, it could indicate errors in the data collection
process. This random distribution suggests that the missing values is
due to chance and not related to any specific characteristics of the
different beers in style, state location, or the dataset. Overall, this
insight provides us with confidence that the records aren’t missing due
to any specific bias or systematic errors.

``` r
#Delete all if missing completely at random
#First we need to check for missing values
dim(merged_data)
```

    ## [1] 2410   10

``` r
sum(is.na(merged_data))
```

    ## [1] 1060

``` r
str(merged_data)
```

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

``` r
sum(is.na(merged_data$Brew_ID))
```

    ## [1] 0

``` r
sum(is.na(merged_data$Name.x))
```

    ## [1] 0

``` r
sum(is.na(merged_data$City))
```

    ## [1] 0

``` r
sum(is.na(merged_data$State))
```

    ## [1] 0

``` r
sum(is.na(merged_data$Name.y))
```

    ## [1] 0

``` r
sum(is.na(merged_data$Beer_ID))
```

    ## [1] 0

``` r
#62 missing values in the ABV column
sum(is.na(merged_data$ABV))
```

    ## [1] 62

``` r
#998 missing values in the IBU column
sum(is.na(merged_data$IBU))
```

    ## [1] 998

``` r
sum(is.na(merged_data$Style))
```

    ## [1] 0

``` r
sum(is.na(merged_data$Ounces))
```

    ## [1] 0

``` r
missing <- is.na(merged_data)
#missing
#Example of MCAR idea: The probability of missing does not depend on the data, the covariates: State, Style or Beer itself.  It is as if the wind blew away records at random and ABU and IBU were all equally likely to by blown away (missing).  List wise Deletion OK and Imputation OK!
#now we need to determine if the values are missing completely at random, so lets check this by plotting the data visually with a scatter plot
dim(merged_data)
```

    ## [1] 2410   10

``` r
#merged_data
#ABV missing values
#is.na will return TRUE if there is an NA value or FALSE if no NA value 
#plug in data,data1, and data2
#We can observe that if we order the data by state or by style we can observe that the data is still spread out through the data providing more confidence that the data for ABV are completely missing at random
data <- data.frame(x = is.na(merged_data$ABV)) 
data1 <- data.frame(x = is.na(merged_data$Style)) 
data2 <- data.frame(x = is.na(merged_data$State)) 
#Scatter Plot of Missing ABV Values  
#We can observe from this scatter plot that the ABV values that are missing for the beers are spread out over the many present ones in this data set. This suggests that the data is missing completely at random so we do not need to include those beers.
gg <- ggplot(data, aes(x = 1:nrow(data), y = x)) +
  geom_point(size = 1, height = .5, width = .5, color = "red") +
  xlab("Beers by row number") +
 ylab("ABV Values Present or Missing") +
 labs(title = "Scatter Plot of Missing ABU Values", size = 10) +
 scale_y_discrete(labels = c("Present", "Missing")) +
 scale_x_continuous(breaks = seq(0, nrow(data), by = 100)) +
 theme(axis.text.x = element_text(angle = 90, hjust  = 1)) + 
 theme_classic()
```

    ## Warning in geom_point(size = 1, height = 0.5, width = 0.5, color = "red"):
    ## Ignoring unknown parameters: `height` and `width`

``` r
#ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

``` r
#From the plots we can observe that the missing values for ABV are spread out overall the data.
#This suggest that the data missing completely at random so we can delete all the NA values.
#The missing values appear to be randomly distributed throughout the data set, it may suggest that the missingness is due to chance.
#The probability of missing does not depend on the data. 
#It is as if the wind blew away records at random and ABV, State,  were all equally likely to by blown away (missing). 
#From the plot we can observe that the missing values for ABV are spread out overall the data, 
#this suggest that the data missing completely at random so we can delete all the NA values.
#the missing values appear to be randomly distributed throughout the dataset, it may suggest that the missingness is due to chance.
#The probability of missing does not depend on the data. 
#It is as if the wind blew away records at random and ABV, State,  were all equally likely to by blown away (missing). 

#IBU
#Scatter Plot of Missing IBU Values
#Let's take a closer look at the missing IBU values in our dataset. We plotted the beers with missing IBU values against the present IBU values, and the resulting scatter plot shows us that the missing values are spread out randomly across the dataset. This is good news, because if the missingness was systematic, it could indicate errors in the data collection process.

#This random distribution suggests that the missingness is due to chance, and is not related to any specific characteristics of the beers or the dataset. In other words, it's as if the wind blew away records at random for ABV and IBU values for those beers, making the missingness completely random. This is what we call missing completely at random (MCAR).
#Overall, this insight helps us to better understand the nature of the missing IBU values and provides us with more confidence that the records aren’t missing due to any specific bias or systematic error in our dataset.
#plug in data3,data4, and data5
#We can observe that if we order the data by state or by style we can observe that the data is still spread out through the data providing more confidence that the data for IBU are completely missing at random.
data3 <- data.frame(x = is.na(merged_data$IBU)) 
data4 <- data.frame(x = is.na(merged_data$Style)) 
data5 <- data.frame(x = is.na(merged_data$State)) 

gg <- ggplot(data3, aes(x = 1:nrow(data), y = x)) +
  geom_point(size = 1, height = .5, width = .5, color = "red") +
  xlab("Beers by row number") +
  ylab("IBU Values Present or Missing") +
  ggtitle("Scatter Plot of Missing IBU values") +
  scale_y_discrete(labels = c("Present", "Missing")) +
  scale_x_continuous(breaks = seq(0, nrow(data), by = 100)) +
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) +
  theme_classic()
```

    ## Warning in geom_point(size = 1, height = 0.5, width = 0.5, color = "red"):
    ## Ignoring unknown parameters: `height` and `width`

``` r
##ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-5-2.png)<!-- -->

``` r
#From the plot we can observe that the missing values for IBU are spread out overall the data, 
#this suggest that the data missing completely at random so we can delete all the NA values. 
#Given that the ABV and IBU are suggested to be completely missing at random since the scatter plots shows wide spread
#We can remove these missing values.
#We will assume that the abv and IBU are missing at random.
dim(merged_data)
```

    ## [1] 2410   10

``` r
#merged_data
```

\#4. Compute the median alcohol content and international bitterness
unit for each state. Plot a bar chart to compare.\
\#Solution:\
\#Moving on, we computed the median Alcohol By Volume or ABV. It is a
standard measure used to indicate the alcoholic percentage in beverages.
And the International Bitterness Units (IBU) measures the bitterness of
the beer, which is primarily determined by the number of hops used
during the brewing process. The IBU’s are used to provide a standardized
scale for measuring bitterness from 0 (no bitterness) to over a 100
(extremely bitter). We showed this with two barplots for Median ABV and
Median IBU respectively.

``` r
#ABV & IBU by State 
#Moving on, we computed the median alcohol ABV which stands for Alcohol By Volume. It is a standard measure used to indicate the percentage of alcohol in alcoholic beverages and the (IBU) which stands for International Bitterness Units. It's worth a reminder that it is a measure of the bitterness of beer, which is primarily determined by the amount of hops used during the brewing process. IBUs are used to provide a standardized scale for measuring the bitterness of different beers, and can range from 0 (no bitterness) to well over 100 (extremely bitter). We plotted the Median ABV and IBU for each state and plotted a bar chart to compare them.

#Group the data by State and compute median ABV and IBU for each group
#In the code above, we first group the data by State using the group_by function and then use the summarize function to compute the median ABV and IBU for each group. We then use ggplot2 to plot a bar chart comparing the median ABV and IBU for each state. The geom_bar function is used to create the bars for each variable (ABV and IBU), and the fill parameter is used to set the color of the bars. The labs function is used to set the title and axis labels,Finally, we use the scale_y_continuous function to format the y-axis labels so they don't display in scientific notation.

#Plot the bar chart for ABV
#ABV by State
#From this ABV bar plot, we can see that the District of Columbia and Kentucky had the highest median ABV of 6.25%, while Utah had the lowest median ABV of 4%. 
#na.rm is an argument in many R functions that indicates whether to remove missing values or not. 
#When na.rm is set to TRUE, any missing values in the data are removed before computation.
#For example, in the mean() function, if na.rm is set to TRUE, any missing values in the data will be ignored when calculating the mean.
# Plot the bar chart
#observe that SD is missing median, since it has so few beweries, it just happen randomly that were missing data for it for IBU. I Imputed the data by looking them up online for the missing IBU values so that SD bar cn be shown.
#removed na values for all observation in merged_data data frame.
#remove na values from merged_data
merged_data <- na.omit(merged_data)
grouped_data <- merged_data %>% 
  group_by(State) %>% 
  summarize(median_ABV = median(ABV, na.rm = TRUE))
gg <- ggplot(grouped_data, aes(x = reorder(State, median_ABV), y = median_ABV)) +
  geom_bar(fill = "steelblue2", stat = "identity") +
  labs(title = "Median ABV by State",
       x = "State",
       y = "Median ABV") +
  theme_classic() +
  #theme(axis.text.x = element_text(size = 9, angle = 45, vjust = 1, hjust = 0.5)) 
  scale_y_continuous(labels = function(x) format(x, scientific = FALSE)) +
  theme(axis.text.x = element_text(angle = 45, hjust = 0.5, size = 11), axis.text.y=element_text(size=13), text=element_text(size=20))
#ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

``` r
#Plot the bar chart for IBU
#IBU by State
#Now for the IBU bar plot, we can see in terms of IBU, Maine had the highest median IBU of 61, while Wisconsin had the lowest median IBU of 19. 
grouped_data <- merged_data %>% 
  group_by(State) %>% 
  summarize(median_IBU = median(IBU, na.rm = TRUE))
gg <- ggplot(grouped_data, aes(x = reorder(State, median_IBU), y = median_IBU)) +
  geom_bar(fill = "darkolivegreen3", stat = "identity") +
  labs(title = "Median IBU by State",
       x = "State",
       y = "Median IBU") +
  theme_classic() +
  #theme(axis.text.x = element_text(size = 9, angle = 45, vjust = 1, hjust = 0.5)) 
  scale_y_continuous(labels = function(x) format(x, scientific = FALSE)) +
  theme(axis.text.x = element_text(angle = 45, hjust = 0.5, size = 11), axis.text.y=element_text(size=13), text=element_text(size=20))
#ggplotly(gg) 
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-6-2.png)<!-- -->
\#5. Which state has the maximum alcoholic (ABV) beer? Which state has
the most bitter (IBU) beer?\
\#Solution:\
\# We can observe from the bar plots that Colorado has the highest ABV
beer and Oregon has the highest IBU.

``` r
#we can observe that Colorado as a state has the highest ABV and Oregon has the highest IBU in the US
#sanity check see output of max for yourself for ABV and IBU to compare against Bar Chart
#State with max ABV

#This code uses the sprintf() function with the format string "%3f", which specifies that the output should have three decimal places. The max() function is used to get the maximum ABV value from the max_abv dataframe, and the na.rm = TRUE argument is included to remove any missing values (represented by NA) from the calculation.
#The cat() function is then used to display the maximum ABV value with a descriptive message. You can modify the message as desired.
#found that colorado has the beer with Highest ABV so going to impute any missing values for this beer so its included into our analysis later
max_abv_value <- sprintf("%.3f", max(merged_data$ABV, na.rm = TRUE))
cat("Maximum ABV value:", max_abv_value)
```

    ## Maximum ABV value: 0.128

``` r
max_ABV_observation <- which.max(merged_data$ABV)
state_with_max_ABV <- merged_data$State[max_ABV_observation]
#State with max ABV
state_with_max_ABV
```

    ## [1] " CO"

``` r
max_IBU_observation <- which.max(merged_data$IBU)
state_with_max_IBU <- merged_data$State[max_IBU_observation]
#State with max IBU
state_with_max_IBU
```

    ## [1] " OR"

``` r
#Group by state and calculate maximum ABV
grouped_data <- merged_data %>% 
  group_by(State) %>% 
  summarize(max_ABV = max(ABV, na.rm = TRUE)) %>%
  filter(!is.na(max_ABV)) %>% # Remove any rows with missing max values
  arrange(desc(max_ABV)) %>% # Sort by max ABV in descending order
  head(5) # Select top 5 states by max ABV

#Plot the bar chart of top 5 states in ascending order from left to right
#We can see the state of Colorado takes the number one spot, with an ABV of 12.8%. 
gg <- ggplot(grouped_data, aes(x = reorder(State, max_ABV), y = max_ABV, fill = State)) +
  geom_bar(stat = "identity") +
  labs(title = "Top 5 States with Most Alcoholic (ABV) Beer",
       x = "State",
       y = "Max ABV") +
  theme_classic() +
  theme(axis.text.x = element_text(size = 13, angle = 90, vjust = 1, hjust = 0.5), axis.text.y=element_text(size = 13), text=element_text(size = 20)) +
  scale_y_continuous(labels = function(x) format(x, scientific = FALSE)) +
  scale_fill_discrete(name = "State")
#ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
#Group by state and calculate maximum IBU
grouped_data <- merged_data %>% 
  group_by(State) %>% 
  summarize(max_IBU = max(IBU, na.rm = TRUE)) %>%
  filter(!is.na(max_IBU)) %>% # Remove any rows with missing max values
  arrange(desc(max_IBU)) %>% # Sort by max ABV in descending order
  head(5) # Select top 5 states by max ABV

#Plot the bar chart of top 5 states in ascending order from left to right
#On the other hand, from this bar plot, for the top 5 most bitter (IBU) beers we can see Oregon to be the winner this time, with a whopping IBU score of 138.
gg<- ggplot(grouped_data, aes(x = reorder(State, max_IBU), y = max_IBU, fill = State)) +
  geom_bar(stat = "identity") +
  labs(title = "Top 5 States with Most Bitter (IBU) Beer",
       x = "State",
       y = "Max IBU") +
  theme_classic() +
  theme(axis.text.x = element_text(size = 13,angle = 90, vjust = 1, hjust = 0.5), axis.text.y=element_text(size=13), text=element_text(size=20)) +
  scale_y_continuous(labels = function(x) format(x, scientific = FALSE)) +
  scale_fill_discrete(name = "State")
#ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-7-2.png)<!-- -->
\#6. Comment on the summary statistics and distribution of the ABV
variable.\
\#Solution:\
\#Here we can see a table of the summary statistics.\
\#Observe that we have the minimum ABV level of 0% for non-alcoholic
beers, a maximum ABV level of 12.8%, a Median ABV level of 5.6% and a
Mean ABV level of 5.97%. \#Here we see a histogram of ABV values.
Observe that there is a wide range of values for the ABV variable, with
many of the value in the range of 4-7%. The distribution appears to be
unimodal. Also notice the histogram is roughly symmetric except for the
long right tail, which indicates that there are some beers with high ABV
values that are considered outliers in this case a Colorado beer.\
\#In general, the ABV variable shows a reasonable range and distribution
of values for beer, with most of the beers having a relatively moderate
alcohol content.

``` r
#From the summary statistics and the distribution plot, we can see that the ABV variable has a minimum value of 0%, a maximum value of 12.7%, and a median value of 5.6%. The mean value is slightly higher at 5.97%, which suggests that the distribution is positively skewed, as can be seen from the longer tail on the right side of the histogram.

# Calculate summary statistics for ABV
abv_summary <- summary(merged_data$ABV)
abv_summary
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ## 0.02700 0.05000 0.05700 0.05995 0.06800 0.12800

``` r
#Standard Deviation of ABV for merged_data data set
sd(merged_data$ABV)
```

    ## [1] 0.01367314

``` r
#Plot the histogram of ABV
#Here we can see the distribution of the ABV values expressed as a histogram. Observe that there is a wide range of values for the ABV variable, with the majority of the values concentrated in the range of 4-7%. The distribution appears to be unimodal. Also notice the histogram is roughly symmetric except for the long right tail, which indicates that there are some beers with high ABV values that are considered outliers.
#In general, the ABV variable shows a reasonable range and distribution of values for beer, with the majority of beers having a relatively moderate alcohol content. However, there are some extreme values that might require further investigation, as they could be due to errors in data entry or some other factors.But not the case I found a one beer in Colorado that has an ABV of 12.8%, which is the outlier.

gg <- ggplot(merged_data, aes(x = ABV)) +
  geom_histogram(color = "white", fill = "red", bins = 30,
                 na.rm = TRUE) + 
  xlab("ABV") +
  ylab("Count") +
  labs(title = "Histogram of ABV") +
  theme_classic() +
  theme(plot.title = element_text(hjust = 0.5, size = 25),
        axis.text.x = element_text(size = 20),
        axis.text.y = element_text(size = 20),
        axis.title.x = element_text(size = 25),
        axis.title.y = element_text(size = 25))
#ggplotly(gg)
gg
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->
\#7. Is there an apparent relationship between the bitterness of the
beer and its alcoholic content? Draw a scatter plot. Make your best
judgment of a relationship and EXPLAIN your answer.\
\#Solution:\
\#Now we explored if there exist an apparent relationship between the
bitterness of the beer and its alcoholic content. We can observe this
relationship between the alcoholic content (ABV) and bitterness (IBU) of
the beers.\
\#The gray dots represent individual beers, and the red line represents
a smoothed curve fit of the data.\
\#Overall, there appears to be a slight positive relationship associated
between ABV and IBU, but we can see a downward trend later since we
account for an outlier that has a high ABV but lower IBU. As the
alcoholic content of beer increases, so does its bitterness, as
indicated by the general upward trend of the red curve. However, the
relationship is not very strong, as there is quite a bit of variability
in IBU values for any given ABV value. This suggests that while there is
some relationship associated between ABV and IBU, other factors such as
the type of beer, brewing methods, and ingredient choices are also
important in determining the bitterness of a beer.

``` r
library(ggplot2)

merged_data <- merge(Breweries, Beers, by.x = "Brew_ID", by.y = "Brewery_id", all = TRUE)
#run na.omit to make the merged_data free of na values this is very important since KNN model will not run if it identifies missing values.
merged_data <- na.omit(merged_data)
#Scatter plot of ABV and IBU with Local polynomial regression
#This scatter plot shows the relationship between the alcoholic content (ABV) and bitterness (IBU) of beer. The gray dots represent individual beers, and the red line represents a smoothed curve fit to the data using the loess method (Local Polynomial regression).
#Overall, there appears to be a slight positive relationship associated between ABV and IBU. As the alcoholic content of beer increases, so does its bitterness, as indicated by the general upward trend of the red curve. However, the relationship is not very strong, as there is quite a bit of variability in IBU values for any given ABV value. This suggests that while there is some relationship between ABV and IBU, other factors such as the type of beer, brewing methods, and ingredient choices are also important in determining the bitterness of a beer.

gg <- ggplot(merged_data, aes(x = ABV, y = IBU)) +
  geom_point(color = "darkgray", position = "jitter") +
  geom_smooth(method = "loess", se = FALSE, color = "red") +
  labs(title = "Scatter Plot of ABV and IBU",
       x = "ABV",
       y = "IBU") +
  theme_classic() +
  theme(plot.title = element_text(hjust = 0.5, size = 12), axis.text.x=element_text(size=12), axis.text.y=element_text(size=12), axis.text=element_text(size=30))
#ggplotly(gg)
gg
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->
\#8. Budweiser would also like to investigate the difference with
respect to IBU and ABV between IPAs (India Pale Ales) and other types of
Ale (any beer with “Ale” in its name other than IPA). You decide to use
KNN classification to investigate this relationship. Provide statistical
evidence one way or the other. In addition, while you have decided to
use KNN to investigate this relationship (KNN is required) you may also
feel free to supplement your response to this question with any other
methods or techniques you have learned. Creativity and alternative
solutions are always encouraged.\
\#Solution\
\#Furthermore, we wanted to identify whether there is a relationship
between a beer’s ABV and IBU values and its classification as an IPA or
Ale. To answer this question, we used a machine learning technique
called K-Nearest Neighbors to classify beers as either an IPA or Ale
based on their ABV and IBU values. To do this, we first ran this
analysis multiple times with different training and testing data sets
and different values of k, which is the number of nearest neighbors used
in the classification. Here we happened to see our best k value is 5
with an accuracy rate around 86%.\
\#The confusion matrix here is a two by two table that summarizes the
performance of a classification model by comparing its predictions to
the actual labels in a test dataset. Here the rows correspond to the
actual classifications and the columns correspond to the predicted
classifications. Here we treat Ale as being the positive classification
and IPA being the negative classification. The four possible outcomes
are:\
\#True positive (TP): The model correctly predicts Ale in this case when
the actual is Ale. So, we have 133 beers correctly classified as Ale\
\#False positive (FP): The model predicts Ale when the actual is IPA.
So, we have 31 beers incorrectly classified as Ale’s when they were
really IPA’s (type 1 error)\
\#False negative (FN): The model predicts IPA when the actual is ALE.
So, we have 13 beers that are actually ALE’S but were predicted to be
IPAs. (type 2 error)\
\#And\
\#True negative (TN): The model correctly predicts IPA in this case when
the actual is IPA. So, we have 108 beers that are correctly classified
as not being ALE’s.\
\#We can observe that the statistic performance results of this KNN
model accurately classifies a beer as an ALE or IPA with an 84 percent
accuracy rate, which is pretty good. So, we are confident that this
Machine learning KNN model is correctly classifying the beers based of
the associated relationship of ABV and IBU.\
\#We can visualize the decision boundary for the KNN model, which is a
straight line that separates the different types of beers based on their
ABV and IBU values. The KNN model uses this boundary to classify new
beers as either Ales or IPAs. In general, we can see that IPAs tend to
have higher IBU and ABV ranges, but there seems to be also some overlap
between the two groups. The decision boundary is set in such a way as to
maximize the accuracy of the KNN model in classifying the beers

``` r
# First we wanted to show different categories of beers of what we are working with.
# add lager, stout, pilsner, zymurgy, shandy, porter to the broader style list
# notice merged_Data will have a column called IPAALE to categorize each beer as an IPA, ALE, LAGER, STOUT, PILSNER, ZYMURGY, SHANDY, PORTER, OR NEITHER and get these key words if they are found in the style column of the style name using the grepl function.
merged_data$IPAAle = case_when(grepl("\\bIPA\\b", merged_data$Style, ignore.case = TRUE) ~ "IPA",
                             grepl("\\bindia pale ale\\b", merged_data$Style, ignore.case = TRUE) ~ "IPA",
                             grepl("\\bale\\b", merged_data$Style, ignore.case = TRUE ) ~ "Ale",
                             grepl("\\blager\\b", merged_data$Style, ignore.case = TRUE) ~ "Lager",
                             grepl("\\bstout\\b", merged_data$Style, ignore.case = TRUE) ~ "Stout",
                             grepl("\\bpilsner\\b", merged_data$Style, ignore.case = TRUE) ~ "Pilsner",
                             grepl("\\bzymurgy\\b", merged_data$Style, ignore.case = TRUE) ~ "Zymurgy",
                             grepl("\\bshandy\\b", merged_data$Style, ignore.case = TRUE) ~ "Shandy",
                             grepl("\\bporter\\b", merged_data$Style, ignore.case = TRUE) ~ "Porter",
                             TRUE ~ "Neither")
#All the categories of beers listed are merged here into merged_data
merged_data$IPAAle <- as.factor(merged_data$IPAAle)
#check what columns are in the merged data so far
head(merged_data)
```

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

``` r
#get names of the columns of the merged_data
names(merged_data)
```

    ##  [1] "Brew_ID" "Name.x"  "City"    "State"   "Name.y"  "Beer_ID" "ABV"    
    ##  [8] "IBU"     "Style"   "Ounces"  "IPAAle"

``` r
#Create new Data Frame so not to confuse
#Filter Ales and IPAs only
buzzKNN <- dplyr::filter(merged_data, IPAAle == "IPA" | IPAAle == "Ale")
iterations = 45
numks = 25
#70-30 split
splitPerc = .70
set.seed(123)
masterAcc = matrix(nrow = iterations, ncol = numks)
#Now we wanted to identify whether there is a relationship between a beer's ABV and IBU values and its classification as an IPA or Ale. To answer this question, we used a machine learning technique called K-Nearest Neighbors (KNN) to classify beers as either an IPA or Ale based on their ABV and IBU values. To do this, we first ran this analysis multiple times with different training and testing data sets and different values of k, which is the number of nearest neighbors used in the classification. Here we happened to see our value for k is 5 with an accuracy rate around 86%.
for(j in 1:iterations)
{
  trainIndices = sample(1:dim(buzzKNN)[1],round(splitPerc * dim(buzzKNN)[1]))
  train = buzzKNN[trainIndices,]
  test = buzzKNN[-trainIndices,]
  for(i in 1:numks)
  {
    classifications = knn(train[,c(7,8)],test[,c(7,8)],train$IPAAle, prob = TRUE, k = i)
    table(classifications,test$IPAAle)
    CM = confusionMatrix(table(classifications,test$IPAAle))
    masterAcc[j,i] = CM$overall[1]
  }
}
MeanAcc = colMeans(masterAcc)
MeanAcc
```

    ##  [1] 0.8465497 0.8397661 0.8520078 0.8550487 0.8646394 0.8627680 0.8579337
    ##  [8] 0.8555166 0.8524756 0.8482651 0.8472515 0.8467057 0.8466277 0.8445224
    ## [15] 0.8444444 0.8414815 0.8431189 0.8424951 0.8415595 0.8411696 0.8411696
    ## [22] 0.8417154 0.8421053 0.8422612 0.8422612

``` r
#Visually find the best value of k by using it's location in the data frame based on the highest Mean value
plot(seq(1,numks,1),MeanAcc, type = "l", 
     col = "#c8201e",
     main = "Value for K Neighbors vs Accuracy", 
     sub = "Budweiser Consultation",
     xlab = "Value of K Neighbors",
     ylab = "Accuracy Rate (Percentage)")
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

``` r
# Locate the value of k based on the best MeanAcc in the dataframe
#match function do Research?
kvalue = match(max(MeanAcc), MeanAcc)
max(MeanAcc)
```

    ## [1] 0.8646394

``` r
kvalue
```

    ## [1] 5

``` r
####### Best value of k = 5 around 0.8646394 Mean Accuracy #####################
####### Train the model using kvalue #####################
#Confusion Matrix and Statistics( read Title)
#The confusion matrix here is a two by two table that summarizes the performance of a classification model by comparing its predictions to the actual labels in a test dataset. Here the rows correspond to the actual classifications and the columns correspond to the predicted classifications. The four possible outcomes are:
#True positive (TP): The model correctly predicts a positive classification Ale in this case when the actual classification is positive or is Ale. So we have 133 beers correctly classified as Ale
#False positive (FP): The model predicts a positive classification ale when the actual classification is negative not an Ale but an IPA. So we have 31 beers incorrectly classified as Ale’s when they were really IPA’s (type 1 error)
#False negative (FN): The model predicts a negative classification IPA in this case when the actual classification is positive or an ALE. So we have 13 beers that are actually  ALE’S but were predicted to be IPAs. (type 2 error)
#And finally we have
#True negative (TN): The model correctly predicts a negative classification IPA in this case when the actual classification is negative or an IPA. So we have 108 beers that are correctly classified as not being ALE’s.
#We can observe that the statistic performance results of this KNN model accurately classifies a beer as an ALE or IPA with an 84 percent accuracy rate, which is pretty good. So we can have confidence this Machine learning KNN model is correctly classifying the beers based of the associated relationship of ABV and IBU. 
classifications = knn(train[,c(7,8)],test[,c(7,8)],train$IPAAle, prob = TRUE, k = kvalue)
table(classifications,test$IPAAle)
```

    ##                
    ## classifications Ale IPA Lager Neither Pilsner Porter Stout
    ##         Ale     133  13     0       0       0      0     0
    ##         IPA      31 108     0       0       0      0     0
    ##         Lager     0   0     0       0       0      0     0
    ##         Neither   0   0     0       0       0      0     0
    ##         Pilsner   0   0     0       0       0      0     0
    ##         Porter    0   0     0       0       0      0     0
    ##         Stout     0   0     0       0       0      0     0

``` r
CM = confusionMatrix(table(classifications,test$IPAAle))
### Get details of test using CM ####
#We can observe here our model has an Accuracy of around 84%, which is really good.
CM
```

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

``` r
dim(merged_data)
```

    ## [1] 1412   11

``` r
## [1] IPA IPA Ale Ale IPA IPA IPA
## attr(,"prob")
## [1] 0.8000000 0.8333333 0.5000000 1.0000000 1.0000000 0.8000000 1.0000000
## Levels: Ale IPA Lager Neither Pilsner Porter Stout
#We can observe the probability for this random set is 0.8000000 0.8333333 0.5000000 1.0000000 1.0000000 0.8000000 1.0000000 data pulled for ABV and IBU columns are very similar to the accuracy of our knn model model. So this gives us higher confidence that our knn model is classifying the beers correctly as  ALE or India Pale Ale.
classifyMyBeers <- data.frame(ABV = c(6,6,5,4,5, 12, 7), 
                              IBU = c(78, 65, 55, 38, 100, 148, 98))
classifications = knn(train[,c(7,8)],classifyMyBeers,train$IPAAle, prob = TRUE, k = kvalue)
classifications
```

    ## [1] IPA IPA Ale Ale IPA IPA IPA
    ## attr(,"prob")
    ## [1] 0.8000000 0.8333333 0.5000000 1.0000000 1.0000000 0.8000000 1.0000000
    ## Levels: Ale IPA Lager Neither Pilsner Porter Stout

``` r
############# Summary data by classification #############
IPAAleSummary <- buzzKNN %>% 
  group_by(IPAAle) %>% 
  dplyr::summarize(ABV.min = min(ABV), 
                   ABV.med = median(ABV),
                   ABV.max = max(ABV), 
                   IBU.min = min(IBU), 
                   IBU.med = median(IBU),
                   IBU.max = max(IBU))
view(IPAAleSummary)
IPAAleSummary
```

    ## # A tibble: 2 × 7
    ##   IPAAle ABV.min ABV.med ABV.max IBU.min IBU.med IBU.max
    ##   <fct>    <dbl>   <dbl>   <dbl>   <int>   <dbl>   <int>
    ## 1 Ale      0.035  0.0545   0.099       4      30     115
    ## 2 IPA      0.038  0.068    0.099      30      70     138

``` r
########################################################
##### Replot and color by beer style ###################
#this plot shows the relationship of ABV and IBU for IPA and ALEs
#Linear Correlation Model for KNN
#We can see the decision boundary for the KNN model, which is a straight line that separates the different types of beers based on their ABV and IBU values. The KNN model uses this boundary to classify new beers as either Ales or IPAs. In general, we can see that IPAs tend to have higher IBU and ABV ranges, but there seems to be also some overlap between the two groups. The decision boundary is set in such a way as to maximize the accuracy of the KNN model in classifying new beers.
comparisonCoef <- coef(lm(ABV ~ IBU, buzzKNN))
comparisonCoef
```

    ##  (Intercept)          IBU 
    ## 0.0449022141 0.0003380218

``` r
buzzKNN %>% 
ggplot(aes(x = IBU, y = ABV, color = IPAAle)) +
  geom_point(show.legend = TRUE, na.rm = TRUE, position = "jitter") +
  geom_abline(intercept =  comparisonCoef[1] , slope = comparisonCoef[2], color = "#c8102E", size = 1) +
  theme_classic() + 
  labs(title = "IBU vs ABV", 
       subtitle = "MSDS Group Consultation",
       y = "Alcohol By Volume", 
       x = "International Bitterness Unit",
       caption="ABV and IBU values imputed where necessary.") +
  scale_color_manual(values = c("#c8102e","#13294b","#b1b3b3"),
                     name = "Type of Beer",
                     breaks = c("Ale", "IPA", "Neither"),
                     labels = c("Ale", "IPA", "Neither"))
```

    ## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ## ℹ Please use `linewidth` instead.
    ## This warning is displayed once every 8 hours.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-10-2.png)<!-- -->

``` r
#Alternative technique for classification
#We implemented a Naive Bayes classifier based on IBU and ABV as a predictor of categorization of style of beer (IPA,Ale, or Neither)
#Create new data frame "bayesDat for Naive Bayes classifier (Don't want to interfere with original merge_data Data Frame)
library(dplyr)
#Use dim function to see the number of observations we are working with.
dim(merged_data)
```

    ## [1] 1412   11

``` r
bayesDat <- dplyr::filter(merged_data, IPAAle == "IPA" | IPAAle == "Ale")
dim(bayesDat)
```

    ## [1] 949  11

``` r
#Make the classifier run properly by converting outcome to a factor
bayesDat$IPAAle <- as.factor(bayesDat$IPAAle)
#Run this loop to run classifier 100 times to determine mean accuracy
iterations = 100
masterAcc = matrix(nrow = iterations,ncol=3)
#Begin the loop
for(j in 1:iterations)
{
  #change seed each iteration
  set.seed(j)
  #Determine training and testing indicies  
  #70-30 split here 
  trainIndices = sample(seq(1:length(bayesDat$IPAAle)),round(.7*length(bayesDat$IPAAle)))
  trainBeer = bayesDat[trainIndices,]
  testBeer = bayesDat[-trainIndices,]
  #Generate model, table, and confusion matrix
  model = naiveBayes(trainBeer[,c(7,8)],trainBeer$IPAAle)
  table(predict(model,testBeer[,c(7,8)]),testBeer$IPAAle)
  CM = confusionMatrix(table(predict(model,testBeer[,c(7,8)]),testBeer$IPAAle))
  #Insert current accuracies
  masterAcc[j,1] = CM$overall[1]
  masterAcc[j,2] = CM$byClass[1]
  masterAcc[j,3] = CM$byClass[2]
}
#Mean accuracy
MeanAcc = colMeans(masterAcc)
MeanAcc
```

    ## [1] 0.8473333 0.8744054 0.8094740

``` r
#Confusion matrix
CM
```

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

``` r
#see the number of observations allocated to train and test data frames 
dim(trainBeer)
```

    ## [1] 664  11

``` r
dim(testBeer)
```

    ## [1] 285  11

\#9. Knock their socks off! Find one other useful inference from the
data that you feel Budweiser may be able to find value in. You must
convince them why it is important and back up your conviction with
appropriate statistical evidence.\
\#Solution:\
\#We can infer from this heat map that Budweiser could adjust their beer
offerings to include more IPAs and ALEs, particularly those with high
IBU values and average IBU respectively, to meet customer demand and
capitalize on this popular beer style.

``` r
merged_data <- merge(Breweries, Beers, by.x = "Brew_ID", by.y = "Brewery_id", all = TRUE)
merged_data <- na.omit(merged_data)
library(tm) #text mining library provides the stopwords() function
library(tidyr)
library(plyr)
library(jsonlite)
library(dplyr)
library(tidyverse)
library(ggplot2)
library(stringr)
library(plotly)
library(ggthemes)
library(caret)
library(class)
library(e1071)
library(usmap)
merged_data$IPAAles = case_when(grepl("\\bIPA\\b", merged_data$Style, ignore.case = TRUE) ~ "IPA",
grepl("\\bindia pale ale\\b", merged_data$Style, ignore.case = TRUE) ~ "IPA",
grepl("\\bale\\b", merged_data$Style, ignore.case = TRUE ) ~ "Ale",
grepl("\\blager\\b", merged_data$Style, ignore.case = TRUE) ~ "Lager",
grepl("\\bstout\\b", merged_data$Style, ignore.case = TRUE) ~ "Stout",
grepl("\\bpilsner\\b", merged_data$Style, ignore.case = TRUE) ~ "Pilsner",
grepl("\\bzymurgy\\b", merged_data$Style, ignore.case = TRUE) ~ "Zymurgy",
grepl("\\bshandy\\b", merged_data$Style, ignore.case = TRUE) ~ "Shandy",
grepl("\\bporter\\b", merged_data$Style, ignore.case = TRUE) ~ "Porter",
TRUE ~ "Neither")
merged_data$IPAAles <- as.factor(merged_data$IPAAles)

#We can infer from this heat map that Budweiser could adjust their beer offerings to include more IPAs, particularly those with high IBU values, to meet customer demand and capitalize on this popular beer style.
# plot style by IBU
beermeIBU <- merged_data %>%
mutate(IBUControlFact = cut(IBU, breaks = c(-10,21,57, 138),
labels = c("Low IBU","Average IBU","High IBU"))) %>%
count(IPAAles, IBUControlFact) %>%
ggplot(aes(x=reorder(IPAAles, -n), IBUControlFact)) +
geom_tile(mapping = aes(fill = n)) +
scale_fill_gradient(low = "#AFDBF5", high = "#012169") +
labs(title = "IBU Assessment of Popular Beer Styles",
subtitle = "MSDS Consulting Group",
y = NULL,
x = "Styles of Beer",
caption="IBU values imputed where necessary.") +
theme_classic()
#ggplotly(beermeIBU)
beermeIBU
```

![](ABV_and_IBU_Exploration_of_Beers_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->
\#In conclusion, our study focused on identifying the number of
breweries present in each state while also ensuring accurate data
merging by matching the first and last six observations. Additionally,
we addressed missing values and computed the median ABV and IBU for each
state. By examining the summary statistics and distributions of the ABV
variable, we were able to determine the state with the maximum ABV and
IBU values. We also explored any potential relationship between
bitterness and alcohol content, and investigated the differences between
IPAs and other types of Ales in terms of IBU and ABV using KNN. Our data
science findings provided us with the necessary insights to make
important strategic decisions for Budweiser, and we made inferences to
provide advice accordingly.
