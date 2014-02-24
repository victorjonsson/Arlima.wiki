Arlima uses [Mustache](http://mustache.github.io/) templates, both on back-end (when rendering the list on your front page) and
front-end (when you preview your Arlima articles in wp-admin). Arlima comes with three default templates
(templates/article.tmpl, templates/giant.tmpl and templates/widget.tmpl). The template rendering class will search for the template file in your theme and if not found fall back on template files located in the Arlima template directory. If you only want to modify a certain part of a template you probably don't need to create an entirely new template, use [the template filters](Filters-and-actions) instead

Here's how you create your own templates:

**1)** Copy the directory named *templates* in the Arlima plugin directory to your theme.

**2)** Rename the file article.tmpl located in the copied template directory to something suitable, the file must have the extension *.tmpl*.
The following variables will be present in the template file:

```js
// Object containing some info describing the configuration
// of this particular article
container : {
    id : 'id of this article'
    class : 'class names that describes how this article is configured'
}

// Object containing article text content
article : {
    title : 'The title of this article'
    url : 'The URL of this article'
    html_title : 'The title of this article as html',
    html_text : 'The text content of this article'
}

// Object describing a streamer. This variable will be false if you
// haven't chosen a streamer for this article
streamer : {
    type : 'the type of streamer you have selected (text|image|extra)',
    style : 'inline css, will only be present if you have chosen a custom streamer',
    content : 'the html content of the streamer'
}

// Object containing image data. This variable will be false if
// you haven't chosen an image for this article
image : {
    html : 'HTML tag for this image, see the default template for instructions',
    src : 'URL for this image', // only available when template is rendered with javascript in wp-admin
    url : 'URL for this image', // only available when template is rendered with php
    image_class :'Suggested class name for this image',
    image_size : 'The name of the size of this image'
}


// Boolean telling us if this particular article is a child article
is_child : true|false

// Boolean telling us if this article is a child article and that it has siblings
is_child_split : true|false

// HTML string with possible child articles
sub_articles : '...'

// HTML content supposed to be added to the beginning of the article
article_begin : '...'

// HTML content supposed to be added to the end of the article
article_end : '...'

// Object with related articles. This variable is false if not articles is related
related : {
    // Boolean that is true if we only have one related article, will be
    // false if we have several related articles
    is_single : true|false,

    // Array with related articles
    posts : [
        {
            post_title : 'Title of the related article',
            url : 'URL of the related article',
            html_comment_stats : 'HTML string with information about the number of comments'
        },
        ....
    ]
}

```

**3)** Add the following code to the file *functions.php* located in your theme directory:

```php
<?php
function my_arlima_template_path($paths) {
  array_unshift($paths, dirname(__FILE__).'/templates/');
  return $paths;
}
add_filter('arlima_template_paths', 'my_arlima_template_path');
```

You can have several different templates, you select which template to use when you create the article list (wp-admin/ -> Article lists -> Edit).
Here you can read more about jQuery TMPL:

- [jQuery TMPL](https://github.com/jquery/jquery-tmpl)
- [jQuery TMPL PHP](https://github.com/xyu/jquery-tmpl-php)


## Combining template files

We have added a template function that makes it possible to include a template within another template, making
it possible to reuse your template code. The function is called like *\{\{include parts/my-template-footer.tmpl\}\}*.

## Image support

<strong>*As of version 2.8*</strong>

By default the editor can choose between the four different image sizes full, half, third and quarter. By using the template function *\{\{image-support\}\}* you can restrict which image sizes that the editor can choose from. The function can be called anywhere in the template. 

## Template example

```html
<div id="${container.id}" class="${container.class} tmpl-article">

  <!-- only allow image sizes third and quarter on parent articles, allow any image size on child articles -->
  {{image-support size="third, quarter" children-size="*"}}

  <article>

    <!-- Bullet point 5 in the interface walkthrough -->
    {{if streamer}}
        <div style="${streamer.style}" class="streamer ${streamer.type}">
            <span>{{html streamer.content}}</span>
        </div>
    {{/if}}

    <!-- Make it possible to insert content via PHP using the filter arlima_article_begin -->
    {{html article_begin}}

    <!-- Bullet point 7 in the interface walkthrough -->
    {{if image}}
        {{if image.src}}
            <img src="{{html image.src}}" class="${image.image_class} ${image.image_size}" alt="" />
        {{else}}
            {{html image.html}}
        {{/if}}
    {{/if}}

    <!-- Article title -->
    {{html article.html_title}}

    <!-- The article text, use the filter arlima_article_content to modify the content -->
    {{html article.html_text}}

    <!-- Display posts related to the post that is connected to this article. This will automatically
         be taken care of if you install the plugin "Microkids Related Posts" -->
    {{if related}}
        <div class="teaser-related-posts">
            <aside>
                {{if related.single}}
                    <h3>Reade more</h3>
                {{else}}
                    <h3>Related articles</h3>
                {{/if}}
                <ul>
                    {{each related.posts}}
                        <li>
                            <a href="${this.url}" class="related">${this.post_title}</a>
                            {{if this.html_comment_stats}}
                                <span title="Number of comments" class="num-comments">
                                    {{html this.html_comment_stats}}
                                </span>
                            {{/if}}
                        </li>
                    {{/each}}
                </ul>
            </aside>
        </div>
    {{/if}}

  </article>

  {{if sub_articles}}
    <div class="teaser-children">
        {{html sub_articles}}
    </div>
  {{/if}}

</div>

<!-- Make it possible to insert code via PHP using the filter arlima_article_end -->
{{html article_end}}
```