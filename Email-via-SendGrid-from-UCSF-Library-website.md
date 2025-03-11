To improve the speed and reliability of email delivery from the UCSF Library website, we have implemented a solution using [SendGrid](https://sendgrid.com/en-us) and [WP Mail SMTP](https://wpmailsmtp.com/).

## Implementation steps
1. Create SendGrid account
2. Request authentication of SendGrid domain by UCSF IT
3. Upgrade SendGrid account to paid tier
4. Install WP Mail SMTP plugin
5. Add SendGrid email API key to WP Mail SMTP
6. Test in multidev environment
7. Push changes to live environment

## Configuration notes
### SendGrid
* Essentials 50K plan - https://sendgrid.com/en-us/pricing
* UCSF IT adds SendGrid DKIM records to UCSF DNS, allowing the library website to send emails from @ucsf.edu email addresses - https://www.twilio.com/docs/sendgrid/ui/account-and-settings/how-to-set-up-domain-authentication
* Generate API key - https://www.twilio.com/docs/sendgrid/ui/account-and-settings/api-keys
### WP Mail SMTP
* Set the default 'From Email' as LibraryUX@ucsf.edu and the default 'From Name' as UCSF Library
* Turn off the 'Force From Email' and 'Force From Name' settings (turning on would force all emails to be sent from libraryux@ucsf.edu, but many of our forms rely on different 'sent from' addresses and names in order to properly create Zendesk tickets from emails)
* Choose SendGrid as mailer
* Add API Key generated in SendGrid account
### Misc


