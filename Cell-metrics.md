Standard cell metrics are described below:

## General
1. Putative cell type
1. Brain region
1. Spike group
1. Max channel

## Spike based metrics
1. Spike count
1. Firing rate (Hz)
1. CV2
1. Refractory period violation (‰)
1. Burst index Mizuseki 2012

## Waveform based metrics
1. Peak voltage is defined from the channel with the maximum waveform. max(waveform)-min(waveform). 
1. Trough-to-peak latency is defined from the trough to the following peak of the waveform. 
1. Asymmetry of the waveforms are calculated by the ration between the two positive peaks (peakB-peakA)/(peakA+peakB)
1. Peak voltage (µV)
1. Trough to peak latency (ms)
1. peakBA ratio

## PCA feature based metrics
Isolation distance and L-ratio as defined by Schmitzer-Torbert et al. Neuroscience. 2005.

1. Isolation distance
1. L Ratio

## ACG & CCG based metrics
1. Theta modulation index is defined by the difference between the theta modulation trough (mean of autocorrelogram bins 50-70 ms) and the theta modulation peak (mean of autocorrelogram bins 100-140ms) over their sum. Autocorrelogram fits with time constants are fitted with a double-exponential equation ( fit = c*exp(-x/τ_decay)-d*exp(-x/τ_rise) )
1. Synaptic effect
1. Theta modulation index
1. ACG tau rise (ms)
1. ACG tau decay (ms)
1. Burst index Royer 2012
1. Synaptic inputs
1. Synaptic outputs

## Other metrics
1. Deep Superficial
1. Deep Superficial depth (in um)
1. Ripple modulation index (How strongly the cell is modulation by ripples)
1. Ripple peak delay
1. Promoter
