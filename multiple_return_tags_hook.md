
Filter with multiple return tags (unusual but should not crash).

## Auto-generated Example

```php
add_filter(
   'multiple_return_tags_hook',
    function( mixed $value ) {
        // Your code here.
        return $value;
    }
);
```

## Parameters

- *`mixed`* `$value` The value to filter.

## Returns

`string` When the value is a string.

## Files

- [tests/fixtures/multiple_return_tags.php:9](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/multiple_return_tags.php#L9)
```php
apply_filters( 'multiple_return_tags_hook', $value )
```



[← All Hooks](Hooks)
