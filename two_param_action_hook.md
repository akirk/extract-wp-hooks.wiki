
Test file with two parameters using do_action

## Auto-generated Example

```php
add_action(
   'two_param_action_hook',
    function(
        $other_param1,
        $other_param2,
        $other_param3 = null
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$other_param1` Other variable names: `$param1`
- `$other_param2` Other variable names: `$param2`
- `$other_param3`

## Files

- [tests/fixtures/two_params_action_second_file.php:5](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/two_params_action_second_file.php#L5)
```php
do_action( 'two_param_action_hook', $other_param1, $other_param2, $other_param3 )
```

- [tests/fixtures/two_params_action.php:5](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/two_params_action.php#L5)
```php
do_action( 'two_param_action_hook', $param1, $param2 )
```



[← All Hooks](Hooks)
