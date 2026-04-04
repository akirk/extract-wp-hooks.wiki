
A hook with fewer parameter tags than actual parameters.

## Auto-generated Example

```php
add_filter(
   'missing_params_hook',
    function(
        string $first,
        $second,
        $third
    ) {
        // Your code here.
        return $first;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$first` The first parameter.
- `$second`
- `$third`

## Files

- [tests/fixtures/missing_params_docblock_hook.php:7](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/missing_params_docblock_hook.php#L7)
```php
apply_filters( 'missing_params_hook', $first, $second, $third )
```



[← All Hooks](Hooks)
