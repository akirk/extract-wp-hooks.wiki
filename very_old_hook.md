> **DEPRECATED**


Deprecated hook without version or replacement.

## Auto-generated Example

```php
add_action(
   'very_old_hook',
    function( int $id ) {
        // Your code here.
    }
);
```

## Parameters

- *`int`* `$id` Some ID.

## Files

- [tests/fixtures/deprecated_hooks.php:44](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/deprecated_hooks.php#L44)
```php
\do_action_deprecated( 'very_old_hook', array( $id ) )
```



[← All Hooks](Hooks)
