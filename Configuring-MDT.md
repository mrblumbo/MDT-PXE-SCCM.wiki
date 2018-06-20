Here I'll show you how to configure Windows 10 ISO into MDT.

Make sure you have the ADK for Windows 10 installed.

* Click on the start menu and look for Deployment Workbench.
* Right click on Deployment Shares and create a New Deployment Share
* Use the defaults until you get to Options. I Just picked Ask to set the local Administrator password but you can jose what you want to modify.
* Click Next till you finish. 
* Once that is done a new folder under Deployment Shares is created. 
* Click on that folder to see a folder called Operation Systems. We are going to import the Windows 10 Enterprise ISO we downloaded.
* Look for the Windows 10 Enterprise ISO and mount it. In server 2016 double clicking the ISO will mount it to a disk drive.
* Next go back to Deployment Workbench and right click on Operating Systems and Import Operating System.
* OS Type - Full set of source files.
* Source - Choose the mounted ISO drive
* This part skips to Destiation - Just name the directory. I used Windows 10 x64
* Click next till Finsh




