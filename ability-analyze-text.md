# analyze-text


Analyzes text.

## Ability

- Name: `analyze-text`
- Label: `Analyze Text`
- Category: `text-processing`
- Execute callback: `my_plugin_analyze_text`
- Permission callback: `__return_true`

## Auto-generated Example

```php
$ability = wp_get_ability( 'analyze-text' );

if ( $ability ) {
    $result = $ability->execute();

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
```

## Files

- [tests/fixtures/wp_ability_without_namespace.php:3](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/wp_ability_without_namespace.php#L3)
```php
wp_register_ability(
		'analyze-text',
		array(
			'label'               => 'Analyze Text',
			'description'         => 'Analyzes text.',
			'category'            => 'text-processing',
			'execute_callback'    => 'my_plugin_analyze_text',
			'permission_callback' => '__return_true',
		)
	)
```



[← All Hooks](Hooks)
