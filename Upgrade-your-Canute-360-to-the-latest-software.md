20200204 Canute 360 upgrade to v1.3.19
=======================================

**Note: Next consumer release will be v1.4.XX**

Notes: READ BEFORE UPGRADING!
---------------------------------------

You will need a blank SD card or USB stick, a desktop or laptop PC, and your Canute on stand-by.

Please only apply this upgrade to a Canute that is already running at version 1.3.14 or higher. You can find the current version by going into the 'system menu' in the Canute.

Please apply this upgrade to one machine first (to test whether it works) before rolling it out to any others.

If in any doubt email support@bristolbraille.co.uk or phone +44 (0)117 325 3022.


Description of changes
---------------------------------------

This upgrade improves the temperature management of your Canute 360.

After you have applied this upgrade your Canute will be on version 1.3.19.


Download link
---------------------------------------

[https://bristolbraille.org/upgrades/20200204_canute_360_upgrade.zip]([https://bristolbraille.org/upgrades/20200204_canute_360_upgrade.zip)

List of files to extract from the zip:
* 'README.txt'
* 'system-v1.3.19.squashfs'
* 'sysupgrade'

If you are unsure how to extract files from a zip please see these instructions: https://www.wikihow.tech/Extract-Zip-Files


Instructions
---------------------------------------

Download the zip file above to your local PC.

Extract the all three files from the zip, titled 'README.txt', 'sysupgrade' and 'system-v1.3.19.squashfs' (total of ~345MiB).

Copy all these files onto an empty FAT32 formatted USB stick or SD card ("the medium"), not FAT16, exFAT or any other format. If in doubt use a small-volume USB stick as these are most likely to be formatted as FAT32. If using an SD card you then you can use SD or SDHC, but not SDXC or SDUC. 

Ensure your Canute 360 is turned off. 

Put the medium in the Canute. If using an SD card be sure to put it in the correct way, which is with the connectors facing up and towards the Canute. 

Turn it on using the switch at the back. The Canute will now go through the upgrade procedure. 

It should take between five and fifteen minutes, but if it takes longer let it run to at least 30 minutes to make sure.

The Canute will display messages informing you of upgrade progress. If you do not get an initial message on the top line of the display within a few minutes the upgrade is not running.

Once it is done you will be instructed by a message on the display to remove the medium. At this stage you can remove the medium and turn off the Canute. 

Then turn the Canute back on again. It will take five minutes to start up again the first time after an upgrade, after which it can be used as normal.

Once it is done please put the medium back in your PC and copy the new log file (called 'sysupgrade.log') to your desktop for safe keeping. It may be useful if there is a problem with your Canute later.

Now you can delete all files from the medium.
