## Overview
- We use the plugin [TablePress](https://tablepress.org/) to import or create tables. 
- There are options and features set for each table individually (checkboxes)
- There are also fields for optional css classes or custom commands (to do things like set the default sort order)
- We do have some styles set in our custom css sheet (Appearance > Simple CSS) using tips from the [TablePress FAQ](https://tablepress.org/faq/). Some of these styles apply to all tables and others only to single tables with a certain ID.

![settings](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/tablepress-options-features.png) 


## Examples: simple tables
There are some of these simple lists around the site:

- https://www.library.ucsf.edu/course-reserves/
- https://www.library.ucsf.edu/use/borrowing/illforlibraries/

## Examples: complex tables

There are also a few tables that are more complex and include the ability to sort by column.

- https://www.library.ucsf.edu/about/staff/
- https://www.library.ucsf.edu/archives/about/bibliography/
- https://www.library.ucsf.edu/data-science-education-and-training-portal/biological-and-clinical-informatics/

## Editing a table
You can use the Table Manipulation area, but it's often easier to right-click and explore the contextual menu

![right-click](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/right-click.png) 


## Inserting a table into a web page

These are placed into an Elementor page using the shortcode widget and syntax like this: 
`[table id=24 / hide-search-box=true]`

![shortcode](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/shortcode.png) 


## Inserting a table into a new post?
- If there is ever a case for putting a table in a news post (those use the native WordPress block editor, not Elementor) use the TablePress block
