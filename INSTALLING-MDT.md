In this page ill be going through on how to install MDT on Server 2016. The MDT/PXE is joined to a Domain where ADDC is being used. I'll be using this site to install MDT https://www.petri.com/deploy-windows-10-using-mdt-wds-part-1-create-mdt-deployment-share But using the latest versions of the files needed 

First download the latest Microsoft Deployment Toolkit here: https://docs.microsoft.com/en-us/sccm/mdt/ it should be under Download MDT. Download the latest Windows 10 ADK here https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install The files I downloaded are MDT Version 8450 x64 and Windows 10 ADK 1803. You will also need to download the Windows 10 Entrprise ISO here https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise since you will need a Windows ISO with the .wim file.

The first thing I installed was the Windows 10 ADK 1803. I used the defaults until you get to the window where you select the features you want. The features I chose was the Deployment Tools, Windows Preinstallation Environment, and User State Migration Tool (USMT). This ADK might take a while to install. 

After the ADK installed I installed the MDT which is really fast to install and that's pretty much it. You've just installed MDT. 

