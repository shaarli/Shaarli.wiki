## Foreword

**Do not edit configuration options in index.php! Your changes would be lost.** 

Once your Shaarli instance is installed, the file `data/config.php` is generated:
* it contains all settings, and can be edited to customize values
* it defines which [plugins](Plugin-System) are enabled
* its values override those defined in `index.php`

## File and directory permissions
The server process running Shaarli must have:
- `read` access to the following resources:
    - PHP scripts: `index.php`, `application/*.php`, `plugins/*.php`
    - 3rd party PHP and Javascript libraries: `inc/*.php`, `inc/*.js`
    - static assets:
        - CSS stylesheets: `inc/*.css`
        - `images/*`
    - RainTPL templates: `tpl/*.html`
- `read`, `write` and `execution` access to the following directories:
    - `cache` - thumbnail cache
    - `data` - link data store, configuration options
    - `pagecache` - Atom/RSS feed cache
    - `tmp` - RainTPL page cache

On a Linux distribution:
- the web server user will likely be `www` or `http` (for Apache2)
- it will be a member of a group of the same name: `www:www`, `http:http`
- to give it access to Shaarli, either:
    - unzip Shaarli in the default web server location (usually `/var/www/`) and set the web server user as the owner
    - put users in the same group as the web server, and set the appropriate access rights
- if you have a domain / subdomain to serve Shaarli, [configure the server](Server-configuration) accordingly

## Example `data/config.php`
See also [[Plugin System]].

```php
<?php 
// User login
$GLOBALS['login'] = '<login>';

// User password hash
$GLOBALS['hash'] = '200c452da46c2f889e5e48c49ef044bcacdcb095';

// Password salt
$GLOBALS['salt'] = '13b654102321576033d8473b63a275a1bf94c0f0'; 

// Local timezone
$GLOBALS['timezone'] = 'Africa/Abidjan';
date_default_timezone_set('Africa/Abidjan');

// Shaarli title
$GLOBALS['title'] = 'My Little Shaarly';

// Link the Shaarli title points to
$GLOBALS['titleLink'] = '?';

// HTTP referer redirector
$GLOBALS['redirector'] = '';

// Disable session hijacking
$GLOBALS['disablesessionprotection'] = false; 

// Whether new links are private by default
$GLOBALS['privateLinkByDefault'] = false;

// Enabled plugins
// Note: each plugin may provide further settings through its own "config.php"
$GLOBALS['config']['ENABLED_PLUGINS'] = array('addlink_toolbar', 'qrcode');

// Subdirectory where Shaarli stores its data files.
// You can change it for better security.
$GLOBALS['config']['DATADIR'] = 'data';

// File used to store settings
$GLOBALS['config']['CONFIG_FILE'] = 'data/config.php';

// File containing the link database
$GLOBALS['config']['DATASTORE'] = 'data/datastore.php';

// Number of links displayed per page
$GLOBALS['config']['LINKS_PER_PAGE'] = 20;

// File recording failed login attempts and IP bans
$GLOBALS['config']['IPBANS_FILENAME'] = 'data/ipbans.php';

// Failed login attempts before being banned
$GLOBALS['config']['BAN_AFTER'] = 4;

// Duration of an IP ban, in seconds (30 minutes)
$GLOBALS['config']['BAN_DURATION'] = 1800;

// If set to true, everyone will be able to add, edit and remove links,
// as well as change configuration
$GLOBALS['config']['OPEN_SHAARLI'] = false;

// Do not show link timestamps
$GLOBALS['config']['HIDE_TIMESTAMPS'] = false;

// Set to false to disable local thumbnail cache, e.g. due to limited disk quotas
$GLOBALS['config']['ENABLE_THUMBNAILS'] = true;

// Thumbnail cache directory
$GLOBALS['config']['CACHEDIR'] = 'cache';

// Enable feed (rss, atom, dailyrss) cache
$GLOBALS['config']['ENABLE_LOCALCACHE'] = true;

// Feed cache directory
$GLOBALS['config']['PAGECACHE'] = 'pagecache';

// RainTPL cache directory (keep the trailing slash!)
$GLOBALS['config']['RAINTPL_TMP'] = 'tmp/';

// RainTPL template directory (keep the trailing slash!)
$GLOBALS['config']['RAINTPL_TPL'] = 'tpl/';

// Whether Shaarli checks for new releases at https://github.com/shaarli/Shaarli
$GLOBALS['config']['ENABLE_UPDATECHECK'] = true;

// File to store the latest Shaarli version
$GLOBALS['config']['UPDATECHECK_FILENAME'] = 'data/lastupdatecheck.txt';

// Delay between version checks (requires to be logged in) (24 hours)
$GLOBALS['config']['UPDATECHECK_INTERVAL'] = 86400;

// For each link, display a link to an archived version on archive.org
$GLOBALS['config']['ARCHIVE_ORG'] = false;

// The RSS item links point:
// true   =>  directly to the link
// false  =>  to the entry on Shaarli (permalink)
$GLOBALS['config']['ENABLE_RSS_PERMALINKS'] = true;

// Hide all links to non-logged users
$GLOBALS['config']['HIDE_PUBLIC_LINKS'] = false;

$GLOBALS['config']['PUBSUBHUB_URL'] = '';

// Show an ATOM Feed button next to the Subscribe (RSS) button.
// ATOM feeds are available at the address ?do=atom regardless of this option.
$GLOBALS['config']['SHOW_ATOM'] = false;

// Set this to true if the redirector requires encoded URL, false otherwise.
$GLOBALS['config']['REDIRECTOR_URLENCODE'] = true;
?>
```

## Additional configuration

The playvideos plugin may require that you adapt your server's [Content Security Policy](https://github.com/shaarli/Shaarli/blob/master/plugins/playvideos/README.md#troubleshooting) configuration to work properly.
