`\PHP\Collections\Iterator`

https://github.com/EvanWashkow/php-libraries/blob/master/PHP/Collections/Iterator.php


## Introduction

Defines a structure that can be iterated over.

## `loop()`

Parameters:
1. `callback $function`: The callback function to invoke for each item in the array, passing to it the key, value, and `...$args`
2. `&...$args`: The parameters to pass to the callback function in addition to the key and value

`callback $function` parameters:
1. The key
2. The value
3. `$args[ 0 ]`
4. `$args[ 1 ]`
5. etc.

**IMPORTANT** Prefer the `loop()` function to `foreach()`. PHP's Iterator interface does not work properly in nested `foreach()` loops. This is because PHP passes objects by reference, not by value. Therefore, when the inner loop executes, it is not operating on its own copy of the Iterator object, but on the same copy as the outer loop. This causes the inside loop to reset and increment the outer loop's cursor, since they are one and the same. When the inner loop finishes executing, the outer loop also exits since its cursor is now at an invalid position. The `loop()` function fixes this issue entirely by restoring the outer loop's cursor position after exiting the inner loop.


### `break` the loop

To `break` the loop, return a non-`null` value from the callback function. This value will also be returned by `loop()`.


### Examples:

```
// Any derivative of Iterator can be used: Sequence as an example
$iterator = new Sequence( 'string' );
$iterator->add( 'little bo peep' );
$iterator->add( 'bill' );
$iterator->add( 'joe' );
$iterator->add( 'sheep' );
$iterator->add( 'susan' );
$iterator->add( 'mountain rushmore' );

// Loop until "sheep" is found, returning longest name until that point
$longestName = '';
$sheepKey  = $iterable->loop( function( $key, $value, &$longestName ) {

    // For kicks and giggles along the way, see who has the longest name
    if ( strlen( $longestName ) < strlen( $value )) {
        $longestName = $value;
    }

    // Break the loop. We found the sheep!
    if ( 'sheep' === $value ) {
        return $key;
    }
}, $longestName );

error_log( $longestName ); // 'little bo peep'
error_log( $sheepKey );  // 3
```