
A hook with more parameter tags than actual parameters.

## Auto-generated Example

```php
add_filter(
   'extra_params_hook',
    function(
        string $first,
        string $second,
        string $third = null
    ) {
        // Your code here.
        return $first;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$first` The first parameter.
- *`string`* `$second` The second parameter.
- *`string`* `$third` A stale parameter that no longer exists.

## Files

- [tests/fixtures/extra_params_docblock_hook.php:9](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/extra_params_docblock_hook.php#L9)
```php
apply_filters( 'extra_params_hook', $first, $second )
```



[← All Hooks](Hooks)
