All the parameters specified during the engine installation are stored in the `config.php` file.
Let’s consider the example of the `config.php` file and all possible parameters.

## About config.php

This file is located in the same folder as other S2 files.
It stores parameters specified during the engine installation.
For fine-tuning the engine as described below, the `config.php` file needs to be edited manually.

Example of `config.php` contents right after installation:

```php
<?php

$db_type = 'mysqli';
$db_host = 'localhost';
$db_name = 's2';
$db_username = 'root';
$db_password = '';
$db_prefix = 'foo_';
$p_connect = false;

define('S2_BASE_URL', 'https://example.com');
define('S2_PATH', '');
define('S2_URL_PREFIX', '');

$s2_cookie_name = 's2_cookie_209796818';
```

## Database Connection

Configured with the following variables:

```php
$db_type = 'mysql';     // Database type (see below)
$db_host = 'localhost'; // Host running the database server
$db_name = 's2';        // Database name containing S2 tables
$db_username = 'root';  // Database username
$db_password = '';      // Database user password
$db_prefix = 'foo_';    // S2 tables prefix
$p_connect = false;
```

`$db_type` defines which database to connect to. Possible values:
- `mysql` (Mysql and MariaDB);
- `pgsql` (PostgreSQL);
- `sqlite` (SQLite).

## URL Setup

During installation, the `S2_BASE_URL` parameter value is specified,
containing the full site address without a trailing slash.
`S2_PATH` contains the same address without protocol and domain.

If S2 is installed in the website root, parameter values should be:

```php
define('S2_BASE_URL', 'https://example.com');
define('S2_PATH', '');
```

If S2 is installed in a folder, for example `subdir`, the values would be:

```php
define('S2_BASE_URL', 'https://example.com/subdir');
define('S2_PATH', '/subdir');
```

## URL Redirection

To use clean URLs, you need to configure the web server to redirect requests to the `index.php` file.

### Nginx

The nginx web server can be configured like this:

```nginx configuration
server {
    listen       80;
    listen       [::]:80;
    server_name  www.example.com;
    access_log   /var/www/example.com/logs/access.log;
    error_log    /var/www/example.com/logs/error.log error;
    return       301    http://example.com$request_uri;
}

server {
    listen       80;
    listen       [::]:80;
    server_name  example.com;

    root         /var/www/example.com/public_html;
    access_log   /var/www/example.com/logs/access.log;
    error_log    /var/www/example.com/logs/error.log error;

    location / {
        index           index.html index.php;
        try_files       $uri $uri/ /index.php?$args;
    }

    location ^~ /_pictures {
        index           index.html;
#        expires         1d;
    }

    location ~ \.php$ {
        try_files       $uri /index.php?$args;
        include         /etc/nginx/fastcgi.conf;
        fastcgi_pass    unix:/run/php/php8.4-fpm.sock;
    }
}
```

### Apache

If the web server is Apache with mod_rewrite enabled, redirection will work automatically
thanks to the `.htaccess` file included in the distribution:

```apacheconf
# BEGIN S2

<IfModule mod_rewrite.c>
# MultiViews interfers with proper rewriting
Options +FollowSymlinks -MultiViews

RewriteEngine On

# Uncomment and properly set the RewriteBase if the rewrite rules are not working properly
#RewriteBase /

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . index.php [L]
</IfModule>

# END S2
```

### Redirection Configuration in the config.php

For the S2 to generate links matching the URL scheme configured in the web server,
the `S2_URL_PREFIX` constant is used.
If redirection to index.php is configured (for example, using one of the methods above),
then `S2_URL_PREFIX` should be empty, and links will have the shortest form:

```php
define('S2_URL_PREFIX', '');             // https://example.com/section1/page1
```

Other possible values for `S2_URL_PREFIX` and examples of resulting URLs:

```php
// Works if index.php is configured as an index file for the root folder
define('S2_URL_PREFIX', '/?');           // https://example.com/?/section1/page1

// Works in some Apache and Nginx configurations
define('S2_URL_PREFIX', '/index.php');   // https://example.com/index.php/section1/page1

// Should work everywhere
define('S2_URL_PREFIX', '/index.php?');  // https://example.com/index.php?/section1/page1
```

During installation, the above `S2_URL_PREFIX` values are checked and the first working one is selected.
If you configure request redirection in the web server after installing the S2,
you'll likely need to change `S2_URL_PREFIX` in the `config.php` file as well.

## Other Optional Parameters

Definitions for these constants are best added to the `config.php` file.
This way they won't be overwritten during engine updates.

### Folder Configuration

`define('S2_IMG_DIR', '_pictures');` – overrides the folder for uploading images and other files.

### Forced Encryption in Control Panel

`define('S2_FORCE_ADMIN_HTTPS', 1);` – enables forced switching to https protocol in the control panel.
This constant is automatically added during installation if the engine detects `https` support.
Before manually adding this constant, make sure your hosting supports `https` protocol.

### Canonical URL

`define('S2_CANONICAL_URL', 1);` – enables canonical URL generation that will be added to all pages.
This helps search engines distinguish the primary website from its mirrors.

Use this setting if you:
- Haven't implemented HTTP to HTTPS redirects
- Haven't set up WWW to non-WWW redirects (or vice versa)
- Need to explicitly specify which URL version should be considered canonical

### Disabling Cache

`define('S2_DISABLE_CACHE', 1);` – disables cache
(writing configuration parameters and installed extensions to the `_cache` folder).
This parameter was introduced to allow engine operation on unusual hosting
where PHP can't get write permissions for the `_cache` folder.
Highly discouraged for use on normal hosting.

### Debugging

`define('S2_DEBUG', 1);` – enables debug information output for errors
and enables PHP notice output, as well as shows page generation time
and database query count in the `<!-- s2_querytime -->` placeholder.

`define('S2_DEBUG_VIEW', 1);` – enables a special template debugging mode with two key features:
1. Each template placeholder is outlined with a red border showing the placeholder's name
2. Every used [view](Styles#html-page-generation-with-templates-and-views) is highlighted
with a gray border containing a special button that displays the variables passed to that view

`define('S2_SHOW_QUERIES', 1);` – enables output the list of executed SQL queries
in the `<!-- s2_debug -->` placeholder.
