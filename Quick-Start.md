# Quick Start

If you are an existing user of SpectrumLab, using action scripts from Paul Hyde's publication (also available for download from our releases page) and are a confident computer user, then this Quick Start article is for you. 

The article will tell you how to generate RMOB images from your un-cleansed data, and it should give you a head-start without having to go through the whole manual!

## 1. Download

First, start by downloading files from our [releases page](https://github.com/RadioAstroRAG/RadioAstroScatterthon/releases). Instructions on that page will also tell you which folders need to be created, and what resources need to be placed where.

Once you've got Scatterthon downloads installed in the right locations, navigate to:
C:\Scatterthon\Workbench\Scatterthon.exe

Double-click on Scatterthon.exe to start it up.

## 2. Configure

Go to the "Config" tab on the right-hand side of the window that appears:

![Sample Cleanse Screen](https://github.com/RadioAstroRAG/RadioAstroScatterthon/blob/dev/Images/Tabs/ConfigTab.png)

We start by configuring our meteor station:

1. Click on "New" button.
2. Put in your station name (such as "GRAVES") in the text box of the popup.
3. Click "OK".
4. Copy-paste the path to your SpectrumLab output folder into "Original log files directory" field (such as C:\Spectrum).
5. Copy-paste the path to your SpectrumLab screenshots folder into "Original screenshots directory" field (such as C:\Spectrum\screenshots).
6. Ensure that "Offset Duration" field value is set to 40.
7. Untick the "Generate RMOB as I navigate" check box.
8. Click "Save" button.
9. Click "Reload" button.

## 3. Classify

Next we will use quick pseudo-classification just to generate RMOB files as an exercise.

In order to do this, click on "Cleanse" tab first:

![Sample Cleanse Screen](https://github.com/RadioAstroRAG/RadioAstroScatterthon/blob/dev/Images/Tabs/CleanseTab.png)

Provided the grid (log file viewer) has populated without errors, we will now classify all your records as true meteor trails:

1. Do "Ctrl" + "A" on your keyboard to select all rows in the grid.
2. Click on the drop-down list to the right of the "Undo" button.
3. Select "Meteor trail" entry.
4. Click "Apply" button.
5. Click "Save".
6. Click ">" button to the left of the calendar to navigate to the next log file.
7. Repeat the above 6 steps for every log file, until all the records in each file are classified as "Meteor trail".

## 4. Generate RMOB

Next we generate RMOB-style images of our data.

In order to do this, click on "RMOB" tab first:

![Sample RMOB Screen](https://github.com/RadioAstroRAG/RadioAstroScatterthon/blob/dev/Images/Tabs/RmobTab.png)
 
To generate RMOB files and the corresponding images:

1. Click on "Go" button under "Recreate RMOB files for..." ("All Time" is selected by default).
2. Use the calendar control to move between images for different months.
3. If any month is of particular interest, click "Capture" button.
4. All captured screenshots are automatically saved in your station's "Rmob" folder (e.g. for station called "GRAVES", your screenshots will be found under "C:\Scatterthon\Workbench\GRAVES\Rmob".

We hope you enjoy visualizing your meteor data with Scatterthon!
