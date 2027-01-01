# The Dragon Code Styler

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://banners.beyondco.de/Codestyler.png?pattern=topography&style=style_2&fontSize=100px&md=1&showWatermark=1&theme=dark&packageManager=composer+require&packageName=dragon-code%2Fcodestyler&description=A+tool+to+automatically+fix+Coding+Style+Standards+issues+by+The+Dragon+Code.&images=https%3A%2F%2Flaravel.com%2Fimg%2Flogomark.min.svg">
    <img src="https://banners.beyondco.de/Codestyler.png?pattern=topography&style=style_2&fontSize=100px&md=1&showWatermark=1&theme=light&packageManager=composer+require&packageName=dragon-code%2Fcodestyler&description=A+tool+to+automatically+fix+Coding+Style+Standards+issues+by+The+Dragon+Code.&images=https%3A%2F%2Flaravel.com%2Fimg%2Flogomark.min.svg" alt="Codestyler">
</picture>

[![Stable Version][badge_stable]][link_repository]
[![Total Downloads][badge_downloads]][link_packagist]
[![License][badge_license]][link_license]

> [!NOTE]
>
> `Codestyler 5` is the last version that runs on its own code and includes a mechanism for publishing files via command
> parameters. It is also the last version installed globally via Composer.
>
> Starting with `Codestyler 6`, the project will contain `pint.json` and `.editorconfig` files, and adding them to the
> project will be done by calling a console command.

## Installation

