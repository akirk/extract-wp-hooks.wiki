# my-apps/add-app

## Ability

- Namespace: `my-apps`
- Name: `add-app`
- REST API: `true`

## Input Schema

```php
array(
    'type' => 'object',
    'required' => array(
        'name',
        'url',
    ),
    'properties' => array_merge(
        array(
            'name' => array(
                'type' => 'string',
            ),
        ),
        array(
            'url' => array(
                'type' => 'string',
                'description' => __('App URL.','my-apps'),
            ),
        ),
    ),
)
```

## Output Schema

```php
array(
    'type' => 'object',
    'properties' => array(
        'url' => array(
            'type' => 'string',
            'description' => 'Returned URL.',
        ),
    ),
)
```

## Metadata

```php
array(
    'annotations' => array(
        'readonly' => false,
    ),
    'show_in_rest' => true,
)
```

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/add-app' );

if ( $ability ) {
    $input = array(
        'name' => 'Example',
        'url' => 'Example',
    );
    $result = $ability->execute( $input );

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
```

## Files

- [tests/fixtures/wp_ability_helpers.php:4](https://github.com/akirk/extract-wp-hooks/blob/main/tests/fixtures/wp_ability_helpers.php#L4)
```php
wp_register_ability( 'my-apps/add-app', array(
			'input_schema' => array( 'type' => 'object', 'required' => array( 'name', 'url' ), 'properties' => array_merge( array( 'name' => array( 'type' => 'string' ) ), self::properties( __( 'App URL.', 'my-apps' ) ) ) ),
			'output_schema' => self::output_schema(),
			'meta' => array( 'annotations' => array( 'readonly' => false ), 'show_in_rest' => true ),
		) )
```



[← All Hooks](Hooks)
