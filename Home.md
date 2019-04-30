![Cell Explorer](https://buzsakilab.com/wp/wp-content/uploads/2018/12/CellInspectorScreenshot3.png)

The Cell Explorer is a Matlab GUI and a standardized pipeline for inspecting and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

## Wiki sections
* [Wiki home](https://github.com/petersenpeter/Cell-Explorer/wiki)
  * [Installation](https://github.com/petersenpeter/Cell-Explorer/wiki#installation)
  * [Introduction](https://github.com/petersenpeter/Cell-Explorer/wiki#introduction)
* Cell metrics pipeline
  * [Running the pipeline](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline)
  * [Data formats](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#data-formats)
  * [Standard cell metrics](https://github.com/petersenpeter/Cell-Explorer/wiki/Cell-metrics)
  * [Adding your own metrics](https://github.com/petersenpeter/Cell-Explorer/wiki/Adding-your-own-metrics)
* GUI
  * [Interface panels](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels)
  * [Preferences](https://github.com/petersenpeter/Cell-Explorer/wiki/Preferences)
  * [Keyboard shortcuts](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts)
  * [Loading and visualizing spike and event data](https://github.com/petersenpeter/Cell-Explorer/wiki/Spike-and-event-data)
* [Using the Buzsaki lab database](https://github.com/petersenpeter/Cell-Explorer/wiki/Using-the-buzsaki-lab-database)

## Installation
Download the repository and add it to your Matlab setpath. There is a batch dataset included in the subfolder TestData. It allows you to explore the interface and its capabilities. 

## Running the Cell Explorer
To run the data ('cell_metrics_batch.mat'), load the mat-file into Matlab and type:

`CellExplorer('metrics',cell_metrics).`

## Introduction
The GUI has 4-9 plots, where the top row is dedicated to population level displays and below are customizable plots for the selected cell. Further there is a table with metrics for the selected cell and [interface panels](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels) on both sides. The left side is focused on the custom population-level plot and the right side has the remaining elements for navigation, classification and customization of the interface. There are a number of [keyboard shortcuts](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts) allowing for easier navigation and interaction with your data. In the Cell Explorer, the list of keyboard shortcuts can be viewed by pressing 'H'.

**Metrics table**

The table contains all numeric values for the selected cell and is updated as you navigate the interface. 

**Message log**

At the bottom of the interface, there is a message log showing details about the actions performed. Further information is available in the Matlab terminal when necessary. 

**Autosave**

The Cell Explorer automatically saves your manual curation every 6 classification action (actions include changes to cell-type, deep-superficial assignment and brain region). You can turn this feature off or adjust the autosave-interval in preferences. The autosave only saves your progress to the workspace and you have to save your changes to the original cell_metrics file through the Cell Explorer interface.

**Database capabilities**

The Cell Explorer is capable of loading datasets from and writing to the Buzsaki lab database. Please setup your credentials as [described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Using-the-buzsaki-lab-database)
