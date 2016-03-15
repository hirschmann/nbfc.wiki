Allows to write to any EC register.

[[images/editor-register-write-cfg.png]] [[images/editor-register-write-cfg-edit.png]]

Example:
```xml
<RegisterWriteConfiguration>
  <WriteMode>Set</WriteMode>
  <WriteOccasion>OnInitialization</WriteOccasion>
  <Register>38</Register>
  <Value>28</Value>
  <ResetRequired>true</ResetRequired>
  <ResetValue>0</ResetValue>
  <ResetWriteMode>Set</ResetWriteMode>
  <Description>Fake thermal zone temperature</Description>
</RegisterWriteConfiguration>
```
***
######WriteMode
Defines how the value will be written.

Options:
- Set: overwrites the register with the specified value (register = value)
- And: performs a binary AND operation (register = register & value)
- Or: performs a binary OR operation (register = register | value)

***
######WriteOccasion
Defines when the value should be written.

Options:
- OnInitialization: writes the value once upon initialization [unclear when "upon initialization" occurs. Is it a) NBFC startup, b) NBFC service activation, c) application of a changed NBFC profile, d) all of the above, e) none of the above, f) other? Please clarify.]
- OnWriteFanSpeed: writes the value everytime the fan speed is set

***
######Register
The register which will be manipulated.<br>
Must be an integer between 0 and 255.
***
######Value
The value which will be written.<br>
Must be an integer between 0 and 255.
***
######ResetRequired
Defines if the register should be reset before the service is shut down.
***
######ResetValue
The value which will be written upon reset.
***
######ResetWriteMode
See [[WriteMode|Register-write-configuration#writemode]].
Will only be applied on reset.
***
######Description
A short description of what effect the RegisterWriteConfiguration will have.
***