# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - 2026-12-01
[1.1.0]: https://github.com/Smile-SA/magento2-module-retailer-promotion/compare/1.0.0...1.1.0

- Supported platforms: Magento 2.4.6 and later, Mage-OS 1.0.0 and later (tested up to Magento 2.4.9 and Mage-OS 4.0), PHP 8.1 to 8.5
- `composer.json` now states it: `php ^8.1` and `magento/framework >=103.0.6` (previously no PHP requirement and any `magento/framework` version)
- Require the 2.x line of the Smile retailer modules: `smile/module-retailer ^2.0` and `smile/module-store-locator ^2.2` (1.0.0 required `smile/module-retailer ~1.2.0`). Projects using `smile/module-retailer` 1.2 stay on 1.0.0
- Code updated for PHP 8.1: strict types, typed properties and method signatures
- The `smile_retailer_promotion` table is declared in `etc/db_schema.xml` instead of `Setup/InstallSchema.php`
- Magento 2.4.4 and 2.4.5 are supported by the 1.0.x line, from 1.0.1
- CI: static analysis and `setup:di:compile` run on Mage-OS, without Magento credentials
