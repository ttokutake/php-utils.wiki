Welcome to the php-utils wiki!

## Walk Through

- `lib` directory include the categorized library files.
  - `error.inc`
  - `string.inc`
  - `debug.inc`
  - `general.inc`
  - `array.inc`
  - `array_of_array.inc`
- `test` directory include the test files for above files.
- `php-utils.php` read above all libraries.

### Try tests
You need to install [PHP](http://php.net/manual/en/install.php) and [PHPUnit](https://phpunit.de/getting-started.html) in advance.

I actually installed them by `$ sudo apt-get install php5 phpunit` in [Linux Mint 17.1](http://linuxmint.com/).

After installation, type bellow commands in shell.

1. `$ git clone https://github.com/ttokutake/php-utils.git`
2. `$ cd php-utils`
3. `$ phpunit test`
(If you want to try each test separately, specify each file like `$ phpunit test/error.inc`.)

### Try to use php-utils by interactive shell
I also recommend you to install `php-cli`. This enable to use [interactive shell](http://php.net/manual/en/features.commandline.interactive.php) mode.
```sh
$ sudo apt-get install php5-cli php5-readline
```

After installation, type bellow commands in shell.

1. Move to the cloned directory.
2. `$ php -a`
3. `php> require 'php-utils.php';`
4. `php> echoln(is_odd(1) ? 'true' : 'false'); // output "true" with line break!`

You got ready to use php-utils!