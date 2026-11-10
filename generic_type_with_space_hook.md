
Filters the AT Tags emitted in the page head.

## Auto-generated Example

```php
add_filter(
   'generic_type_with_space_hook',
    function( array<string, string[]> $tags ) {
        // Your code here.
        return $tags;
    }
);
```

## Parameters

- *`array<string, string[]>`* `$tags` Tag name => list of AT-URIs.

## Returns

`array<string, string[]>` The filtered tags.

## Files

- [tests/fixtures/generic_type_with_space.php:8](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/generic_type_with_space.php#L8)
```php
apply_filters( 'generic_type_with_space_hook', $tags )
```



[← All Hooks](Hooks)
