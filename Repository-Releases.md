List All Releases
-----------------
```php
Github::repo()->releases()->all($owner, $repository);
```

Returns an array of all tagged releases for the specified repository.

### Parameters
- `$owner` (string) User or organization slug. *Required*.
- `$repository` (string) Repository slug. *Required*.

### Returns
`array`

### Example
```php
Github::repo()->releases()->all('caffeinated', 'github');
```