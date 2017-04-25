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


* theme_url
* theme_dir

## Example

```php
$blog_url = Alloy::Constant('blog_url');
```

The above would output the URL string stored in `siteurl`.

## Changelog

- Since 0.1.0