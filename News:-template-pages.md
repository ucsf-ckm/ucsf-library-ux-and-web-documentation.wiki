## News: single post template

_Updated in 2020 to be more readable for users, as well as to draw more attention to post authors while still including a prominent call to action for newsletters._

The archive page template generates pages dynamically and is created using Elementor Pro (otherwise the generic theme version would be used)

`Elementor > Templates > Theme Builder > News single post 2020`

It's possible to create a single post template for a specific category that has some additional custom content.

## News: all posts

_Updated in 2020 to include features that enable users to browse and search based on their interests, as well as subscribe to newsletters._

The archive page template generates pages dynamically and is edited through Elementor Pro (otherwise the generic theme version would be used)

`Elementor > Templates > Theme Builder > News all`

### Design
- 2 columns
- Create everything in Elementor except the list of post categories, but drop in the Elementor sidebar widget as a placeholder
- To make category links display, go to Dashboard > Appearance > Widgets and drop Categories into Right Sidebar and add title: Topics
- Set number of posts to 12 (so it's divisible by 2 or 3) by going to Dashboard > Settings > Reading. This setting applies across all archive templates on the site.
- Display the category badge here for clarity
- No excerpt

### Search
Adding search is complicated. The search box is WordPress is controlled by a php theme template (in our case, GeneratePress: Search Form (searchform.php). All search boxes on the site behave the same way, unless we use a child theme and create additional search template pages.

**Workaround**
* Added an ID news-search to the search form widget
* Rich wrote some JS to make it only search posts (not pages) and to display those results with a slightly different page title. That snippet goes in 

`Appearance > Elements > Legacy Hooks > After footer content`

Snippet

```
<?php
global $wp;
if($wp->request === 'news') :
?>
<!-- Restrict news sidebar search box to search only news. -->
<script>
  var searchBox = document.getElementById('news-search').querySelector('form');
  if (searchBox) {
    var hidden = document.createElement('input');
    hidden.setAttribute('type', 'hidden');
    hidden.setAttribute('name', 'post_type[]');
    hidden.setAttribute('value', 'post');
    searchBox.appendChild(hidden);
  }
</script>
<?php endif; ?>

<?php if (is_search()): ?>
<!-- Change header on search results page if searching news -->
<script>
if (window.location.search.indexOf('&post_type%5B%5D=post') !== -1) {
  var header = document.querySelector('h1');
  if (header) {
    header.prepend('News ');
  }
}
</script>
<?php endif; ?>
```

## News: by category

The archive page template generates pages dynamically and is edited through Elementor Pro (otherwise the generic theme version would be used)

`Elementor > Templates > Theme Builder > News by category`

### Design
- No badge
- Excerpt: 15

We can use one template to display each category page the same way, but it's also possible to customize for an individual category, for example, adding basic archives information to the bottom of template, for example **News by Category for archives and special collections**

## News: by tag

The archive page template generates pages dynamically and is edited through Elementor Pro (otherwise the generic theme version would be used)

`Elementor > Templates > Theme Builder > News by tag`

### Design
- Display the category badge here for clarity
- No excerpt

## News: by author

The archive page template generates pages dynamically and is edited through Elementor Pro (otherwise the generic theme version would be used)
`Elementor > Templates > Theme Builder > News by author`

### Design
- Display the category badge here for clarity
- No excerpt

## References
1. [How to Design a Blog Post on WordPress Using Elementor](https://elementor.com/blog/design-your-single-post-template/)
