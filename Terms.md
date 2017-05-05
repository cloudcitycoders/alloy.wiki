## Description

Get a list of terms.

## Usage

```php
$terms = Alloy::Terms( 'get', $args );
```

## Parameters

**$action**
(string) (required) Right now the Terms class only accepts "get" as the action. This tells it you are requesting a list of terms.

**$args**
(array) (required) An array of arguments using the Alloy [data request syntax](https://github.com/cloudcitycoders/alloy/wiki/Data-Request-Syntax). The `query` array should contain parameters from [get_terms](https://developer.wordpress.org/reference/functions/get_terms/#parameters).

## Presets

You can return the following built in WordPress fields for your terms:

* term_id
* name
* slug
* term_group
* term_taxonomy_id
* taxonomy
* description
* parent
* count

## Example

```php
$categories = Alloy::Terms('get', array(
 'query' => array(
   'taxonomy' => 'category',
   'hide_empty' => false
 ),
 'return' => array(
   'slug',
   'name',
   'Term Options'
 )
));
```

The above example will return any terms from the `category` taxonomy whether they have posts or not. The data returned will be the term slug, term name, and any fields from the Term Options custom field group.

## Changelog

- Since 0.1.0