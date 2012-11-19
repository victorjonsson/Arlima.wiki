In this document we will go through the different filters you can use to modify the content of an article while it's being rendered. All filters has an array with the following variables:

- **article** - Array with [article data](https://github.com/victorjonsson/Arlima/wiki/Template-filters#wiki-article-array)
- **post** - Wordpress post object (may be false if no post is connected to the article)
- **list** - Instance of the Arlima_List object that the article belongs to
- **content** - Empty string, this is where you put the content that you want to put in the template
- **count** - Current article index in the list

The code looks in general something like this:


```php
<?php
function my_xyz_callback($data) {
  $data['content'] = '...'; // The content you want to put in the template
  return $data;
}
add_filter('arlima_xyz', 'my_xyz_callback');
```

#### arlima_article_begin

Lorem te ipusm

#### arlima_article_end

Lorem te ipsum

#### arlima_article_image

Lorem te ipsum

#### arlima_future_post

Lorem te ipsum

#### arlima_article_content

Lorem te ipsum

#### arlima_article_related_content

Lorem te ipsum

# Example code

```php

// Display an ad after every third article
function my_article_begin( $data ) {
  if( $data['count'] % 3 === 0) {
        $data['content'] = my_cool_ad_function();
  }
  return $data;
}
add_action('arlima_article_end', 'my_article_begin');

```

<h1 id="wiki-article-array">Article array</h1>

*The article array available in the filter callback functions (all variables may be undefined).*

````php
'children' => array(),
'id' => 0,
'image' => '',
'image_options' => array(),
'options' => array(
    'pre_title' => '',
    'streamer_color' => '',
    'streamer_content' => '',
    'streamer_image' => '',
    'streamer_type' => 'extra',
    'hiderelated' => false,
    'template' => '',
    'format' => ''
),
'post_id' => 0,
'text' => '',
'title' => 'Unknown',
'title_fontsize' => 24,
'url' => '',
'created' => 0,
'publish_date' => 0
```