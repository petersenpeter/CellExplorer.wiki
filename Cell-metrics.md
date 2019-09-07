The Cell Explorer used a single Matlab struct for handling all cell metrics called 'cell_metrics'. The 'cell_metrics' struct consists of three types of fields for handling different types of data: double, cells and structs. Each field type must be defined for all cells in the session (1xnCells). Single numeric values are saved to numeric fields with double precision, and character/string fields are saved in char cells and struct fields handles other types of metrics. Time series data like waveforms and session parameters are stored in standard struct fields:
* general: basename, basepath, clusteringpath, cellCount, ccg, processinginfo. The general fields also contains a list of timestamps for timeseries metrics. 
* acg: wide, narrow, log10.
* isi: log10.
* waveforms: contains the average waveforms of the cells (raw and filtered).
* events: 
* firingRateMaps: 
* manipulations: 
* putativeConnections: 
* responseCurves: 


## General
* putativeCellType: Putative cell type
* brainRegion: Brain region acronyms from [Allan institute Brain atlas](http://atlas.brain-map.org/atlas?atlas=1).
* animal: Unique name of animal.
* sex: Sex of the animal [Male, Female, Unknown]
* species: Animal species [Rat, Mouse,...]
* strain: Animal strain [Long Evans, C57B1/6,...]
* geneticLine: Genetic line of the animal
* spikeGroup: Spike group: Shank number / spike group. 
* labels: Custom labels.

## Spike events based metrics
* spikeCount: Spike count of the cell from the entire session.
* firingRate: Firing rate in Hz: Spike count normalized by the interval between the first and the last spike.
* cv2: Coefficient of variation (CV2), https://www.ncbi.nlm.nih.gov/pubmed/8734581. 
* refractoryPeriodViolation: Refractory period violation (‰): Fraction of ISIs less than 2ms.
* burstIndex_Mizuseki2012 Burst index: Fraction of spikes with a neighboring ISI < 6ms as defined in [Mizuseki et al. Hippocampus 2012](http://www.buzsakilab.com/content/PDFs/Mizuseki2012.pdf).

## Waveform based metrics
* waveforms: Spike waveform struct with below fields
** filt: Average filtered spike waveform from channel with max amplitude. Highpass filtered above 500Hz to standardize waveforms.
* raw: Average raw spike waveform from channel with max amplitude. 
* time: Time vector for average raw spike waveform from channel with max amplitude.
* maxWaveformCh: Max channel zero-indexed: The channel where the spike has the largest amplitude.
* maxWaveformCh1: Max channel one-indexed: The channel where the spike has the largest amplitude.
* troughToPeak: Trough-to-peak latency is defined from the trough to the following peak of the waveform. 
* Waveform asymmetry: the ratio between the two positive peaks (peakB-peakA)/(peakA+peakB)
* peakVoltage: Peak voltage (µV) Defined from the channel with the maximum waveform (highpass filtered). max(waveform)-min(waveform).

## PCA feature based metrics
Isolation distance and L-ratio as defined by [Schmitzer-Torbert et al. Neuroscience. 2005.](https://www.ncbi.nlm.nih.gov/pubmed/15680687)
1. Isolation distance
1. L-ratio

## ACG & CCG based metrics
1. Autocorrelogram, Wide: -1000ms:1:1000ms, Narrow: -50ms:0.5:50ms.
1. Theta modulation index is defined by the difference between the theta modulation trough (mean of autocorrelogram bins 50-70 ms) and the theta modulation peak (mean of autocorrelogram bins 100-140ms) over their sum. Autocorrelogram fits with time constants are fitted with a double-exponential equation ( fit = c*exp(-x/τ_decay)-d*exp(-x/τ_rise) )
1. Synaptic effect
1. Theta modulation index 
1. ACG tau rise (ms)
1. ACG tau decay (ms)
1. ACG tau bursts (ms)
1. ACG refractory period (ms)
1. ACG fit R-square
1. Burst index (Royer 2012)
1. Burst index doublets
1. Synaptic ingoing connections count
1. Synaptic outgoing connections count

## Sharp wave ripple metrics
1. Ripple modulation index (How strongly the cell is modulation by ripples)
1. Ripple peak delay: Calculated from a ripple triggered average. The delay between the ripple peak and the peak response of the ripple triggered average response.
1. Deep-Superficial [Unknown, Cortical, Superficial, Deep].
1. Deep Superficial depth (in um).

## Theta oscillation metrics
1. Theta phase peak
1. Theta phase trough
1. Theta entrainment

## Spatial metrics
The spatial metrics are all based on average firing rate map.
1. Spatial coverage index: Defined from the inverse cumulative distribution, where bins are sorted by decreasing rate. The 75 percentile point defines the spatial coverage by the fraction of bins below and above the point  [(defined by Royer et al., NN 2012)](http://www.buzsakilab.com/content/PDFs/Royer2012.pdf)
1. Spatial Gini coefficient: Defined as the [Gini coefficient](https://en.wikipedia.org/wiki/Gini_coefficient) of the firing rate map.
1. Spatial Coherence: Defined by the degree of correlation between the firing rate map and a hollow convolution with the same map (reference?)
1. Spatial peak firing rate (Hz): Defined as the peak rate from the firing rate map.
1. Place cell (binary, measure by Mizuseki metrics)
1. Place fields count. Defined as the number of intervals along the firing rate map that fullfills a number of spatial criteria: minimum rate of 2Hz and above 10% of the maximum firing rate bin and minimum of 4 connecting bins. The cell further has to have a spatial coherence greater than 0.6 (Mizuseki et al ?).

## Other metrics
1. Promoter
