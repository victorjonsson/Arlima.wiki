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
<?php

// Display publish date in top of every article
function my_article_begin_hook( $data ) {
  $data['content'] = '<div class="article-date">Published ' .date('r', $article['publish_date']). '</div>';
  return $data;
}
add_action('arlima_article_begin', 'my_article_begin_hook');

// Load large images via wordpress cdn
function my_article_image_hook( $data ) {
  if( $data['width'] > 300 ) {
    $source = str_replace('http://', '', $data['source']);
    $data['resized'] = 'http://i0.wp.com/'.$source.'?w='.$data['width'];
  }
  return $data;
}
add_action('arlima_article_image', 'my_article_image_hook');

// Show stats about facebook shares in the end of every article
function my_article_content_hook( $data ) {
  $data['content'] = arlima_link_entrywords(trim($article['text']), $article['url']);
  $data['content'] .= '<div class="fb-likes" data-fb-share-link="'.$article['url'].'"></div>';
  return $data;
}
add_action('arlima_article_content', 'my_article_content_hook');

// Show link to related post
function my_article_relations_hook( $data ) {
  if( $data['post'] )  {
    $related_post_id = get_post_meta($data['post']->ID, 'my-related-post', true);
    if( $related_post_id && ($related_post = get_post($related_post_id)) ) {
      $related_post->url = get_permlink($related_post->ID);
      $related_post->html_comment_stats = get_comment_count($related_post->ID);
      $data['content] = array(
                          'single' => true,
                          'posts' => array( $related_post )
                        );
    }
  }
  return $data;
}
add_action('arlima_article_related_content', 'my_article_relations_hook');

// Display an ad after every third article
function my_article_end_hook( $data ) {
  if( $data['count'] % 3 === 0 ) {
    $data['content'] = my_cool_ad_function();
  }
  return $data;
}
add_action('arlima_article_end', 'my_article_end_hook');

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