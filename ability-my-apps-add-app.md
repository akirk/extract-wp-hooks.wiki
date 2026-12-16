# my-apps/add-app

## Ability

- Namespace: `my-apps`
- Name: `add-app`
- REST API: `true`

## Input Schema

**Type:** object

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| name | string | Yes |  |  |
| url | string | Yes | App URL. |  |

<details>
<summary>Schema definition</summary>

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

</details>

## Output Schema

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| url | string | No | Returned URL. |  |
| apps | array | No |  |  |

### apps

**Type:** array

### apps: List item

**Type:** object

### apps: List item: Additional field value

**Type:** string

Allowed values: ["a","b"]

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'properties' => array_merge(
        array(
            'url' => array(
                'type' => 'string',
                'description' => 'Returned URL.',
            ),
        ),
        array(
            'apps' => array(
                'type' => 'array',
                'items' => array(
                    'type' => 'object',
                    'additionalProperties' => array(
                        'type' => 'string',
                        'enum' => array(
                            'a',
                            'b',
                        ),
                    ),
                ),
            ),
        ),
    ),
    'additionalProperties' => false,
)
```

</details>

## Metadata

**Read-only:** No

**Instructions:** Use one icon &#124; value.

**Annotation: custom_hint:** Keep me

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'annotations' => array(
        'readonly' => false,
        'instructions' => 'Use one icon | value.',
        'custom_hint' => 'Keep me',
    ),
    'show_in_rest' => true,
)
```

</details>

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
			'meta' => array( 'annotations' => array( 'readonly' => false, 'instructions' => 'Use one icon | value.', 'custom_hint' => 'Keep me' ), 'show_in_rest' => true ),
		) )
```



[← All Hooks](Hooks)
