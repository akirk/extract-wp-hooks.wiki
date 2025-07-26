
Test file with multiple parameters

## Auto-generated Example

```php
add_filter(
   'multi_param_hook',
    function(
        $param1,
        $param2,
        $extra_data
    ) {
        // Your code here.
        return $param1;
    },
    10,
    3
);
```

## Parameters

- `$param1`
- `$param2`
- `$extra_data`

## Files

- [tests/fixtures/multiple_params.php:8](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/multiple_params.php#L8)
```php
apply_filters( 'multi_param_hook', $param1, $param2, $extra_data )
```



[← All Hooks](Hooks)
