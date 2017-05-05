## Description

Get a term.

## Usage

```php
$terms = Alloy::Term( 'get', $args );
```

## Parameters

**$action**
(string) (required) Right now the Term class only accepts "get" as the action. This tells it you are requesting data for a term.

**$args**
(array) (required) An array of arguments using the Alloy [data request syntax](https://github.com/cloudcitycoders/alloy/wiki/Data-Request-Syntax). The `query` array should contain `field`, `value,` and `taxonomy`. See [get_term_by](https://codex.wordpress.org/Function_Reference/get_term_by#Parameters).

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
$category = Alloy::Term('get', array(
  'query' => array(
    'field' => 'slug',
    'value' => 'uncategorized',
    'taxonomy' => 'category'
  ),
  'return' => array(
    'slug',
    'name'
  )
));
```

The above example will return data for the category that has the slug "uncategorized". It will return the slug and the name of this term.

## Changelog

- Since 0.1.0