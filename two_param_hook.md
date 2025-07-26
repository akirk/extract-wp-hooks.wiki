## Auto-generated Example

```php
add_filter(
   'two_param_hook',
    function(
        $first,
        $second
    ) {
        // Your code here.
        return $first;
    },
    10,
    2
);
```

## Parameters

- `$first`
- `$second`

## Files

- [tests/fixtures/two_params.php:8](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/two_params.php#L8)
```php
apply_filters( 'two_param_hook', $first, $second )
```



[← All Hooks](Hooks)
