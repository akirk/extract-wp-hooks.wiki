
Test hook with Example word only

This hook allows filtering the post content.

## Example


You can use this hook like this:
add_filter('post_content_filter', 'my_filter_function');

## Parameters

- *`string`* `$content` The post content

## Returns

`string` Modified content

## Files

- [tests/fixtures/docblock_example_word_only.php:15](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/docblock_example_word_only.php#L15)
```php
apply_filters( 'post_content_filter', $content )
```



[← All Hooks](Hooks)
