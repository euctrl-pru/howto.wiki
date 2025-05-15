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
  1. [Economics](https://www.eurocontrol.int/Economics/DailyDelay-ACCs.html) page: \\ihx-vdm05\LIVE_var_www_Economics$
  2. [ACE](https://www.eurocontrol.int/ACE/ACE-Home.html) page: \\ihx-vdm05\LIVE_var_www_ACE$
  3. [Service Units](https://www.eurocontrol.int/ServiceUnits/Dashboard/EnRouteUnitRates.html) page: \\ihx-vdm05\LIVE_var_www_ServiceUnits$
  4. [Daily Briefing](https://www.eurocontrol.int/Economics/DailyBriefing/General.html) page: \\ihx-vdm05\LIVE_var_www_Economics$\DailyBriefing
* **Who:** Portal Release Master(s)



## Step 5: Write Portal Release Newsletter
[tbd]

## Step 6: Send out pre-release Newsletter for approval to HoU
[tbd]

## Step 7: Incorporate feedback into Newsletter 
[tbd]

## Step 8: Perform monthly data updates
### Task A: Excel files
  1. Check whether all excel files are updated 
  2. Copy excel files from point A to B
Note 1: The excel files are updated by HH (with the exception of the CO2 data). 
Note 2: CO2 data is typically updated a few days after the portal release date due to the delay in data provision. You will need to perform a fix. 

### Task B: CSV files
  1. Check whether all excel files are updated 
  2. Copy excel files from point A to B

Note 1: The excel files are updated by ES. 

## Step 9: Publish portal by merging to main
```shell
$ git checkout master

$ git pull

$ git merge --squash 202308-release-1

$ git commit -m "202308 August full release"

$ git tag -l    (only if you need to check the tag numbers)

$ git tag -af v9.8.1 -m "August 2023 full release"

$ git push origin --follow-tags master
```

## Step 10: Send out Newsletter
[tbd]

## Step 11: Publish CO2 data
[tbd]

## Step 12: Repeat step 1
[tbd]