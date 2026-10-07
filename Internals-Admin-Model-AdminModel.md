# admin\model\AdminModel

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Identity) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/admin/model/AdminModel.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php) · Snapshot `8411f4287706`.

Admin models and authentication manage the framework administrator record and PHP session. Permission levels are compared numerically with lower values granting broader access. Passwords currently use SHA-512.

## Imports and dependencies

```php
use /**
 * The Model class typically serves as the base class for all data-driven models
 * in the application, providing core functionalities for data manipulation,
 * validation, and interaction with data storage mechanisms such as databases.
 *
 * Responsibilities of this class may include:
 * - Defining and managing properties that represent data fields.
 * - Handling data retrieval and storage via external sources such as databases.
 * - Providing methods for data validation and transformation within the model.
 * - Acting as a common interface for various entity-specific models in the system.
 *
 * This class is expected to be extended by specific implementations tailored to
 * the application's needs and should follow common design patterns for managing
 * and structuring data logic.
 */
    model\Model;
use /**
 * The SessionHandler class provides a way to manage session operations in a standardized manner.
 * It implements custom session storage handlers for reading, writing, updating, and deleting session data.
 *
 * This class works as an interface between PHP's session management system and any custom session storage implementation.
 */
    session\SessionHandler;
```


## AdminModel

### Declaration and architectural role

