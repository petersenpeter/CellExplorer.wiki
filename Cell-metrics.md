Standard cell metrics are described below:

## General
Putative cell type
Brain region
Spike group
Max channel

## Spike based metrics
Spike count
Firing rate (Hz)
CV2
Refractory period violation (‰)
Burst index Mizuseki 2012

## Waveform based metrics
Peak voltage is defined from the channel with the maximum waveform. max(waveform)-min(waveform). Trough-to-peak latency is defined from the trough to the following peak of the waveform. Asymmetry of the waveforms are calculated by the ration between the two positive peaks (peakB-peakA)/(peakA+peakB)
Peak voltage (µV)
Trough to peak latency (ms)
peakBA ratio

## PCA feature based metrics
Isolation distance and L-ratio as defined by Schmitzer-Torbert et al. Neuroscience. 2005.
Isolation distance
L Ratio

## ACG & CCG based metrics
Theta modulation index is defined by the difference between the theta modulation trough (mean of autocorrelogram bins 50-70 ms) and the theta modulation peak (mean of autocorrelogram bins 100-140ms) over their sum. Autocorrelogram fits with time constants are fitted with a double-exponential equation ( fit = c*exp(-x/τ_decay)-d*exp(-x/τ_rise) )
Synaptic effect
Theta modulation index
ACG tau rise (ms)
ACG tau decay (ms)
Burst index Royer 2012
Synaptic inputs
Synaptic outputs

## Other metrics
Deep Superficial
Deep Superficial depth (in um)
Ripple modulation index (How strongly the cell is modulation by ripples)
Ripple peak delay
Promoter
