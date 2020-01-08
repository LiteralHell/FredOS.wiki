In this tutorial you will learn how to compile your own FredOS floppy image from source.

**Windows**
To compile FredOS on Windows, follow these steps.

Step 1: Install Cygwin. Make sure to select the nasm (Netwide Assembler) package during installation. Cygwin can be found at [cygwin.com](https://www.cygwin.com/)

Step 2: Install QEMU. Follow the onscreen instructions to preform a standard installation. QEMU can be found at [qemu.org](https://www.qemu.org/)

Step 3: Download the FredOS source. It can be found on this GitHub repo. To test whether everything works, download the master branch.

Step 4: Unzip the FredOS zip file into your Cygwin home directory. This one should be pretty self explanitory. Cygwin home folders can typically be found in C:\cygwin64\home\

Step 5: Navigate into your FredOS folder using Cygwin. If you know Linux, this should be a cakewalk.

Step 6: Now for the fun part. Actually compiling FredOS!

Run these commands:
`nasm -f bin -o boot.bin boot.asm`

then run:
`dd status=noxfer conv=notrunc if=boot.bin of=boot.flp`

Step 7: After compiling the floppy, open Explorer, then navigate to your FredOS folder. Open another Explorer folder, and navigate to the directory you installed QEMU in. Drag boot.flp onto qemu-system-i386.exe.

Congratulations! You should now be running FredOS in QEMU! If you want to edit the code, open the boot.asm file and make your changes. After that, just compile it again.