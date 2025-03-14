# Aviation Intelligence Portal Release Workflow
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

## Step 4: Perform monthly RMarkdown website updates
### Task A: Update the carousel on the landing page
[tbd] 
### Task B: Update the download file dates
[tbd]
### Task C: Add any publications which are being done (if not already done by colleagues)
[tbd]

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