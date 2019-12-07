# Installation

Install through composer, load in bootstrap, done.

```
composer require cnizzardini/cakephp-yummy
```

Load plugin in `config/bootstrap.php`

```php
Plugin::load('Yummy', ['bootstrap' => false, 'routes' => true]);
```

# Documentation

[Yummy Search Documentation](https://github.com/cnizzardini/cakephp-yummy/wiki/Yummy-Search)

[Yummy ACL Documentation](https://github.com/cnizzardini/cakephp-yummy/wiki/Yummy-Acl)

For baking templates

```
bin/cake bake template <ControllerName> -t Yummy
```
