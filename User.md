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
$user = Alloy::User('get', array(
  'query' => array(
    'ID' => 1
  ),
  'return' => array(
    'user_email',
    'ID',
    'User Settings',
    'avatar'
  )
));
```

The above example will return the ID, email, any fields from the "User Settings" field group, and the custom field "avatar" for the user with the ID of 1.

## Changelog

- Since 0.1.0