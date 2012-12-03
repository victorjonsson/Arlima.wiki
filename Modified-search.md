You can modify the functionality of the post search in Arlima admin. This is an example code that makes it possible to choose
whether or not to display posts written by the author Johnny when searching for posts in Arlima admin.

    add_action('arlima_post_search', function() {
        Arlima_modify_post_search(
            function() {
                ?>
                Exclude posts written by John
                <input type="checkbox" name="exclude_johnny" value="1" />
                <?php
            },
            function($args, $posted_data) {
                if( isset($posted_data['exclude_johnny']) ) {
                    $args['author'] = '-'.get_user_by( 'login', 'johnny' )->ID;
                }

                return $args;
            }
        );
    });