The Xar-Trek binary generation assumes that the application was correctly implemented on Popcorn Linux.

It is not necessary to modify any source files to use Xar-Trek. The folder [Xar-Trek-Examples](https://github.com/ssrg-vt/popcorn-compiler/tree/xar-trek/Xar-Trek-Examples)contains two applications (face detection; digit recognition) that can be used to check the tool.




Compile all applications using Popcorn (without migration)  
The Makefile template can be found at Xar-Trek-Scripts

Create the folder xar-trek-app

Copy each application folder to xar-trek-app

Copy all files from Xar-Trek-Scripts to xar-trek-app

Edit "xar-trek.cfg" file accordingly (see comments embedded in the file)

Execute "Xar-Trek-Run.sh"

The x86 and ARM binaries will be stored at /xar-trek-app/Xar-trek-BIN

