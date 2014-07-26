# Tips & Tricks

### Personnalisation du thème
 * Vous pouvez modifiant l'apparence de votre Shaarli en entrant des règles CSS dans le fichier inc/user.css
 * Ne modifiez pas le fichier inc/shaarli.css, il sera écrasé si vous effectuez une mise à jour de Shaarli
 * Des thèmes pour shaarli sont disponibles sur https://github.com/nodiscc/shaarli-themes

### pubsubhubbub support
Download [publisher.php](https://pubsubhubbub.googlecode.com/git/publisher_clients/php/library/publisher.php) at the root of your Shaarli installation and set `$GLOBALS['config']['PUBSUBHUB_URL']` in your `config.php`