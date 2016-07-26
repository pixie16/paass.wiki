In this page we will detail the processes used to extract high resolution timing from the Pixie-16 modules. We will focus on using the methods implemented in the FittingAnalyzer. For more information on this technique see the [paper](http://www.sciencedirect.com/science/article/pii/S0168900213015672) by S. V. Paulauskas. There are [other techniques](http://www.sciencedirect.com/science/article/pii/S0168900215005550) that one can use to optimize the on-board CFD, but they are outside the scope of this guide.

#Terminology
* Trace : The entire digitized signal obtained from the Pixie-16 Modules.
* Waveform : The subset of the trace that contains the digitized signal
* Baseline : The section of the trace immediately preceding the waveform.
* Phase : The sub-sampling arrival time of the waveform (the ultimate result of the waveform analysis).

#Obtaining Traces
The first thing that one needs to do is obtain some traces to analyze. If you are using the scan software (utkscan, or [pixie_ldf_c](https://github.com/pixie16/pixie_scan)) you can extract the traces via the TraceExtractor class. Enable this class through the DetectorDriver node in the XML configuration file, and provide it with the type and subtype that it should plot. 

#Fitting the Trace
Now that you have some traces to fit you can fit them with [a trace fitting program](https://github.com/spaulaus/TraceFitting). This program is based on [ROOT](https://root.cern.ch/). As is the case in utkscan the waveform range is 
