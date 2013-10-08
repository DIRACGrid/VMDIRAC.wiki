=======================
Users FAQs
=======================

### In order to install my software stack, I have to do wget first (to download on your cloud machine), and than run a python script that install it on the machine, and finally launch the command to run my simulations. Is this possible?

The interactions with the VM in the Cloud are automatic, no user loggin, no manual handling, DIRAC do for you.

As a first approach you can create an _ad-hoc_ image with your software stack, and later, when this image is running in a VM we can contextualize with DIRAC stuff using ssh.

If this is test is successfull, we can automatize the software stack contextualization, which for image maintenance resons is better. For this purpose we could use a cvmfs repository or automatic installation by HEPiX / ssh context.

Here it is a possible recipe to prepare an _ad-hoc_ image with your software stack.

1) Install VirtualBox in your computer.
2) Download your favorite Linux install image
3) Run VirtualBox
4) "new" VM: Name something like "Linux-_mysw_-vm", OS: Linux, Version (Your like, f.e. Ubuntu), mem (depending on your _mysw_ memory footprint), new virtual disk (.hdd format), virtual disk size as needed to run your _mysw_ and temporaly store outputs in the VM
5) Start your Linux-_mysw_-vm, the first start you are requested to select the .iso with your favorite linux install, to be installed in the VM
6) Follow your favorite linux installation instructions, (lan, key, install full virtual disk, login, password...)
7) Finish installation in the VM and restart VM 
8) Login the VM with your user/pass (better using the session xterm at bottom right of ubuntu login, so you directly go to a terminal)
9) Install your dependencies and of your _mysw_ and test everything works as expected
10) Delete output files of the test and rename xdm deamon to avoid Desktop Manager to be running (which in Cloud Computing has no sense and it is highly memory consumtion)
11) Your _ad-hoc_ image is ready to be upload to the cloud manager, you will find it in ~/VirtualBox VMs/Linux-_mysw_-vm/Linux-_mysw_-vm.hdd image. 

This image will have a pubkey injection to allows ssh cloud contextualization.

Then you will use DIRAC portal to send JDLs and a executable or script.sh containing parameters and whatever run you want. DIRAC will created new Linux-_mysw_-vm as needed, boot them, contextualize by ssh to be used in Cloud with DIRAC, then mathching with your DIRAC jobs.
 
When finish some job, you can dowload the outputsanbox of your run

