## Auto-generated Example

```php
add_filter(
    'complex_hook',
    function (
        $option,
        $ID,
        array $string_list
    ) {
        // Your code here.
        return $option;
    },
    10,
    3
);
```

## Parameters

- `$option`
- `$ID`
- *`array`* `$string_list`

## Files

- [tests/fixtures/complex_params.php:10](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/complex_params.php#L10)
```php
apply_filters(
		'complex_hook',
		get_option( 'setting' ),
		$user->ID,
		array( 'key' => 'value' )
	)
```



[← All Hooks](Hooks)
