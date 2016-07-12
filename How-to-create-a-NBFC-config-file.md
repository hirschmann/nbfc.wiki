- config files are an important part of NBFC
- define how NBFC interacts with the EC
- EC is a chip on you notebook's mainboard which controls power management, buttons, fans, etc.
- link to NBFC config specs: [[Structure-of-a-NBFC-config-file]]

- 3 steps of creating a config
- before you go on: easiest way to create a new config is to base it on existing one
- not a step by step guide!

###1. Find the datasheet for your EC
- since EC controls fans: find out how your EC works
- what is EC?
- https://en.wikipedia.org/wiki/Embedded_controller 
- http://www.intel.com/content/dam/www/public/us/en/documents/white-papers/controller-usage-low-power-designs-paper.pdf)
- no standard :(
- unfortunately often no datasheet publicy available

###2. Parse DSDT
- as example for what you have to search for:
- an extract of the DSDT of a HP ProBook 6465b
- how to read ASL (ACPI source language): ACPI specs chapter 19
- http://www.uefi.org/specifications
- DSDT editor (upload)
- Editor: file-->extract DSDT (may take a minute)

```asl
Device (LPCB)       // Low Pin Count bus
{
	// ...
	Device (EC0)    // embedded controller 0
	{
		// ...
		OperationRegion (ECRM, EmbeddedControl, 0x00, 0xFF)
		Field (ECRM, ByteAcc, NoLock, Preserve)
		{
			// ...
			Offset (0x2E), 
			FRDC,   8,      // fan read cycle
			FTGC,   8,      // fan target cycle
			PLTP,   8, 
			// ...
		}
		// ...
	}
	// ...
}
```
- EC connected to LPC bus
- https://en.wikipedia.org/wiki/Low_Pin_Count

What I found out:
[[ReadWriteWords|Basic-configuration#readwritewords]]: false, because register width = 8 bit (1 byte)
[[ReadRegister|Basic-fan-configuration#readregister]]:  0x2E = 46 (decimal)
[[ReadRegister|Basic-fan-configuration#writeregister]]: 0x2E + 1 byte = 47 (decimal)

###Trial & error
- http://rweverything.com/
- [[EC-probing-tool]]
- RW Everything screenshots

####If you don't know read/write registers
- if you already know, ignore this chapter
- RW and ec-probe can diff
- diff between temp. ow and temp. high
- trial & error

####Find min/max values
- write to write register: check if fan reacts
- check if read register changes
- try to fin min/max
- if fan does react and stays at speed: find a way to reset
- if fan reacts and does not stay at speed: find a way to set to manual control