# `admin\model\AdminModel`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin)

## Purpose

Models administrator records, credentials, permissions, and hidden output attributes.

## How it works

Administrative authentication uses awt_admin and writes session data. The current implementation compares SHA-512 hashes; this documents existing behavior rather than proposing a new credential format. Admin model helpers compare authentication state and permission levels.

## Declaration and source

Source: [awt_src/classes/admin/model/AdminModel.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/admin/model/AdminModel.php) (declaration near line 43).

```php
class AdminModel extends Model
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)
- [`session\SessionHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Session-SessionHandler)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
public ?int $id = null;
```

Declared default: `null`.

Used by `setID()`. These operations describe how the state is initialized, read, or changed.

### `$username`

```php
public ?string $username;
```

Used by `__construct()`, `setUsername()`. These operations describe how the state is initialized, read, or changed.

### `$profile_picture`

```php
public ?string $profile_picture;
```

Used by `__construct()`, `setProfilePicture()`. These operations describe how the state is initialized, read, or changed.

### `$permission_level`

```php
public ?int $permission_level;
```

Used by `__construct()`, `setPermLevel()`, `setRole()`. These operations describe how the state is initialized, read, or changed.

### `$token`

```php
public ?string $token = null;
```

Declared default: `null`.

Used by `setToken()`, `createToken()`. These operations describe how the state is initialized, read, or changed.

### `$firstname`

```php
public ?string $firstname;
```

Used by `setFirstname()`. These operations describe how the state is initialized, read, or changed.

### `$lastname`

```php
public ?string $lastname;
```

Used by `setLastname()`. These operations describe how the state is initialized, read, or changed.

### `$email`

```php
public ?string $email;
```

Used by `setEmail()`. These operations describe how the state is initialized, read, or changed.

### `$session`

```php
private SessionHandler $session;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$role`

```php
public ?string $role;
```

Used by `__construct()`, `setRole()`. These operations describe how the state is initialized, read, or changed.

### `$password`

```php
public ?string $password;
```

Used by `__construct()`, `setPassword()`, `createToken()`, `changePassword()`. These operations describe how the state is initialized, read, or changed.

### `$roles`

```php
private array $roles = [
        "Admin",
        "Moderator",
        "Author",
    ];
```

Declared default: `[ "Admin", "Moderator", "Author", ]`.

Used by `__construct()`, `setRole()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?int $id = null, bool $manual = false)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | See signature for accepted type and optional default. |
| `bool $manual = false` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();

        if (is_null($id) && !$manual) {
            $this->session = new SessionHandler();
            $this->session->SessionHandler();
            $id = (int)$_SESSION['admin']['id'];
        }

        if (!$manual) {
            $this->selectByID($id, "awt_admin");
            $this->username = $this->getParam("username");
            $this->profile_picture = $this->getParam("profile_picture");
            $this->permission_level = $this->getParam("permission_level");
            $this->role = $this->roles[$this->permission_level];
            $this->password = $this->getParam("password");

        }

        $this->paramBlackList("role");
```

</details>

### `hiddenAttributes()`

Returns `['password', 'token']`.

```php
protected function hiddenAttributes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ['password', 'token'];
```

</details>

### `setID()`

Runs the setID operation. Updates `$this->id`, `$this->model_id`. Returns this instance for chaining on the successful path.

```php
public function setID(int $id)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->id = $id;
        $this->model_id = $id;
        return $this;
```

</details>

### `setUsername()`

Runs the setUsername operation. Updates `$this->username`. Returns this instance for chaining on the successful path.

```php
public function setUsername(string $username): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $username` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->username = $username;
        return $this;
```

</details>

### `setProfilePicture()`

Runs the setProfilePicture operation. Updates `$this->profile_picture`. Returns this instance for chaining on the successful path.

```php
public function setProfilePicture(?string $profile_picture): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $profile_picture` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->profile_picture = $profile_picture;
        return $this;
```

</details>

### `setPermLevel()`

Runs the setPermLevel operation. Updates `$this->permission_level`. Uses `setRole()`. Returns this instance for chaining on the successful path.

```php
public function setPermLevel(int $permission_level): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $permission_level` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->permission_level = $permission_level;
        $this->setRole();
        return $this;
```

</details>

### `setPassword()`

Runs the setPassword operation. Updates `$this->password`. Returns this instance for chaining on the successful path.

```php
public function setPassword(string $password): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $password` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$password = hash("SHA512", $password);
        $this->password = $password;

        return $this;
```

</details>

### `setEmail()`

Runs the setEmail operation. Updates `$this->email`. Returns this instance for chaining on the successful path.

```php
public function setEmail(string $email): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $email` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->email = $email;
        return $this;
```

</details>

### `setRole()`

Runs the setRole operation. Updates `$this->role`. Returns this instance for chaining on the successful path.

```php
public function setRole(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->role = $this->roles[$this->permission_level];
        return $this;
```

</details>

### `setToken()`

Runs the setToken operation. Updates `$this->token`. Returns this instance for chaining on the successful path.

```php
public function setToken(string $token): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $token` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->token = $token;
        return $this;
```

</details>

### `setFirstname()`

Runs the setFirstname operation. Updates `$this->firstname`. Returns this instance for chaining on the successful path.

```php
public function setFirstname(string $firstname): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $firstname` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->firstname = $firstname;
        return $this;
```

</details>

### `setLastname()`

Runs the setLastname operation. Updates `$this->lastname`. Returns this instance for chaining on the successful path.

```php
public function setLastname(string $lastname): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $lastname` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->lastname = $lastname;
        return $this;
```

</details>

### `createToken()`

Runs the createToken operation. Updates `$this->token`. Returns this instance for chaining on the successful path.

```php
public function createToken(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->token = hash("SHA512", time() . $this->password);

        return $this;
```

</details>

### `changePassword()`

Runs the changePassword operation. Updates `$this->password`. Uses `setPassword()`.

```php
public function changePassword(string $oldPassword, string $newPassword): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $oldPassword` | See signature for accepted type and optional default. |
| `string $newPassword` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->password === hash("SHA512", $oldPassword)) {
            return $this->setPassword($newPassword)->save();
        }
        return false;
```

</details>

### `register()`

Runs the register operation. Updates `$this->model_source`. Uses `saveModel()`.

```php
public function register(): int|bool
```

Return contract: `int&#124;bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $this->model_source = "awt_admin";
            return $this->saveModel();
        } catch (\PDOException $e) {
            return false;
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace admin\model;

use
    model\Model;
use
    session\SessionHandler;

// Integration helper: caller supplies the initialized component and inputs.
function useAdminModel(\admin\model\AdminModel $component, int $id): void
{
    $component->setID($id);
}
```

For a complete feature workflow, see [Administration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin).
