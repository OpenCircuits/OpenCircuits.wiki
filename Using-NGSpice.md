# Team
* Evan Cama
* Andrew Barton
* Robert Hammond
# Resources
[NGSpice user manual](http://ngspice.sourceforge.net/docs/ngspice-manual.pdf)  
Important chapters: 19, 32

[NGSpice Shared Library](http://ngspice.sourceforge.net/shared.html)  
This contains a large number of links to numerous uses of the NGSpice library.  
The ones we are currently interested in are the C Language console applications. Clicking [this sourceforge link](http://ngspice.sourceforge.net/ngspice-shared-lib/ngspice_cb.7z) will automatically download these applications for you.  
You will also need the ngspice.dll file. [This](http://ngspice.sourceforge.net/ngspice-shared-lib/ngspice-sh_bin_win32.7z) is the sourceforge link for the 32-bit version, while [this](http://ngspice.sourceforge.net/ngspice-shared-lib/ng_start64_binaries.7z) is the sourceforge link for the 64-bit version.  

The ngspice_cb directory contains 2 methods of linking to the NGSpice library. Either you can link to the library dynamically during runtime, or you can link to it statically during compilation. For our methods, we will likely do the latter. This directory also contains convenient folders with Visual Studio project files, making it much easier to traverse these examples.