Example:
```xml
<NotebookModel>HP ProBook 6465b</NotebookModel>
<Author>Stefan Hirschmann</Author>
<EcPollInterval>6000</EcPollInterval>
<ReadWriteWords>false</ReadWriteWords>
<CriticalTemperature>75</CriticalTemperature>
```
***
######NotebookModel
The notebook model as described in your BIOS.<br>
You can get the model either via NBFC Config Editor (Windows) or via `sudo dmidecode | grep Product` (Linux).
***
######Author
The author of the config file.
Enter whatever you want.
***
######EcPollInterval
Defines how often NBFC polls the EC for changes (in milliseconds).<br>
If this value is below 100, it will be ignored and instead be set to 100.
***
######ReadWriteWords
If `true`, NBFC will combine two 8bit registers to one 16bit register when reading or writing to the EC.<br>
Does not apply for [[Register write configuration]]!<br>
For most notebooks this should be set to `false`.
***
######CriticalTemperature
If the temperature exceeds this threshold, NBFC will ignore all [[Temperature threshold]] elements and set the fan to 100% until the temperature drops below (CriticalTemperature - 15).<br>
Must be an integer (unit: degree Celsius).
***
####Screenshots
[[images/editor-basic-cfg.png]]