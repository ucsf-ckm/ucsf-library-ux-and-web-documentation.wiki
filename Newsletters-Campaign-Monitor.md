## Campaign Monitor

As of the end of July 2021, the library is using Campaign Monitor for newsletters. We had to move away from Mailchimp for security reasons. There are [six library newsletters](https://www.library.ucsf.edu/news-updates/) that go out monthly or even less (sometimes there won't be enough content). These are [registered with the campus](https://docs.google.com/spreadsheets/d/1985YJ2xB04LSKqbVzghwNIJq-7LxAVl4LHn0-Esrqik/edit?usp=sharing).

## Structure

```
Title
intro text for this newsletter
standard image for this newsletter

Latest news about data science
pulled from news post rss feed by category

Upcoming events in data science
pulled from LibCal rss feed by category

standard footer information for this newsletter
```

### templates
For consistency and efficiency, a template with the standard structure has been created for all regular newsletters and should be used as a starting point.

### images
- see CM help [Email builder images](https://help.campaignmonitor.com/email-builder-images)
- set all to 900px width and optimize for web


### rss
See [RSS feeds for newsletters](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/wiki/Newsletters-RSS-Feeds)
 

## Steps

1. In upper right, go to name > My Templates
1. Click on the cog for the correct template and choose Create Campaign

![create](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/create-campaign.png)

Name campaign using date convention: **2021 Sept Makers Lab**

![name](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/name-campaign.png)

Subject line: **What's new in Data Science**
Preheader text: optional
From and Who: varies and must paste in each time. Choices don't save in a dropdown

![name](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/info-campaign.png)


```
campaign name: 2022 Feb Literature and Research
subject line: What's new in Literature and Research 
from: UCSF Library Literature and Research
email: librarynews

campaign name: Campaign name: 2022 Feb Makers Lab
subject line: What's new in the Makers Lab
from: Makers Lab - Powered by the UCSF Library
email: librarynews

campaign name: 2022 Feb Learning Tech
subject line: What's new in Learning Tech
from: UCSF Library Learning Tech Group
email: librarynews

campaign name: 2022 Feb Library Notes
subject line: What's new in the UCSF Library
from: UCSF Library
email: librarynews

campaign name: 2022 Feb Data Science
subject line: What's new in Data Science
from: Library Data Science Initiative
email: LibraryDataSci

campaign name: 2022 Feb Archives and Special Collections
subject line: What's new in Archives and Special Collections
from: UCSF Archives and Special Collections
email: Polina.Ilieva

```

![define](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/define-campaign.png)


NEXT<br>
Edit the template to populate with current content
1. Add optimized images with links and alt text
1. Add highlights to the Recent news section
1. Copy the right range of events from the RSS tool and paste into the Upcoming Events section
1. Preview and check links and layout
1. Review and Test > send a test email (first to self and then to the newsletter owner when warranted)

READY<br>
Send it out!

1. View campaign drafts and open this one to edit
1. Save and Next
1. Choose the mailing list and Next
1. Schedule delivery (send now or schedule)

### social media posting
- Mailchimp had automated posting, but with CM it's all manual
- _design a workflow that makes it easy to copy the CM link and post with the standard text and image for each newsletter_

