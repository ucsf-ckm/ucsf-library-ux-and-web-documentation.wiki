## Background
Our navigation is handled by the theme (Generate Press), and it does take measures like applying [HTML5 Semantic Elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) like `<nav>` to content areas. 

## Problem
Siteimprove was still dinging our accessibility compliance due to links being repeated on the same page (that is, the same text link in the menu and also on the page).

## Solution

This has been fixed by adding a title attribute that is slightly different from the navigation label and then using a PHP Snippet to copy that title attribute to an aria-label attribute.

This must be done for each menu item under Dashboard > Appearance > Menus

![menu title attribute](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/menu-title-attribute.png) 

### HTML Snippet
The snippet was created within the Snippets plugin as **a11y fix for aria-labels on menu headers**.