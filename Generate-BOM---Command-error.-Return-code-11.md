# Problem

I have the bom.csv plug-in loaded and get the following error(s) when I generate a BOM list :

>    Run command:
>
>    xsltproc -o "E:/Program Files/KiCad/share/kicad/Projects/MEDIUM WAVE REFLEX RECEIVER/MEDIUM WAVE REFLEX RECEIVER" "E:/Program Files/KiCad/bin/scripting/plugins/bom_cvs.xsl" "E:/Program Files/KiCad/share/kicad/Projects/MEDIUM WAVE REFLEX RECEIVER/MEDIUM WAVE REFLEX RECEIVER.xml"  
>
>    Command error. Return code 11
>
>    Error messages:  
>    I/O error : Invalid argument  
>    I/O error : Invalid argument  
- - -

# Answer

It seems that xsltproc is sensitive in the first (output file) parameter only, the second and third parameters it accepts \ or /, and embedded spaces. "error 11" is an error specific to the output file.

If you do not use a path, you can have spaces in the name e.g.

> xsltproc.exe -o "my bom.csv" "C:\Program Files\KiCad\bin\scripting\plugins\bom_cvs.xsl" "c:/git_bobc/webradio/hardware/test_main/test main.xml"

If you use a path in the first parameter, it must use / and not contain spaces e.g

> xsltproc.exe -o "c:/temp2/mybom.csv" "C:\Program Files\KiCad\bin\scripting\plugins\bom_cvs.xsl" "c:/git_bobc/webradio/hardware/test_main/test main.xml"

Additionally, you **must** specify a filename for the output parameter, a directory is not enough

The following do **not** work

> xsltproc.exe -o "c:\temp2\mybom.csv" "C:\Program Files\KiCad\bin\scripting\plugins\bom_cvs.xsl" "c:/git_bobc/webradio/hardware/test_main/test main.xml"

> xsltproc.exe -o "c:\temp2\my bom.csv" "C:\Program Files\KiCad\bin\scripting\plugins\bom_cvs.xsl" "c:/git_bobc/webradio/hardware/test_main/test main.xml"

> xsltproc.exe -o "c:/temp2/my bom.csv" "C:\Program Files\KiCad\bin\scripting\plugins\bom_cvs.xsl" "c:/git_bobc/webradio/hardware/test_main/test main.xml"

* Tested on Windows 7

# Alternatives to xsltproc

Another option is to install a different XML processor, e.g. Saxon https://forum.kicad.info/t/bom-generation-in-new-kicad-windows/2282

Or use a Python tool to generate the BOM https://forum.kicad.info/t/kibom-python-bom-generation-tool/30381

Or generate a BOM from pcbnew Fabrication Outputs->BOM File