## Why use a booking system?

* LibCal allows users to book consultations directly with experts during times allotted by the staff member
* LibCal provides a uniform experience for users, so they don't have to navigate a different approach when contacting someone new
* Saves a lot time and back-and-forth emailing for both users and staff
* A LibCal admin can see and respond to request in an emergency if the staff member is unavailable

### Why not email?

* Dead end for users if staff member is out
* Requires waiting for a response and multiple interactions — does not respect the time of the user or staff member
* Exposing email addresses (rather than using a form) is a magnet for spam

## Individual set-up

### Setting up appointments capability
1. LibCal admin must enable appointments for the individual staff member LibCal > Admin > Accounts
1. That staff member must then [set up their personal availability](https://ask.springshare.com/springboards/faq/1967). 
    * <mark>See walkthrough [video](https://springyu.springshare.com/courses/libcal/managing-appointments/appointment-availability).</mark>
    * This covers how to set up availability for more than one location
1. Final step is for staff member to enable sync with Outlook

<mark>July 2026 - **UCSF IT has put new roadblocks in the path of this integration**. See [ticket](https://ucsflibrary.zendesk.com/agent/tickets/59556?brand_id=399748).</mark>

### These addition links from Springshare might be helpful for individuals to set up their availability and calendar syncing.

- [Appointments 101: setting up your schedule and managing appointments](https://ask.springshare.com/springboards/faq/1967)
- [Appointments: Add and delete availability times from your appointment schedule](https://ask.springshare.com/libcal/faq/1516)
- [Integrations: How to sync your appointments to your Outlook calendar using the Azure OAuth 2 integration](https://ask.springshare.com/libcal/faq/2042)


### Setting up Zoom integration
- **As of Dec. 2025, UCSF finally allows this integration**. 
- Set it up by going to 
_LibCal  > click your email in the top right corner > Integrations tab_

![default](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/libcal-manage-account.png)

- Follow the steps

![default](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/step01.png)

![default](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/step02.png)

![default](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/step03.png)

***


### Including Zoom link in your appointments

After setting up Zoom integration, **you must update the automated emails**, so that they include the placeholder for the zoom link URL. Otherwise, the confirmation and reminder emails won't include the zoom link.

1. In LibCal, go to Appointments, then My Settings tab
1. In Confirmation Email to Patron section, for Template, choose system default, or add {{{ONLINE_JOIN_URL}}} in custom template
1. In Confirmation Email to Admin section, for Template, choose system default, or add {{{ONLINE_START_URL}}} in custom template
1. In all other Email to Patron sections (such as Reminder Email to Patron, Follow up Email to Patron), make sure you {{{ONLINE_JOIN_URL}}} is included. 

**Example**
```Hi {{NAME}},

This email confirms your appointment:

When: {{TIME_DATE}} 
With: {{MY_NAME}} ({{MY_EMAIL}})  

Zoom link: {{{ONLINE_JOIN_URL}}}
Zoom password: {{ONLINE_JOIN_PASSWORD}} 

To cancel this appointment visit:  {{{CANCEL_URL}}}```
