## Adding javascript files

```php
add_filter('arlima_admin_scripts-main', 'add_my_scripts_to_list_manager');
function add_my_scripts_to_list_manager($scripts) {
   $js_file = plugin_dir_url(__FILE__) .'/js/arlima-admin-fix.js';
   $scripts[] = $js_file;
   return $scripts;
}
```

## jQuery events

#### $element:change

The `change` event is triggered on the list element every time an article in the list is added, edited, re-positioned or removed.

```js
$.each(ArlimaListContainer.lists, function(i, list) {
   list.$elem.on('change', function() {
      // The list has changed some how
   });
});
```