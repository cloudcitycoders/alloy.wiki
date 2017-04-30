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
(array) (required) An array of arguments. `group_args` and `fields` must be present within this array.

## Example

```php
add_action( 'init', function() {

  Alloy::Post_Type('new', array(
    'label' => 'Team',
    'slug' => 'team-members',
    'supports' => array('title', 'editor', 'thumbnail')
  ));

} );
```

The above example will register a post type with the label "Team", the slug "team-members" and it will display on the post edit screen the title, editor and featured image fields.

## Changelog

- Since 0.1.0