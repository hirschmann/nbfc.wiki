Defines how fast the fan runs at different temperatures.

[[images/editor-fan-cfg-thresholds.png]][[images/editor-fan-cfg-thresholds-edit.png]]

Example:

```xml
<TemperatureThreshold>
  <FanSpeed>7.5</FanSpeed>
  <UpThreshold>63</UpThreshold>
  <DownThreshold>48</DownThreshold>  
</TemperatureThreshold>
```

***

#### FanSpeed

The fan speed in percent.  
Must be a floating point number between 0 and 100.
***

#### UpThreshold

NBFC will select a TemperatureThreshold as soon as the temperature exceeds its UpThreshold.  
Must be an integer (unit: degree Celsius).
***

#### DownThreshold

NBFC will select the next lower threshold as soon as the temperature falls below the DownThreshold.  
Must be an integer (unit: degree Celsius).
***