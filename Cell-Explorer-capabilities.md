The Cell Explorer is a graphical user interface that allow you to explore your data on a single cell level. Each of the plots are interactive using your mouse and keyboard.

### Introduction
The GUI has 4-9 plots, where the top row is dedicated to population level displays and below are customizable plots for individual cells. Further there is a table with metrics for the selected cell and [interface panels](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels) on both sides. The left side panel is used for the custom population-level plot and the right side has the remaining elements for navigation, classification and customization of the interface. There are a number of [keyboard shortcuts](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts) allowing for easier navigation and interaction with your data. In the Cell Explorer, the list of keyboard shortcuts can be viewed by pressing 'H'. Further there is an extensible top menu with options.

## Navigation and cell selection
**Mouse actions in plots**
* **Left mouse click**: go to nearest cell. 
* **Right mouse click**: select nearest cell. Cell point/trace is highlighted and Cell ID is displayed for selected cell(s).
* **Middle mouse click**: activate a group selection function allowing you to draw a polygon (with left mouse clicks) to select multiple cells (finish with a right mouse click; delete points with middle mouse click).
* **Mouse scroll wheel**: zoom in or out at the location of the mouse cursor. When zooming on one of the axis, only that dimension is zoomed. 

The [interface panels are described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Interface-panels) and the [keyboard shortcuts here](https://github.com/petersenpeter/Cell-Explorer/wiki/Keyboard-shortcuts).

## Classification
You can do direct classification in the GUI. The following types of classification can be performed.
* **Putative cell type**: You can create new cell types directly in the GUI.
* **Brain region**: Allen institute atlas.
* **Deep-superficial**: Deep superficial assignment can be done in the Cell Explorer cell-wise and in a separate gui channel-wise.
* **Labels**: You can assign your own labels to any cell.
* **Tags**: A selection of predetermined tags can also be assigned. 
* **Ground truth cell types**: Ground truth data can be analysed directly in the GUI.

**Interface for deep-superfial classification**
![](https://buzsakilab.com/wp/wp-content/uploads/2019/11/Cell-Explorer-gui_deep-superfial.png)

## Monosynaptic connections
Monosynaptic connections are determined in the pipeline, and you can visualize the connections in the GUI and redo the manual curation directly from the GUI. You can adjust connections from the Cell Explorer by launching the monosyn interface.

**Interface for adjustment of monosynaptic connections**
![](https://buzsakilab.com/wp/wp-content/uploads/2019/11/Cell-Explorer-gui_monosyn.png)

### Reference data
To help you characterize your own data, you can load reference data provided by our lab.

### Ground truth data
There are a subset of ground truth cell types provided.

### Share cell metrics in your publications or with your peers
You can save your combined cell metrics from a study into a single mat file that can be shared together with a publication. This allows peers to verify your classification or use your cell metrics directly. You can save the mat file from the Cell Explorer from the menu File -> Save classification.


**Metrics table**

The table contains all numeric values for the selected cell and is updated as you navigate the interface. 

**Message log**

At the bottom of the interface, there is a message log showing details about the actions performed.

**Autosave**

The Cell Explorer automatically saves your manual curation every 6 classification action (actions include changes to cell-type, deep-superficial assignment and brain region). You can turn this feature off or adjust the autosave-interval in preferences. The autosave only saves your progress to the workspace and you have to save your changes to the original cell_metrics file through the Cell Explorer interface.

**Database capabilities**

The Cell Explorer is capable of loading datasets from and writing to the Buzsaki lab database. Please setup your credentials and local paths as [described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Using-the-buzsaki-lab-database).

