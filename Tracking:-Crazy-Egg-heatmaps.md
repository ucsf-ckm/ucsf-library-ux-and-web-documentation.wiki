## Main Library website

There is a WordPress plugin, but we don't use it because it adds the snippet to every single page. Although Crazy Egg does some things to minimize performance impact, it is still significant by some measurements.

So instead, in the WordPress administrative interface:

1. `Appearance` -> `Elements`
2. `Legacy Hooks` button
3. In the `wp_head` box, you will see a code snippet like this:

```php
<?php
global $wp;
if (preg_match('/zsfg/i', $wp->request)) {
?>
<!-- Crazy Egg heatmap tracking -->
<script type="text/javascript" src="//script.crazyegg.com/pages/scripts/0014/1423.js" async="async"></script>
<?php
}
?>
```

4. Update the regular expression (`/zsfg/` in this example) to account for URL paths that you want to track. `/zsfg/` will track any URL containing `zsfg`. (Matching is case-insensitive.) To add tracking for URLs containing `archives`, separate it from the other entries with the pipe (`|`) character: `/zsfg|archives/`. 


## Zendesk Help Center
1. The code snippet must first be added to the site Zendesk Guide > eye icon > customize > Edit code > document_head.hbs
 ```
{{!-- CrazyEgg tracking --}}
<script type="text/javascript" src="//script.crazyegg.com/pages/scripts/0014/1423.js" async="async"></script>
```
2. To start tracking a certain page for a certain length of time, log into https://app.crazyegg.com/ and paste the URL

## LibCal

1. The code snippet must first be added LibCal > Admin > Systems Settings > Custom Analytics / Tracking Code
```
<!-- Crazy Egg heatmap tracking -->
<script type="text/javascript" src="//script.crazyegg.com/pages/scripts/0014/1423.js" async="async"></script>
```
2. To start tracking a certain page for a certain length of time, log into https://app.crazyegg.com/ and paste the URL

## LibGuides
1. The code snippet must first be added LibGuides > Admin > Look and Feel > Custom JS/CSS
```
<!-- Crazy Egg heatmap tracking -->
<script type="text/javascript" src="//script.crazyegg.com/pages/scripts/0014/1423.js" async="async"></script>
```
2. To start tracking a certain page for a certain length of time, log into https://app.crazyegg.com/ and paste the URL