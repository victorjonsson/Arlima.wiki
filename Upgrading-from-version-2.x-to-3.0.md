We have since the beginning of 2014 started to work on version 3.0 of Arlima. This is a critical upgrade of the code to make sure that Arlima can be used with future versions of WordPress without having to bend forks with mind-power. 

The major changes in the new version can be boiled down to the following:

- jquery-tmpl has been replaced with Mustache
- jQuery nestedSortable has been removed. The plugin now only relies on jQuery-UI
- Some major refactoring of the javascript code in the list manager
- All previously deprecated functions and arguments are now removed.

**The first stable version of Arlima 3.1 will be released some time during the spring of 2015**

There should not be any problems to upgrade from version 2.8.6 to 3.1 as long as you don't have custom code that interacts with Arlima, here's what you need to look into if that is the case:

**Article templates** has to be re-written following the Mustache syntax. You can take a look at article.tmpl shipped with the plugin to get you going. [Click here for more info](https://github.com/victorjonsson/Arlima/wiki/Custom-article-templates)

**The article object** used in the Arlima filters and the Mustache templates has some [renamed properties](https://github.com/victorjonsson/Arlima/wiki/Filters-and-actions#wiki-article-array).
 