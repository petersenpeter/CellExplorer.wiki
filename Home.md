![Cell Explorer](https://buzsakilab.com/wp/wp-content/uploads/2019/07/Cell-Explorer.png)

The Cell Explorer is a Matlab GUI and a standardized pipeline for exploring and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

### Wiki sections overview
Please use the right hand menu to navigate the documentation for the Cell Explorer.

### Installation
Download the repository and add it to your Matlab setpath. There is an example dataset included in the subfolder exampleData, which allows you to explore the interface and its capabilities. Please visit [this page](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline) for further details on installation.

### Try the Cell Explorer with example data
There is an example dataset included in the repository. Load the mat-file ['cell_metrics_batch.mat'](https://github.com/petersenpeter/Cell-Explorer/tree/master/exampleData) into Matlab and type:

`CellExplorer('metrics',cell_metrics).`

### Tutorial for running the pipeline on your data
There is a [tutorial script: CellExplorer_Tutorial.m](https://github.com/petersenpeter/Cell-Explorer/blob/master/CellExplorer_Tutorial.m) included for running the pipeline on your data. Briefly, it consists of three lines of code. In Matlab, go to a session that has a .dat, .xml, and spike sorted data, and type:

`session = sessionTemplate('showGUI',true); % Generates required metadata and shows a GUI for further manual entry` 

`cell_metrics = calc_CellMetrics('session', session); % Runs the pipeline` 

`cell_metrics = CellExplorer('metrics',cell_metrics); % Opens the session in the Cell Explorer` 

### How to cite
Please use below DOI for citing the Cell Explorer in your research and publications:

The Cell Explorer: a graphical user interface and a standardized pipeline for exploring and classifying single cells. By Peter C. Petersen and György Buzsáki. 2019.

<a href="https://zenodo.org/badge/latestdoi/152647739"><img src="https://zenodo.org/badge/152647739.svg" alt="DOI"></a>

