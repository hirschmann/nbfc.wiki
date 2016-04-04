NBFC comes with a EC probing tool: _ec-probe.exe_  
It allows you to read from and write to the [embedded controller](https://en.wikipedia.org/wiki/Embedded_controller)'s registers.  
This tool might be useful if you try to create a new config for an yet unsupported notebook model.

Input values are interpreted as decimal numbers by default.
Hexadecimal values may be entered by prefixing them with _0x_.

###Synopsis
usage: ec-probe.exe [--version] [--help] &lt;command&gt; [&lt;args&gt;]

###Commands
**dump**  
Dump all registers that are present in EC memory as hexadecimal table

**read** &lt;register&gt;  
Print the value of the given EC register number

**write** &lt;register&gt; &lt;value&gt; [-v|--verbose]  
Write the given value to the given EC register number  
If the verbose option is set, also read and print the updated value
 
###Examples
Dump all EC registers into a file: `ec-probe dump > dump.txt`
***
Write 0xFF to register 123: `ec-probe.exe write 123 0xFF`  
123 is interpreted as decimal number. 0xFF is interpreted as hexadecimal number.
***
Read from register 123: `ec-probe.exe read 123`  
Alternatively: `ec-probe.exe read 0x7B`
***