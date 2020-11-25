* [The virtual machine is running slowly!](#slowvm)
* [I can’t install VMWare or VirtualBox on Windows 10.](#cantinstall)
* [Intel/AMD Virtualization not enabled in BIOS](#notenabledbios)
* [The screen is hard to read.](#hardtoread)
* [Failed to import appliance. Code:  NS_ERROR_INVALID_ARG(0x80070057)](#failedtoimport)
* [After importing the OVA in VirtualBox, it quits.](#vbquits)

# The virtual machine is running slowly! <a name=“slowvm”/>

Check the following links to increase the amount of resources in the virtual machine so that you can run more applications concurrently.  

**VMWare:** https://kb.vmware.com/s/article/1004059  

**VirtualBox:** https://docs.bitnami.com/virtual-machine/faq/administration/increase-memory/  
  
  
# I can’t install VMWare or VirtualBox on Windows 10. <a name=“cantinstall”/>

Windows 10 has a new feature called Credential Guard which stops VMware being installed. You may want to refer to the following Microsoft article: 
https://support.microsoft.com/en-au/help/3204980/virtualization-applications-do-not-work-together-with-hyper-v-device-g  
  
  
# Intel/AMD Virtualization not enabled in BIOS <a name=“notenabledbios”/>

You may get an error such as this when trying to power on a virtual machine.  
[[images/VirtualBox_virtualization.png]]  
If so, it means you need to enable virtualization in your BIOS. https://www.howtogeek.com/213795/how-to-enable-intel-vt-x-in-your-computers-bios-or-uefi-firmware/  
  
  
# The screen is hard to read. <a name=“hardtoread”/>
On high definition monitors the virtual machine may appear to be hard to read. Please refer to this guide: https://www.kali.org/docs/general-use/hidpi/  
  

# Failed to import appliance. Code:  NS_ERROR_INVALID_ARG(0x80070057) <a name=“failedtoimport”/>
If you encounter a message in VirtualBox that it failed to import appliance, there is not enough space on the disk. Refer to the VM specs and make sure there’s enough hard disk space.  
  
  
# After importing the OVA in VirtualBox, it quits. <a name=“vbquits”/>
The message below is from an older version of VirtualBox. The current OVA is compatible with VirtualBox version 6.1.16. Update your version of VirtualBox.   
[[images/Virtual_Box_v6_1_14_Quit.png]]





