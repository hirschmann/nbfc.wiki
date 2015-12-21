Overrides the default algorithm to calculate fan speeds.

Example:
```xml
<FanSpeedPercentageOverride>
  <FanSpeedPercentage>0</FanSpeedPercentage>
  <FanSpeedValue>255</FanSpeedValue>
  <TargetOperation>ReadWrite</TargetOperation>
</FanSpeedPercentageOverride>
```
***
######FanSpeedPercentage
The fan speed in percent.<br>
Must be a floating point number between 0 and 100.
***
######FanSpeedValue
The fan speed value which will be written to [[WriteRegister|Basic-fan-configuration#writeregister]].
Must be an integer between 0 and 255.
***
######TargetOperation
Defines for which operations the speeds should be overridden.

Options:
- Read: if the value in the EC's [[ReadRegister|Basic-fan-configuration#readregister]] is equal to [[FanSpeedValue|Fan-speed-percentage-override#fanspeedvalue]], the corresponding percentage will not be calculated, but instead be set to [[FanSpeedPercentage|Fan-speed-percentage-override#fanspeedpercentage]]
- Write: if the target fan speed percentage is equal to [[FanSpeedPercentage|Fan-speed-percentage-override#fanspeedpercentage]], the corresponding value will not be calculated, but instead be set to [[FanSpeedValue|Fan-speed-percentage-override#fanspeedvalue]]
- ReadWrite: applies to both, read and write operations

***
####Screenshots
[[images/editor-fan-cfg-overrides.png]]
[[images/editor-fan-cfg-overrides-edit.png]]