```php
class AdminModel extends Model
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Class AdminModel

Represents an administrative user with various properties and methods for managing user data,
including authentication, session handling, and role-based permissions.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $id | `public ?int $id = null;` | Used by `setID()`. |
| $username | `public ?string $username;` | Used by `__construct()`, `setUsername()`. |
| $profile_picture | `public ?string $profile_picture;` | Used by `__construct()`, `setProfilePicture()`. |
| $permission_level | `public ?int $permission_level;` | Used by `__construct()`, `setPermLevel()`, `setRole()`. |
| $token | `public ?string $token = null;` | Used by `setToken()`, `createToken()`. |
| $firstname | `public ?string $firstname;` | Used by `setFirstname()`. |
| $lastname | `public ?string $lastname;` | Used by `setLastname()`. |
| $email | `public ?string $email;` | Used by `setEmail()`. |
| $session | `private SessionHandler $session;` | Used by `__construct()`. |
| $role | `public ?string $role;` | Used by `__construct()`, `setRole()`. |
| $password | `public ?string $password;` | Used by `__construct()`, `setPassword()`, `createToken()`, `changePassword()`. |
| $roles | `private array $roles = [ "Admin", "Moderator", "Author", ];` | Used by `__construct()`, `setRole()`. |
| Constructor-promoted | `public function __construct(?int $id = null` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?int $id = null, bool $manual = false)` |
| [hiddenAttributes](#method-hiddenattributes) | `protected function hiddenAttributes(): array` |
| [setID](#method-setid) | `public function setID(int $id)` |
| [setUsername](#method-setusername) | `public function setUsername(string $username): self` |
| [setProfilePicture](#method-setprofilepicture) | `public function setProfilePicture(?string $profile_picture): self` |
| [setPermLevel](#method-setpermlevel) | `public function setPermLevel(int $permission_level): self` |
| [setPassword](#method-setpassword) | `public function setPassword(string $password): self` |
| [setEmail](#method-setemail) | `public function setEmail(string $email): self` |
| [setRole](#method-setrole) | `public function setRole(): self` |
| [setToken](#method-settoken) | `public function setToken(string $token): self` |
| [setFirstname](#method-setfirstname) | `public function setFirstname(string $firstname): self` |
| [setLastname](#method-setlastname) | `public function setLastname(string $lastname): self` |
| [createToken](#method-createtoken) | `public function createToken(): self` |
| [changePassword](#method-changepassword) | `public function changePassword(string $oldPassword, string $newPassword): bool` |
| [register](#method-register) | `public function register(): int\|bool` |

<a id="method-__construct"></a>

### `__construct`

[Source line 65](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L65)

```php
public function __construct(?int $id = null, bool $manual = false)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `?int $id = null` | Record or runtime identifier selected by this operation. |
| `$manual` | `bool $manual = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->session`, `$this->username`, `$this->profile_picture`, `$this->permission_level`, `$this->role`, `$this->password`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(?int $id = null, bool $manual = false)
    {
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
    }
```


</details>

<a id="method-hiddenattributes"></a>

### `hiddenAttributes`

[Source line 88](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L88)

```php
protected function hiddenAttributes(): array
```


Return expressions (including local callbacks): `['password', 'token']`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function hiddenAttributes(): array { return ['password', 'token']; }
```


</details>

<a id="method-setid"></a>

### `setID`

[Source line 90](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L90)

```php
public function setID(int $id)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


State writes: `$this->id`, `$this->model_id`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setID(int $id)
    {
        $this->id = $id;
        $this->model_id = $id;
        return $this;
    }
```


</details>

<a id="method-setusername"></a>

### `setUsername`

[Source line 97](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L97)

```php
public function setUsername(string $username): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$username` | `string $username` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->username`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setUsername(string $username): self
    {
        $this->username = $username;
        return $this;
    }
```


</details>

<a id="method-setprofilepicture"></a>

### `setProfilePicture`

[Source line 103](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L103)

```php
public function setProfilePicture(?string $profile_picture): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$profile_picture` | `?string $profile_picture` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->profile_picture`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setProfilePicture(?string $profile_picture): self
    {
        $this->profile_picture = $profile_picture;
        return $this;
    }
```


</details>

<a id="method-setpermlevel"></a>

### `setPermLevel`

[Source line 109](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L109)

```php
public function setPermLevel(int $permission_level): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$permission_level` | `int $permission_level` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->permission_level`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setPermLevel(int $permission_level): self
    {
        $this->permission_level = $permission_level;
        $this->setRole();
        return $this;
    }
```


</details>

<a id="method-setpassword"></a>

### `setPassword`

[Source line 116](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L116)

```php
public function setPassword(string $password): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$password` | `string $password` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->password`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setPassword(string $password): self
    {
        $password = hash("SHA512", $password);
        $this->password = $password;

        return $this;
    }
```


</details>

<a id="method-setemail"></a>

### `setEmail`

[Source line 124](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L124)

```php
public function setEmail(string $email): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$email` | `string $email` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->email`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setEmail(string $email): self
    {
        $this->email = $email;
        return $this;
    }
```


</details>

<a id="method-setrole"></a>

### `setRole`

[Source line 130](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L130)

```php
public function setRole(): self
```


State writes: `$this->role`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setRole(): self
    {
        $this->role = $this->roles[$this->permission_level];
        return $this;
    }
```


</details>

<a id="method-settoken"></a>

### `setToken`

[Source line 136](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L136)

```php
public function setToken(string $token): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$token` | `string $token` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->token`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setToken(string $token): self
    {
        $this->token = $token;
        return $this;
    }
```


</details>

<a id="method-setfirstname"></a>

### `setFirstname`

[Source line 142](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L142)

```php
public function setFirstname(string $firstname): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$firstname` | `string $firstname` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->firstname`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setFirstname(string $firstname): self
    {
        $this->firstname = $firstname;
        return $this;
    }
```


</details>

<a id="method-setlastname"></a>

### `setLastname`

[Source line 148](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L148)

```php
public function setLastname(string $lastname): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$lastname` | `string $lastname` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->lastname`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setLastname(string $lastname): self
    {
        $this->lastname = $lastname;
        return $this;
    }
```


</details>

<a id="method-createtoken"></a>

### `createToken`

[Source line 154](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L154)

```php
public function createToken(): self
```


State writes: `$this->token`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function createToken(): self
    {
        $this->token = hash("SHA512", time() . $this->password);

        return $this;
    }
```


</details>

<a id="method-changepassword"></a>

### `changePassword`

[Source line 161](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L161)

```php
public function changePassword(string $oldPassword, string $newPassword): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$oldPassword` | `string $oldPassword` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$newPassword` | `string $newPassword` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->setPassword($newPassword)->save()`; `false`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function changePassword(string $oldPassword, string $newPassword): bool
    {
        if ($this->password === hash("SHA512", $oldPassword)) {
            return $this->setPassword($newPassword)->save();
        }
        return false;
    }
```


</details>

<a id="method-register"></a>

### `register`

[Source line 169](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/admin/model/AdminModel.php#L169)

```php
public function register(): int|bool
```


State writes: `$this->model_source`.

Return expressions (including local callbacks): `$this->saveModel()`; `false`.

Failure handling catches `\PDOException`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function register(): int|bool
    {
        try {
            $this->model_source = "awt_admin";
            return $this->saveModel();
        } catch (\PDOException $e) {
            return false;
        }
    }
```


</details>

## Related types

- [model\Model](Internals-Model-Model)

- [session\SessionHandler](Internals-Session-SessionHandler)
