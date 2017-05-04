[[Config files|Structure-of-a-NBFC-config-file]] are a integral part of NBFC, because they define how NBFC interacts with your notebook's [embedded controller (EC)](https://en.wikipedia.org/wiki/Embedded_controller). The EC, among other things, monitors your system's temperatures and controls the fan(s). It usually sits on the motherboard or is integrated into a [Super I/O chip](https://en.wikipedia.org/wiki/Super_I/O) and is connected to the Southbridge via the [Low Pin Count (LPC) bus](https://en.wikipedia.org/wiki/Low_Pin_Count).  
If you want to learn more about the EC in general, this [paper by Intel](http://www.intel.com/content/dam/www/public/us/en/documents/white-papers/controller-usage-low-power-designs-paper.pdf) and the [ACPI specifications](http://uefi.org/specifications) (ch. 12) might be helpful.

In order to create a working NBFC config you have to find out how the EC in your notebook model works, especially which EC registers allow you to control your notebook's fan(s).

Most important registers you should look for:

- A register which allows you to control the fan. In a NBFC config this is called [[WriteRegister|Basic-fan-configuration#writeregister]].
- A register which holds the current fan speed. In a NBFC config this is called [[ReadRegister|Basic-fan-configuration#readregister]]. This one may be equal to the [[WriteRegister|Basic-fan-configuration#writeregister]].
- On some ECs you have to find a register which allows you to set the fan control mode from *automatic* (= controlled by the EC's firmware) to *manual*, otherwise the EC will ignore or overwrite external input.

In the following chapters I will describe different ways of how to gather information about the EC and how to finally create a working NBFC config:

1. [[Search for datasheets or configs of similar notebooks]]
2. [[Analyze your notebook's DSDT]]
3. [[Probe the EC's registers]]
4. [[Create-a-NBFC-config]]
