## Description

Create a taxonomy.

## Usage

```php
add_action( 'init', function() {

  Alloy::Taxonomy( $action, $args );

} );
```

## Parameters

**$action**
(string) (required) Right now the Taxonomy class only accepts "new" as the action. This tells it you are registering a new taxonomy.

**$args**
(array) (required) An array of arguments. `label` and `post_type` must always be defined. You may pass any argument from [register_taxonomy](https://codex.wordpress.org/Function_Reference/register_taxonomy) into this array. Alloy by default will use the label to generate the slug for this taxonomy. If you'd like to have a different slug simply pass a "slug" key in via the `$args` array. The `hierarchical` arg is set to true by default but can be overwritten.

## Example

```php
add_action( 'init', function() {

  Alloy::Taxonomy('new', array(
    'label' => 'Team Class',
    'post_type' => 'team-members'
  ));

} );
```

The above example will register a taxonomy called "Team Class" that belongs to the `team-members` post type.

## Changelog

- Since 0.1.0