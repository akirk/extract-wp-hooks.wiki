## Auto-generated Example

```php
add_filter(
   'no_title_hook',
    function(
        string $value,
        int $count
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$value` The value.
- *`int`* `$count` The count.

## Files

- [tests/fixtures/no_title_docblock_hook.php:6](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/no_title_docblock_hook.php#L6)
```php
apply_filters( 'no_title_hook', $value, $count )
```



[← All Hooks](Hooks)
