# Introduction
Utkscan requires a configuration file. This guide will walk you through all of the various nodes that can be present 
in the file. 

# Configuration Node
This is the opening of the XML file. The configuration node is the root node for the file. If the configuration node 
is missing, then the entire thing goes belly up.
## Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration>
    <!-- All of the other nodes must go within this node -->
</Configuration>
```

# Author Node
This node is not used by the software in any way. This node simply serves as a record of who to ~~blame~~ contact in 
the event that you want to use this configuration file. The date, if kept current, can serve as a fingerprint for how
 out of date you might be. 
 
## Example
```xml
<Author>
    <Name>S. V. Paulauskas</Name>
    <Email>stanpaulauskas AT gmail DOT com</Email>
    <Date>June 4, 2017</Date>
</Author>
```
# Description Node
This node contains a description of your experiment. You can add all kinds of information into this node that you may
 want to keep associated with this configuration file. 
 
## Example
```xml
<Description>
A timing setup to measure time difference between two pulser signals
</Description>
```

# Global Node
The Global node contains only three options. The Revision and EventWidth nodes are both critical nodes, and the 
program will throw an `invalid_argument` if they are missing. 

## Fields
### Revision **REQUIRED**
This node has an attribute called `value` that can take any value of A, D or F. This should match the format of the 
data that you are attempting to analyze.

### EventWidth **REQUIRED**
EventWidth has two attributes: `unit` and `value`. The `unit` can be s, ms, us or ns. `value` can 
take any positive floating point value. 

### HasRaw
This will enable or disable plotting of the raw histograms 1-1900 in the DAMM histogram. You will still get most of 
the 1800 IDs since they are always useful. It has a single attribute, ```value```, which is a boolean. 

## Example
```xml
<Global>
    <Revision version="F"/>
    <EventWidth unit="s" value="1e-6"/>
    <HasRaw value="true"/>
</Global>
```
# Reject Node
The Reject node sets rejection regions for the data. More than one rejection region can be defined. The values are 
always provided in **seconds**. Any events that arrive within the specified time windows will be ignored and skipped 
by the analysis. They will still be unpacked.

## Example
```xml
<Reject>
   <Time start="300" end="500"/>
   <Time start="10000" end="16000"/>
</Reject>
```
# DetectorDriver Node
The DetectorDriver node setups the main trace analysis, detector processing, and experiment specific processing. It 
is one of the most important nodes if you want to do any complicated analysis. There are two children `Processor`
 and `Analyzer`. Analyzers are responsible for performing trace analysis. Processors perform detector specific 
 analysis (ex. VANDLE or DSSD). A subset of processors are dedicated to experiment specific analysis.

## List of known Processors:
* BetaScintProcessor
  * gamma_beta_limit = "200.e-9"
  * energy_contraction = "1.0"
* CloverProcessor
  * optional attributes and their default values:
    * gamma_threshold="1.0"
    * low_ratio="1.0"
    * high_ratio="3.0"
    * sub_event="100e-9"
    * gamma_beta_limit="200e-9"
    * gamma_gamma_limit="200e-9"
    * cycle_gate1_min="0.0"
    * cycle_gate1_max="0.0"
    * cycle_gate2_min="0.0"
    * cycle_gate2_max="0.0"
* CloverCalibProcessor
  * optional attributes and their default values:
    * gamma_threshold="1.0"
    * low_ratio="1.0"
    * high_ratio="3.0"
* DoubleBetaProcessor
* GeProcessor
* Hen3Processor
* IonChamberProcessors
* LiquidScintProcessor
* LogicProcessor
    * double_stop="False"
    * double_start="False"
* NeutronScintProcessor
* PositionProcessor
* SsdProcesssor
* TeenyVandleProcessor
* TemplateProcessor
* VandleProcessor (if no types given defaults to small)
  * Mandatory attributes and their defaults:
    * types="small" (comma separated list containing small, medium, or large)
  * Optional attributes
    * offset="1000." - Sets the offset for DAMM histograms
    * res="2." - Sets the resolution of DAMM histograms 
    * NumStarts="1" - Sets the number of starts that are necessary to plot properly
    * compression="1." - Sets the compression factor for the QDC.
* RootProcessor

## List of known Analyzers:
**Note: If the Cfd, Fitting or WaaAnalyzers are defined you must also include the WaveformAnalyzer.**

* CfdAnalyzer
* FittingAnalyzer
  * Required Argument: type="XXX" where XXX = gsl or root
* TraceFilterAnalyzer
* TauAnalyzer
* TracePlotter
* TraceExtractor
* WaaAnalyzer
* WaveformAnalyzer

## Example
``` xml
<DetectorDriver>
    <Analyzer name="WaveformAnalyzer"/>
    <Analyzer name="FittingAnalyzer" type="gsl"/>
    <Processor name="TemplateProcessor"/>
    <Processor name="GeProcessor"/>
    <Processor name="TemplateExpProcessor"/>
