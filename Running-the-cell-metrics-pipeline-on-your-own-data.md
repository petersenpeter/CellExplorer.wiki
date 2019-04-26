### Requirements
The Cell explorer is built upon the Neurosuite standard and buzcode for some of the analysis code. Your raw data file (basename.dat) and meta-data (basename.xml) of the data must follow the [Neurosuite standard](http://neurosuite.sourceforge.net/information.html). Beside the data standard there is only one requirement for the pipeline: [the Buzsakilab Github repository: buzcode](https://github.com/buzsakilab/buzcode). Please download and install it before running the Cell explorer metrics pipeline.

### Instructions for running the pipeline
The Cell explorer uses a single metadata structure for handling required metadata. As an example see the [calc_CellMetrics_sessionStruct](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/calc_CellMetrics_sessionStruct.m) file for how to provide this correctly.

### Spike format

### Event format
The event format is a Matlab structure with the same name, e.g. sessionName.eventName.events.mat
* timestamps
* peaks: Timepoint of peak of the event. Allows you to describe 
* amplitude : amplitude of the event (undefined unit)
* stimID: numeric ID for classifying various event types
* center : Center timepoint of event (in seconds)
* duration : Duration of event (in seconds)
