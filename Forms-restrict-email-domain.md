## Problem
Need to limit submissions for [DPH ILL requests](https://www.library.ucsf.edu/use/borrowing/ill/request/) to users with an email address @sfdph

## Solution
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

![snippets plugin](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/snippets.png)