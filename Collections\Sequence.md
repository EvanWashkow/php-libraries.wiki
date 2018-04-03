`\PHP\Collections\Sequence`

https://github.com/EvanWashkow/php-libraries/blob/master/PHP/Collections/Sequence.php


## Introduction

Similar to a Java / C# `List`. Stores multiple entries in sequential order, starting at index 0 and incrementing from there for each additional entry. This also enforces strict typing (if desired to do so), ensuring every value is of, or derived from, the type.

Sidenote: I would have named this `List`, had I been able to. However, `List` is a reserved keyword in PHP, and it could not be used.


## `getIndexOf()`

Search for, and return, the index of the specified value or -1 if that value does not exist.

Parameters:
1. `$value`: The value to search, and get the index, for
2. `int $offset = 0`: The index at which to start searching
3. `bool $isReverseSearch = false`: Search from the end of the sequence


## `loop()`

See [Traversable->loop()](https://github.com/EvanWashkow/php-libraries/wiki/Collections%5CTraversable#loop)