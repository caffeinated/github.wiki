Get Repository Information
--------------------------
```php
Github::repo()->show($user, $repository);
```

Returns an array of information about the specified repository.

### Parameters
- `$user` (string) User or organization slug. *Required*.
- `$repository` (string) Repository slug. *Required*.

### Returns
`array`

### Example
```php
Github::repo()->show('caffeinated', 'github');
```