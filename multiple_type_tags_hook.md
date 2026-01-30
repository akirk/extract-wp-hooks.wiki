
Filter term arguments before creating the term.


Term arguments.

}

## Auto-generated Example

```php
add_filter(
   'multiple_type_tags_hook',
    function( array $args ) {
        // Your code here.
        return $args;
    }
);
```

## Parameters

- *`array`* `$args` {
  - *`string`* `$name` Term name.
  - *`string`* `$slug` Term slug.
  - *`int`* `$parent` Parent term ID.
  - *`string`* `$taxonomy` Taxonomy name.
  - *`int`* `$level` Hierarchy level (1-6).
  - *`array<string, string>`* `$location` Full location data array.

## Files

- [tests/fixtures/multiple_type_tags.php:18](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/multiple_type_tags.php#L18)
```php
apply_filters(
	'multiple_type_tags_hook',
	array(
		'name'     => $name,
		'slug'     => $slug,
		'parent'   => $parent_id,
		'taxonomy' => $taxonomy,
		'level'    => $level,
		'location' => $location,
// ...
```



[← All Hooks](Hooks)
