Oldschool Runescape Pets Exploratory Data Analysis
================
Yi Zhou
2026-11-15

## Introduction

Old School RuneScape (OSRS) is a 20+ year old (and surprisingly one of
the most popular) point and click simulator (actually MMORPG) which I
play. Within the game, pets are untradeable cosmetic items obtained very
rarely from a variety of different content, with most bosses, skills and
minigames having their own unique pet. This notebook analyzes 71 of the
pets which have been released as of the latest snapshot date, using
population snapshots from 2015 to 2026. Recently released pets appear
only in the last one or two snapshots.

## Data

| Variable | Description |
|----|----|
| Population (one column per snapshot date) | Number of unique accounts owning the pet on a given date |
| Days since Release | Number of days the pet has been acquirable in the game |
| Source of Drop | Boss, Skilling, Minigame, or Other |
| Drop Rate | Chance of getting the pet on any one given kill or roll |
| Rolls per Hour | Rolls per hour using the most efficient known method |
| Expected Time to Acquire | Hours to reach $n$ rolls for a $1/n$ drop rate (this gives approximately $63\%$ chance of receiving the pet by that many rolls). Calculated by computing $n/(Rolls \ per \, Hours)$ |
| Progression Category | Earlygame/Midgame/Lategame/Endgame: the stage of account progression at which the source content can be done consistently and/or efficiently. Determined by a combination of gear requirement, level requirement, and skill needed. |
| Boostability | Whether other players can help increase rolls per hour |

