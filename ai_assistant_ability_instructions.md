## Auto-generated Example

```php
add_filter(
   'ai_assistant_ability_instructions',
    function(
        string $value,
        $ability_id,
        $arguments,
        $result
    ) {
        // Your code here.
        return $value;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$value`
- `$ability_id`
- `$arguments`
- `$result`

## Files

- [tests/fixtures/empty_string_param.php:2](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/empty_string_param.php#L2)
```php
apply_filters( 'ai_assistant_ability_instructions', '', $ability_id, $arguments, $result )
```



[← All Hooks](Hooks)
