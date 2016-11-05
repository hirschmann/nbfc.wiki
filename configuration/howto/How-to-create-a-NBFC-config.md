[[Config files|Structure-of-a-NBFC-config-file]] are a integral part of NBFC, because they define how NBFC interacts with your notebook's [embedded controller (EC)](https://en.wikipedia.org/wiki/Embedded_controller). The EC monitors your system's temperatures and controls the fan(s). It usually sits on the motherboard or is integrated into a [Super I/O chip](https://en.wikipedia.org/wiki/Super_I/O) and is connected to the Southbridge via the [Low Pin Count (LPC) bus](https://en.wikipedia.org/wiki/Low_Pin_Count).  
If you want to learn more about the EC in general, this [paper by Intel](http://www.intel.com/content/dam/www/public/us/en/documents/white-papers/controller-usage-low-power-designs-paper.pdf) and the [ACPI specifications](http://uefi.org/specifications) (ch. 12) might be helpful.

In order to create a working NBFC config you have to find out how the EC in your notebook model works, especially which EC registers allow you to control your notebook's fan(s). In the following chapters I will describe different ways of how to gather information about the EC:

- [[Search-for-datasheets-or-configs-of-similar-notebooks]]
- [[Analyze-your-notebook's-DSDT]]
- [[Monitor-the-EC's-registers]]

In the final chapter I will show you how to create a working config of the information you've gathered:

- [[Create-a-NBFC-config]]