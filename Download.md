## Get Shaarli!
### Latest stable revision
This revision has been [released](https://github.com/shaarli/Shaarli/releases) and tested.

#### Clone with Git (recommended)
```bash
$ git clone https://github.com/shaarli/Shaarli.git -b stable shaarli
```

#### Download as an archive
```bash
$ wget https://github.com/shaarli/Shaarli/archive/stable.zip
$ unzip stable.zip
$ mv Shaarli-stable shaarli
```

Tarballs are also available:
```bash
$ wget https://github.com/shaarli/Shaarli/archive/stable.tar.gz
$ tar xvf stable.tar.gz
$ mv Shaarli-stable shaarli
```

### Development (mainline)
_Use at your own risk!_

To get the latest changes:
```bash
# clone the repository
$ git clone https://github.com/shaarli/Shaarli.git shaarli

# update an existing repository
$ cd path/to/shaarli
$ git pull

# install/update third-party dependencies
$ composer update --no-dev
```