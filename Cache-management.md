Saving an Arlima list will invoke a [wordpress action](http://codex.wordpress.org/Function_Reference/add_action) named "arlima\_save\_list" with the *Arlima_List* object sent as argument to the callback function. Your
cache expiring code might look something like:

    add_action('arlima_save_list', function($list) {
        foreach( explode(',', $list->options['pagestopurge']) as $page_url ) {
            some_slick_cache_purger( sprintf('%s/%s/', home_url(), trim($page_url, '/')) );
        }
    });

