
A hook with a description but no parameter tags.

## Auto-generated Example

```php
add_filter(
   'description_only_hook',
    function(
        $value,
        $extra
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- `$value`
- `$extra`

## Files

- [tests/fixtures/description_only_docblock_hook.php:5](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/description_only_docblock_hook.php#L5)
```php
apply_filters( 'description_only_hook', $value, $extra )
```



[← All Hooks](Hooks)
