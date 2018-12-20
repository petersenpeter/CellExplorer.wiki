![Cell inspector](http://buzsakilab.com/wp/wp-content/uploads/2018/11/CellInspectorScreenshot2.png)

The Cell-Inspector is a Matlab GUI for inspecting and classifying spike sorted single units acquired using extracellular electrodes, like silicon probes or tetrodes.

Wiki sections: 
* [Installation and introduction](https://github.com/petersenpeter/Cell-Inspector/wiki#installation): in the sections below
* [Definition of the standard cell metrics](https://github.com/petersenpeter/Cell-Inspector/wiki/Cell-metrics)
* [How the metrics are stored](https://github.com/petersenpeter/Cell-Inspector/wiki/Cell_metrics-matlab-structure)
* [Interface panels](https://github.com/petersenpeter/Cell-Inspector/wiki/Interface-panels)
* [Keyboard shortcuts](https://github.com/petersenpeter/Cell-Inspector/wiki/Keyboard-shortcuts)

## Installation
Download the repository and add it to your Matlab setpath. There are two test datasets included in the sub folder TestData that allows you to explore the interface and its capabilities. To run the regular dataset, go to the TestData folder in Matlab and write CellInspector in the Matlab terminal. To run the batch data ('cell_metrics_batch.mat'), load the mat-file into Matlab and type CellInspector('metrics','cell_metrics_batch').

## Features
The GUI have 6 plots, where the top row shows population level displays and the bottom row shows the Spike waveform, the ACG and a customisable plot.  for the selected cell. Further there is a table with metrics for selected cells and navigational elements on both sides. The left side is focused on navigation for the custom population level plot and the right side has the remaining elements for navigation, classification and customization of the display. There are a number of [keyboard shortcuts](https://github.com/petersenpeter/Cell-Inspector/wiki/Keyboard-shortcuts) allowing for easier navigation and interaction with the data. In the Cell inspector, the list of shortcuts can be viewed by pressing 'H'.
