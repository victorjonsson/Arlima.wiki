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

<hr />
<hr />

### Arlima version <= 2.7.17 (deprecated)
Copy the file */css/template.css* located in the Arlima plugin directory to your theme and do the changes you want in that file. Last but not least you add the following code to the file *functions.php* located in
your theme directory:

```php
<?php
function my_arlima_css() {
    return get_stylesheet_directory_uri() . '/template.css';
}
add_filter('arlima_template_css', 'my_arlima_css');
```