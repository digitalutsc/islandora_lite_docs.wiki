# Phan

For detailed installation and usage instructions, visit [Getting Started](https://github.com/phan/phan/wiki/Getting-Started) and [Phan Tutorial](https://github.com/phan/phan/wiki/Tutorial-for-Analyzing-a-Large-Sloppy-Code-Base).
1. Install [Phan](https://github.com/phan/phan).
```bash
isle-dc/codebase$ composer require phan/phan
```

2. Install Phan dependency: [php-ast](https://github.com/nikic/php-ast). Installation instructions can be found [here](https://github.com/nikic/php-ast#installation).

3. Create `isle-dc/codebase/.phan/config.php`

**Sample Configuration File**
```php
<?php

return [
    // Supported values: `'5.6'`, `'7.0'`, `'7.1'`, `'7.2'`, `'7.3'`,
    // `'7.4'`, `'8.0'`, `'8.1'`, `null`.
    'target_php_version' => 8.1,

    // directories to parse and analyze
    'directory_list' => [
        'web/modules/contrib',
        'web/core/lib/Drupal',
        'vendor'
    ],

    'exclude_file_regex' => '@^vendor/.*/(tests?|Tests?)/@',
    'exclude_analysis_directory_list' => [
        'web/core/lib/Drupal',
        'vendor/'
    ],

    'analyzed_file_extensions' => [
        'php',
    ]
];
```

For more configuration options, please see: 
* [Creating a Config File](https://github.com/phan/phan/wiki/Getting-Started#creating-a-config-file)
* [Phan Config Settings](https://github.com/phan/phan/wiki/Phan-Config-Settings)
* [/Phan/config](https://github.com/phan/phan/blob/v5/src/Phan/Config.php)

4. Run Phan.
```bash
isle-dc/codebase$ ./vendor/bin/phan
```

## Generating separate output files for different modules

```bash
#!/bin/bash

src=web/modules/contrib # directory containing modules
dest=phan_logs # output directory

mkdir -p $dest

# get phan output
output=$dest/phan_output.txt
./vendor/bin/phan -o $output

# generate separate files for each module
for module in $src/*; do

    msgs=$dest/$(basename "$module").txt
    grep "$module" $output > $msgs

    # remove file if empty (no logs)
    if [[ -z $(grep '[^[:space:]]' $msgs) ]]; then
        rm $msgs
    fi

done
```

To run: `isle-dc/codebase$ ./generate_phan.sh`

If permission denied, check if you have execute permissions by running `ls -l generate_phan.sh`. If not, run `chmod +x generate_phan.sh`.

# PHPStan

1. Install [PHPStan](https://github.com/phpstan/phpstan)
```bash
composer require --dev phpstan/phpstan
```

2. Run PHPStan
```bash
vendor/bin/phpstan analyse path1 path2 path3 ...
```

For more options, see [PHPStan Documentation](https://phpstan.org/user-guide/getting-started)

## Drupal Deprecation Analysis

See [mglaman/drupal-check: Rollback update to PHPStan level 2 for deprecation analysis](https://github.com/mglaman/drupal-check#rollback-update-to-phpstan-level-2-for-deprecation-analysis)

## Useful Extensions

### PHPStan Deprecation Rules

[PHPStan Deprecation Rules](https://github.com/phpstan/phpstan-deprecation-rules) helps detect deprecation errors.

To install:

```bash
composer require --dev phpstan/phpstan-deprecation-rules
composer require --dev phpstan/extension-installer
```

## Generating output files for each module in a directory

This shell script runs PHPStan against each subdirectory within the specified `dir`.

```bash
#!/bin/bash

dir="web/modules/contrib" # directory containing modules

target="phpstan_logs" # output directory
mkdir -p $target

for module in $dir/*; do
    out=$target/$(basename "$module").txt

    if ./vendor/bin/phpstan analyse $module > $out; then
        # delete file if no errors
        rm $out
    fi
done
```

Run using the command: `./generate_phpstan.sh`

If permission denied, check if you have execute permissions by running `ls -l generate_phpstan.sh`. If not, run `chmod +x generate_phpstan.sh`.

# Drupal-Check

1. Install drupal-check
```bash
composer require mglaman/drupal-check --dev
```

2. Run
```bash
path/to/vendor/bin/drupal-check -d dir/to/analyze
```

See [drupal-check](https://github.com/mglaman/drupal-check) for more configuration options.

## Running drupal-check against multiple directories

This shell script runs drupal-check against each subdirectory within the specified `dir`, generating individual output files for each.

```bash
#!/bin/bash

dir="web/modules/contrib" # directory containing modules to run drupal-check against
target="drupal_check_logs" # output directory

mkdir -p $target

for module in $dir/*; do
    out=$target/$(basename "$module").txt
    ./vendor/bin/drupal-check -d $module > $out
done
```

To run: `isle-dc/codebase$ ./drupalcheck.sh`

If permission denied, check if you have execute permissions by running `ls -l drupalcheck.sh`. If not, run `chmod +x drupalcheck.sh`.

