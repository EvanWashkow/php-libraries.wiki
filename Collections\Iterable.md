## Introduction

`\PHP\Collections\Iterable`

Defines a structure that can be iterated over.


## Methods

There are only (and probably ever) two:

### `construct( array $entries )`

Takes in the array of entries to be looped over

### `loop( callback $function, &...$args )`

Invokes the callback function for every item in the array, passing, in order:
1. The index
2. The value
3. Arbitrary parameter #1
4. Arbitrary parameter #2
5. etc.

To pass the "arbitrary parameter" to the callback function, simply list them, in order, after the function definition (see the Example below).

To exit the loop early, simply return a non-`null` value


## Examples:

```
$iterable = new Iterable( [ 'little bo peep', 'bill', 'joe', 'sheep', 'susan', 'mountain rushmore' ] );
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