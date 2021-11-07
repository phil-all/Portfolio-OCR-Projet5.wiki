# Composer install for debian linux user
## 1. install php-cli**

Update your packages manager

```bash
sudo apt update
```

Then, install php-cli (needed by composer), type Y and `ENTER`

```bash
sudo apt install php-cli unzip
```

## 2 - download composer**

Be sure you're in origin folder, and download composer installer script

```bash
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
```

Checks the scrpit isn't corrupt and correspond to SHA-384 hash

```bash
HASH=`curl -sS https://composer.github.io/installer.sig`
```

Now execute PHP code as given on [Composer downloading page](https://getcomposer.org/download/), to check script can be safely executed :

```bash
php -r "if (hash_file('SHA384', 'composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```

Output will display

```output
installer verified
```

## 3 - install composer**

```bash
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

Output will display

```output
All settings correct for using Composer
Downloading...

Composer (version 1.10.5) successfully installed to: /usr/local/bin/composer
Use it: php /usr/local/bin/composer
```

To checks Composer is successfully installed and globaly available in all system, run as follow :

```bash
composer
```