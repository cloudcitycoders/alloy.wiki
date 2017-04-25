## Description

Retrieve commonly used WordPress and theme variables.

## Usage

```php
Alloy::Constant( $constant );
```

## Parameters

**$constant**
(string) (required) The variable you want to access. _Example: blog_url_

## Available Constants

* `site_title` The title of the WordPress instance.
* `site_url` The URL of the WordPress instance. 
* `theme_url` The URL to the active theme.
* `theme_dir` The directory path to the active theme.
* `assets_url` The URL to the assets directory that contains CSS, JavaScript and media files.
* `css_url` The URL to the CSS directory inside the assets folder.
* `js_url` The URL to the JavaScript directory inside the assets folder.
* `media_url` The URL to the folder that contains images, videos and other media inside the assets folder.

## Example

```php
$site_url = Alloy::Constant('site_url');
```

The above would output the URL string stored in `siteurl`.

## Changing Values

You can change the output of these constants through the `/alloy/config/constants.config.php` file. Simply change the value of the constant you want to modify and save the file.

## Changelog

- Since 0.1.0