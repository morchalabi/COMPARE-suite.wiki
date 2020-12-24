# COMPARE-suite
###### Made by GitHub Wiki
<p>&nbsp;</p>

An ultra-fast software suite (pipeline) to analyze small to large scale multiparametric screening. The suite consists of modules for experiment quality control, bias correction, similarity measurement, clustering and visualization. Equipped with multithreading for parallel computing, COMPARE-suite can process hundreds of samples with numerous markers containing millions of events/cells in a few hours rather than days. It can run through a graphical user interface (GUI) on desktop machines or command-line interface (CLI) on computer clusters. It can read in both text and binary tabular data such as mass cytometry and flow cytometry data.


Contents |
------------ |
|[1 Introduction](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#introduction)</ol>|
|[2 Acquisition and installation](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#acquisition-and-installation)|
|[3 Modules](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#modules)<ol><li>[Import](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#import)</li><li>[Spillover compensation](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#spillover-compensation)</li><li>[Signal drift correction](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#signal-drift-correction)</li><li>[Cell viability correction](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#Cell-viability-correction)</li><li>[Similarity matrix generator](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#similarity-matrix-generator)</li><li>[Similarity matrix heatmap](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#similarity-matrix-heatmap)</li><li>[Negative control outlier detection](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#negative-control-outlier-detection)</li><li>[Clustering](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#clustering)</li><li>[GUI](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#gui)</li></ol>|
|[4 Current research](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#current-research)|
|[5 Troubleshooting](https://github.com/morchalabi/COMPARE-suite/wiki/User-Guide#troubleshooting)|

## Introduction
Methodologies such as high content microscopy and HT flow cytometry have become more available. However, automated tools for analyzing the volume of data produced have not been readily available. Effective analysis of such datasets becomes the bottleneck and a limiting factor in generating unbiased interpretations of the results. Several existing methods could be adopted for fulfilling this goal, but since most of those methods are primarily designed for clustering cells within individual samples instead of clustering samples themselves, they suffer from several drawbacks. We introduce COMPARE for ultra-fast analysis of massive multidimensional screening data. Applying a mass-aware gridding algorithm using hypercubes, COMPARE performs automatic and effective similarity comparisons for hundreds of wells (samples) and provides information about the treatment effect. In addition, COMPARE is equipped with a number of modules to remove intra- as well as inter-plate sources of bias from screening data.

<img src="https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/pipeline.png" width="1000" height="675">
<p>&nbsp;</p>

The online tutorial covers the same information as the manuals in addition to the different types of read-outs such as plots, tables, etc.

[![Tutorial](https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/thumbnail.png)](https://www.youtube.com/embed/Z_6LhY0r9-I "Tutorial")

## Acquisition and installation
To acquire the latest release of COMPARE-suite, download the zip file from [Releases](https://github.com/morchalabi/COMPARE-suite/releases/). COMPARE-suite is purely written in R and therefore doesn't need installation. However, it relies on some R packages that must be already installed on your machine. First, install the **latest** release of [R](https://cloud.r-project.org/). Then, get the **latest** version of [Bioconductor](https://www.bioconductor.org/install/) by **starting R** and entering the commands:

    if (!requireNamespace("BiocManager", quietly = TRUE))
        install.packages("BiocManager")
    BiocManager::install(version = "3.12")

At the time of writing, the latest versions of R and bioconductor were 4.0.2 and 3.11 respectively. To find out the latest versions of R and Bioconductor already installed on your machine, type in the commands:

    R.Version
    BiocManager::version()

If you already have latest versions of R and Bioconductor, it is recommended to update old packages. Type in the commands, and follow the questions possibly asked. You may skip over troublesome packages as they would not interfere with COMPARE-suite's functionality. You may need to contact your system administrator if it crashes all the time.

    update.packages(ask = FALSE)
    BiocManager::install(ask = FALSE)

Having successfully installed R and Bioconductor, you may now proceed with installing packages COMPARE-suite relies on. As these are basically prevalent packages, there should be no issue installing them. You may open the **INSTALL.R** script in **src** to check out the packages or even install them individually. Like before, make sure to follow questions possibly asked. Type in the command in **terminal**:

    $ Rscript INSTALL.R

## Modules
COMPARE is comprised of several modules for experiment quality control (QC), bias correction, similarity measurement, clustering, and visualization. As an example, figure below shows steps in the downstream analysis of a high-throughput flow cytometry screening of mouse AML cells treated with hundreds of antineoplastic agents. During quality control, sources of bias and errors in high-throughput flow cytometry data such as, autofluorescence, carryover effect, drift in the marker fluorescence intensity signal (signal drift) and drift in the number of live cells (cell viability drift) are identified. A user at this point can decide to discard samples or even entire microtiter plates associated with wells affected by, for example, autofluorescence and carryover effect. In the bias correction module, the identified signal cell viability drifts are corrected using regression analysis.

Based on the similarity, COMPARE performs clustering using a weighted graph algorithm. Initially, all nodes (samples) are connected forming a complete weighted graph wherein weights represent similarity values measured. The graph is then pruned to remove potential false positive edges using a similarity threshold inferred automatically from negative controls. After constructing a linked graph, clustering is tantamount to finding maximal cliques (complete subgraphs that cannot be extended) each containing the treatments with similar responses. 

COMPARE carries out the analysis using parallel computing. Modules can also run independently from each other so that the similarity and clustering modules of COMPARE may be applied autonomously to any tabular datasets such as flow and mass cytometry data.

COMPARE-suite is a self-organizing tool meaning it is organized into several folders including **src** which contains the module scripts, **data** which contains data files and **out** which will contain read-outs. The data needed to follow this tutorial can be downloaded from FLOWRepository with the repository ID [FR-FCM-Z357](https://flowrepository.org/id/FR-FCM-Z357). The data set contains sample files of an acute myeloid leukemia (AML) mouse model analyzed by high-throughput flow cytometry. The files are in [Flow Cytometry Standard](https://en.wikipedia.org/wiki/Flow_Cytometry_Standard) (FCS) format. The investigator should replace these data files with their screening data files.

### Import
This is a preliminary step of the pipeline allowing the investigator to take an overview of the screening data files. Using this module, one can set the minimum number of live cells for a data file (a sample file). Files with fewer cells or other issues, if any, are removed from **data** folder and placed into **REMOVED** folder as noise for further consideration. To start this step, first unzip the downloaded data and move all files (not the folder) to **data** subdirectory. Then, redirect current directory to the **src** subdirectory and make sure `Rscript` command is available in the terminal window:

    $ pwd
    /Users/bnk107/Documents/workspace/GitHub/COMPARE-suite/src
    $ Rscript --version
    R scripting front-end version 4.0.2 (2020-06-22)

The `pwd` command prints the current directory which is already **src** here. For Windows users, `cd` is equivalent to `pwd` on [POSIX systems](https://en.wikipedia.org/wiki/POSIX) (macOS, Linux, etc.). Typing the command of each step with no option, if any, should print out its usage. Here for the AML mouse data, we set the minimum number of live cells to 1000. Several fcs files should be moved to **REMOVED**.

    $ Rscript run_1_import.R 

    Minimum number of events/cells to process a fcs file was not passed in. Usage:
    Rscript run_1_import.R \
    --min-events 1000 \
    -inURL ../data

    $ Rscript run_1_import.R --min-events 1000 -inURL ../data

![import](https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/import.gif)

The rest of the steps are run using the remaining fcs files.

### Spillover compensation
If samples have been analyzed by a flow cytometer (a microplate-reader technology), due to technological limitations, spectra of different color lasers may overlap. This causes color-signal [spillovers](https://en.wikipedia.org/wiki/Compensation_(cytometry)#:~:text=fluorescein%20and%20rhodamine.-,Spillover,This%20is%20called%20a%20spillover.) into unrelated channels each measuring one specific color. In case the FCS files have not been compensated yet, providing the spillover matrix is embedded in them (FCS version 3+), this preliminary step applies the matrix to the channels. If you are sure that the FCS files **only** contain compensated channels, you may skip over this step, otherwise they **must** be compensated before moving forward.

    $ Rscript run_2_spillover_compensation.R

Please note that the spillover matrix is computed by the plate reader and written to the FCS file. A FCS file normally contains only original uncompensated channel values unless the investigator has already applied the matrix to the channels and saved only the compensated values in the file. You might be tricked into thinking that your FCS files already contain compensated values when you open them in FCS file parsers such as [FlowJo](https://www.flowjo.com/solutions/flowjo) or [FCS Express](https://denovosoftware.com/academic-research/) which automatically apply the matrix before showing values. Therefore, for downstream analyses of FCS files like those carried out by by COMPARE-suite, this process must be done by the investigator using this module. Please also note that this module will **modify** FCS files by replacing the spillover matrix with the [identity matrix](https://en.wikipedia.org/wiki/Identity_matrix) and adding "compensated" postfix to the **$FIL** keyboard. Therefore, it is a good idea to keep a backup of your screening data.

### Signal drift correction
Microplate heatmaps of median fluorescence intensities (MFIs) come in handy in QC to reveal possible issues such as signal drift occurring during screening. However, as a typical heatmap has an equally spaced color palette, small but significant differences between wells are obscured and probably not visible. Therefore, we normalized the color palette by the distribution of MFIs. Also, before clustering, we removed outliers in negative controls that were different from others in terms of similarity values measured by COMPARE-suite.

Signal and cell viability drifts are two main sources of bias within and across plates. Depending on the order and the protocol by which wells are aspirated by the plate reader, time may become a major concern so that some wells may have lower or higher MFIs than expected. To correct for this bias, we employed a two-step correction: intra-plate correction and inter-plate correction. For a given plate, we first fit a linear regression model and then vertically translate points (MFIs) with respect to the learned line as it rotates to slope zero. After correcting for intra-plate signal drift, inter-plate signal drift is corrected by aligning medians of the plates, that is, translating to a common baseline.

<we removed all wells in plate 3 and columns 8-9 in plate 1 ending up with 465 wells in total>

To invoke this module, type in the following command in which `-chnl` takes list of **channels** (**not** markers like CD16), `-correct` means whether or not to correct for this bias, and `--fit-plot` and `--heat-plot` plot regression plots and heatmaps respectively.

    $ Rscript run_3_signal_drift_correction.R -chnl 'BL5-H,RL1-H,VL6-H' -correct TRUE --fit-plot TRUE --heat-plot TRUE

To see what your screening plates look like, first run the command by setting `-correct` to FALSE. Please note that like the previous module, this one also alters the FCS files (if -correct TRUE) and adds "corrected" postfix to $FIL. Matrices used to generate the plots are also output for custom plotting purposes.

<img src="https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/bias_correction.png" width="1000" height="701">

### Cell viability correction
The same approach as in signal drift correction is employed for correcting cell viability drift.

    $ Rscript run_4_viability_correction.R -correct TRUE --fit-plot TRUE --heat-plot TRUE

### Similarity matrix generator
To measure similarity between two datasets, COMPARE divides each dimension into n subsets for each dataset individually. Therefore, a dataset with d dimensions (markers) will be gridded into at most n<sup>d</sup> spatial units called hypercubes. COMPARE grids only part of the space encompassing data points, avoiding empty regions. It then measures the ratio of data points for either dataset within each of the corresponding hypercubes. The difference between the two ratios is indicative of similarity within that relative spatial position represented by the hypercube. Similarity in exclusive hypercubes is considered 0. Averaging these differences across all hypercubes shows the amount of similarity between the two datasets.

To generate a similarity matrix of multiple input samples, COMPARE runs in parallel. The similarity matrix could then be used for identifying clusters of samples such as drugs with similar dose responses. Since COMPARE forms hypercubes for two samples separately, two technical replicates suffering from batch effect or signal drift will still have 100% similarity. This makes COMPARE be able to measure the similarity even without using batch or signal drift correction.

<img src="https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/compare_algo.png" width="1000" height="860">

At the top level, all the cells (table rows) are in the region number (RN) 0. First iteration divides the first dimension formed by CD1 marker into 3 (= n) subsets. Assuming left-first numbering rule, the RN column is dynamically updated (blue column) for each subset using some information such as current RN (grey column), current dimension and possible number of families and siblings behind. For instance, child node 12 has parent node 3, could have 2 siblings (node 6, node 9) and 2 families (parent 1, parent 2) behind, although children 11 and 9 were never born as shown by X. The final leaf numbers are the hypercubes (HCs). The corresponding grid on the biplot demonstrates that two regions devoid of data points have not been assigned any hypercube. The tree graph is just for better visualization and is not part of the implementation.

    $ Rscript run_5_similarity_matrix_generator.R -chnl 'BL5-H,RL1-H,VL6-H' -n 3 -cpu 3

### Similarity matrix heatmap

    $ Rscript run_6_similarity_matrix_heatmap.R

### Negative control outlier detection

    $ Rscript run_7_negative_control_outlier_detector.R

### Clustering
To cluster samples we developed a graphical clustering algorithm in which initially all nodes (samples) are connected forming a weighted complete graph wherein edges represent similarity between nodes. This graph is then pruned to remove potential false positive edges for a given cutoff inferred from negative controls. The optimal cutoff turns out to be the minimum weight in the maximum spanning tree of negative control nodes. After pruning, some samples could be connected to negative controls (biologically inactive agents) and some could be disconnected from them (active agents). After constructing this graph, clustering is tantamount to finding maximal cliques among potent agents. In addition to maximal cliques, it also reports disconnected components known as communities (a clique is actually part of a community).

    $ Rscript run_8_clustering.R -chnl 'BL5-H,RL1-H,VL6-H' -nn 5

### GUI

The modules explained above have been integrated into the COMPARE-suite's GUI. Check boxes related to steps you would like to run and set options accordingly. When you hover the cursor over the items, the descriptions of them appear. To start the GUI, type in the command:

    $ Rscript COMPARE-suite.R

Since the GUI is a web application, you should copy-paste the IP:PORT address to which the web server is listening into a web browser like Firefox as shown below:

![GUI_start](https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/GUI.gif)

Every time you run a web application, the web server may assign it a different port. Note **127.0.0.1:6708** in the address bar of the Firefox browser. If it does not start, it could be due to the firewall blocking the port used by the GUI. Contact your system administrator for assistance.

<img src="https://github.com/morchalabi/COMPARE-suite/blob/dev/doc/GUI.png" width="600" height="485.25">
<p>&nbsp;</p>

The GUI can be run in [Rstudio](https://rstudio.com/products/rstudio/download/) as well which uses its own integrated web browser automatically.

## Current research
Benchmarking tests show COMPARE can circumvent batch effect and perform a similarity analysis of 21 mass cytometry samples 20 times faster than adapted approaches. Applying COMPARE to high throughput flow cytometry, we effectively identified both striking and subtle phenotypic drug responses in a genetically engineered mouse model of acute myeloid leukemia (AML) and an AML patient sample, as well as, identifying the drugs that cause the selective effects ultimately paving the way for exploring novel targeted ways to treat AML. Further applying COMPARE to retrospective clinical flow cytometry data from AML and myelodysplastic syndrome (MDS) patients, COMPARE was able to group the patients based on disease and clinical severity even with batch effects in the raw data.

## Troubleshooting
Depending on the configuration of your OS, particularly Linux distributions, you may encounter problems when installing R packages. For example, if you have difficulties installing **inlmisc** R package, consider installing **gdal** and **geos** first. On CentOS Linux distribution, you may type in the following commands:

    $ sudo yum install gdal.x86_64 gdal-devel.x86_64 gdal-libs.x86_64 
    $ sudo yum install proj.x86_64 proj-devel.x86_64 
    $ sudo yum install proj-epsg.x86_64 proj-nad.x86_64
    $ sudo yum install geos geos-devel

Please always Google these libraries to make sure you are installing the latest packages.