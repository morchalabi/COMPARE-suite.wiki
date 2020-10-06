# COMPARE
###### Made by GitHub Wiki
<p>&nbsp;</p>

An ultra-fast and precise software suite (pipeline) to analyze massive multiparametric flow cytometry data such as high-throughput screening (HTS), high-throughput flow cytometry (HTFC) and high-content microscopy screening (HCS/HCA). It can also be applied to mass cytometry and flow cytometry datasets to cluster samples with any number of markers.

Contents |
------------ |
|[1 Introduction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide/_edit#introduction) |
|[2 Modules<br/>&nbsp;&nbsp;&nbsp; 2.1 Overview<br/>&nbsp;&nbsp;&nbsp; 2.2 Spillover compensation<br/>&nbsp;&nbsp;&nbsp; 2.3 Signal drift correction<br/>&nbsp;&nbsp;&nbsp; 2.4 Cell viability correction<br/>&nbsp;&nbsp;&nbsp; 2.5 Similarity matrix generator<br/>&nbsp;&nbsp;&nbsp; 2.6 Similarity matrix heatmap<br/>&nbsp;&nbsp;&nbsp; 2.7 Negative control outlier detection<br/>&nbsp;&nbsp;&nbsp; 2.8 Clustering](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide/_edit#modules) |
|[3 Installation](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide/_edit#installation) |
|[4 References](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide/_edit#references) |
|[5 External links](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide/_edit#External-links) |
|2 Modules<ul><li>[Overview](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#overview)</li><li>[Spillover compensation](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#spillover-compensation)</li><li>[Signal drift correction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#signal-drift-correction)</li><li>[Cell viability correction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#Cell-viability-correction)</li><li>[Similarity matrix generator](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#similarity-matrix-generator)</li><li>[Negative control outlier detection](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#negative-control-outlier-detection)</li><li>[Similarity matrix heatmap](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#similarity-matrix-heatmap)</li><li>[Clustering](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#clustering)</li></ul> |

## Introduction
Hi

## Modules
Hi
### Overview
Hi
### Spillover compensation
Hi
### Signal drift correction
Signal and cell viability drifts are two main sources of bias within and across plates. Depending on the order and the protocol by which wells are aspirated by the plate reader, time may become a major concern so that some wells may have lower or higher MFIs than expected. To correct for this bias, we employed a two-step correction: intra-plate correction and inter-plate correction. For a given plate, we first fit a linear regression model and then vertically translate points (MFIs) with respect to the learned line as it rotates to slope zero. After correcting for intra-plate signal drift, inter-plate signal drift is corrected by aligning medians of the plates, that is, translating to a common baseline.

h<sub>&theta;</sub>(x) = &theta;<sub>o</sub> x + &theta;<sub>1</sub>x

To correct signal drift, we employed a two-step correction: intra-plate correction and inter-plate correction. For a given plate, we first fit a linear regression model and then vertically translate points (MFIs) with respect to the leaned line as it rotates to slope zero. This is because the relative distance between the points must be retained as much as possible, and no point must be translated to  quadrant after correction. In this way, a point at  is translated to  after intra-plate correction. The coefficient  is called correction coefficient and derives from the ratio of y-coordinates of any point on the regression line before and after translation:  where y* is translated y, m is the slope and b is the intercept of the line. This ratio holds true for all other points in the xy-plane.
After correcting for intra-plate signal drift, inter-plate signal drift is corrected by aligning MFI medians of the plates, that is, translating to a common baseline. Let’s say b* is the baseline, and b is the median of corrected MFIs in a plate, then the inter-plate correction coefficient is given by  , and a point at  is translated to . The same approach is employed for correcting cell viability bias (Supplementary Figure 1).
### Cell viability correction
The same approach as in signal drift correction is employed for correcting cell viability drift.
### Similarity matrix generator
Hi
### Similarity matrix heatmap
Hi
### Negative control outlier detection
Hi
### Clustering
Hi
## Installation
Hi
## References
Hi
## EXternal links
