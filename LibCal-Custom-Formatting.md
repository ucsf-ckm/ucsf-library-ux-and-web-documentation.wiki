
***
Background: Custom formatting for LibCal to improve the user experience.

### Contents:
[Landing page](#landingPage)    
[Language options](#languageOptions)  

***

# <a name="landingPage">Landing page</a>
CSS applied to **Admin** > **Look and Feel** > **Code Customizations** that adds staff title to LibCal landing page in Book a Consultation dropdown.
  

```CSS
#s-lc-content-mysched-000000000:after {
content: ' - title of staff member';
}
```
For the 9-digit id number (shown above as `000000000`), right click the expert's name from the LibCal landing page and select **Inspect Element** and copy/paste in their unique number.

![LibCal landing page](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/libcalLandingConsult.png)

# <a name="languageOptions">Language options</a>
Instructions for overriding language for certain buttons, headings, and error messages so we can remove confusing language like _Add to Cart_. Springshare documentation [here](https://ask.springshare.com/libcal/faq/1178).

You can find these settings by heading to **Admin** > **System Settings** > **Language Options** (tab) > **Custom Language**. Simply enter the text you want to replace the default text with and save your changes.

The following labels were changed under **Equipment & Spaces** after receiving specific feedback from library stakeholders from the [2019 Springshare Satisfaction Survey](https://staff.library.ucsf.edu/share/2019/12/18/user-research-springshare-satisfaction/).

1. in cart > **reserved**  
2. Add to Cart > **Add Item**  
3. Add to Car & Checkout > **Submit Reservation**   

![LibCal interface](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/language1-3.png)  

4. Checkout > **Submit Reservation**  

![LibCal interface](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/language4.png)  

5. Equipment Checkout > **Equipment Reservation**  
6. Booking Details > **Reservation Details** 
7. Add Another Booking > **Add Another Item**  

![LibCal interface](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/language5-7.png)  

8. Fill out this form to complete the booking. > **Fill out this form to complete your reservation** 
9. Submit my Booking > **Submit**  

![LibCal interface](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/master/images/language8-9.png)


10. Create a shopping cart with these space bookings, and go to equipment booking page to add more items to the cart.  > **Create a reservation with these space bookings and go to the equipment reservation page to add more items.** 
 

