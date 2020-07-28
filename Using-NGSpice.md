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

# Compiling with Linux
[Compiling NGSpice, according to the manual](http://ngspice.sourceforge.net/docs/ngspice-manual.pdf#chapter.32)  
The manual gives a (probably) good explanation on how to compile NGSpice. For now, we are testing everything on 64-bit Linux. Instructions for other operating systems will be added in the future. What follows is just a set of additional notes when following along in the manual.  

- In general, required packages can automatically be installed in the terminal with `sudo apt install packageName`  
- Packages to install: ngspice, bison, flex, libx11-6, libx11-dev, libxaw7, libxaw7-dev, libfftw3-3, libreadline8, libreadline-dev, and gcc-multilib. If installing from git, also install autoconf, automake, and libtool.
- Link to the specific tarball folder [here](https://sourceforge.net/projects/ngspice/files/ng-spice-rework/32/ngspice-32.tar.gz/download). We may want to go through the tarball installation instead of using the Git, as the Git is still under development and may be unstable. The tarball is the official released distribution.
- When installing for a tarball, the manual gives a ./configure command to run. In addition to the flags listed, also include the flag --with-ngshared. This will actually create the shared library that we will need to use later. The command should look like `./configure --enable-xspice --disable-debug --with-readline=yes --with-ngshared`
- When running that ./configure command, you may get an error at the end of runtime that reads "configure: error: Couldn't find GNU readline headers." If this is the case, your system itself is missing the readline.h header. You may need the lib64readline-dev package.

Section 32.2.1 of the user manual explains building ngspice with MS Visual Studio.

[Where the package files are]
After you run `sudo make install`, the package's files will be installed in `/usr/local/bin`, `/usr/local/man`, `/usr/local/lib`, `/usr/local/share`, and `/usr/local/include`. The shared object file(s) `libngspice.so` is located in `/usr/local/lib`.  

[Linking the libngspice.so files]  
cd over to the folder /usr/local/lib and run the following commands:  
`file libngspice.so`  
`file libngspice.so.0.0.0`  

[Running the test program]
After installing ngspice, you can compile and run the test program of ngspice_cb. As mentioned in compile-linux-new.txt, you will have to run the following command in the `ngspice_cb` directory:  
`export LD_LIBRARY_PATH=/lib:/usr/lib:/usr/local/lib`  
For static linking of ngspice,  
`cd ng_shared_test_sl`  
`gcc main.c -m32 -Wall -s -lngspice -lpthread -ldl -o ./bin/Debug/ng_sh`  
This may give you a compilation error "unable to find -lngspice". To fix this, add the `-L` flag to the gcc command:  
`gcc main.c -L -m32 -Wall -s -lngspice -lpthread -ldl -o ./bin/Debug/ng_sh`  
Additionally, you may need to cd into ng_shared_test_dl/bin/Debug and run the command `sudo ln -s /usr/local/lib/libngspice.so.0.0.0 /usr/local/lib/libngspicelib.so`

# Compiling with MinGW32
To install MinGW, navigate to mingw.org/wiki/Getting_Started and follow the instructions up to and including the "After Installing You Should ..." section. Read everything very carefully. You will also want to install msys, the command line interface for MinGW (this part is explained in the same guide).  

To install MSYS32, this [guide](https://github.com/orlp/dev-on-windows/wiki/Installing-GCC--&-MSYS2) is very helpful.  
```
pacman -S gcc libtool autoconf automake bison git make
git clone git://git.code.sf.net/p/ngspice/ngspice
cd ngspice
./compile_min_shared.sh
```
You may get an error "unknown type name CRITICAL_SECTION", which I do not know how to fix as of this moment.