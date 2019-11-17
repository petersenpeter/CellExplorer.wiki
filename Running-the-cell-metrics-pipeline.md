**Content**
* [Dependencies for the pipeline](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#dependencies-for-the-pipeline)
* [Instructions for running the pipeline with a session struct / local path](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#instructions-for-running-the-pipeline-with-a-session-struct--local-path)
* [Instructions for running the pipeline using the Buzsaki lab database](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#instructions-for-running-the-pipeline-using-the-buzsaki-lab-database)
* [Running the Cell Explorer in batch mode](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#running-the-cell-explorer-in-batch-mode)
* [Data structure and format](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#data-structure-and-format)

### Dependencies for the pipeline
The Cell Explorer GUI and pipeline have no outside dependencies except the Matlab toolbox curvefit (that and three required toolboxes are included in the repository in the folder toolboxes). The pipeline follows the data standards [described in below section](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#data-formats). The Cell Explorer is built upon [Neurosuite](http://neurosuite.sourceforge.net/information.html) and buzcode for some of the analysis code.

**Dependencies (all included)**
* [Curvefit Matlab Toolbox](https://www.mathworks.com/help/curvefit/index.html?s_cid=doc_ftr)
* [JSONLab Matlab Toolbox](https://www.mathworks.com/matlabcentral/fileexchange/33381-jsonlab-a-toolbox-to-encode-decode-json-files)
* [UMAP Matlab Toolbox](https://www.mathworks.com/matlabcentral/fileexchange/71902-uniform-manifold-approximation-and-projection-umap)
* [IoSR Matlab Toolbox](https://github.com/IoSR-Surrey/MatlabToolbox)

Saving your data in the specified data formats, integrates your data better with the Cell Explorer, allowing you to plot spike rasters and event histograms among other things.

### Instructions for running the pipeline from a data path
To run the pipeline from a session struct, please see this example
[sessionTemplate](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/sessionTemplate.m) file for how to format this properly.
To run the pipeline from the Matlab Command Window from a session struct type:

`cell_metrics = calc_CellMetrics('session', session);`

You can also run it directly from a basepath and generate the session struct directly:

`cell_metrics = calc_CellMetrics;`

When calling the pipeline with the sessionTemplate, a GUI will be shown allowing you to edit the metadata both for the input parameters and the session struct. 

To view the result in the Cell Explorer type:

`cell_metrics = CellExplorer('metrics',cell_metrics);`

### Instructions for running the pipeline using the Buzsaki lab database
The Cell Explorer pipeline uses a single Matlab struct for handling metadata. The struct is automatically loaded from the buzsaki lab database if you are running the pipeline with the database, and is located in the base path once a session has been processed. To run the pipeline on a session named 'PetersSession' using the database type:

`cell_metrics = calc_CellMetrics('sessionName','PetersSession');`

To view the result in the Cell Explorer type:

`cell_metrics = CellExplorer('metrics',cell_metrics);`

### Running the Cell Explorer in batch mode
To open multiple sessions together you can run the Cell Explorer in batch mode. Below is an example for running the Cell Explorer on three sessions from the database:

`sessionNames = {'sessionName1','sessionName2','sessionName3'};`

`cell_metrics = LoadCellMetricBatch('sessions',sessionNames);`

`cell_metrics = CellExplorer('metrics',cell_metrics);`

As you perform classifications in the Cell Explorer, you may save back to the original cell metrics stored with the sessions defined above. You can perform the batch mode from a list of paths as well.

## Data structure and format
There is two main paths for each session that the Cell Explorer uses, a basepath and a clusteringpath. The basepath contains the raw data and session level files including .events.mat and .channelinfo.mat files as described below. The data in the basepath should follow this naming convention sessionName.*, e.g. sessionName.dat or sessionName.lfp. The clusteringpath contains the spike sorted data, including the cell_metrics and the .spikes.cellinfo.mat data. The cell metrics are all stored in a cell_metrics struct/file. The cell metrics are calculated from the raw sessionName.dat file and a lowpass filtered and downsampled sessionName.lfp file (the lfp file is automatically generated in the pipeline if required). The spikes, events, and channel specific calculations are all stored in the format specified below. The necessary metadata is stored in a session.mat file located in the basePath folder. The basic metadata about the raw dat should be stored in a sessionName.xml in the [Neurosuite](http://neurosuite.sourceforge.net/information.html) format.

### Cell metrics
The cell metrics are stored in a cell_metrics struct with the [standard fields described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Cell-metrics). It is a struct with a field for each metric. The cell_metrics contains a field called 'general', which contains information about the session, the clustering data, CCGs, SWR and details about the custom metric plots. Mat file follows standard convention: sessionName.cell_metrics.cellinfo.mat.

### Spikes
A Matlab struct (spikes), stored in a .mat file: sessionName.spikes.cellinfo.mat with the following fields:
* ts: a 1xN cell-struct for N units each containing a 1xM vector with M spike events in samples.
* times: a 1xN cell-struct for N units each containing a 1xM vector with M spike events in seconds.
* cluID: a 1xN vector with inherited IDs from the applied clustering algorithm.
* UID: a 1xN vector with values 1:N.
* shankID: a 1xN vector containing the corresponding shank/spikegroup each unit (1-indexed).
* maxWaveformCh: a 1xN vector with the channel for the maximum waveform for the units (0-indexed) 
* maxWaveformCh1: a 1xN vector with the channel for the maximum waveform for the units (1-indexed) 
* total: a 1xN vector with the total number of spikes for each unit.
* amplitudes: a 1xN vector with spike waveform amplitude in µV.
* spindices: a Kx2 matrix where the first column contains the K spike times for all units and the second column contains the unit index for each spike. 
* processinginfo: a substruct with information about how the spikes was generated including the name of the function, version, date and the parameters.

Further any extra field can be added with info about the units, e.g. the theta phase of each spike for the units, or the position/speed of the animal for each spike.

### firing rate maps
A Matlab struct (ratemap) containing firing rat maps, stored in a .mat file: sessionName.ratemap.firingRateMap.mat with the following fields:
* map: a 1xN cell-struct for N units each containing a KxL matrix, where K corresponds to the bin count and L to the number of states. States can be trials, manipulatio states, left-right states... 
* x_bins: a 1xK vector with K bin values used to generate the firing rate map.
* state_labels: a 1xL vector with char labels describing the states.

The processed spike data should be stored in the clusteringPath. The Cell Inspector's pipeline (calc_CellMetrics.m) used the general script loadSpikes.m, to automatically load spike data from either Kilosort/Phy or Neurosuite and saves it to a spikes struct. It detects and loads spike data saved in the spikes format automatically if it is located in the clusteringPath.

### Events
A Matlab struct (eventName), stored in a .mat file: sessionName.eventName.events.mat with the following fields:
* timestamps: Px2 matrix with intervals for the P events in seconds.
* peaks: Event time for the peak of each events in seconds (Px1).
* amplitude: amplitude of each event (Px1).
* amplitudeUnits: specify the units of the amplitude vector.
* eventID: numeric ID for classifying various event types  (Px1).
* eventIDlabels: cell array with labels for classifying various event types defined in stimID (cell array, Px1).
* eventIDbinary: boolean specifying if eventID should be read as binary values (default: false).
* center: center time-point of event (in seconds; calculated from timestamps; Px1).
* duration: duration of event (in seconds; calculated from timestamps; Px1).
* detectorinfo: info about how the events were detected.

The *.events.mat files should be stored in the basePath.

### Manipulations
A Matlab struct (manipulationName), stored in a .mat file: sessionName.eventName.manipulation.mat with the following fields:
* timestamps: Px2 matrix with intervals for the P events in seconds.
* peaks: Event time for the peak of each events in seconds (Px1).
* amplitude: amplitude of each event (Px1).
* amplitudeUnits: specify the units of the amplitude vector.
* eventID: numeric ID for classifying various event types  (Px1).
* eventIDlabels: cell array with labels for classifying various event types defined in stimID (cell array, Px1).
* eventIDbinary: boolean specifying if eventID should be read as binary values (default: false).
* center: center time-point of event (in seconds; calculated from timestamps; Px1).
* duration: duration of event (in seconds; calculated from timestamps; Px1).
* detectorinfo: info about how the events were detected.

The *.manipulation.mat files should be stored in the basePath.

### Channels
A matlab struct (ChannelName), stored in a .mat file: sessionName.ChannelName.channelinfo.mat with the following fields:
* channel: a 1xQ vector containing a list of Q channel indexes (0-indexed)
* channelClass: a 1xQ cell with classification assigned to each channel (char)
* processinginfo: a struct with information about how mat file was generated including the name of the function, version, date and the parameters.
* detectorinfo: If the channelinfo struct is based on determined events, detectorinfo contains info about how the event was processed.

The *.channelinfo.mat files should be stored in the basePath.

### Time series
A matlab struct (timeserieName), stored in a .mat file: sessionName.timeserieName.timeseries.mat with the following fields:
* channel: a 1xQ vector containing a list of Q channel indexes (0-indexed)
* timestamps: a 1xQ cell with classification assigned to each channel (char)
* processinginfo: a struct with information about how mat file was generated including the name of the function, version, date and the parameters.

Any other field can be added to the struct containing time series data. The *.timeseries.mat files should be stored in the basePath.

### Session metadata
The session struct contains all necessary metadata to process a recording. It is structured into group-fields with a subset of the sub-fields listed below as well:

* general:
  * name : name of session
  * investigator : investigator of the session
  * projects : projects the session belong to
  * date : date the session was recorded
  * time : start time of the session
  * location : location where the session took place
  * experimenters : who performed the experiments
  * duration : the total duration of the session (seconds)
  * sessionType : type of session (chronic/acute)
  * notes : any notes
* animal:
  * name : name of animal
  * sex : sex of animal
  * species : species of animal
  * strain : strain of animal
  * geneticLine : genetic line of animal
* epochs:
  * name
  * behavioralParadigm
  * builtMaze
  * mazeType
  * manipulations
  * startTime
  * stopTime
* extracellular: 
  * equipment : hardware used to acquire the data
  * fileFormat : format of the raw data
  * sr : sample rate
  * nChannels : number of channels
  * nSamples : number of samples
  * nElectrodeGroups : number of electrode groups
  * electrodeGroups (struct) : struct with definition of electrode groups (0-indexed)
  * nSpikeGroups : number of spike groups
  * spikeGroups (struct) : struct with definition of spike groups (0-indexed)
  * precision : e.g. signed int16.
  * leastSignificantBit : range/precision in µV. Intan system: 0.195µV/bit
  * srLFP : sample rate of the LFP file
* brainRegions: 
  * regionAcronym : e.g. CA1 or HIP, Allen institute Atlas
    * brainRegion 
    * channels : list of channels
    * spikeGroups : list of spike groups
* channelTags: 
  * tagName (e.g. Theta, Cortical, Ripple, Bad)
    * channels : list of channels (1-indexed)
    * spikeGroups : list of spike groups (1-indexed)
* behavioralTracking: 
  * equipment : hardware used to acquire the data
  * filenames : file names containing the tracking
  * framerate : frame rate of the tracking
  * notes
* inputs: 
  * inputTag : unique name, e.g. temperature, stimPulses,OptitrackTTL
    * equipment : hardware used to acquire the data
    * inputType : adc, aux, dat, dig ...
    * channels : list of channels (1-indexed)
    * description
* analysisStats: 
* analysisTags: 
* spikeSorting: 
  * method : e.g. Kilosort
  * format : Phy, KiloSort, KlustaViewer, Klustakwik, ...
  * relativePath : relative to base/sessionpath
  * channels : list of channels selected.
  * spikeSorter : Person performed the manual spike sorting
  * notes
  * cellMetrics : (boolean) if the cell metrics has been run
  * manuallyCurated : (boolean) if manual curation has been performed
* timeseries: 
  * typeTag : unique type (adc, aux, dat, dig ...)
    * fileName : file name
    * precision : e.g. int16
    * nChannels : number of channels
    * sr : sample rate
    * nSamples : number of samples
    * leastSignificantBit : range/precision in µV. Intan system: 0.195µV/bit
    * equipment : hardware used to acquire the data

To be continued..
