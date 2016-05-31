you can secure your routes with oauth middleware 
* you can set scopes like this 'middleware' => 'oauth:scope1,scope2,...'

```php
Route::get('admin/profile', ['middleware' => 'oauth', function () {
    //
}]);
```