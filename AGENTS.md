# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating Paid Memberships Pro with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-paid-memberships-pro/`: Distributable WordPress plugin directory
  - `class-omnisend-paidmembershipsproaddon.php`: Plugin header and bootstrap
  - `includes/Cron/`: Scheduled synchronization tasks
  - `includes/Mapper/`: Data mapping to Omnisend SDK models
  - `includes/Service/`: Integration and sync services
  - `includes/Validator/`: Input and state validation
  - `css/`: Admin styles
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-paid-memberships-pro`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-paid-memberships-pro`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and Paid Memberships Pro so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
