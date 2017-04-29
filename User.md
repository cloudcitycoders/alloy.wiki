## Description

Return selected data for a specified user.

## Usage

```php
$user = Alloy::User($action, $args);
```

## Parameters

**$action**
(string) (required) Right now the User class only accepts "get" as the action. This tells it you are requesting data.

**$args**
(array) (required) An array of arguments using the Alloy [data request syntax](https://github.com/cloudcitycoders/alloy/wiki/Data-Request-Syntax).

## Presets

You can return the following built in WordPress fields for a given user:

* ID
* user_nicename
* user_email
* user_url
* user_registered
* display_name
* first_name
* last_name
* nickname
* description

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