We have a GitHub Action that runs once a day to check that people listed in the `Book Consultations` pull down menu have appointments available. When they do not, it is often a sign that their Exchange connector has stopped working and they need to remove and re-add it.

Here's how you can get the results from the most recent LibCal check from the home page of this repository.

1. Select the badge.

![](https://raw.githubusercontent.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/main/images/libcal-check-badge.png)

2. That will take you to a page that lists all the runs of the LibCal check with the most recent one at the top of the list. Select the "LibCal check" label for the most recent run to see its results. Note that there may be multiple failures for the same thing, since it runs once a day (see timestamps).

![](https://raw.githubusercontent.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/main/images/libcal-check-jobs.png)

3. On the results page, there is a button thing in the middle that says "check". (I should probably see if I can configure the job to change that label.)
 
![](https://raw.githubusercontent.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/main/images/libcal-check-button.png)

Clicking the check button takes you to the actual results of the check.

![](https://raw.githubusercontent.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/main/images/libcal-check-results.png)

