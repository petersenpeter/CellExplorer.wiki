### Requirements
The Cell explorer is built upon the Neurosuite standard and buzcode for some of the analysis code. Your raw data file (basename.dat) and meta-data (basename.xml) of the data must follow the [Neurosuite standard](http://neurosuite.sourceforge.net/information.html). Beside the data standard there is only one requirement for the pipeline: [the Buzsakilab Github repository: buzcode](https://github.com/buzsakilab/buzcode). Please download and install it before running the Cell explorer metrics pipeline.

### Instructions for running the pipeline
The Cell explorer uses a single metadata structure for handling required metadata. As an example see the [calc_CellMetrics_sessionStruct](https://github.com/petersenpeter/Cell-Explorer/blob/master/calc_CellMetrics/calc_CellMetrics_sessionStruct.m) file for how to provide this correctly.

### Spike format

### Event format