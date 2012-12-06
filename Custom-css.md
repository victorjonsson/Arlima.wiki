Copy the file */css/template.css* located in the Arlima plugin directory to your theme and do the changes you want
in that file. Last but not least you add the following code to the file *functions.php* located in
your theme directory:

```php
<?php
function my_arlima_css() {
    return get_stylesheet_directory_uri() . '/template.css';
}
add_filter('arlima_template_css', 'my_arlima_css');
```
