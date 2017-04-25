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

**handle**
_(string)(required)_ Name of the file. This must be unique. 

**src**
_(string)(optional)_ The URL path to the file. If not specified Alloy will set the path to use the URL to the CSS or JavaScript directory as defined in the Constants class. 

**deps**
_(array)(optional)_ An array of registered stylesheet or script handles this file depends on.

**ver**
_(string|bool|null)(optional)_ The version of this file. Used for cache busting purposes.

**media**
_(string)(optional)_ The media that this stylesheet has been defined for. Only when `type` is set to `css`.

**in_footer**
_(string)(optional)_ Whether to load the script in the bottom of the page document or not. Unlike WordPress the default here is set to true. Only when the `type` is set to `js`.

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