You can install the package using [Composer](https://getcomposer.org):

```bash
composer require dragon-code/codestyler --dev

composer config scripts.style "vendor/bin/rector && vendor/bin/pint --parallel"
```

It is also possible to establish dependence in the global area of visibility:

```bash
composer global require dragon-code/codestyler
```

After installing the dependency, add a file copy command to the `scripts.post-update-cmd` section.
This will automatically copy the `pint.json` file to the project root.

Replace `8.6` in the examples with the minimum PHP version your application supports.
Available presets are `8.2`, `8.3`, `8.4`, `8.5` and `8.6`.

The `8.6` preset uses `@PHP8x5Migration`, the latest PHP migration set available in Pint 1.33.

You can also add copying the `.editorconfig` file to help the IDE and calling normalize the `composer.json` file
and `biome.json` file for [Biome Linter](https://biomejs.dev):

```json
{
    "scripts": {
        "post-update-cmd": [
            "vendor/bin/codestyle pint 8.6",
            "vendor/bin/codestyle rector laravel",
            "vendor/bin/codestyle editorconfig",
            "vendor/bin/codestyle npm",
            "composer normalize"
        ]
    }
}
```

When using a globally established dependence, the call must be replaced with the following:

```json
{
    "scripts": {
        "post-update-cmd": [
            "codestyle pint 8.6",
            "codestyle rector laravel",
            "codestyle editorconfig",
            "codestyle npm",
            "composer normalize"
        ]
    }
}
```

### For JS, CSS, JSON

If it is necessary to correct the code style for JS, CSS and JSON, you need to separately set the dependence through
the NPM package manager (or any other):

```bash
npm i -D @biomejs/biome
```

After that, write the commands in the `package.json` file:

```json
{
    "scripts": {
        "lint": "npx @biomejs/biome lint --write",
        "format": "npx @biomejs/biome format --write",
        "style": "npm run lint && npm run format"
    }
}
```

## Usage

### PHP Linter

[`Laravel Pint`](https://laravel.com/docs/pint) is used as the linter for PHP.

The linter is invoked by a console command:

```bash
composer style
```

### Rector

[`Rector`](https://getrector.com) is uses as the code rector for PHP.

The Rector is invoked by a console command:

```bash
composer style
```

To do this, make sure the file is in the root of the project.
You can also automate this process by adding a call to the file copy function in the `scripts.post-update-cmd`
section of the `composer.json` file.

```JSON
{
    "scripts": {
        "post-update-cmd": [
            "vendor/bin/codestyle rector laravel"
        ]
    }
}
```

Available presets:

- `laravel`
- `default`

### Node Linter

[Biome](https://biomejs.dev) is used as the linter for JS, CSS and JSON.

Make sure the `biome.json` file is in the root of the project.
You can also automate this process by adding a call to the file copy function in the `scripts.post-update-cmd`
section of the `composer.json` file:

```JSON
{
    "scripts": {
        "post-update-cmd": [
            "vendor/bin/codestyle npm"
        ]
    }
}
```

### EditorConfig

The `.editorconfig` file helps your IDE to work according to certain rules.

To do this, make sure the file is in the root of the project.
You can also automate this process by adding a call to the file copy function in the `scripts.post-update-cmd`
section of the `composer.json` file.

```JSON
{
    "scripts": {
        "post-update-cmd": [
            "vendor/bin/codestyle editorconfig"
        ]
    }
}
```

### Composer Normalize

We recommend using the [Composer Normalize](https://github.com/ergebnis/composer-normalize) plugin,
which normalizes the `composer.json` file appearance to match its schema.
This will keep each project's file consistent, making it much easier to read.

To activate the plugin, call the console command:

```bash
composer config allow-plugins.ergebnis/composer-normalize true
```

To use this feature, add a call parameter to the `post-update-cmd` block of the `composer.json` file:

```JSON
{
    "scripts": {
        "post-update-cmd": [
            "composer normalize"
        ]
    }
}
```

Now you can just a run console command:

```bash
composer update
```

### Finalized `composer.json`

After completing all the steps, the `composer.json` file will have the following changes:

```json
{
    "require-dev": {
        "dragon-code/codestyler": "^6.0"
    },
    "config": {
        "allow-plugins": {
            "ergebnis/composer-normalize": true
        }
    },
    "scripts": {
        "post-update-cmd": [
            "vendor/bin/codestyle pint 8.6",
            "vendor/bin/codestyle rector laravel",
            "vendor/bin/codestyle editorconfig",
            "vendor/bin/codestyle npm",
            "composer normalize"
        ],
        "style": [
            "vendor/bin/rector",
            "vendor/bin/pint --parallel"
        ]
    }
}
```

### Finalized `package.json`

After completing all the steps, the `package.json` file will have the following changes:

```json
{
    "scripts": {
        "lint": "npx @biomejs/biome lint --write",
        "format": "npx @biomejs/biome format --write",
        "style": "npm run lint && npm run format"
    },
    "devDependencies": {
        "@biomejs/biome": "^2.2.2"
    }
}
```

### GitHub Actions

To use the Linter with GitHub Actions, just create a file `.github/workflows/code-style.yml` and insert this content
into it:

```yaml
name: Code Style

on:
    push:
    pull_request:

permissions: write-all

jobs:
    Checks:
        uses: TheDragonCode/.github/.github/workflows/code-style.yml@main
        with:
            php: true
            node: true
```

Defaults:

- php: true
- node: true

### IDE

After executing the `composer update` console command, a `.editorconfig` file will be added to your application.
If the file already exists, it will be replaced.

In order for your IDE to read the code style settings from it, make sure its support is enabled in the settings.

For example, in `phpStorm` the setting is in
the [File | Settings | Editor | Code Style](jetbrains://PhpStorm/settings?name=Editor--Code+Style):

![image](https://github.com/TheDragonCode/codestyler/assets/10347617/0a0ac61e-f297-41c9-b034-4ae52ea96da6)

## License

This package is licensed under the [MIT License](LICENSE).

[badge_downloads]: https://img.shields.io/packagist/dt/dragon-code/codestyler.svg?style=flat-square
[badge_license]: https://img.shields.io/badge/license-MIT-green?style=flat-square
[badge_stable]: https://img.shields.io/github/v/release/TheDragonCode/codestyler?label=stable&style=flat-square
[link_license]: LICENSE
[link_packagist]: https://packagist.org/packages/dragon-code/codestyler
[link_repository]: https://github.com/TheDragonCode/codestyler
