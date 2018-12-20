The interface consists of 5 panels on either side of the graphs: The right side of the GUI consists of the Navigation panel, Cell Assignment panel, Display Settings panel and the File handling panel. The left side has the Plot selection panel. The panels are described in details below.

### Navigation panel
The Navigation panel allows you can navigate and select which cell to display.
Right arrow: navigate to the next cell (n+1).
Left arrow: navigate to the previous cell (n-1).
X Select: allows you to select a cell from the plot.  You can select a cell from any of the scatter plots, the waveforms or the ACGs. You can go to a specific id or session (batch mode). 
GoTo: Opens a dialog box that allows you go to a specific cell number or to a specific session, when visualizing a batch of sessions.
Further, there are many keyboard shortcuts that allow you to quickly navigate your data. Press H in the cell inspector to learn Keyboard shortcuts. 

Cell Assignment panel### 
The cell assignment panel allows you to do relevant cell-assignments such as cell-type, Deep/Superficial, Brain region or Labels. 
Cell-type list: You can assign/change cell-type of a single cell by clicking the cell-type in the list of cell-types. 
O Polygon: Perform cell classification on a group of cells by drawing a polygon circling the points in either of the scatter plots, waveforms, or ACGs. 
Region: Brain regions assignment to the selected cell according to the Allan Institute Brain Atlas.
Label: Assign a label to the selected cell.

Display Settings### 
The Display Settings panel allows you to customize the plots in the Cell inspector. The top list defines the displayed cell-types. The Custom plot options dropdown contains the available options like the Firing rate map, Ripple triggered cell average, Ripple triggered average within the shank, all associated with the selected cell.
ACG Fit: displays the triple exponential fit (fitting parameters available in cell_metrics).
Waveforms: display selected, all or a t-SNE scatter plot of the waveforms.
ACGs: display selected, all or a t-SNE scatter plot of ACGs.
MonoSyn: None/Selected/All, display monosynaptic connections for the selected cell or for all cells. All: all connections are highlighted in black in the top row scatter plots. Selected: for the selected cell, the ingoing connections are shown with black lines, the outgoing in magenta. The synaptic connected partners' curves are also displayed in the custom plot, including the Firing rate map, ThetaPhaseResponse.

Display synaptic connections: You can select in which of the figures you want the mono-synaptic connections displayed, using the toggles for the three main scatter plots.

File handling panel### 
Load dataset from database: Using the buzsakilab database, you can load sessions from the database that cell metrics have been calculated for. You can select a single or multiple of the available sessions in the database. 
Save classification: Allows you to save the performed classification back to the original cell_metrics.mat files, even when visualizing a batch of sessions. Further you can save the cell_metrics to a new mat file.

Plot selection panel### 
The plot selection panel allows you to customize the first scatter plot, select what data to display, change the axis type, adjust the plotting style and the color groups.
Select X,Y and Z data: Allows you to select what metrics that are displayed on the X,Y and Z axes respectively
Log X, Y and Z: Define if a linear or log scale will be used for the X, Y and Z axes respectively
Show Z: Whether to display the third axis
Select plot style: Allows you to display a double histogram along the X and Y axes. A smooth or a stairs histogram can be selected. Only the X and Y axes are displayed here.
Select color group: A dropdown menu with cell-array metrics, which allows you to group the cells according to these metrics including, Deep-Superficial, Brain regions, Labels. When selecting another option than cell-types, two new menu items appears below the dropdown that allows you to select a subset of groups in the scatter plots, and further combine this selection with a potential subset selection in Cell types.
Group by cell-type: Allows you to define a subset of cells that fulfills both the selection in cell-types and the selection in color group, but group the data according to cell types.
