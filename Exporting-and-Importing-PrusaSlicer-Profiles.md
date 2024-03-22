# MakerGear Users:
For your convenience I've already exported a bunch of M3 profiles that you can download and then import into the slicer:
> https://drive.google.com/drive/folders/1clAeH3LzR5lxdnGdyDZRZJehGiZ66EIs

Please note: M3-SE profiles can also be used for the M3-ID printer, it'll just slice the part(s) for Tool_0.
***


### Step 1: Exporting your printer's PrusaSlicer profile

* Download PrusaSlicer from the link below if you don't already have it installed:

https://www.prusa3d.com/page/prusaslicer_424/

[(Here is a guide on how to select your machine's printer if you've never used PrusaSlicer before)](https://help.prusa3d.com/article/configuration-wizard_1754)

* Select the print, filament, and printer profile you'd like to use with the OctoPrint-Slicer


<img src="https://raw.githubusercontent.com/Garr-R/OctoPrint-Slicer/master/docs/tutorial_1.png" width="600">

* Open the "File" menu -> Export -> Export Config

<img src="https://raw.githubusercontent.com/Garr-R/OctoPrint-Slicer/master/docs/tutorial_2.png" width="600">

* Rename and save the config.ini file somewhere on your computer

### Step 2: Importing your profile into the OctoPrint-Slicer

* Open the OctoPrint Settings menu -> Slicer tab

<img src="https://raw.githubusercontent.com/Garr-R/OctoPrint-Slicer/master/docs/tutorial_3.png" width="600">

* Select the "Import Profile" button and then select the newly exported .ini file

### Done!

**If you haven't already downloaded/extracted PrusaSlicer to your Raspberry Pi, here is a link to those instructions:**

https://github.com/Garr-Garr/OctoPrint-InternalSlicer/wiki/Downloading-PrusaSlicer-to-OctoPrint

