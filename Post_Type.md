Post_Type allows you to quickly and easily add new post types to the website you are building:

```php
add_action( 'init', function() {

  Alloy::Post_Type('new', array(
    'label' => 'Team',
  ));

} );
```