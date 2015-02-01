Welcome to the How-to-install-and-run-OSX-virtual-machine-on-Windows-7 wiki!

Hi, 
I am going to show you steps on how to install OSX (Mac) virtual machine on windows 7. I struggled a lot in installing VM, so I thought to make step by step process for easy access if anybody insterested in installing.

Here we go,
Step 0 : You need to change in BIOS security. When window starting press F1 or F10 or key w.r.t to your laptop that will show machine hardware setting (blue screen :( ) . Please ENABLE system virtualization and reboot system. 

Step 1 : Download and extract (using 7zip or winRar)  OSX from either torrent or buy a Mac OSX from website. Apple license is not permitting you to run , install mac on non-apple products. But this is widespread practise and people are using mac OSX on windows system to work on some applications. Please check according to your country license. 

Step 2 : Install VMware player for windows(its free :) ). Download version 7.0 or latest. I tried with version 4.0 but no success. Better deal with version 7.0 or latest. Link to download is :
https://my.vmware.com/web/vmware/details?downloadGroup=WKST-716-WIN&productId=154&rPId=2615  . click on bif download button and it ask you to create an account. Please do that with a valid id. I didn't find any use of it :) still i guess it is advisable.

Step 3 : Install Microsoft Assisted Virtualization detection tool. Link to this is : 
http://www.microsoft.com/en-ca/download/details.aspx?id=592

Step 4 : Go inside the folder : C:\Users\MyUserName\Desktop\OS X Mavericks 10.9 Retail VMware Image\VMware Unlocker - Mac OS X Guest\VMware 8.x + 9.x + 10.x Series\VMware Workstation Unlocker - Windows 
Right Click on Install.cmd and "run as administrator". Its important to run as administrator otherwise you won't be able to run and find errors. 

Step 5 : Install.cmd will run and show you "Run" screen, ignore that. Next is click on 
C:\Users\MyUserName\Desktop\OS X Mavericks 10.9 Retail VMware Image\OS X Mavericks 
and in that folder click on OS X Mavericks.vmx file and this file will open in VMware Player. 

Step 6 : If you find a problem like : Vmware authorization is not starting or your internet security setting prevented one or more file being opened. Then click on there are blogs where you can definetly find answer and link to these blogs are given below : 

https://social.technet.microsoft.com/Forums/windows/en-US/6bd973a1-38b5-4ad2-bcf5-e90be18cc64b/your-internet-security-settings-prevented-one-or-more-files-from-being-opened?forum=w7itproinstall

http://answers.microsoft.com/en-us/windows/forum/windows_7-security/these-files-cant-be-opened-your-internet-security/7bbe6bc9-d89f-4407-81fa-ea4c24b39aaf

Step 7 : Once VmPlayer started it will ask you for some settings, read it carefully and click OK. 

Step 8 : You will have a screen with APPLE logo at the center and this will take long long time because it will install some features compatible to windows. 