
### Setup your environment for tests
The framework used is [PHPUnit](https://phpunit.de/); it can be installed with [Composer](https://getcomposer.org/), which is a dependency management tool.

Regarding Composer, you can either use:
* a system-wide version, e.g. installed through your distro's package manager
* a local version, downloadable [here](https://getcomposer.org/download/)

#### Sample usage
```bash
# system-wide version
$ composer install
$ composer update

# local version
$ php composer.phar self-update
$ php composer.phar install
$ php composer.phar update
```

#### Install Shaarli dev dependencies
```bash
$ cd /path/to/shaarli
$ composer update
```

#### Install and enable Xdebug to generate PHPUnit coverage reports
For Debian-based distros:
```bash
$ aptitude install php5-xdebug
```
For ArchLinux:
```bash
$ pacman -S xdebug
```

Then add the following line to `/etc/php/php.ini`:
```ini
zend_extension=xdebug.so
```
#### Run unit tests
```bash
$ make test
```

### Development notes
The main aspects of the PR are to:
* move the `LinkDB` class from `index.php` to its own file
* add test coverage for its methods
 * nominal usage cases
 * some corner cases as well ;-)

#### Syntax
I've tried to stick to the [PHP Standard Recommendations](http://www.php-fig.org/psr/) (PSR), especially:
* [PSR-1](http://www.php-fig.org/psr/psr-1/) - Basic Coding Standard
* [PSR-2](http://www.php-fig.org/psr/psr-2/) - Coding Style Guide

To this effect:
* missing comments have been added
* all comments have been unified to follow the same style
* code syntax has been unified to follow the same style
 * indentation
 * spacing
 * braces, brackets