</DetectorDriver>
```

# Map Node
The map node is most likely the most important node contained in the configuration file. Use it to map Module/Channel 
combinations to a specific type/subtype of detector. There are quite a number of options here and this can be the 
biggest source of headaches for users. Read this section carefully and let us know if you find any errors.  
 
The Map node has one optional attribute, `verbose`, which is a boolean. If this attribute is omitted then the 
verbosity will default to `false`. Setting `verbose="true"` will output all Modules/Channels defined in the 
Map node along with their calibrations and settings.

## Example
```xml
<Map verbose="true">
 <!-- All of the Modules and channels will get defined in here. -->
</Map>
```

## Module Node
There is one recognized child, `Module`. The Module node has three attributes : `number`, `frequency`,
and `firmware`. `Number` represents the number of the module in the system (zero counting). For example, the 
module in Slot 2 of the crate will be `number="0"`. `Frequency` is the module's sampling frequency, i.e. 250 
MS/s for Rev F. Finally, `firmware` is the version of the firmware that was loaded into the module, ex. 30474. If 
`firmware` and `frequency` are omitted. Then you **must** specify the firmware and frequency from the command 
line. To reiterate, you should either specify the `firmware` and `frequency` for **all** modules in the 
configuration file or specify the values in the command line. For known values of the Frequency and Firmware please 
see [this page](pixie-firmware-information)

### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| number    |    None       |     Y     | Number of the module in the system. |
| firmware  |    None       |     N     | Firmware loaded on the module |
| frequency |    None       |     N     | Sampling ADC frequency of the module  |

## Example
```xml
<Module number="0" frequency="" firmware="">
 <!-- All of the channels will go here. -->
</Module>
```

## Channel Node
`Module` has a single recognized child, `Channel`. `Channel` has four attributes: `number`, `type`, 
`subtype`, and `tags`. The first three attributes are required. `tags` is an optional attribute that can 
be used to enable special behavior. You can use any combination of type/subtype in the channel specifications, there is 
no restriction. Only certain types/subtypes are able to be processed by the predefined processors. Please see the 
[Detector Driver](#detectordriver-node) section for more information on the types that the Processors can process.

### Attributes 
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| number    |     None      |     Y     | The physical channel number. |
| type      |     None      |     Y     | Detector type to use for analysis. |
| subtype   |     None      |     Y     | Detector subtype to use for analysis. |
| tags      |     None      |     N     | Tags for special processing. |

**NOTE1: There is a special type/subtype combination ignore:ignore that will cause the channel to be ignored in the 
analysis. **
**NOTE2: The `start` tag notifies the VandleProcessor that this channel will be used for ToF analysis.**

### Energy Calibrations
Energy calibrations are used to calibrate the on-board energy, which is stored in the private variable 
XiaData::energy_. Omitting this node assumes no calibration, and the calibration will return 0. The function 
coefficients **must** be input in ascending power order. 

#### Attributes
This node has three attributes: ```model```, ```min```, and  ```max```. Min and max are optional attributes. If the 
limits  are not provided a range of [0,inf] will be assumed. Multiple ranges can be defined, and they can overlap. If 
ranges overlap then we use the first defined model. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
|  model    |      None     |     Y     | The calibration model that you want. Choose from the list below. |
|  min      |       0       |     N     | The low bound for the calibration. |
|  max      |      inf      |     N     | The upper bound for the calculation. |

#### Models
| Name       | Free Params | Equation      | Notes |
|------------|:-----------:|:-------------:|-------|
| linear     |      2      | ![eqn:line]   |       |
| quadratic  |      3      | ![eqn:quad]   |       |
| cubic      |      4      | ![eqn:cube]   |       |
| polynomial |      n      | ![eqn:poly]   | Generalized version of first 3; can be slowwww |
| hyplin     |      3      | ![eqn:hyplin] | Suitable for low energy calibrations  |

[eqn:line]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x
[eqn:quad]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x%2Ba_2*x^2
[eqn:cube]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x%2Ba_2*x^2%2Ba_3*x^3
[eqn:poly]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x...a_n*x^n
[eqn:hyplin]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0/x%2Ba_1%2Ba_2*x

#### Example
```xml
<Calibration model="quadratic" min="0" max="100">
    -0.912 0.625 1.2390e-5
