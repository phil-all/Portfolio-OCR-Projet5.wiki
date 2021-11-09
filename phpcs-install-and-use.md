# phpcs

phpcs is used to respect PSR.

* * *

## Getting started

[phpcs documentation](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Usage)

## Installation

### :bug: Troubles via composer

phpcs command could stay unknown as in my terminal despite a global 4.-.- version install via `composer` following carefully [phpcs documentation](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Usage).

### :bulb: Problem bypass

Make a 3.5.4 version install directly by linux packages of my distribution, as follow :

```bash
sudo apt-get update && sudo apt-get install phpcs 3.5.4
```

## Standard list

In terminal

```bash
phpcs -i
```

Display

```output
The installed coding standards are PSR12, PSR1, Squiz, PSR2, Zend, MySource and PEAR
```

## Choose a standard to parse a folder

For exemple, to parse folder `libraries/routes` with PSR12 rules:

```bash
phpcs --standard=PSR12 ./libraries/routes
```

Display

```output
FILE: /opt/lampp/htdocs/www/over_code/libraries/routes/urlParser.php
-------------------------------------------------------------------------------------------
FOUND 3 ERRORS AFFECTING 2 LINES
-------------------------------------------------------------------------------------------
 50 | ERROR | [x] No space found after comma in argument list
 50 | ERROR | [x] TRUE, FALSE and NULL must be lowercase; expected "null" but found "NULL"
 52 | ERROR | [x] Expected 1 newline at end of file; 0 found
-------------------------------------------------------------------------------------------
PHPCBF CAN FIX THE 3 MARKED SNIFF VIOLATIONS AUTOMATICALLY
-------------------------------------------------------------------------------------------

```

## Fix [x] marked errors

```bash
phpcbf --standard=PSR12 ./libraries/routes
```

More details in [Fixing Errors Automatically](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Fixing-Errors-Automatically) chapter of documentation.

## Ignorer files

To ignore following filess: test, vendor, .phpdoc :

```bash
phpcclear && phpcs --ignore=*/.phpdoc/*,*/test/*,*/vendor/* --standard=PSR12 ./
```
