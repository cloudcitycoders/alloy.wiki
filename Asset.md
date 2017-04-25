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

**data**
_(array)(optional)_ If you're adding a JavaScript file that requires data to be passed to it via `wp_localize_script()` you can set it up here. The array must have two keys. `handle` which will be the name of the object passed to the JavaScript file and `data` which will be the actual data sent to the JavaScript file. See below for an example.

## Example — Adding a CSS file

```php
add_action('wp_enqueue_scripts', function() {

  Alloy::Asset('new', array(
    'type' => 'css',
    'handle' => 'application.css'
  ));

});
```

## Example — Adding a JavaScript file

```php
add_action('wp_enqueue_scripts', function() {

  Alloy::Asset('new', array(
    'type' => 'js',
    'handle' => 'main.js'
  ));

});
```

## Example — Adding a Remote JavaScript file

```php
add_action('wp_enqueue_scripts', function() {

  Alloy::Asset('new', array(
    'type' => 'js',
    'handle' => 'jquery',
    'src' => '//ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js'
  ));

});
```

## Example — Adding data to a JavaScript file

```php
add_action('wp_enqueue_scripts', function() {

  Alloy::Asset('new', array(
    'type' => 'js',
    'handle' => 'main.js',
    'data' => array(
      'handle' => 'myajax',
      'data' => array(
        'ajax_url' => admin_url( 'admin-ajax.php' )
      )
    )
  ));

});
```

## Changelog

- Since 0.1.0