
Test file with two parameters

## Auto-generated Example

```php
add_action(
   'two_param_hook',
    function(
        $param1,
        $param2,
        $first,
        $second
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- `$param1`
- `$param2`
- `$first`
- `$second`

## Files

- [tests/fixtures/two_params_action.php:6](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/two_params_action.php#L6)
```php
do_action( 'two_param_hook', $param1, $param2 )
```

- [tests/fixtures/two_params.php:8](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/two_params.php#L8)
```php
apply_filters( 'two_param_hook', $first, $second )
```



[← All Hooks](Hooks)