</Calibration>
```

### Walk Calibrations
Walk calibrations adjust for time walk in the on-board trigger filter. If you are performing timing using the trigger 
filter or the high resolution timing then you should consider a walk correction. Omitting this node assumes no 
calibration, and the calibration will return 0. The function coefficients **must** be input in ascending power order. 

These models expect times to be in pixie "natural" units, i.e. clock-ticks. 

#### Attributes
This node has three attributes: ```model```, ```min```, and  ```max```. Min and max are optional attributes. If the 
limits  are not provided a range of [0,inf] will be assumed. Multiple ranges can be defined, and they can overlap. If 
ranges overlap then we use the first defined model. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
|  model    |      None     |     Y     | The calibration model that you want. Choose from the list below. |
|  min      |       0       |     N     | The low bound for the calibration. |
|  max      |      inf      |     N     | The upper bound for the calculation. |

#### Models
| Name | Free Params | Equation      | Notes |
|------|:-----------:|:-------------:|-------|
| A    |      5      | ![eqn:A]  | Derived for Clovers/Betas in 85,86Ga exp. |
| B1   |      4      | ![eqn:B1] | For low energy Clovers/Beta in 93Br |
| B2   |      2      | ![eqn:B2] | For mid-high energy Clovers/Beta in 93Br |
| VS   |      0      |           | For use with vandle/small w/ "default" fit parameters, Rev F |
| VD   |      0      |           | For use with vandle/small w/ "default" fit parameters, Rev D  |

[eqn:A]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1/(a_2%2Bx)%2Ba_3*exp(-x/a_4)
[eqn:B1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2B(a_1%2Ba_2/(x%2B1))*exp(-x/a_4)
[eqn:B2]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*exp(-x/a_2)

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
<WalkCorrection model="A">
    2.322 12487.727 432.257 19.268 140.189
</WalkCorrection>
</Channel>
```

### Trace Node
This node contains information related to trace analysis. The WaveformAnalyzer uses this information to perform its 
calculations. 
 	 
#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| delay               | None | Y | Tells us where we should start looking for the waveform. **Units are Samples.** |
| DiscriminationStart |  3   | N | Where we should start our secondary sum of the waveform for discrimination. |
| baselineThreshold   |  3   | N | The threshold for the standard deviation of the baseline for trace rejection. |
| RangeLow            |  5   | N | This is the low range for the waveform measured from the maximum. |
| RangeHigh           | 10   | N | This is the high range for the waveform measured from the maximum. |

**NOTE : The waveform range is defined as [MaxPosition - Low, MaxPosition + High].**

### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Trace delay="" baselineThreshold="" RangeLow="" RangeHigh=""/>
</Channel>
```

### Fit Node
This node contains information necessary for the high resolution fitting of traces. I recommend only the 
[Vandle Timing Function](http://www.sciencedirect.com/science/article/pii/S0168900213015672). Be warned that the 
paper has a typo and the actual function is as follows. 
![func:vandletiming]

[func:vandletiming]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=
 
#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| beta      | 0.254373      |     N     | The first parameter for the fitting function. |
| gamma     | 0.208072      |     N     | The second parameter for the fitting function. |

### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Fit beta="0.254373" gamma="0.208072"/>
</Channel>
```

