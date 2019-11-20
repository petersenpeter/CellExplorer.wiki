![Cell Explorer](https://buzsakilab.com/wp/wp-content/uploads/2019/11/Cell-Explorer-example.png)

The Cell Explorer is a Matlab GUI and a standardized pipeline for exploring and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

### Wiki sections overview
Please use the right hand menu to navigate the documentation for the Cell Explorer.

### Installation
Download the repository and add it to your Matlab setpath. There is an example dataset included in the subfolder exampleData, which allows you to explore the interface and its capabilities. The pipeline uses CCGHeart.c. to calculate the CCGs. Compiled versions are included for Windows and Mac, but if you are using Linux you likely have to compile the script. In Matlab, go to Cell-Explorer/calc_CellMetrics/CCG/ and run this line:

mex -O CCGHeart.c

### Dependencies for the pipeline
The Cell Explorer GUI and pipeline have no outside dependencies (four required toolboxes are included in the repository in the folder toolboxes).

**Toolbox dependencies (all included)**
* [Curvefit Matlab toolbox](https://www.mathworks.com/help/curvefit/index.html?s_cid=doc_ftr) (ACG fit in pipeline)
* [JSONLab Matlab toolbox](https://www.mathworks.com/matlabcentral/fileexchange/33381-jsonlab-a-toolbox-to-encode-decode-json-files) (db tools)
* [UMAP Matlab toolbox](https://www.mathworks.com/matlabcentral/fileexchange/71902-uniform-manifold-approximation-and-projection-umap) (Cell Explorer for clustering)
* [IoSR Matlab toolbox](https://github.com/IoSR-Surrey/MatlabToolbox) (lfp filtering in pipeline)

### Try the Cell Explorer with example data
There is an example dataset included in the repository. Load the mat-file ['cell_metrics_batch.mat'](https://github.com/petersenpeter/Cell-Explorer/tree/master/exampleData) into Matlab and type:

`CellExplorer('metrics',cell_metrics).`

### Tutorial for running the pipeline on your data
There is a [tutorial script: CellExplorer_Tutorial.m](https://github.com/petersenpeter/Cell-Explorer/blob/master/CellExplorer_Tutorial.m) included for running the pipeline on your data.

### How to cite
Please use below DOI for citing the Cell Explorer in your research and publications:

The Cell Explorer: a graphical user interface and a standardized pipeline for exploring and classifying single cells. By Peter C. Petersen and György Buzsáki. 2019.

<a href="https://zenodo.org/badge/latestdoi/152647739"><img src="https://zenodo.org/badge/152647739.svg" alt="DOI"></a>

