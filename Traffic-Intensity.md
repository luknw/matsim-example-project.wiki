### Traffic Intensity Metrics

1. the number of vehicles leaving a link in a time window to its capacity
2. current density understood as a number of vehicles in each link to its capacity (or average over some chosen period)
3. average delays on links (how long it took to pass the link comparing to the time set in the configuration - length/free speed ) over some period


### Automated Measurements

1. MatSim has a module responsible for gathering statistics: _org.matsim.analysis.LinkStatsControlerListener.class_. The metric used to measure intensity over links is volume understood as a number of vehicles leaving given link in a period. Measurements are provided by _org.matsim.analysis.LinkStatsControlerListener.VolumesAnalyzer.class_, by default, time buckets are set to 1h (3600s) but their size can be configured. 
2. To obtain information about the vehicles' density in the links we created _org.matsim.intensity.DensityMonitor.class_. It's implemented similarly to VolumesAnalyzer as an event handler listening for LinkEnterEvent and LinkLeaveEvent. It collects information about average and instant density within a single iteration.  
3. The idea of measuring intensity by comparing the average speed of the vehicles in the link comes from the example from _matsim.signals_ library _SimpleResponsiveSignal.class_. Our implementation will be provided soon. 

### Evaluation

To be able to evaluate intensity (for the purpose of adaptive traffic lights management)  metrics can be used as they are or intensity can be sampled over time and their tendency can be examined.
Our implementations of SignalControllers will come soon. 