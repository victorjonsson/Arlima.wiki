In this document we will try to go through the integral parts of Arlimas system design on the server side. What you will find reading this documentation is that Arlima is a somewhat stand-alone system integrated with WordPress in form of a plugin. This is an intentional design, treating portability and modifiability as two highly prioritized quality attributes of the system architecture.

**Table of contents**

- [UML](#uml) — The overall design of the core system. 
- [Conceptual model](#conceptual-model) — What is what and how do they all relate to one another.
- [Object repositories](#object-repositories) — Lorem te ipsum
- [List builder](#constructing-list-objects) — Putting it all together


### UML

Looking at the model below you'll see the design of Arlima at its core. Arlima has two responsibilites on the server side, creation of objects and rendering of lists. Arlima does this with help of the underlying CMS (WordPress) and Mustache. Arlima never interacts directly with these two helper systems, all is handled via the facades `TemplateEngine` and `CMSInterface`

![UML](uml.png?v3)

### Conceptual model 

Lorem te ipsum...

![Concept](concept.png)

### Object repositories

Lorem te ipsum dolor sit amet...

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
