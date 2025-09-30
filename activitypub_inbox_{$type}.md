
ActivityPub inbox action for specific activity types.

## Auto-generated Example

```php
add_action(
   'activitypub_inbox_*',
    function(
        array $data = null,
        int $user_id = null,
        Extract_WP_Hooks\Activity|\WP_Error $activity = null
    ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`Extract_WP_Hooks\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [tests/fixtures/dynamic_hook.php:9](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/dynamic_hook.php#L9)
```php
do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity )
```



[← All Hooks](Hooks)
