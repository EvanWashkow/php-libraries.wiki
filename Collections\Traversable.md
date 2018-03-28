`\PHP\Collections\Traversable`

https://github.com/EvanWashkow/php-libraries/blob/master/PHP/Collections/Traversable.php


## Introduction

Defines a structure that can be iterated over.


There are only (and probably ever) two:

## `construct()`

Parameters:
1. `array $entries`: The array of entries to be looped over

## `loop()`

Parameters:
1. `callback $function`: The callback function to invoke for each item in the array, passing to it the index, value, and `...$args`
2. `&...$args`: The parameters to pass to the callback function in addition to the index and value

`callback $function` parameters:
1. The index
2. The value
3. Arbitrary parameter #1
4. Arbitrary parameter #2
5. etc.

To pass "arbitrary parameters" to the callback function, simply list them, in order, after the function definition (see the Example below).

To exit the loop early, simply return a non-`null` value


## Examples:

```
$traversable = new Traversable( [ 'little bo peep', 'bill', 'joe', 'sheep', 'susan', 'mountain rushmore' ] );
$longestName = '';
$sheepIndex  = $traversable->loop( function( $index, $value, &$longestName ) {
    if ( strlen( $longestName ) < strlen( $value )) {
        $longestName = $value;
    }
    if ( 'sheep' === $value ) {
        return $index;
    }
}, $longestName );

error_log( $longestName ); // 'little bo peep'
error_log( $sheepIndex );  // 3
```