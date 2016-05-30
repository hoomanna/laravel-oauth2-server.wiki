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
// ['password'] shows which grant is active
$response = Oauth2Server::makeAuthorizationServer(['password'])->respondToAccessTokenRequest($request, $response);

// this part use to chenge AuthorizationServer's response
// if you don't need to change it you can return $response
$oauthResponse = new JsonRespondManipulator($response);
$oauthResponse->editBody(function ($data) {
    $data['test'] = 'testing';
    return $data;
});

return $oauthResponse->getRespond();
```

[see Flow](https://oauth2.thephpleague.com/authorization-server/resource-owner-password-credentials-grant/#flow)
for usage info