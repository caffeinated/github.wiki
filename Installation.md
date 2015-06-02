Installation
============
Begin by installing the package through Composer. Simply add the following to your `composer.json` **require** config array, and run `composer update`:

```
"caffeinated/github": "0.2-alpha"
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file.

## Service Provider

```php
'Caffeinated\Github\GithubServiceProvider'
```

## Facade

```php
'Github' => 'Caffeinated\Github\Facades\Github'
```

And that's it! With your coffee in reach, start calling on the GitHub API!
