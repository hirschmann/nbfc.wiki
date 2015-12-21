Defines how fast the fan runs at different temperatures.

Example:
```xml
<TemperatureThreshold>
  <UpThreshold>69</UpThreshold>
  <DownThreshold>65</DownThreshold>
  <FanSpeed>65</FanSpeed>
</TemperatureThreshold>
```
***
######UpThreshold
NBFC will select a TemperatureThreshold as soon as the temperature exceeds its UpThreshold.<br>
Must be an integer (unit: degree Celsius).
***
######DownThreshold
NBFC will select the next lower threshold as soon as the temperature falls below the DownThreshold.<br>
Must be an integer (unit: degree Celsius).
***
######FanSpeed
The fan speed in percent.<br>
Must be a floating point number between 0 and 100.
***
####Screenshots
[[images/editor-fan-cfg-thresholds.png]]
[[images/editor-fan-cfg-thresholds-edit.png]]