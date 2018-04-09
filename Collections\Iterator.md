`\PHP\Collections\Iterator`

https://github.com/EvanWashkow/php-libraries/blob/master/PHP/Collections/Iterator.php


## Introduction

Defines a structure that can be iterated over.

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
$sheepIndex  = $iterable->loop( function( $index, $value, &$longestName ) {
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