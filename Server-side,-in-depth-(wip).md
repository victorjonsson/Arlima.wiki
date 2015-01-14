Lorem te ipsum



### Assemble list objects

To assemble list objects you can use `Arlima_ListBuilder` which can be accessed statically via `Arlima_List::builder`. This can "assemble" list objects following a set of instructions, it also uses method chaining.

Use either the method `id()` or `slug()` to reference a list object

```php

// Load the latest version of a list (future articles excluded)
$list = Arlima_List::builder()->id(12)->build();
$list = Arlima_List::builder()->slug('my-list')->build();

```