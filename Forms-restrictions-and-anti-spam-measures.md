## Anti-spam measures for Elementor forms
- all newsletter subscribe forms are Elementor
- they have [Honeypot](https://elementor.com/help/form-fields/) protection added to each form
- [CAPTCHA is possible](https://elementor.com/help/recaptcha-elementor-integration/), but would require rethinking our minimal design, since it adds a big section.

## Anti-spam measures for Zendesk forms
- all have CAPTCHA?

## Anti-spam measures for WPForms

**All forms created with WPForms are currently protected**.

### [Anti-spam protection option](https://wpforms.com/docs/how-to-prevent-spam-in-wpforms/#anti-spam)
* WPForms own `Enable anti-spam protection` option should be toggled on by default
* Note that anti-spam honeypot was included for any forms created prior to the 1.6.2 release. However, newer forms will only have the anti-spam protection option.
* As of May 2022, enabled WPForms spam protection on all forms and turned off the obsolete honeypot setting on older forms.

### [CAPTCHA option](https://wpforms.com/docs/setup-captcha-wpforms/)

_**Currently not enabled due to accessibility issues**_

1. First, generate a reCAPTCHA key in Google. See [plugin documentation](https://wpforms.com/docs/setup-captcha-wpforms/) for all details.
1. Then go back to the WordPress dashboard > WPForms > Settings > reCAPTCHA and enter the key
1. Once reCAPTCHA is activated (previous step) it must be toggled on for each form. Go to Settings > General and check Enable anti-spam and Enable Google Checkbox v2 reCAPTCHA

![captcha settings](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/wpforms-spam-options.png)

## Forms restrict email domain

### Problem
Need to limit submissions for [DPH ILL requests](https://www.library.ucsf.edu/use/borrowing/ill/request/) to users with an email address @sfdph

### Solution
WPForms provides [options to limit or block email address](https://wpforms.com/introducing-wpforms-1-6-3-divi-module-email-address-restrictions-date-time-limits-more/) form fields. 

![limit domain](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/form-email-field-options.png)

### Solution (older and no longer needed)
1. Get a snippet from [WPForms support](https://wpforms.com/developers/how-to-restrict-email-domains/) and customize to include the desired domain and the [specific form ID](https://wpforms.com/developers/how-to-locate-form-id-and-field-id/) 
```
/*
 * Whitelist email domains from your WPForms.
 *
 * @link https://wpforms.com/developers/how-to-restrict-email-domains/
 *
*/
function wpf_whitelist_domains( $field_id, $field_submit, $form_data ) {
    $domain          = substr( strrchr( $field_submit, "@" ), 1 );
    $whitelist       = array( 'sfdph.org' );
    if( ! in_array( $domain, $whitelist ) && $form_data[ 'id' ] == 15647 ) {
        wpforms()->process->errors[ $form_data['id'] ][ $field_id ] = esc_html__( 'Email domain must be @sfdph.org', 'wpforms' );
        return;
    }
}
add_action('wpforms_process_validate_email', 'wpf_whitelist_domains', 10, 3 );
```
2. Add the edited code via the plugin Code Snippets

![snippets plugin](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/snippets.png)