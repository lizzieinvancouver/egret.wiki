
## I Getting Started
1. A list of papers to scrape can be found in the source tab of: data/oegres.xlsx
     - Papers will be assigned in the "scraped.by" column
2. The pdf's of papers are in the Oegres Google drive folder (UPDATE: 2 July 2025 -- use EGRET folder on the lab's Microsoft Teams drive)
3. We have decided to not scrape data from crop species, this was decided after abstracts were screened, so we will have to check as we go.

## II Take screenshots of relevant figures
1. Some figures have already been extracted and named, so check the Google drive figures folder first
2. When taking screenshots of figures data extraction, zoom into figures and take the largest versions of each figure possible -- this will provide more accurate data for us. 
3. Figures can be names as "studyID_Fig#" for example, "Bae09_Fig1.png"
4. Figures can be saved in the Figures folder of the Google drive, but should not be pushed to the repo

## III To extract the data, we are using Fiji (previously called ImageJ)
1. Fiji can be downloaded from [here](https://imagej.net/software/fiji/)
2. To calibrate the image scale, you will have to download the Figure_calibration.class file found in the Google drive folder
3. Move the Figure_calibration file to a known location on your computer
4. In Fiji, go to Plugins >> Install plugin >> Find the Figure_calibration file and follow the prompts to install it

## IV How to scrape data
To briefly summarize the steps outlined in the [OSPREE how to scrape data tutorial video](https://github.com/lizzieinvancouver/ospree/blob/master/notes/howtoscrape/Data%20Scraping%20Tutorial.mp4). Remember to make the figures LARGE when using Fiji, this will let you more accurately extract data from the figures. 
1. Using the square tool, draw a rectangle with the limits aligning with known values on the x and y axis (for example, the lower left corning would start at 0,0 for most figures)
2. Calibrate the figure: plugins >> Figure calibration >> enter the axes values in the resulting box (you can double check that they appear correct by moving the cursor around the figure and watching the values below the tool bar
3. Using the point tool (cluster of stars), you can select each data point of interest
4. To get the values: Analyze >> measure
5. Copy these values into the scratch tab of your excel file
6. To extract the error, you will have to measure the values of the top (or bottom) of the error bar and take the difference from the mean (ie the value that is +/- the mean)

## V A few useful shortcuts (for mac at least)
1. To undo a point: shift+command + select the point with your cursor
2. To remove all points at once: shift + command + A
3. To measure the points: command + M 

## VI And what to do about data you need to fix
1. Usually we clean data in R code, but every so often that is not possible. When that happens, assuming the data is from a study that you, or someone who is still in the lab scraped, then that individual should fix their own data file.
2. Alternatively, if we need NEW data added, there are some files for that (currently data entered by Ken is: [missingData.csv](https://github.com/lizzieinvancouver/egret/blob/main/data/scrapedEgret/missingData.csv)) and [egret_SS.xlsx](https://github.com/lizzieinvancouver/egret/blob/main/data/scrapedEgret/egret_SS.xlsx) is added data. *You should check with Deirdre if you are altering/adding to one of these!*
See also [this issue.](https://github.com/lizzieinvancouver/egret/issues/17)

## Misc notes from well after data scraping was finished
* What happened with warm strat you ask? [Find out here.](https://github.com/lizzieinvancouver/egret/issues/23#issuecomment-3895716578)
