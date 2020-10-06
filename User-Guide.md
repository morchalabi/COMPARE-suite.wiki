# COMPARE
###### Made by GitHub Wiki
<p>&nbsp;</p>

An ultra-fast and precise software suite (pipeline) to analyze massive multiparametric flow cytometry data such as high-throughput screening (HTS), high-throughput flow cytometry (HTFC) and high-content microscopy screening (HCS/HCA). It can also be applied to mass cytometry and flow cytometry datasets to cluster samples with any number of markers.

Contents |
------------ |
|[1 Introduction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#introduction) |
|[2 Modules](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#modules)<ul><li>[Overview](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#overview)</li><li>[Spillover compensation](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#spillover-compensation)</li><li>[Signal drift correction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#signal-drift-correction)</li><li>[Cell viability correction](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#Cell-viability-correction)</li><li>[Similarity matrix generator](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#similarity-matrix-generator)</li><li>[Negative control outlier detection](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#negative-control-outlier-detection)</li><li>[Similarity matrix heatmap](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#similarity-matrix-heatmap)</li><li>[Clustering](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#clustering)</li></ul> |
|[3 Installation](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#installation) |
|[3 Current research](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#current-research) |
|[4 References](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#references) |
|[5 External links](https://github.com/morchalabi/COMAPRE-suite/wiki/User-Guide#External-links) |


## Introduction
Hi

## Modules
Hi
### Overview
Hi
### Spillover compensation
Hi

### Signal drift correction
Microplate heatmaps of MFIs come in handy in QC to reveal possible issues such as signal drift occurring during screening. However, as a typical heatmap has an equally spaced color palette, small but significant differences between wells are obscured and probably not visible. Therefore, we normalized the color palette by the distribution of MFIs. Also, before clustering, we removed outliers in negative controls that were different from others in terms of similarity values measured by COMPARE.

Signal and cell viability drifts are two main sources of bias within and across plates. Depending on the order and the protocol by which wells are aspirated by the plate reader, time may become a major concern so that some wells may have lower or higher MFIs than expected. To correct for this bias, we employed a two-step correction: intra-plate correction and inter-plate correction. For a given plate, we first fit a linear regression model and then vertically translate points (MFIs) with respect to the learned line as it rotates to slope zero. After correcting for intra-plate signal drift, inter-plate signal drift is corrected by aligning medians of the plates, that is, translating to a common baseline.

### Cell viability correction
The same approach as in signal drift correction is employed for correcting cell viability drift.

### Similarity matrix generator
To measure similarity between two datasets, COMPARE divides each dimension into n subsets for each dataset individually. Therefore, a dataset with d dimensions (markers) will be gridded into at most nd spatial units called hypercubes. COMPARE grids only part of the space encompassing data points, avoiding empty regions. It then measures the ratio of data points for either dataset within each of the corresponding hypercubes. The difference between the two ratios is indicative of similarity within that relative spatial position represented by the hypercube. Similarity in exclusive hypercubes is considered 0. Averaging these differences across all hypercubes shows the amount of similarity between the two datasets.

To generate a similarity matrix of multiple input samples, COMPARE runs in parallel. The similarity matrix could then be used for identifying clusters of samples such as drugs with similar dose responses. Since COMPARE forms hypercubes for two samples separately, two technical replicates suffering from batch effect or signal drift will still have 100% similarity. This makes COMPARE be able to measure the similarity even without using batch or signal drift correction.

### Similarity matrix heatmap
hi

### Negative control outlier detection
Hi

### Clustering
To cluster samples we developed a graphical clustering algorithm in which initially all nodes (samples) are connected forming a weighted complete graph wherein edges represent similarity between nodes. This graph is then pruned to remove potential false positive edges for a given cutoff inferred from negative controls. The optimal cutoff turns out to be the minimum weight in the maximum spanning tree of negative control nodes. After pruning, some samples could be connected to negative controls (biologically inactive agents) and some could be disconnected from them (active agents). After constructing this graph, clustering is tantamount to finding maximal cliques among potent agents. In addition to maximal cliques, it also reports disconnected components known as communities (a clique is actually part of a community).

## Installation
Hi
## References
Hi
## EXternal links
