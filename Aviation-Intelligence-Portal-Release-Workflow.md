# Aviation Intelligence Portal Release Workflow

Note: All files which should be edited are referenced in the GitHub repo using a GitHub URL. Note that all changes should happen locally first on your computer, don't edit files directly on GitHub. These URLs are just to point you in the right direction on your local cloned repo file structure. 

## Step 1: Organize a Portal Release meeting

* **What:** We have a monthly planning meeting for the next release.
* **When:** ASAP after the last portal release (typically around the last week of the month)
* **Where:** Typically via Teams.
* **Who:** ES, HH, QG, OAO, NC, DB
* **Goal(s):**
  1. Go over the items completed in previous release
  2. Establish the next workplan (to-do's) for the next release
  2. Establish the items to be features in the next release email
  3. Plan the next release date

## Step 2: Git preparations

* **What:** Create a git branch and pull request (PR) to create a portal release preview. Note: You may also want to clean up previous PRs and branches.
* **When:** ASAP after the Portal Release meeting
* **Where:** GitHub [aiu-portal branch](https://github.com/euctrl-pru/aiu-portal/branches) and [aiu-portal PR](https://github.com/euctrl-pru/aiu-portal/pulls)
* **Name branch:** `YYYYMM-release` (where YYYY is the release year and MM is the release month (M-1)). 
* **Name PR:** `YYYYMM-release`
* **Who:** Portal Release Master(s)
* **Goal(s):**
  1. Prepare branch for colleagues to work on for the next release
  2. Clean up old branches by deleting/archiving them
  3. Prepare Pull Request for colleagues to see the the deploy preview on Netlify

## Step 3: Colleagues will update release branch based on the work plan
* **What:** Colleagues will update the website according to the workplan. 
* **File:** Depending on workplan.
* **Who:** ES, HH, QG, OAO, NC, DB

## Step 4: Perform monthly RMarkdown website updates
### Task A: Update the carousel on the landing page
* **What:** The carousel on the [ansperformance.eu landing page](https://ansperformance.eu/) under [What's new?](https://ansperformance.eu/#what%E2%80%99s-new) is updated every month with the latest news items (these should be identical to the release email).
* **File:** The code to be edited can be found under [content/](https://github.com/euctrl-pru/aiu-portal/blob/master/content/_index.Rmd). You can modify the elements under `<div class="carousel-inner">`. You need to modify the `_index.Rmd` and then render the `_index.html` and push both changed files. 
* **Image(s):** The images go under [static/images/landing](https://github.com/euctrl-pru/aiu-portal/tree/master/static/images/landing). Don't forget to commit these files as well. 
* **Who:** Portal Release Master(s)

### Task B: Update the download file dates
* **What:** The periods on the [ansperformance.eu Data Page](https://ansperformance.eu/data/) needs to have the dates under `Period` to be updated. 
* **File:** The dates are entered into the data page dynamically. They are read from [this YAML file](https://github.com/euctrl-pru/aiu-portal/blob/master/data/dwnld.yml). Instructions in the file have been added for each data item, some need to be updated monthly (M) and others are updated to the previous month (M-1) as they are updated with one month delay.
* **Who:** Portal Release Master(s)

### Task C: Add any publications which are being done (if not already done by colleagues)
* **What:** When there is a new publication which should go under [Publications](https://ansperformance.eu/publications/) the necessary steps should be taken to add this on the portal. 
* **File:** Depending on the publication you need to modify the right file (see URL structure which corresponds to the file structure under [/content/publications](https://github.com/euctrl-pru/aiu-portal/tree/master/content/publications). 
* **Who:** Portal Release Master(s)


### Task D: Update the header and footer of the HTML pages
* **What:** There are four HTML pages that are separate from the [Portal](https://ansperformance.eu/). They are all stored in a Network drive (i.e. not stored on GitHub).
* **File:** If the HTML page navigation, header and footer do not match the [main Portal](https://ansperformance.eu/) page then the HTML header/footer pages in the following four locations must be changed. 
  1. [Economics](https://www.eurocontrol.int/Economics/DailyDelay-ACCs.html) page:  `\\ihx-vdm05\LIVE_var_www_Economics$` 
  2. [ACE](https://www.eurocontrol.int/ACE/ACE-Home.html) page: `\\ihx-vdm05\LIVE_var_www_ACE$`
  3. [Service Units](https://www.eurocontrol.int/ServiceUnits/Dashboard/EnRouteUnitRates.html) page: `\\ihx-vdm05\LIVE_var_www_ServiceUnits$`
  4. [Daily Briefing](https://www.eurocontrol.int/Economics/DailyBriefing/General.html) page: `\\ihx-vdm05\LIVE_var_www_Economics$\DailyBriefing`
* **Who:** Portal Release Master(s)



## Step 5: Write Portal Release Newsletter
### Go to the [Salesforce Marketing Cloud](https://mcs25kjb4-zp2x48mn5blp8ksl24.login.exacttarget.com/sso/eb3f153c2d20403d361e6f6a27403e6b53292b305b3a360a2e20201b7a7342737637067d681179726d19797114786835502b720978276757792741797031017f6a587170660c7a7d) page (preferably on the Firefox browser).
 * Click on _Email Studio_ &rarr; _Email_ &rarr; _Content_ &rarr; _AIU Newsletter_ (_my emails_ -> _EGSD_ -> _Newsletters_ -> _AIU Newsletter_).
 * Duplicate the previous month's AIU Newsletter.
 * You can create a folder in the _AIU Portal_ &rarr; _Whats New_ section on this [SharePoint page](https://eurocontrol.sharepoint.com/sites/ECTL-AviationIntelligenceUnit) to save the email images for the Portal release.
 * For updating the email you can refer to this [video](https://eurocontrol.sharepoint.com/:v:/r/sites/ECTL-AviationIntelligenceUnit/Shared%20Documents/AIU%20Portal/How%20To/Salesforce%20Cloud%20_%20Sending%20out%20portal%20newsletter-20240916_161457-Meeting%20Recording.mp4?csf=1&web=1&e=ajOP46). For updating the first chart on the right side (_Evolution of daily flights in the EUROCONTROL area_) you can use this [link](https://ansperformance.eu/traffic_viz/).<sup>1</sup>

<sup>1</sup>**Make sure to edit each block in the HTML Editor** to ensure that all block links and titles are up to date.
<img height="400"  src="https://github.com/user-attachments/assets/a121682d-2650-45e3-8450-fdc746dc6f46" />

## Step 6: Send out a pre-release Newsletter for approval to HoU
* **What:** Send out a pre-release email to the Head of Unit and team leaders in the AIU.
* **When:** The day before the Portal release.
* **How:**
  1. Edit the Newsletter on [Salesforce](https://mcs25kjb4-zp2x48mn5blp8ksl24.login.exacttarget.com/sso/eb3f153c2d20403d361e6f6a27403e6b53292b305b3a360a2e20201b7a7342737637067d681179726d19797114786835502b720978276757792741797031017f6a587170660c7a7d), go to _Preview and Test_ &rarr; _Test Send_ (make sure you check that you are sending it to your email address) &rarr; _Send Test_

  <img src="https://github.com/user-attachments/assets/da4cae5b-8657-418d-b950-a78858d5b3ff" height="600">

  2. Once the preview email arrives in your inbox and the format looks correct<sup>1</sup> <sup>2</sup>, then you can send the preview email as an attachment to the HoU and team leaders in the AIU (if you forward the email, Outlook will probably mess up the formatting).

<sup>1</sup> _Make sure you check the formatting in both **Classic Outlook** (search for it in the Windows search bar) and the **new Outlook**. Classic Outlook highlights formatting issues, whereas the new Outlook often displays the formatting as correct even when issues exist._

<sup>2</sup> _Make sure all your images have width="270". You can check this in the HTML section._


&nbsp;&nbsp;<img  height="250" alt="image" src="https://github.com/user-attachments/assets/248fb017-66fd-41ba-acde-d662841c3561" />


## Step 7: Incorporate feedback into Newsletter 

For changing the content of the email you can refer to this [video](https://eurocontrol.sharepoint.com/:v:/r/sites/ECTL-AviationIntelligenceUnit/Shared%20Documents/AIU%20Portal/How%20To/Salesforce%20Cloud%20_%20Sending%20out%20portal%20newsletter-20240916_161457-Meeting%20Recording.mp4?csf=1&web=1&e=ajOP46).<sup>1</sup>

<sup>1</sup>**Make sure to edit each block in the HTML Editor** to ensure that all block links and titles are up to date.
<img height="400"  src="https://github.com/user-attachments/assets/a121682d-2650-45e3-8450-fdc746dc6f46" />


## Step 8: Perform monthly data updates
### Task A: Excel files
   1. Check whether all [excel files](https://eurocontrol.sharepoint.com/sites/ECTL-AviationIntelligenceUnit) (_AIU Portal_ &rarr; _Download data files_) are updated
   2. Copy excel files from point A (SharePoint) to B (`\\ihx-vdm05\LIVE_var_www_performance$\data\download\xls`)

Note 1: The excel files are updated by HH (with the exception of the CO2 data). 

Note 2: CO2 data is typically updated a few days after the portal release date due to the delay in data provision. You will need to perform a fix. 

### Task B: CSV files
  #### Option 1: ES updates the csv files 
  1. Check whether all [csv files](https://eurocontrol.sharepoint.com/sites/ECTL-AviationIntelligenceUnit) (_AIU Portal_ &rarr; _Download data files_ &rarr; _csv_) are updated
  2. Copy csv files from point A (SharePoint) to B (`\\ihx-vdm05\LIVE_var_www_performance$\data\download\csv`)

  #### Option 2: You generate the files yourself by running updateCSV on GitBash
   1.  Open GitBash, go to the directory where you have cloned the aiu-portal and run `./updateCSV`

```shell
$ cd /c/Users/<user>/dev/repos/aiu-portal
$ ./updateCSV
```
  2. Once the script has finished running, make sure that all the files have been added/updated to this folder on your PC `C:\Users\<user>\OneDrive - EUROCONTROL\Download data files\csv`
  3. Copy the files from the folder to this location [csv files](https://eurocontrol.sharepoint.com/sites/ECTL-AviationIntelligenceUnit) (_AIU Portal_ &rarr; _Download data files_ &rarr; _csv_) 
  4. Copy the csv files from point A (SharePoint) to B (\\\\ihx-vdm05\LIVE_var_www_performance$\data\download\csv)
  ##### If the code fails to run, check the following:
  _You might need to close and reopen GitBash if you make any updates_   
 * If you run `which Rscript` in GitBash and it does not return the correct location then try running the following:
```shell
$ which Rscript
$ echo 'export PATH=$PATH:/mnt/c/Program\ Files/R/R-4.3.0/bin' >> ~/.bashrc
$ which Rscript
```
Note: The `Rscript` file is usually stored in `C:\\Program Files\\R\\R-4.3.0\\bin`, unless you have moved it.
 * You get "Error in .oci.Connect(" error message. Make sure you have connections to PRU_TEST, PRU_AIRPORT and PRU_DEV set up in your environment variables
    
## Step 9: Regenerate Rmd files
In the R console of the aiu-portal project, run the following code to regenerate the Rmd files and their corresponding HTML files
```shell
options(blogdown.hugo.dir = 'C:\\Users\\<user>\\dev\\R\\win-library\\4.0')
blogdown::build_site(build_rmd=TRUE)
```
Push the updated files to the branch




## Step 10: Publish portal by merging to main
```shell
$ git checkout master

$ git pull

$ git merge --squash 202308-release-1

$ git commit -m "202308 August full release"

$ git tag -l    (only if you need to check the tag numbers)

$ git tag -af v9.8.1 -m "August 2023 full release"

$ git push origin --follow-tags master
```

Choose the tag according to the month number and start from 0 (ex.: v.9.8.0 for August), except if the tag was used already.

## Step 11: Send out Newsletter
When you are ready to send the Newsletter in Salesforce<sup>1</sup>, 
  1. Click on the "send" button.

<img src="https://github.com/user-attachments/assets/b245d43c-7826-41e2-bda1-cf33ecbe2b64" height="150" >

  2. Select "EUROCONTROL AIU Newsletter" as the SAVED SEND CLASSIFICATION.

<img src="https://github.com/user-attachments/assets/988eab6e-b787-4a24-8076-e475dea6942b" height="150" >

  3. In the SELECT AUDIENCE section, click on Salesforce Campaigns and search for "AIU Newsletter". Click on "AIU Newsletter" and drag and drop it into the Targeted box.

<img src="https://github.com/user-attachments/assets/16c5730b-429e-4d6f-9e59-cd87a6c2509c" height="150" >

  4. For CONFIGURE DELIVERY, you can send it immediately.
  5. Finally, tick "This information is correct and this email is ready to send." and then click "send".

For sending the email you can also refer to this [video](https://eurocontrol.sharepoint.com/:v:/r/sites/ECTL-AviationIntelligenceUnit/Shared%20Documents/AIU%20Portal/How%20To/Salesforce%20Cloud%20_%20Sending%20out%20portal%20newsletter-20240916_161457-Meeting%20Recording.mp4?csf=1&web=1&e=ajOP46).

<sup>1</sup> _Make sure all your images have width="270". You can check this in the HTML section._

&nbsp;&nbsp;<img  height="250" alt="image" src="https://github.com/user-attachments/assets/248fb017-66fd-41ba-acde-d662841c3561" />

## Step 12: Publish CO2 data
After the billing date, the CO2 data should be published.

How to update the CO2 CSV files:
 - Open the aiu-portal repo.
 - Go to aiu-portal/content/efficiency/emissions.Rmd and knit the file.
 - Check whether the latest CSV file in \\ihx-vdm05\LIVE_var_www_performance$\data\download\csv has been updated with the latest month of data.
 - If the latest data is available, push the emissions.Rmd and emission.html to the main branch.
 - Ask Holger to update the xlsx file if it has not yet been updated (or add the data to the xlsx file manually and update the pivot tables).

## Step 13: Repeat step 1
[tbd]