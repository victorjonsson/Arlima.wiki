The "Streamer" is what we call a line of text or an image that's positioned above the article image (bullet point 5 in the [interface walkthrough](https://github.com/victorjonsson/Arlima/wiki/Interface-walkthrough)).

## Adding your own background colors to text streamers

Since version 2.7 you can define which background colors that should be available in the settings page (open up wp-admin and navigate to Arlima -> Settings).

#### Using filter arlima_streamer_colors

By default you get a wide variety of background colors to choose from. You can how ever add your own colors by using the filter &quot;arlima\_streamer\_colors&quot; in file *functions.php* located in the theme directory. Your code might look something like:  

```php
<?php
function my_streamer_colors($colors) {
    $colors[] = '007fc2'; // red
    $colors[] = 'b22e2a'; // red
    $colors[] = 'E2E2E2'; // gray
    $colors[] = '894b94'; // purple
    return $colors;
}
add_filter('arlima_streamer_colors', 'my_streamer_colors');
```

## Adding your own streamer images

You can use the filter &quot;arlima\_streamer\_images&quot; if you want to add your own streamer images. The code might look something like:

```php
<?php
function my_streamer_images($streamers) {
    $theme_url = get_stylesheet_directory_uri();
    $streamers[] = $theme_url . '/images/my-cool-streamer.png';
    $streamers[] = $theme_url . '/images/another-cool-streamer.png';
    return $streamers;
}
add_filter('arlima_streamer_images', 'my_streamer_images');
```