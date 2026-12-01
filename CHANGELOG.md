# Changelog

All notable changes to this project will be documented in this file.

## [1.0.1] - 2026-12-01
[1.0.1]: https://github.com/Smile-SA/magento2-module-retailer-promotion/compare/1.0.0...1.0.1

- Supported platforms: Magento 2.4.4 and 2.4.5 only, PHP 8.1
- `composer.json` now states it: `php ^8.1` and `magento/framework >=103.0.4 <103.0.6` (previously no PHP requirement and any `magento/framework` version)
- Require the Smile modules of the same line: `smile/module-retailer ~2.0.5`, `smile/module-store-locator ~2.2.5` (1.0.0 required `smile/module-retailer ~1.2.0`). Projects using `smile/module-retailer` 1.2 stay on 1.0.0
- Code updated for PHP 8.1: strict types, typed properties and method signatures, without native `mixed` or union types so that `setup:di:compile` passes on Magento 2.4.4 and 2.4.5
- The `smile_retailer_promotion` table is declared in `etc/db_schema.xml` instead of `Setup/InstallSchema.php`
- Magento 2.4.6 and later and Mage-OS are supported by the 1.1.x line
- CI: static analysis on Magento 2.4.5, `setup:di:compile` on Magento 2.4.4 and 2.4.5
