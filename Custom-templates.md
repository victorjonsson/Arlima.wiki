
Arlima uses jQuery templates, both in back-end (when rendering the list on your front page) and
front-end (when you preview your Arlima articles in wp-admin). Arlima comes with two default templates
(templates/article.tmpl and templates/giant.tmpl). The template rendering class will search for the template
file in your theme and if not found fall back on template files located in the Arlima template directory.
If you only want to modify a certain part of a template you probably don't need to create an entirely
new template, use [the template filters](Template-filters) instead


Here's how you create your own templates:

**1)** Copy the directory named *templates* in the Arlima plugin directory to your theme.

**2)** Rename the file article.tmpl located in the copied template directory to something suitable, the file must have the extension *.tmpl*.
The following variables will be present in the template file:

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

**3)** Add the following code to the file *functions.php* located in your theme directory:

    add_filter('arlima_template_paths', function($paths) {
        array_unshift($paths, __DIR__.'/templates/');
        return $paths;
    });


You can have several different templates, you select which template to use when you create the article list (wp-admin/ -> Article lists -> Edit).
Here you can read more about jQuery TMPL:

- [jQuery TMPL](http://api.jquery.com/jquery.tmpl/)
- [jQuery TMPL PHP](https://github.com/xyu/jquery-tmpl-php)


### Combining template files

We have added a template function that makes it possible to include a template within another template, making
it possible to reuse your template code. The function is called like *\{\{include parts/my-template-footer.tmpl\}\}*.
You can read more about this in the default template that comes together with the Arlima plugin.