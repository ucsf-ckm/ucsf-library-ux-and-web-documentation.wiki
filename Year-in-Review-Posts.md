## Goal
* Various departments and groups do a Year in Review post. 
* The Year in Review posts have a wider layout and no author displayed.
These will be assigned the tag `yir`.

## How it is automated
* For the library website, there are two different WordPress templates for a single post: `News single post` and `YIR news single post`.
![single post templates](https://github.com/ucsf-ckm/ucsf-library-ux-and-web-documentation/blob/HEAD/images/elementor-theme-build-single-post.png)
* By editing the conditions for the `YIR news single post` template, we have it set up to be applied only to posts with the tag `yir`.
* All other posts will be displayed using `News single post`
