## Description

Define a custom field as part of a field group. This must be used within a `fields` or `sub_fields` array as part of [Alloy::Fieldset](https://github.com/cloudcitycoders/alloy/wiki/Fieldset).

## Usage

```php
Alloy::Field( $type, $label, $name, $args );
```

## Parameters

**$type**
(string) (required) The type of field being registered. _Example: textarea_

**$label**
(string) (required) The label of the field. This is what people see.

**$name**
(string) (required) The name of the field. This is what you use when getting the field value. 

**$args**
(array) (optional) An array of Advanced Custom Fields args for that particular field.

## Example — A Text Field

```php
Alloy::Field( 'text', 'Sub Title', 'sub_title' )
```

## Example — A Select Field

```php
Alloy::Field( 'select', 'Color Options', 'sub_title' array( 
  'choices' => array(
    'red' => 'Red',
    'blue' => 'Blue'
  )
) )
```

## Example — A Repeater Field

```php
Alloy::Field( 'repeater', 'Slides', 'slides' array( 
  'button_label' => 'Add Slide',
  'max' => '5',
  'layout' => 'block',
  'sub_fields' => array(
    Alloy::Field( 'text', 'Title', 'title' ),
    Alloy::Field( 'textarea', 'Description', 'description' ),
    Alloy::Field( 'image', 'Background Image', 'bg_image', array(
      'instructions' => 'Dimensions: 1500 x 750',
      'return_format' => 'url'
    ) )
  )
) )
```

The above example would create a repeater field for a slider. It would allow for a maximum of 5 slides.

## Example — A Flexible Content Field

```php
Alloy::Field('flexible_content', 'Page Builder', 'page_builder', array(
  'button_label' => 'Add Module',
  'layouts' => array(
    Alloy::Layout( 'Hero', 'hero', array(
      'sub_fields' => array(
        Alloy::Field( 'text', 'Title', 'title' ),
        Alloy::Field( 'textarea', 'Description', 'description' ),
        Alloy::Field( 'image', 'Background Image', 'bg_image', array(
          'instructions' => 'Dimensions: 1500 x 750',
          'return_format' => 'url'
        ) ),
      )
    ) ),
    Alloy::Layout( 'Content', 'content', array(
      'sub_fields' => array(
        Alloy::Field( 'wysiwyg', 'Content', 'content' ),
      )
    ) ),
  )
) )
```

The above example would add a Flexible Content field with hero and content sections.

## Related

* [Alloy::Fieldset](https://github.com/cloudcitycoders/alloy/wiki/Fieldset)

## Changelog

- Since 0.1.0