# Omnisend for Paid Memberships Pro Add-On

WordPress add-on plugin that syncs Paid Memberships Pro contacts, new subscribers, and membership levels to [Omnisend](https://www.omnisend.com/) for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-paid-memberships-pro-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [Paid Memberships Pro](https://wordpress.org/plugins/paid-memberships-pro/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-paid-memberships-pro/`: Distributable plugin source
  - `class-omnisend-paidmembershipsproaddon.php`: Plugin bootstrap entrypoint
  - `includes/`: Cron jobs, mappers, services, and validators
  - `css/`: Admin stylesheet
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-paid-memberships-pro
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-paid-memberships-pro
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-paid-memberships-pro/readme.txt` for details.
