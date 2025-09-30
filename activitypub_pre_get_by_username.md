
Filter the username before we do anything else.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_get_by_username',
    function(
        null $pre,
        string $username
    ) {
        // Your code here.
        return $pre;
    },
    10,
    2
);
```

## Parameters

- *`null`* `$pre` The pre-existing value.
- *`string`* `$username` The username.

## Files

- [tests/fixtures/null_param.php:8](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/null_param.php#L8)
```php
apply_filters( 'activitypub_pre_get_by_username', null, $username )
```



[← All Hooks](Hooks)
