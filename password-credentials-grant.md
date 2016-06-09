first add a client into oauth_clients table, with this datas:
```php
'_id' => 'foo',
'grant_type' => 'password',\\ optional, it fix it to just work with password credentials grant
'secret' => 'bar', 
'name' => 'foo_client',
'redirect_uri' => 'http://foo/bar',
'scopes' => json_encode(['scopeOne', 'scopeTwo']), \\ optional, set array here instead of json_encode for usage with mongo
```


then make route like getAccessToken and add this into it
```php
<?php
namespace App\Http\Controllers;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use RTLer\Oauth2\Facade\Oauth2Server;

class OAuthController extends Controller
{

    public function postAccessToken(ServerRequestInterface $request, ResponseInterface $response)
    {
        // ['password'] shows which grant is active
        $response = Oauth2Server::makeAuthorizationServer(['password', 'client_credentials'])
            ->respondToAccessTokenRequest($request, $response);
        return $response;
    }
}
```

[see Flow](https://oauth2.thephpleague.com/authorization-server/resource-owner-password-credentials-grant/#flow)
for usage info