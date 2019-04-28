### Requirements
The Cell Explorer is built upon [Neurosuite](http://neurosuite.sourceforge.net/information.html) and [the Buzsakilab Github repository: buzcode](https://github.com/buzsakilab/buzcode) for some of the analysis code. The Cell Explorer does not have any dependencies, but the pipeline follow the data standards described below. Please download and install Buzcode before running the Cell explorer metrics pipeline. Saving your data in the specified data formats, integrates your data better with the Cell Explorer, allowing you to plot spike rasters, event histogram and others.

### Instructions for running the pipeline using the buzsaki lab database
The Cell explorer pipeline uses/requires a single metadata structure, called session, for handling the metadata. The structure is automatically loaded from the buzsakilab database in you are running the pipeline with the database, and is located in the session folder once a session has been processed. To run the pipeline from the via the database type:

`cell_metrics = calc_CellMetrics('session',sessionName);`

To view the result in the Cell Explorer type:

`cell_metrics = CellExplorer('metrics',cell_metrics);`

### Instructions for running the pipeline without the database
To run the pipeline without the database you will have to create the session structure. See the example 
[calc_CellMetrics_sessionStruct](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/calc_CellMetrics_sessionStruct.m) file for how to format this properly.
To run the pipeline with a session structure type:

`calc_CellMetrics_sessionStruct`

`cell_metrics = calc_CellMetrics('sessionStruct',calc_CellMetrics_sessionStruct);`

To view the result in the Cell Explorer type:

`cell_metrics = CellExplorer('metrics',cell_metrics);`

### Running the Cell Explorer in batch mode
To visualize multiple sessions together you can run the Cell Explorer in batch mode. Below is an example for running the Cell Explorer on three sessions from the database:

`sessionNames = {'sessionName1','sessionName2','sessionName3'};`

`cell_metrics = LoadCellMetricBatch('sessions',sessionNames);`

`cell_metrics = CellExplorer('metrics',cell_metrics);`

As you perform classifications in the Cell Explorer, you may save back to the original cell metrics existing with the sessions defined above.

## Data format
The cell metrics are all stored in a cell_metrics structure/file saved with in the folder with the spike sorted. The cell metrics are calculated from the raw sessionName.dat file and a lowpass filtered and downsampled sessionName.lfp file. The spikes, events, and channel specific calculations are all stored in the format specified below. The necessary metadata is stored in a session.mat file located in the session folder. 

### Cell_metrics
The cell metrics are stored in a cell_metrics structure with the [standard fields described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Cell-metrics). It is a structure with a field for each metric. 

### Spike format
The spike format is a Matlab structure with the same name, stored in a .mat file e.g. sessionName.spikes.cellinfo.mat with the following fields:
* ts: a 1xN cell structure for N units each containing a 1xM vector with M spike events in samples
* times: a 1xN cell structure for N units each containing a 1xM vector with M spike events in seconds
* cluID: ID from clustering algorithm
* UID: a 1xN vector with values 1:N.
* shankID: a 1xN vector containing the corresponding shank/spikegroup each unit (1-indexed).
* maxWaveformCh: a 1xN vector with the channel for the maximum waveform for the units (0-indexed) 
* maxWaveformCh1: a 1xN vector with the channel for the maximum waveform for the units (1-indexed) 
* total: a 1xN vector with the total number of spikes for each unit.
* amplitudes: a 1xN vector with spike waveform amplitude in µV.
* spindices: a Kx2 matrix where the first column contains the K spike times for all units and the second column contains the unit index for each spike. 
* processinginfo: a structure with information about how the spikes structure was generated including the name of the function, version, date and the parameters.
Further any extra field can be added with info about the units, e.g. the theta phase of each spike for the units, or the position/speed of the animal for each spike.

The spikes should be saved with the clustered data. The built-in script loadClustering, automatically loads spike data from either the Kilosort/Phy or the Neurosuite format and saves it to a spike structure, and automatically detects spike data saved in the format above if it is located with the clustering data.

### Event format
The event format is a Matlab structure with the same name, stored in a .mat file e.g. sessionName.eventName.events.mat with the following fields:
* timestamps: Px2 matrix with intervals for each P event in seconds. 
* peaks: Event time for the peak of each events in seconds.
* amplitude: amplitude of the event (undefined unit)
* stimID: numeric ID for classifying various event types
* center: Center timepoint of event (in seconds; calculated from timestamps)
* duration: Duration of event (in seconds; calculated from timestamps)
* detectorinfo: info about how the events were detected. 

### Channel format
A channel format is a matlab structure with the same name, stored in a .mat file e.g. sessionName.eventName.channelinfo.mat with the following fields:
* channel: a 1xQ vector containing a list of Q channel indexes (0-indexed)
* channelClass: a 1xQ cell with classification assigned to each channel (char)
* processinginfo: a structure with information about how mat file was generated including the name of the function, version, date and the parameters.
* detectorinfo: If the channelinfo structure is based on determined events, detectorinfo contains info about how the event was processed.
