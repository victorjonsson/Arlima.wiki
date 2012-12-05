### How do I display an article list on my front page?

Go to Settings -> Reading in wp-admin and choose the page that you have related your article list to as 
a static front page. [Here you can read more about how to create article lists and how to relate them to pages](Publishing-article-lists) 

<hr />
### How do I remove the page title above the article list?

You need to modify the page template in your theme (this is usually the file named page.php). Here's an example code that only displays the title incase it doesn't exist an article list.

```php
<?php if( !has_arlima_list() ): ?>
  <header>
    <h1><?php the_title(); ?></h1>
  </header>
<?php endif; ?>
```

<hr />
### Can I use actions or filters to modify the content in my articles?

Yes, of course! [Click here to read more](Filters-and-actions)

<hr />
### None of the filters is helping me. Is there a way to create my own article templates?

Yes, of course! [Click here to read more](Custom-jQuery-templates)
 