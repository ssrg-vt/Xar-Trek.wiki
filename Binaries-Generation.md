The Xar-Trek binary generation assumes that the application was correctly implemented on [Popcorn Linux](https://github.com/ssrg-vt/popcorn-kernel/wiki).

It is not necessary to modify any source files to use Xar-Trek. The folder [Xar-Trek-Examples](https://github.com/ssrg-vt/popcorn-compiler/tree/xar-trek/Xar-Trek-Examples) contains two applications (face detection; digit recognition) that can be used as test cases.

Create the folder xar-trek-app

Copy each application folder to xar-trek-app

Copy all files from Xar-Trek-Scripts to xar-trek-app

Edit "xar-trek.cfg" file accordingly (see comments embedded in the file)

Execute "Xar-Trek-Run.sh"

The x86 and ARM binaries will be stored at /xar-trek-app/Xar-trek-BIN

