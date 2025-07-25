
This is example filter 2.

## Example

```php
add_filter( 'example_filter2', function ( $text ) {
    return strtolower( $text );
} );
```

## Parameters

- *`string`* `$text` The text to modify.
- *`string`* `$mode` Extra information that might be useful.

## Returns

`string` The modified text.

## Files

- [/example.php:28](https://github.com/akirk/extract-wp-hooks/blob/main//example.php#L28)
```php
apply_filters( 'example_filter2', $text, $mode )
```



[← All Hooks](Hooks)
