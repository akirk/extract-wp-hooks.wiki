
A hook with a malformed example.

## Example

add_filter( 'malformed_example_hook', function( $value ) {
return $value;
} );

## Parameters

- *`string`* `$value` The value.

## Files

- [tests/fixtures/malformed_example_hook.php:12](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/malformed_example_hook.php#L12)
```php
apply_filters( 'malformed_example_hook', $value )
```



[← All Hooks](Hooks)
