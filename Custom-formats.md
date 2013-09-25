When you create an article your're able to choose a "format" for the article (check point 9 in the [interface walkthrough](Interface-walkthrough)). An article format is nothing more than a class that will be added to the DIV element containing the article. Here's how the code could look like if you wanted to add your own formats:

```php
<?php
function my_arlima_formats() {
    // Format that will be possible to choose for all templates
    arlima_register_format('my-format-class', 'My format label');

    // Format that only will be possible to choose for the template giant.tmpl
    arlima_register_format('my-other-format', 'My other format label', array('giant'));
}
add_action('arlima_register_formats', 'my_arlima_formats');
```

And in your stylesheet you would have something like:

```css
.tmpl-article.my-format-class {
  /* some cool looking CSS that only will be applied to articles having this format */
}

.tmpl-article.my-other-format {
  /* some cool looking CSS that only will be applied to articles having this format */
}
```

*<strong>Notice!</strong> You must use a [custom css file](https://github.com/victorjonsson/Arlima/wiki/Custom-css) if you want the format to be displayed in the article preview* 