### Cfd Node
This node provides the arguments necessary for CFD analysis of traces. You can learn more about how CFDs work 
[here](https://jrm.phys.ksu.edu/Resource/Pubs/CFD/CFD.html).

#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| f         | 0.8           |     N     | The fraction for scaling the CFD. |
| d         | 1             |     N     | The delay of the CFD |
| l         | 0             |     N     | Not currently used. |

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Cfd f="125" d="125" l="10"/>
</Channel>
```

### Filter Node
This node provides information necessary for trace filtering. The two children `Trigger` and `Energy` must be defined. 
They each have the same arguments `l`, `g`, and `t`. These arguments must be provided in units of ns.   

#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| l         | 100           |     Y     | Risetime to use for the filter. |
| g         | 100           |     Y     | Flattop for the filter. |
| t         | 1             |     Y     | Threshold (Trigger) or Tau (Energy) of the filter. |
| unit      | ns            |     N     | Used just to remind the user of the units. |

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Filter>
        <Trigger l="125" g="125" t="10" unit="ns"/>
        <Energy l="300" g="300" t="50" unit="ns"/>
    </Filter>
</Channel>
```

## Putting them all together
```xml
<Map verbose_map="True" verbose_calibration="True" verbose_walk="True">
    <Module number="0" frequency="250" firmware="30474">
        <Channel number="0" type="ge" subtype="clover_high">
            <Calibration model="quadratic" min="0" max="100"> -0.912 0.625 1.2390e-5 </Calibration>
            <Calibration model="linear" min="100"> 0.1 0.515 </Calibration>
            <WalkCorrection model="A"> 2.322 12487.727 432.257 19.268 140.189 </WalkCorrection>
            <Filter>
                <Trigger l="125" g="125" t="10" unit="ns"/>
                <Energy l="300" g="300" t="50" unit="ns"/>
            </Filter>
        </Channel>
        <Channel number="1" type="beta_scint" subtype="beta" tags="start"> 
            <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
            <Cfd f="0.8" d="1" l="0"/>    
        </Channel>
        <Channel number="2" type="vandle" subtype="medium" tags="left"> 
            <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
            <Fit beta="0.254373" gamma="0.208072"/>
        </Channel>
        <Channel number="3" type="vandle" subtype="medium" tags="right"> 
           <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
           <Fit beta="0.254373" gamma="0.208072"/>
           You can also add notes like this, that the program will ignore. 
        </Channel>
    </Module>
</Map>
```

# TimeCalibration Node
We use time calibrations to calibrate the VANDLE ToF spectra. These calibrations are discussed in more detail on the 
[[Time Calibrations]] page. If there is a request for a bar that doesn't have a calibration the calibration will 
return 0. 

```xml
<TimeCalibration verbose_timing="False">
    <Vandle>
        <small>
            <Bar number="25" lroffset="" z0="" xoffset="" zoffset="">
                <TofOffset location="" offset=""/>
            </Bar>
        </small>
    </Vandle>
</TimeCalibration>
```

# Vandle Node
This node contains information that's only useful to the VandleProcessor.

**NOTE: There is currently no error checking on the units for these parameters.** 

## Children:
* **SpeedOfLightSmall** - Speed of light in a small VANDLE module in cm/ns
* **SpeedOfLightMedium** - Speed of light in a medium VANDLE module in cm/ns
* **SpeedOfLightBig** - Speed of light in a big VANDLE module in cm/ns
	 
## Example
```xml
<Vandle>
    <SpeedOfLightBig unit="cm/ns" value="15.22998"/>
    <SpeedOfLightMedium unit="cm/ns" value="15.5"/>
    <SpeedOfLightSmall unit="cm/ns" value="12.65822"/>
</Vandle>
```

# TreeCorrelator Node
Editor's note: This section needs to be updated and expanded for clarity.

Create here tree of correlations for the experiment. The root element of . Basic places are created automatically 
from entries in the Map section using type_subtype_location pattern.

Each <Place> element has a following attributes:

## Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| name        | None        |     Y     | Tokens are separated by '_'. The last token is an int (X)  or a range (Y-Z) |
| type        | See Notes   |     N     | A type from the following table. Missing or empty ("") type assumes it exists. |
| replace     | false       |     N     | Will replace an existing place with the one defined here. |
| fifo        | 2           |     N     | Depth of the place's FIFO. |
| low_limit   | ns          |     N     | Required for PlaceThreshold and PlaceThresholdOR, defines lower threshold limit. |
| high_limit  | ns          |     N     | Required for PlaceThreshold and PlaceThresholdOR, defines upper threshold limit. |
| coincidence | true        |     N     | Defines what type of relationship with the parent node.  |
| init        | false       |     N     |  |
| coincidence | true        |     N     |  |
| reset       | true        |     N     |  |

## Known Types
| Type | Description | 
|------|-------------|
| PlaceDetector | A place that defines either a physical or virtual detector type. |
| PlaceThreshold | A place whose children are only added to the FIFO if they fall in the threshold range. |
| PlaceOR | A place that is a logical OR between all children. |
| PlaceAND | A place that is a logical AND between all children. |
| PlacePlaceThresholdOR | A place that is a combination of an OR and Threshold. |
| PlaceCounter | A place that simply counts when the children are present. |

**NOTE: There may be places missing from this list.**

```xml
<TreeCorrelator name="root" verbose="False">
    <Place type="PlaceOR" name="Beta" fifo="10">
        <Place type="PlaceThreshold" name="template_start_0" low_limit="10.0" high_limit="16382" fifo="5" replace="true"/>
    </Place>

    <Place type="PlaceOR" name="Gamma">
        <Place type="PlaceOR" name="Clover0">
            <Place type="PlaceThreshold" name="ge_clover_high_0-3" low_limit="20.0" high_limit="99999" replace="true"/>
        </Place>
    </Place>

    <Place type="PlaceAND" name="GammaWOBeta">
        <Place type="" name="Gamma" coincidence="true"/>
        <Place type="" name="Beta" fifo="10" coincidence="false"/>
    </Place>

    <Place type="PlaceDetector" name="TapeMove" reset="false"/>
    <Place type="PlaceDetector" name="Beam" reset="false"/>
    <Place type="PlaceDetector" name="Cycle" reset="false"/>
</TreeCorrelator>
```

# Notebook Node
Configuration of Notebook object that saves handy notes (things that are not easy to present on graph e.g. single 
event details). 

## Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| file      |    None       |     Y     | File name that you want to write to. |
| mode      |    a          |     N     | 'a' for append, 'r' for replace |

```xml
<NoteBook file='notes.txt' mode='a'/>
```
