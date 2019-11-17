There are two main paths for each session that the Cell Explorer uses, a basepath and a clusteringpath. The basepath contains the raw data and session level files including .events.mat and .channelinfo.mat files as described below. The data in the basepath should follow this naming convention: sessionName.*, e.g. sessionName.dat or sessionName.lfp. The clusteringpath contains the spike sorted data, including the cell_metrics. The cell metrics are all stored in a cell_metrics struct/file. The cell metrics are calculated from the raw sessionName.dat file and a lowpass filtered and downsampled sessionName.lfp file (the lfp file is automatically generated in the pipeline if required). The spikes, events, and channel specific calculations are all stored in the formats specified below. The necessary metadata is stored in a sessionName.session.mat file located in the basepath folder. Some basic metadata can be extracted from a sessionName.xml (Neurosuite), if it exist in the basepath. Learn more about [the Neurosuite format here](http://neurosuite.sourceforge.net/information.html).

### Cell metrics
The cell metrics are stored in a cell_metrics struct with the [standard fields described here](https://github.com/petersenpeter/Cell-Explorer/wiki/Cell-metrics). It is a struct with a field for each metric. The cell_metrics contains a field called 'general', which contains information about the session, the clustering data, CCGs, SWR and details about the custom metric plots. The cell metrics are stored in a .mat file: sessionName.cell_metrics.cellinfo.mat.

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

The processed spike data should be stored in the clusteringpath. The Cell Inspector's pipeline (calc_CellMetrics.m) used the general script loadSpikes.m, to automatically load spike data from either Kilosort/Phy or Neurosuite and saves it to a spikes struct. It detects and loads spike data saved in the spikes format automatically if it is located in the clusteringpath.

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

The *.events.mat files should be stored in the basepath.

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

The *.manipulation.mat files should be stored in the basepath.

### Channels
A matlab struct (ChannelName), stored in a .mat file: sessionName.ChannelName.channelinfo.mat with the following fields:
* channel: a 1xQ vector containing a list of Q channel indexes (0-indexed)
* channelClass: a 1xQ cell with classification assigned to each channel (char)
* processinginfo: a struct with information about how mat file was generated including the name of the function, version, date and the parameters.
* detectorinfo: If the channelinfo struct is based on determined events, detectorinfo contains info about how the event was processed.

The *.channelinfo.mat files should be stored in the basepath.

### Time series
A Matlab struct (timeserieName), stored in a .mat file: sessionName.timeserieName.timeseries.mat with the following fields:
* channel: a 1xQ vector containing a list of Q channel indexes (0-indexed)
* timestamps: a 1xQ cell with classification assigned to each channel (char)
* processinginfo: a struct with information about how mat file was generated including the name of the function, version, date and the parameters.

Any other field can be added to the struct containing time series data. The *.timeseries.mat files should be stored in the basepath.

### Session metadata
A Matlab struct (session), stored in a .mat file: sessionName.session.mat. The session struct contains all session-level metadata. It is structured by data types as defined below:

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

The sessionName.session.mat files should be stored in the basepath. The session struct can be generated using the [sessionTemplate.m](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/sessionTemplate.m) and visualized with the [gui_session.m](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/gui_session.m).