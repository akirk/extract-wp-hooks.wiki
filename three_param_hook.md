
Test file with three parameters using do_action

## Auto-generated Example

```php
add_action(
   'three_param_hook',
    function(
        $param1,
        $param2,
        $param3
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- `$param1`
- `$param2`
- `$param3`

## Files

- [tests/fixtures/three_params_action.php:6](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/three_params_action.php#L6)
```php
do_action( 'three_param_hook', $param1, $param2, $param3 )
```



[← All Hooks](Hooks)
