![Cell inspector](https://buzsakilab.com/wp/wp-content/uploads/2018/12/CellInspectorScreenshot3.png)

The Cell-Inspector is a Matlab GUI for inspecting and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

Wiki sections: 
* [Installation and introduction](https://github.com/petersenpeter/Cell-Inspector/wiki#installation) (sections below)
* [Definition of the standard cell metrics](https://github.com/petersenpeter/Cell-Inspector/wiki/Cell-metrics)
* [Adding your own metrics](https://github.com/petersenpeter/Cell-Inspector/wiki/Adding-your-own-metrics)
* [Interface panels](https://github.com/petersenpeter/Cell-Inspector/wiki/Interface-panels)
* [Keyboard shortcuts](https://github.com/petersenpeter/Cell-Inspector/wiki/Keyboard-shortcuts)

## Installation
Download the repository and add it to your Matlab setpath. There are two test datasets included in the subfolder TestData: a regular and a batch dataset. They allow you to explore the interface and its capabilities. To run the regular dataset, go to the TestData folder in Matlab and write CellInspector in the Matlab terminal. To run the batch data ('cell_metrics_batch.mat'), load the mat-file into Matlab and type CellInspector('metrics','cell_metrics_batch').

## Introduction
The GUI has 6 plots, where the top row shows population level displays and the bottom row shows the Spike waveform(s), the ACG(s) and a customisable plot. for the selected cell. Further there is a table with metrics for the selected cell and [interface panels](https://github.com/petersenpeter/Cell-Inspector/wiki/Interface-panels) on both sides. The left side is focused on the custom population-level plot and the right side has the remaining elements for navigation, classification and customization of the interface. There are a number of [keyboard shortcuts](https://github.com/petersenpeter/Cell-Inspector/wiki/Keyboard-shortcuts) allowing for easier navigation and interaction with your data. In the Cell inspector, the list of keyboard shortcuts can be viewed by pressing 'H'.

### Metrics table
The table contains all numeric values for the selected cell and is updated as you navigate the interface. 

### Terminal line
At the bottom of the interface, there is a terminal line showing details about the recent action performed. Further information is available in the Matlab terminal when necessary. 