Population counts, drop rates, release dates and drop sources come from
the [OSRS Wiki](https://oldschool.runescape.wiki/w/Pet), with population
counts being released by the game developers, so are very reliable.
Rolls per hour come from community guides on the OSRS Petcord Discord.
**Progression Category is a categorical variable I constructed myself**
from my own experience with the game. These last two variables are
player driven so are more subjective than the other variables.

``` r
str(osrspetdata)
```

    ## 'data.frame':    71 obs. of  21 variables:
    ##  $ Pet                                                   : chr  "Abyssal Orphan" "Abyssal Protector" "Aggy" "Baby Chinchompa" ...
    ##  $ Source.of.Drop                                        : chr  "Boss Drop" "Minigame Drop" "Boss Drop" "Skilling Drop" ...
    ##  $ Release.Date                                          : chr  "1-Oct-15" "23-Mar-22" "29-Jul-26" "5-Nov-15" ...
    ##  $ Days.Since.Release.As.of.September.18.2026            : int  4005 1640 51 3970 4446 1150 3970 205 3726 590 ...
    ##  $ Drop.Rate.Using.Fastest.Method                        : num  0.000391 0.00025 0.0005 0.0000125 0.000333 0.0004 0.00000382 0.001 0.001 0.000667 ...
    ##  $ Rolls.per.Hour                                        : num  50 39 55 889 100 ...
    ##  $ Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method: num  51.2 102.6 36.4 90.3 30 ...
    ##  $ Progression.Category.of.Source.Content                : chr  "Midgame" "Earlygame" "Earlygame" "Earlygame" ...
    ##  $ Boostable                                             : chr  "Yes" "Yes" "No" "No" ...
    ##  $ X10.8.2015                                            : int  76 NA NA NA 521 NA NA NA NA NA ...
    ##  $ X3.14.2016                                            : int  444 NA NA 1345 782 NA 2458 NA NA NA ...
    ##  $ X11.7.2016                                            : int  1572 NA NA 5119 1610 NA 10804 NA 137 NA ...
    ##  $ X5.16.2017                                            : int  2579 NA NA 8098 2766 NA 17838 NA 305 NA ...
    ##  $ X11.16.2017                                           : int  3953 NA NA 11022 4668 NA 25219 NA 492 NA ...
    ##  $ X5.24.2018                                            : int  5135 NA NA 14122 6562 NA 33305 NA 739 NA ...
    ##  $ X2.22.2019                                            : int  6635 NA NA 19397 8334 NA 47237 NA 1171 NA ...
    ##  $ X2.21.2020                                            : int  9215 NA NA 26957 11818 NA 68482 NA 2071 NA ...
    ##  $ X12.24.2021                                           : int  16461 NA NA 22326 21171 NA 94686 NA 3912 NA ...
    ##  $ X12.13.2023                                           : int  28372 48191 NA 60351 43910 7778 174924 NA 7982 NA ...
    ##  $ X9.18.2026                                            : int  52363 100663 7255 44978 66384 34402 257779 177308 14509 28786 ...
    ##  $ LatestPop                                             : int  52363 100663 7255 44978 66384 34402 257779 177308 14509 28786 ...

``` r
## Summary
summary(osrspetdata)
```

    ##      Pet            Source.of.Drop     Release.Date      
    ##  Length:71          Length:71          Length:71         
    ##  Class :character   Class :character   Class :character  
    ##  Mode  :character   Mode  :character   Mode  :character  
    ##                                                          
    ##                                                          
    ##                                                          
    ##                                                          
    ##  Days.Since.Release.As.of.September.18.2026 Drop.Rate.Using.Fastest.Method
    ##  Min.   :  51                               Min.   :0.000000558           
    ##  1st Qu.:1150                               1st Qu.:0.000200000           
    ##  Median :3424                               Median :0.000333000           
    ##  Mean   :2825                               Mean   :0.001907349           
    ##  3rd Qu.:4201                               3rd Qu.:0.001000000           
    ##  Max.   :4551                               Max.   :0.023300000           
    ##                                                                           
    ##  Rolls.per.Hour    Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method
    ##  Min.   :    1.0   Min.   :  1.667                                       
    ##  1st Qu.:   29.0   1st Qu.: 32.667                                       
    ##  Median :   55.0   Median : 55.556                                       
    ##  Mean   :  553.5   Mean   : 70.067                                       
    ##  3rd Qu.:   90.0   3rd Qu.: 92.513                                       
    ##  Max.   :26400.0   Max.   :307.692                                       
    ##                                                                          
    ##  Progression.Category.of.Source.Content  Boostable           X10.8.2015    
    ##  Length:71                              Length:71          Min.   :  76.0  
    ##  Class :character                       Class :character   1st Qu.: 309.2  
    ##  Mode  :character                       Mode  :character   Median : 513.0  
    ##                                                            Mean   : 915.0  
    ##                                                            3rd Qu.: 946.2  
    ##                                                            Max.   :4051.0  
    ##                                                            NA's   :47      
    ##    X3.14.2016       X11.7.2016      X5.16.2017     X11.16.2017   
    ##  Min.   : 136.0   Min.   :  137   Min.   :  305   Min.   :   24  
    ##  1st Qu.: 518.2   1st Qu.: 1008   1st Qu.: 1747   1st Qu.: 1774  
    ##  Median : 986.0   Median : 1870   Median : 3171   Median : 4668  
    ##  Mean   :1516.6   Mean   : 3260   Mean   : 5189   Mean   : 7079  
    ##  3rd Qu.:1687.2   3rd Qu.: 3883   3rd Qu.: 7321   3rd Qu.:10426  
    ##  Max.   :6006.0   Max.   :13062   Max.   :20883   Max.   :28447  
    ##  NA's   :43       NA's   :37      NA's   :35      NA's   :32     
    ##    X5.24.2018      X2.22.2019      X2.21.2020     X12.24.2021   
    ##  Min.   :   86   Min.   :  194   Min.   :  508   Min.   : 1531  
    ##  1st Qu.: 2601   1st Qu.: 2950   1st Qu.: 4331   1st Qu.: 6963  
    ##  Median : 5894   Median : 7576   Median : 9675   Median :14222  
    ##  Mean   : 9715   Mean   :13810   Mean   :19947   Mean   :27793  
    ##  3rd Qu.:12835   3rd Qu.:16507   3rd Qu.:26804   3rd Qu.:38228  
    ##  Max.   :36147   Max.   :50906   Max.   :72510   Max.   :97357  
    ##  NA's   :31      NA's   :29      NA's   :26      NA's   :23     
    ##   X12.13.2023       X9.18.2026       LatestPop     
    ##  Min.   :  2624   Min.   :  1739   Min.   :  1739  
    ##  1st Qu.: 11978   1st Qu.: 19732   1st Qu.: 19732  
    ##  Median : 27700   Median : 36841   Median : 36841  
    ##  Mean   : 51868   Mean   : 64302   Mean   : 64302  
    ##  3rd Qu.: 59703   3rd Qu.: 78644   3rd Qu.: 78644  
    ##  Max.   :211565   Max.   :281756   Max.   :281756  
    ##  NA's   :15

### Cleaning

The NA values in the population counts are on dates before a pet was
released, as it is obvious that one cannot obtain a pet which does not
exist in the game yet. These NAs are set to 0.

In addition, some pets can be obtained in several ways with different
drop rates and rates of rolls. For these pets, the data and calculation
will assume the fastest possible method is used.

``` r
## Data cleaning. In particular, change the NA in time data to 0, implying it hasn't been released yet
osrspetdata[is.na(osrspetdata)] <- 0
osrspetdata$Boostable <- factor(osrspetdata$Boostable, levels = c("Yes", "No"))
osrspetdata$Progression.Category.of.Source.Content <- factor(
  osrspetdata$Progression.Category.of.Source.Content, levels = c("Earlygame", "Midgame", "Lategame", "Endgame"))
osrspetdata$Source.of.Drop <- factor(
  osrspetdata$Source.of.Drop, levels = c("Boss Drop", "Skilling Drop", "Minigame Drop", "Other"))
```

## Distributions

``` r
## Box plot of the expected time to acquire a pet and the total population as of the most recent date
par(mfrow = c(1, 2))
boxplot(osrspetdata$Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method,
        main = "Expected Time to Acquire", ylab = "Hours",ylim = c(0,350), col = rgb(0, 0.7, 0, 0.7))
boxplot(osrspetdata$LatestPop,
        main = paste("Total Pet Population,", latestlabel), ylab = "Population", ylim = c(0, max(300000, osrspetdata$LatestPop)), col = rgb(0, 0.7, 0, 0.7))
```

![](figures/boxplots-1.png)<!-- -->

``` r
par(mfrow = c(1, 1))
```

Expected time to acquire ranges from 1.7 to 307.7 hours, with a median
of 56 hours and a mean of about 70 hours. Population on September 18,
2026 ranges from 1,739 to 281,756, and its median (36,841) is far below
its mean (64,302), so the distribution is strongly right-skewed.

``` r
## Box plot of the expected time to acquire a pet of boostable vs non-boostable pets
boxplot(Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method ~ Boostable, data = osrspetdata,
        main = "Expected Time to Acquire: Boostable vs Non-boostable Pets",
        xlab = "Boostable", ylab = "Expected Time to Acquire (Hours)",
        ylim = c(0,350),
        col = c(rgb(0, 0.7, 0, 1), rgb(1, 0, 0, 0.8)))
```

![](figures/boostable-1.png)<!-- -->

Pets that can be boosted have a median expected time to acquire of 55
hours, compared to 74 hours for pets that can’t be boosted, a
non-trivial increase.

``` r
## Histogram of drop rates
hist(osrspetdata$Drop.Rate.Using.Fastest.Method, breaks = seq(0, 0.03, 0.001), xlim = c(0, 0.03), ylim = c(0, 60), 
     main = "Drop Rate of Pets Using Fastest Method", xlab = "Drop Rate", col = rgb(0, 0.7, 0, 0.7))
```

![](figures/droprate-1.png)<!-- -->

About 79% of pets have a drop rate of 1/1000 or rarer. The rest range
from 0.0012 to 0.023, with a median of 0.004.

``` r
## Table and bar plot of progression category by source of drop
progtable <- table(osrspetdata$Progression.Category.of.Source.Content, osrspetdata$Source.of.Drop)
progtable
```

    ##            
    ##             Boss Drop Skilling Drop Minigame Drop Other
    ##   Earlygame         9            11             2     0
    ##   Midgame          27             1             2     0
    ##   Lategame          8             0             2     2
    ##   Endgame           5             0             2     0

``` r
barcols <- c(rgb(0, 0.7, 0, 0.7), rgb(1, 0.75, 0.05, 0.7), rgb(1, 0.45, 0, 0.8), rgb(0.85, 0, 0, 0.8))
barplot(progtable, beside = TRUE, col = barcols, ylab = "Count", ylim = c(0,30),
        main = "Progression Category by Source of Drop")
legend("topright", levels(osrspetdata$Progression.Category.of.Source.Content), fill = barcols, title = "Progression Category")
```

![](figures/barplot-1.png)<!-- -->

Midgame boss drops are by far the largest group, at over a third of all
pets. Skilling pets are almost entirely Earlygame, while Lategame and
Endgame pets come mostly from bosses and minigames. Bosses and skilling
account for the large majority of unique pets, which matches the game’s
core gameplay loop.

## Population vs. Expected Time to Acquire

``` r
## Scatter plot of Expected Time to Acquire against Pet Population as of the most recent snapshot date, separated by source of drop classification
srccols <- c(rgb(0, 0.8, 1, 0.7), rgb(0, 0.2, 0.8, 0.7), rgb(0.5, 0, 0.8, 0.7), rgb(1, 0, 1, 1))
srclevels <- levels(osrspetdata$Source.of.Drop)
plot(NULL, xlim = c(0, 1.05 * max(osrspetdata$LatestPop)), ylim = c(0, 500),
     main = paste0("Expected Time to Acquire vs Population (", latestlabel, "), by Source of Drop"),
     xlab = paste("Population as of", latestlabel), ylab = "Expected Time to Acquire (Hours)")
grid(col = "gray70")
for (k in seq_along(srclevels)) {
  sel <- osrspetdata$Source.of.Drop == srclevels[k]
  points(osrspetdata$LatestPop[sel],
         osrspetdata$Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method[sel],
         col = srccols[k], pch = 15 + k, cex = 1.3)
}
legend("topright", srclevels, col = srccols, pch = 16:19, title = "Source of Drop")
```

![](figures/scatter-source-1.png)<!-- -->

From this graph, we can see that boss pets usually take less time to
acquire than skilling pets (median 55 vs 77 hours), yet skilling pets
are far more common (median population 132,010 vs 34,402). This is
likely since the barrier to entry (and thus progression level needed) of
Skilling pets is very low, so any player can grind them with minimal
preparation, as well as being tasks that every player needs to do in
order to progress, whereas many bosses are optional. Only 3 boss pets
take more than 150 hours.

``` r
## Scatter plot of Expected Time to Acquire against Pet Population as of the most recent snapshot date, separated by progression category
bcols <- barcols
blevels <- levels(osrspetdata$Progression.Category.of.Source.Content)
plot(NULL, xlim = c(0, 1.05 * max(osrspetdata$LatestPop)), ylim = c(0, 500),
     main = paste0("Expected Time to Acquire vs Population (", latestlabel, "), by Progression Category"),
     xlab = paste("Population as of", latestlabel), ylab = "Expected Time to Acquire (Hours)")
grid(col = "gray70")
for (k in seq_along(blevels)) {
  sel <- osrspetdata$Progression.Category.of.Source.Content == blevels[k]
  points(osrspetdata$LatestPop[sel],
         osrspetdata$Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method[sel],
         col = bcols[k], pch = 15 + k, cex = 1.3)
}
legend("topright", blevels, col = bcols, pch = 15 + seq_along(blevels), title = "Progression Category")
```

![](figures/scatter-progression-1.png)<!-- -->

Earlygame pets have the highest median population (64,358) and Lategame
pets the lowest (15,540). Endgame pets (35,323) are surprisingly close
to Midgame (37,107). One potential explanation is that Endgame content
tends to have slightly higher drop rates, giving Endgame pets the lowest
median expected time (33 hours, compared to 98 for Lategame). Apart from
Endgame, there does appear to be an inverse relationship between
population and progression category by difficulty: the earlier in
progression a pet’s source is (and thus the easier the content is) the
higher population it has.

Population is right-skewed, so we apply a log transform.

## Linear Regression on log(Population)

``` r
model0 <- lm(Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method ~ log(LatestPop),
             data = osrspetdata)
summary(model0)
```

    ## 
    ## Call:
    ## lm(formula = Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method ~ 
    ##     log(LatestPop), data = osrspetdata)
    ## 
    ## Residuals:
    ##    Min     1Q Median     3Q    Max 
    ## -67.05 -39.78 -16.84  23.91 222.32 
    ## 
    ## Coefficients:
    ##                Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept)     137.243     65.487   2.096   0.0398 *
    ## log(LatestPop)   -6.368      6.176  -1.031   0.3061  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 55.87 on 69 degrees of freedom
    ## Multiple R-squared:  0.01517,    Adjusted R-squared:  0.0009011 
    ## F-statistic: 1.063 on 1 and 69 DF,  p-value: 0.3061

``` r
b   <- coef(model0)
rse <- summary(model0)$sigma

plot(NULL, xlim = range(log(osrspetdata$LatestPop)) + c(-0.5, 0.5), ylim = c(0, 500),
     main = "Expected Time to Acquire vs log(Population)",
     xlab = paste("log(Population as of", paste0(latestlabel, ")")), ylab = "Expected Time to Acquire (Hours)")
grid(col = "gray70")
for (k in seq_along(blevels)) {
  sel <- osrspetdata$Progression.Category.of.Source.Content == blevels[k]
  points(log(osrspetdata$LatestPop[sel]),
         osrspetdata$Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method[sel],
         col = bcols[k], pch = 15 + k, cex = 1.3)
}
abline(model0, lwd = 2)
abline(b[1] + rse, b[2], lty = 2)
abline(b[1] - rse, b[2], lty = 2)
legend("topright", c(blevels, "Fit", "Fit +/- residual SE"), col = c(bcols, "black", "black"),
       pch = c(15 + seq_along(blevels), NA, NA), lty = c(rep(NA, length(blevels)), 1, 2),
       lwd = c(rep(NA, length(blevels)), 2, 1))
```

![](figures/regression-1.png)<!-- -->

The fitted line is

$$\text{Expected Time} \approx 137.2 - 6.4 \log(\text{Population}).$$

This is a weak model. The p-value for log(Population) is 0.306 and
$R^2 \approx 0.015$. I keep the slope because it is the only predictor,
and a constant-only model would be even less informative. The residual
standard error is about 55.9 hours, and all but 15 of the 71 pets fall
within one residual standard error of the line (the dashed lines).

## Population Over Time

``` r
## Time series graph of a few specific examples: We now consider some specific pet examples which are either representative of entire categories or are unique and implies something about the game
pets <- c("Jal-nib-rek", "Rocky", "Pet Snakeling", "Pet Smoke Devil")
petpops <- sapply(pets, function(p) as.numeric(osrspetdata[osrspetdata$Pet == p, popcols]))
petdf <- melt(data.frame(date = osrspetdatadates, petpops, check.names = FALSE), id.vars = "date")

ggplot(petdf, aes(x = date, y = value, colour = variable)) +
  geom_line(linewidth = 1) +
  theme_minimal() +
  scale_y_continuous(limits = c(0, max(300000, petdf$value, na.rm = TRUE))) +
  scale_colour_manual(values = c("red", "gray", "blue", "green")) +
  labs(colour = "Pet", title = paste("Selected Individual Pet Populations,", yearrange), x = "Year", y = "Population")
```

![](figures/ts-examples-1.png)<!-- -->

- **Pet Smoke Devil:** A run-of-the-mill Midgame boss pet, close to the
  overall mean throughout. It is representative of most mid and lategame
  boss encounters.
- **Rocky:** One of the most common pets, at over 250,000. It is a fast
  skilling pet with almost no requirements.
- **Jal-nib-rek:** Comes from the Inferno, considered one of the most
  difficult pieces of content the game offers, and stays under 6,000
  despite being in the game for almost a decade.
- **Pet Snakeling:** An interesting datapoint as its population drops
  twice (once between 2020 and 2021, and again between 2023 and 2026),
  which should be impossible as pets are essentially permanent account
  unlocks. Both drops are almost certainly caused by the mass banning of
  bot accounts, as the boss this pet comes from is a very popular boss
  for farming gold due to its gold per hour is disproportionately high
  for being solidly Midgame content, so the barrier to entry is not
  particularly high. Between the bans, the population grows quickly.

``` r
## Time Series of Pet Population by Progression Category
groupmeans <- function(groupvar) {
  sapply(levels(groupvar), function(g) {
    x <- osrspetdata[groupvar == g, popcols]
    x[x == 0] <- NA            # exclude pets not yet released on a given date
    as.numeric(colMeans(x, na.rm = TRUE))
  })
}

progdf <- melt(data.frame(date = osrspetdatadates,
                             groupmeans(osrspetdata$Progression.Category.of.Source.Content)),
                  id.vars = "date")
sourcedf <- melt(data.frame(date = osrspetdatadates, groupmeans(osrspetdata$Source.of.Drop), check.names = FALSE), id.vars = "date")
ymax <- max(150000, progdf$value, sourcedf$value, na.rm = TRUE)

ggplot(progdf, aes(x = date, y = value, colour = variable)) +
  geom_line(linewidth = 1) +
  theme_minimal() +
  scale_y_continuous(limits = c(0, ymax)) +
  scale_colour_manual(values = bcols) +
  labs(colour = "Progression Category", title = paste("Mean Pet Population by Progression Category,", yearrange),
       x = "Year", y = "Mean Population")
```

![](figures/ts-progression-1.png)<!-- -->

As expected, Earlygame pets have the highest mean population at every
snapshot since 2016, and Midgame pets are consistently second.
Surprisingly, Lategame and Endgame are nearly tied, with Endgame
slightly ahead since 2021. This can maybe be explained by the fact that
raids are classified as Endgame and are some of the most popular content
among higher skilled players. The dip in the Earlygame mean at the
latest snapshot is explained by the release of several new Earlygame
pets with small populations which pull the average down.

``` r
## Time Series of Pet Population by Source of Drop
ggplot(sourcedf, aes(x = date, y = value, colour = variable)) +
  geom_line(linewidth = 1) +
  theme_minimal() +
  scale_y_continuous(limits = c(0, ymax)) +
  scale_colour_manual(values = srccols) +
  labs(colour = "Source of Drop", title = paste("Mean Pet Population by Source of Drop,", yearrange),
       x = "Year", y = "Mean Population")
```

![](figures/ts-source-1.png)<!-- -->

Skilling pets have by far the highest mean population at every snapshot
since 2016, mirroring the Earlygame group, as almost all skilling pets
are accessible in the Earlygame. On the other hand, Boss, Minigame and
Other pets are much closer together. The flattening of the Skilling line
at the latest snapshot is again caused by newly released skilling pets
with small populations.

## Logistic Regression: Is Boostability Related to Expected Time?

``` r
osrspetdata$BoostableNum <- as.numeric(osrspetdata$Boostable == "Yes")
mlog1 <- glm(BoostableNum ~ Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method,
             data = osrspetdata, family = binomial())
summary(mlog1)
```

    ## 
    ## Call:
    ## glm(formula = BoostableNum ~ Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method, 
    ##     family = binomial(), data = osrspetdata)
    ## 
    ## Coefficients:
    ##                                                         Estimate Std. Error
    ## (Intercept)                                             0.383056   0.456379
    ## Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method -0.013668   0.006524
    ##                                                        z value Pr(>|z|)  
    ## (Intercept)                                              0.839   0.4013  
    ## Expected.Time.to.Acquire.in.Hours.Using.Fastest.Method  -2.095   0.0362 *
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for binomial family taken to be 1)
    ## 
    ##     Null deviance: 94.317  on 70  degrees of freedom
    ## Residual deviance: 88.372  on 69  degrees of freedom
    ## AIC: 92.372
    ## 
    ## Number of Fisher Scoring iterations: 4

