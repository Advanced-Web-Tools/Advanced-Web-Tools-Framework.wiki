# `admin\Admin`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin)

## Purpose

Administrator model helper for checking session authentication, permission levels, and logout.

## How it works

Administrative authentication uses awt_admin and writes session data. The current implementation compares SHA-512 hashes; this documents existing behavior rather than proposing a new credential format. Admin model helpers compare authentication state and permission levels.

## Declaration and source

Source: [awt_src/classes/admin/Admin.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/admin/Admin.php) (declaration near line 35).

```php
class Admin extends AdminModel
```

Related contracts and collaborators (including the parent reference where available):

- [`admin\model\AdminModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Model-AdminModel)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();
```

</details>

### `checkPermission()`

Checks if the administrator has permission at a specified level.
 Compares the current administrator's permission level with the provided level and returns true if the current level is less than or equal to the specified level. Uses `getParam()`.

```php
public function checkPermission(int $level): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $level` | The permission level to check against. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if($this->getParam("permission_level") <= $level) {
            return true;
        }
        return false;
```

</details>

### `checkAuthentication()`

Checks if the administrator is authenticated based on the session token.
 This method ensures that a session is started and verifies that the stored token matches the token in the session. Returns true if authenticated, false otherwise. Updates `$this->token`.

```php
public function checkAuthentication(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: session changes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(!isset($_SESSION)) {
            session_start();
        }

        if($this->token === null) {
            return false;
        }

        if($this->token !== $_SESSION['admin']['token']) {
            return false;
        }

        return true;
```

</details>

### `logout()`

Logs out the administrator by clearing the session.
 This method unsets the admin session to effectively log the administrator out.

```php
public function logout(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
unset($_SESSION['admin']);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace admin;

use
    admin\model\AdminModel;

// Integration helper: caller supplies the initialized component and inputs.
function useAdmin(\admin\Admin $component, int $level): void
{
    $component->checkPermission($level);
}
```

For a complete feature workflow, see [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin).
