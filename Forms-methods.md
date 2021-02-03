## Overview
We have a few different types of forms on the main library website.
1. help center form
1. general contact form
1. single area contact forms
1. single area subscribe to newsletters form
1. general subscribe to newsletters form

## Help Center widget
* There is a Help widget on every page. When the user does not find an answer right away, it offers a general contact form with 5 choices for _I need help with_.
* Zendesk generates the form, and form submissions open a ticket in Zendesk.  

![generic widget](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/widget-zen-5-choice.png) 

### Help Center pages
* There is also a Contact us link on every page of the Help Center (built in Zendesk, not part of main library site) that opens the same general contact form with 5 choices for _I need help with_.
* Zendesk generates the form, and form submissions open a ticket in Zendesk. 

## General contact form
* There is a Send a Message link in the footer that opens the same general contact form with 5 choices for _I need help with_.
* Zendesk generates the form, and form submissions open a ticket in Zendesk.

![generic](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/generic-contact-zen-5-choice.png)
 
## Single area contact form
* When a user is already on a page in a specific area, the Contact us link provides a more focused form (fields vary)
* We create these forms using the plugin WPForms Plus and insert individual forms into our pages with the Elementor Pro widget: WPForms
* Form submissions usually notify a Zendesk email address that opens a ticket for a specific Zendesk group. In a few exceptions, notifications are just sent to an @ucsf.edu address.

![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/tech-form.png) 

![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/elementor-wpforms.png) 

![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/notifications.png) 

### example of necessary Zendesk steps
We need a form that will submit a Zendesk ticket to the group UC Library Search Support.

1. Set up a new group in Zendesk: UC Library Search
2. Create a new address in Zendesk uclibrarysearch@ucsflibrary.zendesk.com and use triggers to that assign any tickets to group UC Library Search
3. Create a form on the library website using WPForms that submits to uclibrarysearch@ucsflibrary.zendesk.com


## Single area subscribe to newsletters form

Individual mailing lists on expert pages use an Elementor form which connects directly to Mailchimp.

* When a user is already on a page in a specific area, the news sign-up is also specific
* We create these using the forms widget in Elementor Pro along with integration of our Mailchimp account
* Form submissions add the email address to the specified Mailchimp list

![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/elementor-form-mailchimp.png) 

## General subscribe to newsletters form

To offer the option to sign up for multiple different newsletters, we cannot use the same approach as for the single area subscribe above.
- We have a Mailchimp account that has already defined different mailing lists
- We have integrated Mailchimp into WPForms using an API key
- We create the form using the plugin WPForms Plus with Mailchimp Addon and include the checkbox field with six options
- Under Marketing, set up a separate connection for each choice
- Within each connection, use conditionals to map the choice(s) to the correct Mailchimp mailing list(s).
- Settings > Notifications is not needed.

![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/newsletter-choice.png)
 
![single](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/newsletter-choice-mailchimp.png) 

## WPForms Support docs
- [How to Install and Use the Mailchimp Addon with WPForms](https://wpforms.com/docs/install-use-mailchimp-addon-wpforms/)
- [How to Add a Mailchimp Signup Checkbox to Your Contact Form](https://wpforms.com/how-to-add-a-mailchimp-signup-checkbox-to-your-contact-form/)



