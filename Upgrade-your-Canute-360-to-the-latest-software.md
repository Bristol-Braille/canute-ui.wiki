20200114 Canute 360 upgrade to v1.3.16
=======================================


Notes: READ BEFORE UPGRADING!
---------------------------------------

DO NOT APPLY THIS TO A PROTOTYPE CANUTE. This is only intended for the production Canute 360. 

DO NOT APPLY THIS TO A CANUTE UNLESS IT IS ALREADY RUNNING AT LEAST VERSION 1.3.14. You can find the current version by going into the 'system menu'.

Please apply this upgrade to one machine first (to test whether it works) before rolling it out to any others.

If in any doubt email enquiries@bristolbraille.co.uk or phone +44 (0)117 325 3022.


Description of changes
---------------------------------------

This upgrade improves the mechanical performance of the display, reducing errors in Braille output.

You will notice the 'hard reset' performed on start-up sounds different. You will also notice the Canute now runs with a slightly different ticking background noise when idling between changing pages.

After you have applied this upgrade your Canute will be on version 1.3.16.


Download link
---------------------------------------

http://bristolbraille.co.uk/upgrades/20200114_canute_360_upgrade.zip


List of files to extract from the zip:
* 'README.txt'
* 'system-v1.3.16.squashfs'
* 'sysupgrade'

If you are unsure how to extract files from a zip please see these instructions:
* https://www.wikihow.tech/Extract-Zip-Files


Instructions
---------------------------------------

Download the zip file above to your local PC.

Extract the all three files from the zip, titled 'README.txt', 'sysupgrade' and 'system-v1.3.16.squashfs' (total of ~345MiB).

Copy all these files onto an empty FAT32 formatted USB stick or SD card ("the medium"). If in doubt use a small-volume USB stick as these are most likely to be formatted as FAT32.

Ensure your Canute 360 is turned off. 

Put the medium in the Canute. If using an SD card be sure to put it in the correct way, which is with the connectors facing up and towards the Canute. 

Turn it on using the switch at the back. The Canute will now go through the upgrade procedure. 

It should take between five and fifteen minutes, but if it takes longer let it run to at least 30 minutes to make sure.

The Canute will display messages informing you of upgrade progress. If you do not get an initial message on the top line of the display within a few minutes the upgrade is not running.

Once it is done please make a local copy of the log file left on the medium you used for the upgrade. 

Now delete the original three files ('README.txt', 'sysupgrade' and 'system-v1.3.16.squashfs') from the medium. 
