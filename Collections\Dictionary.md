`\PHP\Collections\Dictionary`

https://github.com/EvanWashkow/php-libraries/blob/master/PHP/Collections/Dictionary.php


## Introduction

Similar to a Java / C# `Dictionary`. Stores multiple entries in an unordered list, where the value is stored at the provided index (or key), "mapping" the value to that index. This also enforces strict typing (if desired to do so), ensuring every index and value is of, or derived from, its specified, corresponding type.

## `__construct()`

Parameters
1. `$indexType`: Specifies the type requirement for all indices. An empty string permits all types. Must be either 'string' or 'integer'.
2. `$valueType`: Specifies the type requirement for all values. An empty string permits all types.

By specifying either type, it forces every entry to be of, or derived from, that type. If, for example, the `$valueType` was specified as `'WP_User'`, every value in the dictionary is a `WP_User` object, or derived from it. If the user attempts to add an integer instead, the Dictionary will throw a warning message, complaining about type mis-match.


## `loop()`

See [Traversable->loop()](https://github.com/EvanWashkow/php-libraries/wiki/Collections%5CTraversable#loop)