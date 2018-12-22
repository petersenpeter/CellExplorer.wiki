Standard cell metrics are described below:

## General
1. Putative cell type
1. Brain region
1. Animal
1. Sex
1. Species
1. Strain
1. Genetic line
1. Spike group
1. Max channel
1. Labels

## Spike based metrics
1. Spike count
1. Firing rate (Hz)
1. CV2
1. Refractory period violation (‰)
1. Burst index (Mizuseki 2012)

## Waveform based metrics
1. Spike waveform
1. Peak voltage is defined from the channel with the maximum waveform. max(waveform)-min(waveform). 
1. Trough-to-peak latency is defined from the trough to the following peak of the waveform. 
1. Waveform asymmetry: the ratio between the two positive peaks (peakB-peakA)/(peakA+peakB)
1. Peak voltage (µV)
1. Trough to peak latency (ms)
1. peakBA ratio

## PCA feature based metrics
Isolation distance and L-ratio as defined by Schmitzer-Torbert et al. Neuroscience. 2005.

1. Isolation distance
1. L Ratio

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
1. Ripple peak delay
1. Deep Superficial
1. Deep Superficial depth (in um)

## Theta oscillation metrics
1. Theta phase peak
1. Theta phase trough
1. Theta entrainment

## Spatial metrics
1. SpatialCoverage
1. Spatial Gini coefficient
1. Spatial Coherence
1. Spatial peak firing rate (Hz)
1. Place cell (binary, measure by Mizuseki metrics)
1. Place fields count

## Other metrics
1. Promoter
