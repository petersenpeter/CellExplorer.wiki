![Cell Explorer](https://buzsakilab.com/wp/wp-content/uploads/2019/07/Cell-Explorer.png)

The Cell Explorer is a Matlab GUI and a standardized pipeline for inspecting and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

## Wiki sections
* Wiki home
  * [Installation](https://github.com/petersenpeter/Cell-Explorer/wiki#installation)
  * [Running the Cell Explorer](https://github.com/petersenpeter/Cell-Explorer/wiki#running-the-cell-explorer)
  * [Introduction](https://github.com/petersenpeter/Cell-Explorer/wiki#introduction)
* Cell metrics pipeline
  * [Running the pipeline](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline)
  * [Data structure and format](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#data-structure-and-format)
  * [Standard cell metrics](https://github.com/petersenpeter/Cell-Explorer/wiki/Cell-metrics)
  * [Adding your own metrics](https://github.com/petersenpeter/Cell-Explorer/wiki/Adding-your-own-metrics)
* GUI
  * [Interface panels](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels)
  * [Preferences](https://github.com/petersenpeter/Cell-Explorer/wiki/Preferences)
  * [Keyboard shortcuts](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts)
  * [Loading and visualizing spike and event data](https://github.com/petersenpeter/Cell-Explorer/wiki/Spike-and-event-data)
* Buzsaki lab database
  * [Using the database](https://github.com/petersenpeter/Cell-Explorer/wiki/Using-the-buzsaki-lab-database)

## Installation
Download the repository and add it to your Matlab setpath. There is an example dataset included in the subfolder exampleData, which allows you to explore the interface and its capabilities. The pipeline has two toolboxes as dependencies. Please visit [this page](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline) for further details on installation.

## Running the Cell Explorer
To run the example data, load the mat-file 'cell_metrics_batch.mat' into Matlab and type:

`CellExplorer('metrics',cell_metrics).`

## Introduction
The GUI has 4-9 plots, where the top row is dedicated to population level displays and below are customizable plots for individual cells. Further there is a table with metrics for the selected cell and [interface panels](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels) on both sides. The left side is focused on the custom population-level plot and the right side has the remaining elements for navigation, classification and customization of the interface. There are a number of [keyboard shortcuts](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts) allowing for easier navigation and interaction with your data. In the Cell Explorer, the list of keyboard shortcuts can be viewed by pressing 'H'. Further there is an extensible top menu with options.

**Metrics table**

The table contains all numeric values for the selected cell and is updated as you navigate the interface. 

**Message log**

At the bottom of the interface, there is a message log showing details about the actions performed.

**Autosave**

The Cell Explorer automatically saves your manual curation every 6 classification action (actions include changes to cell-type, deep-superficial assignment and brain region). You can turn this feature off or adjust the autosave-interval in preferences. The autosave only saves your progress to the workspace and you have to save your changes to the original cell_metrics file through the Cell Explorer interface.

**Database capabilities**

The Cell Explorer is capable of loading datasets from and writing to the Buzsaki lab database. Please setup your credentials and local paths as [described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Using-the-buzsaki-lab-database)

### How to cite
Please use below DOI for citing the Cell Explorer in your research and publications:

The Cell Explorer: a Matlab GUI and a standardized pipeline for inspecting and classifying single cells. By Peter C. Petersen and György Buzsáki. 2019.

<a href="https://zenodo.org/badge/latestdoi/152647739"><img src="https://zenodo.org/badge/152647739.svg" alt="DOI"></a>

