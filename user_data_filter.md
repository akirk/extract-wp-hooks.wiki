
Test hook with example code

This hook allows filtering the user data before saving.

## Example

```php
add_filter('user_data_filter', function($data, $user_id) {
    $data['last_modified'] = current_time('mysql');
    return $data;
}, 10, 2);
```

## Parameters

- *`array`* `$data` The user data array
- *`int`* `$user_id` The user ID

## Returns

`array` Modified user data

## Files

- [tests/fixtures/docblock_with_example.php:19](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/docblock_with_example.php#L19)
```php
apply_filters( 'user_data_filter', $data, $user_id )
```



[← All Hooks](Hooks)
