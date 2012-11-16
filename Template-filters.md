You can use the following filters to modify the content of an article while it's rendered. All filters has
an array with the following variables:

- **article** - Array with [article data][#abra]
- **post** - Array representing a Wordpress post (may be false if no post is connected to the article)
- **list** - Instance of the Arlima_List object that the article belongs to
- **content** - Empty string, this is where you put the content the you want to put in the template

The code looks in general something like this

```php
function my_xyz_callback($data) {
  $data['content'] = '...'; // The content you want to put in the template
  return $data;
}
add_filter('arlima_xyz', 'my_arlima_xyz_callback');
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

## Example code

```php
lorem();
```

## Article array

*The article array available in the filter callback functions (all variables may be empty).*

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
'status' => 1,
'text' => '',
'title' => 'Unknown',
'title_fontsize' => 24,
'url' => '',
'created' => 0,
'publish_date' => 0
```