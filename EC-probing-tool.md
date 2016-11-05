(available since version 1.4.2)

NBFC comes with a EC probing tool: _ec-probe.exe_  
It allows you to read from and write to the [embedded controller](https://en.wikipedia.org/wiki/Embedded_controller)'s registers.  
This tool might be useful if you try to create a new config for an yet unsupported notebook model.

Input values are interpreted as decimal numbers by default.
Hexadecimal values may be entered by prefixing them with _0x_.

### Synopsis

usage: ec-probe.exe [--version] [--help] &lt;command&gt; [&lt;args&gt;]

### Commands

**dump**  
Dump all EC registers as hexadecimal table.

**read** &lt;register&gt;  
Read the value of a EC register.  
Register range: 0-255

**write** &lt;register&gt; &lt;value&gt; [-v|--verbose]  
Write a value to a EC register.
If the _verbose_ option is set, also read and print the updated value.  
Register range: 0-255  
Value range: 0-255
 
### Examples

Dump all EC registers into a file: `ec-probe.exe dump > dump.txt`
***
Write 0xFF to register 123: `ec-probe.exe write 123 0xFF`  
123 is interpreted as decimal number. 0xFF is interpreted as hexadecimal number.
***
Read from register 123: `ec-probe.exe read 123`  
Alternatively: `ec-probe.exe read 0x7B`
***