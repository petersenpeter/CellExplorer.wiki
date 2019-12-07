Custom single cell plots can be created and loaded in the Cell Explorer. Custom plot functions should be located in the folder /customPlots. Each plot must be saved individually and there is a template available to get you started. 

`function subsetPlots = template(cell_metrics,UI,ii,col)`
    `% This is a example template for creating your own custom plots`
    
    `subsetPlots = [];`
    `plot(cell_metrics.waveforms.time{ii},cell_metrics.waveforms.filt_zscored(:,ii),'-','Color',col)`
`end`