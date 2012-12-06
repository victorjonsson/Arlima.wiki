### How do I display an article list on my front page?

Go to Settings -> Reading in wp-admin and choose the page that you have related your article list to as 
a static front page. [Here you can read more about how to create article lists and how to relate them to pages](Publishing-article-lists) 

<hr />
### How do I remove the page title above the article list?

You need to modify the page template in your theme (this is usually the file named page.php). Here's an example code that won't display the title if there's an article list related to the page.

```php
<?php if( !has_arlima_list() ): ?>
  <header>
    <h1><?php the_title(); ?></h1>
  </header>
<?php endif; ?>
```

Here you can read more about the [template functions provided by Arlima](Writing-a-custom-page-template)

<hr />
### Can I use actions or filters to modify the content in my articles?

Yes, of course! [Click here to read more](Filters-and-actions)

<hr />
### None of the filters is helping me. Is there a way to create my own article templates?

Yes, of course! [Click here to read more](Custom-jQuery-templates)
 
<hr />
### My images does not fill up the article horizontally, what is wrong?

Arlima uses WordPress functions to resize images. These functions will not enlarge images that is to small.

If you know that the source image is wide enough you should make sure that the width of your article list
is as wide as the content column. Open your page in wp-admin and increase the number in the input labeled "Width" in the Arlima meta box until the images gets wide enough. 

