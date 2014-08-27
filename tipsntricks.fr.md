# Divers

### Personnalisation du thème
 * Vous pouvez modifiant l'apparence de votre Shaarli en entrant des règles CSS dans le fichier inc/user.css
 * Ne modifiez pas le fichier inc/shaarli.css, il sera écrasé si vous effectuez une mise à jour de Shaarli
 * Des thèmes pour shaarli sont disponibles sur https://github.com/nodiscc/shaarli-themes

### pubsubhubbub support
Download [publisher.php](https://pubsubhubbub.googlecode.com/git/publisher_clients/php/library/publisher.php) at the root of your Shaarli installation and set `$GLOBALS['config']['PUBSUBHUB_URL']` in your `config.php`

### Exporting from Diigo

If you export your bookmark from Diigo, make sure you use the Delicious export, not the Netscape export. (Their Netscape export is broken, and they don't seem to be interested in fixing it.)


### Hosting
 * On **free.fr** : Please note that free uses php 5.1 and thus you will not have autocomplete in tag editing.  Don't forget to create a `sessions` directory at the root of your webspace. Then rename the file to `.php5` or create a `.htaccess` file in the directory where Shaarli is located containing:

```
php 1
SetEnv PHP_VER 5
```

 * If you have an error such as: `Parse error: syntax error, unexpected '=', expecting '(' in /links/index.php on line 54`, it means that your host is using php4, not php5. 
 * On **1and1** : If you add the link from the page (and not from the bookmarklet), Shaarli will no be able to get the title of the page. You will have to enter it manually. (Because they have disabled the ability to download a file through HTTP).
 * On hosts which forbid outgoing HTTP requests (such as free.fr), some thumbnails will not work.


### Autres
 * [Adieu Delicious, Diigo et StumbleUpon. Salut Shaarli ! - sebsauvage.net](http://sebsauvage.net/rhaa/index.php?2011/09/16/09/29/58-adieu-delicious-diigo-et-stumbleupon-salut-shaarli-) _16/09/2011_