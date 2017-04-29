## Description

Alloy features the ability to query and return specified data for many different structures within WordPress. It utilizes a standardized style of array to query the data and return it in a specific way.

## Usage

```php
$data_request = array(
  'query' => array(
    // data to query for. ID is typically required.
  ),
  'return' => array(
    // fields to return
  )
);
$user = Alloy::User('get', $data_request);
```

## Returning WordPress Fields

Each method that allows for querying data (Post, User, etc.) has fields that are returned by WordPress. For instance if you are retrieving a post you can access anything within the WordPress post object that is returned. Example `post_type`. These are called presets in Alloy. Each method lists their presets on their own respective pages.

## Returning Groups of Custom Fields

If you are using the Advanced Custom Fields plugin you can return entire sets of group data. Simply specify the title of the field group. For example, if you are querying a post with the ID 45869 and want to get the post title and the fields in a group called "Post Options" you would do the following:

```php
$data_request = array(
  'query' => array(
    'ID' => 45869
  ),
  'return' => array(
    'post_title',
    'Post Options'
  )
);
$post = Alloy::Post('get', $data_request);
```

## Returning Custom Fields

If you are using the Advanced Custom Fields plugin you can return an individual field in addition to groups.. Simply specify the name of the field. To build on the above example if you want to return a field called "Intro Text" you would just add the name of the field to the return array:

```php
$data_request = array(
  'query' => array(
    'ID' => 45869
  ),
  'return' => array(
    'post_title',
    'Post Options',
    'intro_text'
  )
);
$post = Alloy::Post('get', $data_request);
```
