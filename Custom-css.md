Copy the CSS in */css/template.css* located in the Arlima plugin directory to a CSS-file of your own. You can for example add the template CSS to the end of the file *style.css* located in your theme directory. 

For Arlima to know which CSS-files that should be loaded in the article preview you must hook into the filter *arlima_template_stylesheets*. The filter should return an array with CSS-files, the first file in the array will also be loaded into the text editor in the list manager. 

```php
<?php
function my_arlima_css($files) {
    $files[] = get_stylesheet_directory_uri() . '/style.css';
    return $files;
}
add_filter('arlima_template_stylesheets', 'my_arlima_css');
```

#### As of version 3.1.* (3.1.beta.35)

The CSS-files declared using this filter will become enqueued on front end by Arlima. To prevent this you can return false from the filter callback. Example:

```php
add_filter('arlima_template_stylesheets', function($files) {
    if( !is_admin() )
        return false; // don't let arlima enqueue any styles on front end

    $files[] = get_stylesheet_directory_uri() . '/arlima-styles.css';
    return $files;
});
```
