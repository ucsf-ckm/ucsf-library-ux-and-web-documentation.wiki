The icons for noise level on https://www.library.ucsf.edu/use/student-study-spaces/ now have tooltips upon hover.
## Steps
1. use hot spot widget
1. 20 pixel transparent image is necessary for the widget, then choose the icon and add tool tip text
1. set trigger to hover
1. style tool tip
1. set direction for screen and mobile so it is visible
1. set to inline

Video walkthrough of the workaround: https://youtu.be/Qbj3sRqCDwg

## How we are using it
Adjust the offset of the hotspot to better align with the text on the [Study Spaces page](https://www.library.ucsf.edu/use/student-study-spaces/). An offset of 50 is ideal, but any offset value other than 0 or 100 results in a javascript console warning with Elementor 3.25 and higher, so we use offsets of 100 with the default horizontal orientation (left) and the default vertical orientation (top)

![hotspot-offset-100](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/hotspot-offset-100.png)
