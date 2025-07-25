
This is example filter 1.

## Auto-generated Example

```php
add_filter(
    'example_filter1',
    function (
        string $text,
        string $mode
    ) {
        // Your code here.
        return $text;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$text` The text to modify.
- *`string`* `$mode` Extra information that might be useful.

## Returns

`string` The modified text.

## Files

- [/example.php:12](https://github.com/akirk/extract-wp-hooks/blob/main//example.php#L12)
```php
apply_filters( 'example_filter1', $text, $mode )
```



[← All Hooks](Hooks)
