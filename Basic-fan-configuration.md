Example:
```xml
<ReadRegister>46</ReadRegister>
<WriteRegister>47</WriteRegister>
<MinSpeedValue>88</MinSpeedValue>
<MaxSpeedValue>48</MaxSpeedValue>
<ResetRequired>true</ResetRequired>
<FanSpeedResetValue>255</FanSpeedResetValue>
<FanDisplayName>CPU fan</FanDisplayName>
```
***
######ReadRegister
The register from which NBFC reads the fan speed.<br>
Must be an integer between 0 and 255.

Note: [[ReadRegister|https://github.com/hirschmann/nbfc/wiki/Basic-fan-configuration#readregister]] and [[WriteRegister|https://github.com/hirschmann/nbfc/wiki/Basic-fan-configuration#writeregister]] may be equal.
***
######WriteRegister
The register which NBFC uses to control the fan.<br>
Must be an integer between 0 and 255.
***
######MinSpeedValue
The value which puts the fan to the lowest possible speed (usually this stops the fan).<br>
Must be an integer between 0 and 255 (or 0 and 65535 if [[ReadWriteWords|https://github.com/hirschmann/nbfc/wiki/Basic-configuration#readwritewords]] is `true`).

Note: [[MinSpeedValue|https://github.com/hirschmann/nbfc/wiki/Basic-fan-configuration#minspeedvalue]] must not necessarily be smaller than [[MaxSpeedValue|https://github.com/hirschmann/nbfc/wiki/Basic-fan-configuration#maxspeedvalue]].
***
######MaxSpeedValue
The value which puts the fan to the highest possible speed.<br>
Must be an integer between 0 and 255 (or 0 and 65535 if [[ReadWriteWords|https://github.com/hirschmann/nbfc/wiki/Basic-configuration#readwritewords]] is `true`).
***
######ResetRequired
Defines if the EC should be reset before the service is shut down.
***
######FanSpeedResetValue
Defines the value which will be written to [[WriteRegsiter|https://github.com/hirschmann/nbfc/wiki/Basic-fan-configuration#writeregister]] to reset the EC.<br>
Must be an integer between 0 and 255 (or 0 and 65535 if [[ReadWriteWords|https://github.com/hirschmann/nbfc/wiki/Basic-configuration#readwritewords]] is `true`).
***
######FanDisplayName
A name for the fan. Useful to differentiate between multiple fans.<br>
If this element is empty, the fan gets a default name (e.g. Fan #1).
***
####Screenshots
[[images/editor-fan-cfg-basic.png]]