
This is example filter 2.

### Example

```php
add_filter( 'example_filter2', function ( $text ) {
    return strtolower( $text );
} );
```

## Parameters

- *`string`* `$text` The text to modify.
- *`string`* `$mode` Extra information that might be useful.

## Returns

`Extract_Hooks\Return` the modified text.

## Files

- [/example.php:26](https://github.com/akirk/extract-hooks/blob/main//example.php#L26)
```php
apply_filters( 'example_filter2', $text, $mode )
```



[Hooks](Hooks)
