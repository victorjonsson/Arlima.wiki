In this document we will go through the integral parts of Arlimas system design on the server side. What you will find reading this documentation is that Arlima is a somewhat stand-alone system integrated with WordPress in form of a plugin. This is an intentional design decision, treating portability and modifiability as two highly prioritized quality attributes of the system architecture.

**Table of contents**

- [UML](#uml) — The overall design of the core system. 
- [Conceptual model](#conceptual-model) — What is what and how do they all relate to one another.
- [Object repositories](#object-repositories) — Managing of CRUD-operations on objects
- [List builder](#constructing-list-objects) — Putting it all together

*In addition to this documentation we also have the auto-generated [class docs](lslds) that you can take look at if you really want to dig deep into the code.*

### UML

Looking at the model below you'll see the design of Arlima at its core. Arlima has two responsibilites on the server side, creation of objects and rendering of lists. Arlima does this with help of the underlying CMS (WordPress) and template engine (Mustache). Arlima never interacts directly with these two helper systems, all is handled via the facades `TemplateEngineInterface` and `CMSInterface`

![UML](uml.png?v3)

### Conceptual model 

At a conceptual level you could say that Arlima is a tool for arranging a bunch of articles in a bunch of different lists. You then probably think that these articles is the same as WordPress posts but that is not the case. Arlima has its own article object which is nothing other than a container for data representing something. This "something" might be a post in a WordPress database but it might just as well be an article on an external website, it might even be something totally different like a reference to a PHP-file in the local filesystem that should be executed when the article gets rendered.  

In the conceptual model below we try to illustrate some of the entities and how they relate to one another.

![Concept](concept.png)

### Object repositories

Arlima has two repositories that it uses to perform CRUD-operations on objects that is persisted in the data storage provided by the underlying content management system. When wanting to modify any of these objects the repository classes is where you turn to. When rendering lists, on the other hand, you should turn to the list builder. This class is capable of constructing list objects with certain versions ([read more here](lala)) and it also has a built in object cache that might improve the performance.

![UML, repositories](repos2.png)

### Constructing list objects

To get hold of list objects you can use `Arlima_ListBuilder` which can be accessed statically via `Arlima_List::builder`. This class can construct list objects following a set of instructions, it also uses method chaining.

Use either the method `id()` or `slug()` to reference a list object.

```php
// Load the latest version of a list (future articles excluded)
$list = Arlima_List::builder()->id(12)->build();
$list = Arlima_List::builder()->slug('my-list')->build();

// Load latest version of a list including future articles
$list = Arlima_List::builder()
              ->id(12)
              ->includeFutureArticles()
              ->build();

// Load a specific version of a list including future articles
$list = Arlima_List::builder()
              ->id(12)
              ->version(1192)
              ->includeFutureArticles()
              ->build();

// Load preview version of a list
$list = Arlima_List::builder()
              ->id(12)
              ->loadPreview()
              ->build();

// Load latest version of a list that is connected to 
// a specific page (excluding future articles)
$list = Arlima_List::builder()
              ->fromPage(341)
              ->build();

// Load external list, including future posts
$list = Arlima_List::builder()
              ->import('http://website.fi/sport/arlima-export/')
              ->includeFutureArticles();
              ->build();

// Load a remote RSS feed
$list = Arlima_List::builder()->import('http://website.de/feed')->build();
```

Note that you also can use the template function [arlima_load_list](https://github.com/victorjonsson/Arlima/wiki/Writing-a-custom-page-template#arlima_load_list-id_or_slug-versionfalse-include_future_postfalse---arlima_list).

| Visibility | Function |
|:-----------|:---------|
| public | <strong>function addChild(</strong><em>array</em> <strong>$article_data)</strong> : <em>void</em> |
| public | <strong>function canBeRendered()</strong> : <em>bool</em><br /><em>Whether or not the article should be rendered. It should not be rendered in case the article is missing both title and content or the article is scheduled to be displayed at another time or if it's not yet published</em> |
| public | <strong>function getChildArticles()</strong> : <em>Arlima_Article[]</em> |
| public | <strong>function getContent()</strong> : <em>string</em><br /><em>Get the body content of the article</em> |
| public | <strong>function getCreationTime()</strong> : <em>int</em><br /><em>Get an unix timestamp (in seconds) of when the article was created</em> |
| public | <strong>function getId()</strong> : <em>int</em> |
| public | <strong>function getImageAlignment()</strong> : <em>mixed</em> |
| public | <strong>function getImageId()</strong> : <em>int|string</em><br /><em>Get id of possibly connected image. Will return empty string if no images is attached to the article</em> |
| public | <strong>function getImageSize()</strong> : <em>mixed</em> |
| public | <strong>function getImageURL()</strong> : <em>mixed</em> |
| public | <strong>function getParentIndex()</strong> : <em>int</em><br /><em>Will return -1 if the article does'nt have a parent article (see ischild())</em> |
| public | <strong>function getPostID()</strong> : <em>int</em><br /><em>Get id of possibly connected post</em> |
| public | <strong>function getPublishTime()</strong> : <em>int</em><br /><em>Get an unix timestamp (in seconds) of when the article is considered to be published</em> |
| public | <strong>function getSize()</strong> : <em>int</em><br /><em>Get "size" of the article. This is normally used as font-size of the article title when the article gets rendered</em> |
| public | <strong>function getTitle(</strong><em>string</em> <strong>$linebreak_replace=' ')</strong> : <em>string</em><br /><em>Get title of the article. Set parameter $linebreak_replace to a br-tag if you want to convert a double-underscore to a linebreak</em> |
| public | <strong>function getURL()</strong> : <em>string</em><br /><em>Get the URL of the article which is either the URL of the post connected to the article or the value of the option "overridingURL". This function will return an empty string if the article does'nt have a URL</em> |
| public | <strong>function hasChildren()</strong> : <em>bool</em><br /><em>Tells whether or not the article is a parent of other articles (see getChildArticles())</em> |
| public | <strong>function hasImage()</strong> : <em>bool</em> |
| public | <strong>function hasPost()</strong> : <em>bool</em> |
| public | <strong>function isChild()</strong> : <em>bool</em> |
| public | <strong>function isEmpty()</strong> : <em>bool</em><br /><em>The article is considered "empty" if it's missing title, content and image</em> |
| protected | <strong>function isInScheduledInterval(</strong><em>string</em> <strong>$schedule_interval)</strong> : <em>bool</em><br /><em>Will try to parse a schedule-interval-formatted string and determine if we're currently in the time interval</em> |
| public | <strong>function isPublished()</strong> : <em>bool</em> |
| public | <strong>function isScheduled()</strong> : <em>bool</em> |
| public | <strong>function opt(</strong><em>string</em> <strong>$opt</strong>, <em>mixed</em> <strong>$default=bool/false)</strong> : <em>string</em><br /><em>Get an article option, will return the value of $default if the option does'nt exist</em> |
| public | <strong>function toArray()</strong> : <em>array</em><br /><em>Get all data of the article as an array</em> |