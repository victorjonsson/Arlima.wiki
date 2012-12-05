The "Streamer" is what we call a line of text or an image that's positioned above the article image.

## Adding your own background colors to text streamers

By default you get a wide variety of background colors to choose from. You can how ever add your own colors by using
the filter &quot;arlima\_streamer\_colors&quot; in file *functions.php* located in the theme directory. Your code might look something like:

```php
<?php
add_filter('arlima_streamer_colors', function($default_colors) {
    $colors[] = '007fc2'; // red
    $colors[] = 'b22e2a'; // red
    $colors[] = 'E2E2E2'; // gray
    $colors[] = '894b94'; // purple
    return $colors;
});
```

## Adding your own streamer images

You can use the filter &quot;arlima\_streamer\_images&quot; if you want to add your own streamer images. The code might look something like:

```php
<?php
add_filter('arlima_streamer_images', function($streamers) {
    $theme_url = get_stylesheet_directory_uri();
    $streamers[] = $theme_url . '/images/my-cool-streamer.png';
    $streamers[] = $theme_url . '/images/another-cool-streamer.png';
    return $streamers;
});
```