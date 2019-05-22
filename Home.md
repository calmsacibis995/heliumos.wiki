Welcome to the pjd-os wiki!

PJD OS is an operating system made by Missileboi(me).

Installition procedure:

On your computer:
1.Download the pjdos.zip package from the releases tab.
2.Install Windows XP in a virtual machine.(in VMware,Virtualbox,etc.I recomend VMware because it has the ability to mount the virtual disk to your PC.).
3.Transfer the file you downloaded to the VM.

On the Windows XP VM:
1.Extract the content of the zip file you download to your desktop.
2.Incert to the VM a floppy disk image.
3.Type the following commands in the command prompt window:
cd desktop
debug
n boot.bin
l 0
w 0 0 0 1
quit
copy kernel.bin a:\
exit
4.Drag the features folder and programs folder to the floppy disk.
5.Restart the VM.
6.If you use VMware press ESC key when the VM is POSTing to bring the boot menu.
7.Select "External Devices" and press Enter.
8.PJD OS has booted up!