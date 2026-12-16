# my-plugin/analyze-text


Analyzes text and returns a sentiment result.

## Ability

- Namespace: `my-plugin`
- Name: `analyze-text`
- Label: `Analyze Text`
- Category: `text-processing`
- Execute callback: `my_plugin_analyze_text`
- Permission callback: `array('My_Plugin','can_analyze_text')`
- REST API: `true`

## Input Schema

**Type:** string

The text to analyze.

Minimum length: 10

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'string',
    'description' => __('The text to analyze.','my-plugin'),
    'minLength' => 10,
)
```

</details>

## Output Schema

**Type:** string

Allowed values: ["positive","negative","neutral"]

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'string',
    'enum' => array(
        'positive',
        'negative',
        'neutral',
    ),
)
```

</details>

## Metadata

**REST API availability:** Yes

**Read-only:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'show_in_rest' => true,
    'annotations' => array(
        'readonly' => true,
    ),
)
```

</details>

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-plugin/analyze-text' );

if ( $ability ) {
    $input = 'ExampleExample';
    $result = $ability->execute( $input );

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
```

## Files

- [tests/fixtures/wp_ability.php:6](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/wp_ability.php#L6)
```php
wp_register_ability(
		'my-plugin/analyze-text',
		array(
			'label'               => __( 'Analyze Text', 'my-plugin' ),
			'description'         => __( 'Analyzes text and returns a sentiment result.', 'my-plugin' ),
			'category'            => 'text-processing',
			'execute_callback'    => 'my_plugin_analyze_text',
			'permission_callback' => array( 'My_Plugin', 'can_analyze_text' ),
			'input_schema'        => array(
				'type'        => 'string',
				'description' => __( 'The text to analyze.', 'my-plugin' ),
				'minLength'   => 10,
			),
			'output_schema'       => array(
				'type' => 'string',
				'enum' => array( 'positive', 'negative', 'neutral' ),
			),
			'meta'                => array(
				'show_in_rest' => true,
				'annotations'  => array(
					'readonly' => true,
				),
			),
		)
	)
```



[← All Hooks](Hooks)