The p-value for expected time is 0.036. Each additional hour of expected
time multiplies the odds of a pet being boostable by about
$e^{-0.0137} \approx 0.986$, roughly a 1.4% decrease, which matches the
box plot above: boostable pets tend to be quicker to obtain.

## Conclusions and Limitations

**Conclusion:**

From the exploratory data analysis I have just conducted, I believe the
following conclusions have some merit to them:

- Skilling pets are the most common and grow fastest, even though they
  are not the quickest to acquire. This suggests that most of the player
  base trains skills whereas fighting bosses and partaking in minigames
  are less popular activities.

- Later progression categories generally have lower populations, but the
  relationship is not strictly ordered: Endgame pets have a median
  population close to Midgame pets, and a mean close to Lategame pets,
  likely because of the popularity of raids among the player
  demographic.

- Expected time to acquire alone is a poor predictor of population.

**Limitations:**

A few limitations this study has had which should be addressed in future
works on this topic include the following:

- There are only 11 population snapshots, so the time series are coarse.
  Unfortunately, unless the game developers Jagex release this more
  often, this is as fine as we can get.

- Progression Category and Source of Drop are two categorical variables
  that I assigned myself, so are biased and not necessarily
  representative of the entire community. For example, I have opted to
  classify wave based content (Tzrek-jad, Jal-nib-rek, and Smol Heredit
  from Fight Caves, Inferno, and Colosseum respectively) as minigames
  and raids (Olmlet, Lil’zik, and Tumeken’s Guardian from Chambers of
  Xeric, Theatre of Blood, and Tombs of Amascut resp.) as bosses, which
  some community members will certainly disagree with. My reasoning for
  not including them in their own category or in the other category is
  that I think they are too similar to their current classification to
  be reasonably put into the other category, and that if each had their
  own category there would be too many categories to analyze.

- Progression level is just in general very vague and poorly defined.
  There is a lot of overlap between different stages of progression, and
  there is no set standard, so what one player can call earlygame
  content, another might think of it as midgame content.

- Source for rolls per hour is a statistic discovered by the community
  and assumes maximum efficiency. These statistics are meant for
  dedicated so-called “pet hunters”, so is not very representative of
  the wider player base. A potential change in a future analysis on this
  topic can instead focus on the most common methods instead of the most
  efficient methods of acquiring specific pets.
