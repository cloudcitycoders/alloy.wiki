## Description

Create a group of custom fields. This requires the Advanced Custom Fields plugin to be active. This must be called from a globally accessible file such as `functions.php`.

## Usage

```php
add_action( 'init', function() {

  Alloy::Fieldset( $action, $args );

} );
```

## Parameters

**$action**
(string) (required) Right now the Fieldset class only accepts "register" as the action. This tells it you are registering a new group of fields.

**$args**
(array) (required) An array of arguments. `group_args` and `fields` must be present within this array. `group_args` requires the `title` to be set. You can pass any [ACF group settings variables](https://www.advancedcustomfields.com/resources/register-fields-via-php/#group-settings) to this array. `fields` will accept a list of [Alloy::Field](https://github.com/cloudcitycoders/alloy/wiki/Field) calls.

## Example

```php
Alloy::Fieldset('register', array(
  'group_args' => array(
    'title' => 'Post Options',
    'location' => array(
      array(
        array(
          'param' => 'post_type',
          'operator' => '==',
          'value' => 'post'
        )
      )
    )
  ),
  'fields' => array(
    Alloy::Field( 'text', 'Sub Title', 'sub_title' )
  )
));
```

The above example will add a "Post Options" section containing a field for Sub Title to any edit post screen for the `post` post type.

## Related

* [Alloy::Field](https://github.com/cloudcitycoders/alloy/wiki/Field)

## Changelog

- Since 0.1.0