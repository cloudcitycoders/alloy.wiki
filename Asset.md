## Description

Add a CSS or JavaScript file to the site.

## Usage

```php
add_action( 'wp_enqueue_scripts', function() {

  Alloy::Asset( $action, $args );

} );
```

## Parameters

**$action**
(string) (required) Right now the Asset class only accepts "new" as the action. This tells it you are adding a new script or stylesheet.

**$args**
(array) (required) An array of arguments.

## Arguments

**type** 
_(string)(required)_ The type of file being enqueued. Either `css` or `js`. 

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