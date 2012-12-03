The "Streamer" is what we call a line of text or an image that's positioned above the article image.

## Adding your own background colors to text streamers

By default you get a wide variety of background colors to choose from. You can how ever add your own colors by using
the filter &quot;arlima\_streamer\_colors&quot; in file *functions.php* located in the theme directory. Your code might look something like:

    add_filter('arlima_streamer_colors', function($default_colors) {
        $my_colors = array(
                '007fc2', // blue
                'b22e2a', // red
                'E2E2E2', // gray
                '894b94' // purple
            );

        return array_merge($default_colors, $my_colors);
    });

## Adding your own streamer images

You can use the filter &quot;arlima\_streamer\_images&quot; if you want to add your own streamer images. The code might look something like:

    add_filter('arlima_streamer_images', function($default_streamers) {
        $theme_url = get_stylesheet_directory_uri();
        $my_streamers =  array(
                    $theme_url . '/images/my-cool-streamer.png',
                    $theme_url . '/images/another-cool-streamer.png'
                );

        return array_merge($default_streamers, $my_streamers);
    });
