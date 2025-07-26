
Complex parameter test with docblock

## Auto-generated Example

```php
add_filter(
   'complex_hook',
    function(
        string $setting,
        int $user_id,
        array $options
    ) {
        // Your code here.
        return $setting;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$setting` The setting value
- *`int`* `$user_id` The user ID
- *`array`* `$options` Additional options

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
