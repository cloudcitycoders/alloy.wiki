## Description

Return selected data for a specified user.

## Usage

```php
$user = Alloy::User('get', array(
  'query' => array(
    'ID' => 1
  ),
  'return' => array
    'ID'
  )
));
```

## Parameters

**$action**
(string) (required) Right now the Post_Type class only accepts "new" as the action. This tells it you are registering a new post type.

**$args**
(array) (required) An array of arguments. "label" must always be defined. You may pass any argument from [register_post_type](https://codex.wordpress.org/Function_Reference/register_post_type) into this array. Alloy by default will use the label to generate the slug for this post type. If you'd like to have a different slug simply pass a "slug" key in via the `$args` array. `public` is set to true by default unlike the `register_post_type` default. This can be overwritten.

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