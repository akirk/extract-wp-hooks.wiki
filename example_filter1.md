
This is example filter 1.

### Auto-generated Example

```php
add_filter(
    'example_filter1',
    function (
        string $text,
        string $mode
    ) {
        // Your code here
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

`Extract_Hooks\Return` the modified text.

## Files

- [/example.php:10](https://github.com/akirk/extract-hooks/blob/main//example.php#L10)
```php
apply_filters( 'example_filter1', $text, $mode )
```



[Hooks](Hooks)
