You can find an example of an R tool via a screen cast at http://screencast.g2.bx.psu.edu/toolIntegration/ This screen cast also shows how to integrate your tool into Galaxy. The file that the screen cast creates can be found at galaxy-dist/tools/plotting/xy_plot.xml.

When you add a tool, you'll need to make an XML file. The full documentation for supported tags in Galaxy can be found here: http://wiki.g2.bx.psu.edu/Admin/Tools/Tool%20Config%20Syntax

Important tags are:
*    tool: http://wiki.g2.bx.psu.edu/Admin/Tools/Tool%20Config%20Syntax#A.3Ctool.3E_tag_set
*    inputs: Consists of all tag sets that define the tool's input parameters.
*    param: Makes the select boxes, text fields, etc for your parameters. http://wiki.g2.bx.psu.edu/Admin/Tools/Tool%20Config%20Syntax#A.3Cparam.3E_tag_set 