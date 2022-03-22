## Overview

* All library hours are entered into LibCal and pulled in and displayed on various pages and reservation bookings. This is made possible by a [custom plugin developed by Stefan](https://github.com/ucsf-ckm/wplibcalhours). 
* For holidays or other closures, exceptions can be set one day at a time, or a closed template can be applied, for example **Closed (COVID_19)**. 
* To assign hours templates, go to **LibCal > Admin > Hours**.
* There are also some places that require manual updates in the top level hours.

Manual edits on right of pages for **Parnassus** page and **Hours** page
```
<strong>Service Desk</strong>
Regular building hours

<a href="/about/parnassus/floor-plans/3rd-floor/"><strong>Hearst Reading Room</strong></a>
24/7 with UCSF Student ID

<a href="/technology/"><strong>Tech Commons Help Desk</strong></a>
Mon–Fri 8am to 4:30pm

<a href="/use/makerslab/"><strong>Makers Lab</strong></a>
Mon–Fri 10am to 6pm

<strong>Caffé Central</strong>
Mon–Fri 8am to 6pm

<a href="/archives/ask-an-archivist/"><strong>Archives and Special Collections</strong></a>
Mon–Wed by appointment

<strong>Documents and Media Service Center</strong>
```

### Adding holiday closures/exceptions

1. Go to LibCal > Admin > Hours
1. Down to ID 798 Parnassus Library
1. click Exceptions
1. add date
1. in note say "holiday"
1. copy to all location


### Best practices for using a closed template
* Save a screen shot of the regular settings, so they can be easily resumed later.
* Do not set a date range — leave the regular one as is.
* When it's time to switch back to regular hours, you should only need to change the dropdown choice for each. 

### Top level hours

![top level hours by location](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/top%20level%20hours%20by%20location.png)

### Parnassus sub-level hours

![sub level hours](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/sub%20level%20hours.png)