## Auto-generated Example

```php
add_filter(
   'complex_hook_invalid_comment',
    function(
        $setting,
        $ID,
        array $string_list
    ) {
        // Your code here.
        return $setting;
    },
    10,
    3
);
```

## Parameters

- `$setting`
- `$ID`
- *`array`* `$string_list`

## Files

- [tests/fixtures/complex_params_invalid_comment_position.php:14](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/complex_params_invalid_comment_position.php#L14)
```php
apply_filters(
		'complex_hook_invalid_comment',
		$setting,
		$user->ID,
		array( 'key' => 'value' )
	)
```



[← All Hooks](Hooks)
