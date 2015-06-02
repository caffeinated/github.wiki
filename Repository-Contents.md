Download a File
---------------
```php
Github::repo()->contents()->download($user, $repository, $path, $reference);
```

Downloads the given file from GitHub.

### Parameters
- `$user` (string) User or organization slug. *Required*.
- `$repository` (string) Repository slug. *Required*.
- `$path` (string) Path to the file in relation to the repository. *Required*.
- `$reference` (string) A specific commit reference to pull the file from. *Optional*.

### Returns
`mixed`

### Example
```php
Github::repo()->contents()->download('caffeinated', 'github', 'README.md');
```