# Sessions and administration

The session/admin classes document an existing database-backed authentication flow. SessionHandler is an explicit helper; AdminAuthentication compares credentials and populates the session; Admin reads the administrator model/session and checks permissions.

## Actual session behavior

Instantiate session/SessionHandler and call SessionHandler() explicitly before output. The method configures SameSite/Secure/HttpOnly from database settings, starts the session if needed, initializes start time, applies expiration handling when that state exists, and updates the ID regeneration timestamp.

The SessionHandler method is not __construct and the class does not implement PHP SessionHandlerInterface. It cannot be registered as a custom save handler on that basis. Older source comments mention IP binding, but there is no IP check in the current method. sessionDumper prints session content and is intended for debugging, not normal delivery.

## Authentication and permissions

AdminAuthentication stores supplied username/password and a DatabaseManager. authenticate hashes the password with SHA-512, queries awt_admin, starts session handling on a match, stores ID/username/permission/token, and updates last_logged_ip. It returns false on no matching row. This describes the stored credential scheme used by the implementation; it does not introduce password-hash migration or rate limiting.

Admin is a model helper rather than an IMiddleware implementation. Admin construction loads the session-selected record; checkAuthentication compares its token with the session token; checkPermission compares its permission field and returns a boolean. A route guard must implement IMiddleware itself and decide how to stop an unauthorized request. Core AdminModel output hiding excludes credential/token fields from ordinary model serialization.

Core references: [SessionHandler](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Session-SessionHandler), [AdminAuthentication](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-AdminAuthentication), [Admin](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Admin), [AdminModel](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Model-AdminModel).

## Example: authentication result

After database/settings bootstrap and before response output:

```php
$authentication = new \admin\AdminAuthentication($validatedUsername, $validatedPassword);
if (!$authentication->authenticate()) {
    return \response\Response::make(401, 'Authentication failed')
        ->data(['authenticated' => false])->asJson();
}
return \response\Response::make(200)
    ->data(['authenticated' => true])->asJson();
```

The enclosing controller action supplies validated inputs. Do not include the raw session record or credentials in the response.
