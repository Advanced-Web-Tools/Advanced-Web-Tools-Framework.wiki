# `admin\AdminAuthentication`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin)

## Purpose

Authenticates awt_admin credentials using the existing SHA-512 comparison, starts session handling, and records login data.

## How it works

Administrative authentication uses awt_admin and writes session data. The current implementation compares SHA-512 hashes; this documents existing behavior rather than proposing a new credential format. Admin model helpers compare authentication state and permission levels.

## Declaration and source

Source: [awt_src/classes/admin/AdminAuthentication.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/admin/AdminAuthentication.php) (declaration near line 54).

```php
final class AdminAuthentication extends SessionHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`session\SessionHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Session-SessionHandler)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$userName`

```php
private string $userName;
```

Used by `__construct()`, `authenticate()`. These operations describe how the state is initialized, read, or changed.

### `$password`

```php
private string $password;
```

Used by `__construct()`, `authenticate()`. These operations describe how the state is initialized, read, or changed.

### `$database`

```php
private DatabaseManager $database;
```

Used by `__construct()`, `authenticate()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $userName, string $password)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $userName` | The username of the administrator. |
| `string $password` | The password of the administrator. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->userName = $userName;
        $this->password = $password;
        $this->database = new DatabaseManager();
```

</details>

### `authenticate()`

Authenticates the administrator by verifying the username and password against the database.
 The method hashes the password using SHA-512 and checks for a matching record in the "awt_admin" table. If a match is found, it initializes the session and stores the admins information. Uses `SessionHandler()`.

```php
public function authenticate(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$password_hash = hash('SHA512', $this->password);
        $result = $this->database->table("awt_admin")
            ->select()
            ->where([
                'username' => $this->userName,
                'password' => $password_hash,
            ])
            ->get();
        if(!empty($result)){

            $this->SessionHandler();
            $_SESSION['admin']['id'] = $result[0]['id'];
            $_SESSION['admin']['username'] = $result[0]['username'];
            $_SESSION['admin']['permission'] = $result[0]['permission_level'];
            $_SESSION['admin']['token'] = $result[0]['token'];


            $this->database->table("awt_admin")->where(["id" => $result[0]['id']])->update(["last_logged_ip" => $_SERVER['REMOTE_ADDR']]);

            return true;
        }

        return false;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace admin;

use
    database\DatabaseManager;
use
    session\SessionHandler;

$auth = new \admin\AdminAuthentication($validatedUsername, $validatedPassword);
$authenticated = $auth->authenticate(); // requires initialized settings/database
```

For a complete feature workflow, see [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin).
