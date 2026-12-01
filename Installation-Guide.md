# Installation Guide

[Home](Home) · [Developer Guide](Developer-Guide) · [Installation Internals](Internals-Installation)

Welcome to Advanced Web Tools!

AWT can be installed on your existing web hosting account, a dedicated server, a VPS, or your own computer.

Getting started is simple: download AWT, extract the files, open your website, and follow the installation wizard.

No command-line access, Composer, Git, or dedicated database server is required for a standard web hosting installation.

## Choose your installation method

| Installation method | Recommended for |
| --- | --- |
| [Web Hosting](#web-hosting-installation) | Website owners and regular users |
| [Local Installation](#local-installation) | Testing, learning and development |
| [Advanced Installation](#advanced-installation) | Developers and system administrators |

---

## System Requirements

- PHP 8.4 or newer
- A compatible web server
- Required PHP extensions
- Writable application directories
- A supported database engine

The installation wizard automatically checks your environment and informs you if any requirements are missing.

### Supported databases

| Database | Database server required | Configuration |
| --- | --- | --- |
| SQLite | No | Automatic |
| MySQL | Yes | Database credentials |
| PostgreSQL | Yes | Database credentials |

SQLite is the default database option. It allows you to install AWT without creating a database or configuring a separate database server.

---

## Web Hosting Installation

This is the recommended installation method for most users.

You can install AWT using your hosting provider's File Manager and a web browser.

There is no need to change your existing document root when using a compatible Apache hosting environment with the supplied `.htaccess` configuration.

### 1. Download AWT

Download the latest stable version:

**[Download Advanced Web Tools](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/releases/latest)**

Download the framework ZIP archive from the release assets.

You do not need to download the CMS separately. The installation wizard allows you to select the CMS profile during setup.

### 2. Prepare your hosting account

Log in to your hosting control panel.

Make sure that:

- Your domain or subdomain is configured.
- PHP 8.4 or newer is selected.
- Your hosting account has sufficient disk space.
- HTTPS is enabled.

AWT can be installed in compatible hosting environments managed through control panels such as cPanel, Plesk, DirectAdmin, HestiaCP, and CyberPanel.

The exact configuration options depend on your hosting provider and web server.

### 3. Upload and extract AWT

Open your hosting provider's File Manager.

Navigate to your website's existing document root. This directory is commonly named:

- `public_html`
- `httpdocs`
- `www`
- `htdocs`

Upload the downloaded AWT ZIP archive and extract its contents directly into that directory.

Your installation should look similar to this:

```text
public_html/
├── awt_data/
├── awt_packages/
├── awt_src/
├── bootstrap/
├── public/
├── .htaccess
└── awt
```

Make sure that the archive contents are extracted directly into the website directory rather than into an unnecessary additional subdirectory.

Keep the supplied `.htaccess` files intact.

On compatible Apache environments, these files handle request routing and access restrictions automatically.

> [!NOTE]
> Some File Managers hide files beginning with a dot. Enable the option to display hidden files if you cannot see `.htaccess`.

> [!IMPORTANT]
> The standard installation requires the web server to enforce the supplied routing and access restrictions. If your hosting provider uses Nginx or another server that does not process `.htaccess` files, use the appropriate server configuration described in Advanced Installation or contact your hosting provider.

### 4. Prepare your database

Choose one of the following database options.

#### SQLite (Recommended)

No additional setup is required.

Make sure that your hosting provider supports the PHP `pdo_sqlite` extension.

AWT automatically creates the database during installation.

#### MySQL

If you prefer MySQL, open the database management section of your hosting control panel.

Create an empty database and a database user with appropriate permissions.

Keep the following information available:

- Database hostname
- Database name
- Database username
- Database password

#### PostgreSQL

If your hosting provider supports PostgreSQL, create an empty database and a dedicated database user.

Keep your database connection details available.

### 5. Open your website

Open your domain in a web browser:

```text
https://example.com
```

The AWT installation wizard should appear automatically.

> [!WARNING]
> Restrict access to your website until installation is complete. The web installer does not require a separate setup password, meaning that anyone who can access an unfinished installation could configure it.
>
> Use your hosting provider's password protection, IP restrictions, or another appropriate access control mechanism during setup.

### 6. Complete the installation wizard

The installer guides you through:

1. System requirements verification.
2. Database configuration.
3. Website configuration.
4. Installation profile selection.
5. Administrator account creation, when required.
6. Package installation.
7. Installation completion.

For the simplest experience, select SQLite and the CMS installation profile.

### 7. Start using AWT

Once installation is complete, the installer closes automatically.

Remove any temporary access restrictions after verifying that the installation is complete and that private framework files are protected.

Your AWT instance is now ready to use.

---

## Installation Profiles

AWT provides different installation profiles depending on how you intend to use the platform.

### CMS

Choose this profile if you want a ready-to-use content management system.

Recommended for:

- Website owners
- Content creators
- Designers
- Businesses
- Users without programming experience

The CMS profile automatically installs the required packages and their dependencies.

It provides a foundation for managing websites, content, themes, users, and additional applications.

An administrator account is required.

### Framework

Choose this profile if you want to develop your own applications or build a customized AWT environment.

Recommended for:

- PHP developers
- Application developers
- Package developers
- System administrators

The Framework profile provides the shared AWT infrastructure without installing the complete CMS ecosystem.

During installation, additional packages can be added using:

- A package download URL.
- A local ZIP archive.

Select **From URL** or **From ZIP** to add a package.

When you are finished, select **Finish adding packages**.

Packages installed during setup are enabled automatically.

Creating an administrator account is optional for this profile.

---

## Local Installation

Local installation is recommended for testing, learning, and application development.

### 1. Install PHP

Install PHP 8.4 or newer on your computer.

See the official [PHP installation documentation](https://www.php.net/manual/en/install.php).

Verify that PHP is available:

```bash
php -v
```

### 2. Download AWT

Download and extract the latest stable release:

**[Download AWT](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/releases/latest)**

Alternatively, developers can clone the framework repository:

```bash
git clone https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework.git awt
cd awt
```

### 3. Start the local server

Open a terminal inside the framework directory.

Run:

```bash
php -S 127.0.0.1:8080 -t public public/index.php
```

Open the following address in your browser:

**http://127.0.0.1:8080**

### 4. Complete the installation

Follow the installation wizard.

SQLite is recommended for local installations because it does not require a separate database server.

Keep the terminal open while using AWT.

Press `Ctrl+C` to stop the development server.

> [!NOTE]
> The built-in PHP server is intended for local development and testing. It should not be used as a production web server.

---

## Advanced Installation

This section is intended for developers, hosting providers, and system administrators who want greater control over their deployment.

You can skip this section if you have already completed the standard installation.

### PHP extensions

| Extension or capability | Purpose |
| --- | --- |
| PDO | Database connectivity |
| pdo_sqlite | SQLite support |
| pdo_mysql | MySQL support |
| pdo_pgsql | PostgreSQL support |
| DOM / XML | Document processing and rendering |
| JSON | Structured data |
| Session | Session management |
| Hash | Hashing operations |
| ZipArchive | Package archive installation |
| cURL | Remote package downloads |
| mbstring | Multibyte string processing |
| Readline | Interactive CLI functionality |

Only the PDO driver corresponding to your selected database engine is required.

Individual packages may introduce additional requirements.

Check your PHP environment:

```bash
php -v
php --ini
php -m
```

Keep the PHP versions and extensions consistent between your command-line and web server environments.

### Linux

The following examples apply to Debian and Ubuntu-based distributions with PHP 8.4 available through their configured package repositories.

```bash
sudo apt update

sudo apt install git unzip \
    php8.4-cli \
    php8.4-common \
    php8.4-xml \
    php8.4-mbstring \
    php8.4-zip \
    php8.4-curl \
    php8.4-readline \
    php8.4-sqlite3
```

For MySQL support:

```bash
sudo apt install php8.4-mysql
```

For PostgreSQL support:

```bash
sudo apt install php8.4-pgsql
```

Verify the installation:

```bash
php -v
php -m
```

Package names and availability may vary depending on your Linux distribution.

### Windows

Download PHP from the official website:

https://windows.php.net/download/

Follow the [Windows installation instructions](https://www.php.net/manual/en/install.windows.manual.php).

Configure PHP, create a `php.ini` file, and add the PHP installation directory to your PATH.

Enable the required extensions if they are not already available.

For SQLite:

```ini
extension=pdo_sqlite
extension=sqlite3
```

For MySQL:

```ini
extension=pdo_mysql
```

For PostgreSQL:

```ini
extension=pdo_pgsql
```

Other commonly required extensions:

```ini
extension=curl
extension=mbstring
extension=zip
```

Open a new PowerShell window and verify PHP:

```powershell
php -v
php --ini
php -m
```

If interactive CLI functionality is unavailable, use the web installer or Windows Subsystem for Linux (WSL).

### macOS

PHP can be installed using Homebrew:

```bash
brew install php@8.4 git
```

Follow the Homebrew instructions to configure your PATH.

Verify your installation:

```bash
php -v
php -m
```

### Document root configuration

AWT supports two deployment approaches.

#### Standard deployment

Extract the framework into the existing website document root.

```text
public_html/
├── awt_data/
├── awt_packages/
├── awt_src/
├── bootstrap/
├── public/
├── .htaccess
└── awt
```

On compatible Apache servers, the supplied `.htaccess` configuration handles request routing and access restrictions.

This approach is convenient for shared hosting environments where changing the document root is unavailable or unnecessary.

#### Dedicated public directory

For greater control and filesystem-level isolation, configure the web server's document root to point directly to the framework's `public` directory.

```text
awt/
├── awt_data/
├── awt_packages/
├── awt_src/
├── bootstrap/
├── awt
└── public/       <-- Document root
    ├── index.php
    └── .htaccess
```

Example document root:

```text
/var/www/awt/public
```

This approach keeps private framework directories physically outside the publicly accessible document root.

It is recommended for dedicated servers, VPS deployments, and environments where custom document root configuration is available.

### Apache configuration

For standard hosting installations, the supplied `.htaccess` files handle the necessary routing and access restrictions when supported by the server.

Make sure Apache has the required modules enabled and permits the applicable `.htaccess` directives.

For dedicated server installations, install Apache and PHP-FPM:

```bash
sudo apt install apache2 php8.4-fpm
```

Enable the required modules:

```bash
sudo a2enmod rewrite proxy_fcgi setenvif
sudo a2enconf php8.4-fpm
```

The following example uses the dedicated public directory deployment approach:

```apache
<VirtualHost *:80>
    ServerName example.com

    DocumentRoot /var/www/awt/public

    <Directory /var/www/awt/public>
        Require all granted
        AllowOverride All
        Options -Indexes
        DirectoryIndex index.php
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/awt-error.log
    CustomLog ${APACHE_LOG_DIR}/awt-access.log combined
</VirtualHost>
```

Save the configuration as:

```text
/etc/apache2/sites-available/awt.conf
```

Enable the website:

```bash
sudo a2ensite awt.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Replace the example domain and paths with your actual deployment configuration.

Configure HTTPS before allowing public access.

### Nginx configuration

Nginx does not process `.htaccess` files.

When deploying AWT using Nginx, configure the document root to point directly to the framework's `public` directory.

Install Nginx and PHP-FPM:

```bash
sudo apt install nginx php8.4-fpm
```

Example server configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/awt/public;
    index index.php;

    access_log /var/log/nginx/awt-access.log;
    error_log /var/log/nginx/awt-error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ /\. {
        deny all;
    }

    location = /index.php {
        include fastcgi_params;

        fastcgi_param SCRIPT_FILENAME
            $document_root/index.php;

        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    location ~ \.php$ {
        return 404;
    }
}
```

Save the configuration as:

```text
/etc/nginx/sites-available/awt
```

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/awt \
    /etc/nginx/sites-enabled/awt
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Adjust the domain, framework path, and PHP-FPM socket to match your environment.

Configure HTTPS before allowing public access.

### Hosting control panels

When deploying AWT through a hosting control panel, use the configuration tools provided by that control panel.

For standard Apache installations, changing the document root is not required when the supplied `.htaccess` configuration is supported.

For Nginx-based environments, configure the appropriate document root and request routing.

Avoid manually modifying automatically generated Apache, Nginx, or PHP-FPM configuration files unless your hosting environment explicitly supports it.

Hosting control panels may overwrite manual configuration changes when domains, PHP versions, or other hosting settings are updated.

### Database configuration

#### SQLite

SQLite is an embedded database engine that does not require additional server software.

Make sure that:

- The `pdo_sqlite` extension is enabled.
- The database directory is writable.
- Sufficient disk space is available.
- Database files cannot be accessed through the web server.

AWT automatically creates the database during installation.

SQLite is suitable for local development, personal websites, and many application workloads.

For applications involving substantial concurrent database writes, consider MySQL or PostgreSQL.

#### MySQL

Connect to your database server:

```bash
sudo mysql
```

Create an empty database and a dedicated database user:

```sql
CREATE DATABASE awt
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'awt'@'localhost'
    IDENTIFIED BY 'replace-with-a-strong-password';

GRANT ALL PRIVILEGES ON awt.*
    TO 'awt'@'localhost';

EXIT;
```

Use the resulting credentials during installation.

Do not use the database server's root account for AWT.

#### PostgreSQL

Connect to PostgreSQL:

```bash
sudo -u postgres psql
```

Create a database and dedicated user:

```sql
CREATE USER awt
    WITH PASSWORD 'replace-with-a-strong-password';

CREATE DATABASE awt OWNER awt;
```

Exit PostgreSQL:

```text
\q
```

Use the resulting credentials during installation.

### Package database compatibility

AWT supports multiple database engines. However, individual third-party packages may introduce database-specific requirements.

Check package compatibility before installing applications that depend on database-specific functionality.

### Framework configuration

The main framework configuration is located at:

```text
awt_data/config/awt_config.php
```

Database configuration is stored at:

```text
awt_data/config/awt_db.php
```

The web installer is available when:

- `DB_TYPE` is empty.
- `awt_data/config/awt_db.php` does not exist.

The database configuration is generated after successful installation.

Do not delete or clear an existing database configuration to force reinstallation.

### Command-line installation

AWT includes a built-in command-line interface for installation, package management, and maintenance.

From the framework directory, run:

```bash
php awt
```

Display the installation command documentation:

```text
help install
```

Follow the installation instructions provided by your framework version.

Start a fresh CLI process after completing installation.

### File permissions

The PHP process requires appropriate filesystem permissions to operate AWT.

Depending on your installation, writable locations may include:

- Framework configuration during installation.
- Application package directories.
- Framework storage.
- Cache and temporary directories.
- SQLite database files.
- Framework-managed public storage.

On shared hosting, permissions are usually managed by the hosting account.

On dedicated servers, configure ownership and permissions according to your PHP-FPM user and deployment strategy.

Do not grant unrestricted permissions to the entire installation.

Avoid using:

```bash
chmod -R 777 .
```

### PHP configuration

Depending on your hosting environment and installed applications, review the following PHP settings:

| Setting | Purpose |
| --- | --- |
| memory_limit | Available PHP memory |
| max_execution_time | Maximum execution time |
| upload_max_filesize | Maximum uploaded file size |
| post_max_size | Maximum POST request size |
| session.save_path | PHP session storage |
| display_errors | PHP error visibility |
| log_errors | PHP error logging |
| open_basedir | Allowed filesystem locations |

Package installations may require higher upload limits and execution times than ordinary web requests.

If `open_basedir` is enabled, ensure that PHP can access all required framework directories.

### Installation recovery

The web installer provides recovery mechanisms when an installation step fails.

If an installation attempt fails:

- Changes made during the failed step are restored where supported.
- Previously completed steps are preserved.
- Successfully installed packages remain available.
- The failed step can be retried.

Select **Start again** to roll back the pending installation and restart setup.

Use the same browser to resume an interrupted installation.

Recovery covers framework-managed resources, including:

- Database tables.
- Package files.
- Public storage.
- Framework caches.

External services, database routines, and files outside framework-managed locations may not be recoverable automatically.

---

## Installing Applications and Packages

AWT provides a shared platform for independently developed applications.

You do not need to reinstall the framework every time you want to introduce new functionality.

### Using the Marketplace

Explore available applications, themes, and extensions:

**[AWT Marketplace](https://store.advancedwebtools.com/)**

If your installation includes the graphical Package Manager, compatible packages can be managed directly from your browser without terminal access.

### Using the CLI

Open the AWT command-line interface:

```bash
php awt
```

List installed packages:

```text
pm list
```

Display available package management commands:

```text
help pm
```

Install a ZIP package where supported by your framework version:

```text
pm install /absolute/path/Application.zip
```

Enable the package if required:

```text
pm enable PACKAGE_ID
```

Replace `PACKAGE_ID` with the actual package identifier.

Start a fresh CLI process or make a new web request after installing or enabling packages.

> [!WARNING]
> Packages can execute PHP code with the permissions of your application. Only install packages from trusted developers and sources.

### Verify your installation

Open the CLI:

```bash
php awt
```

Check the framework version:

```text
version
```

List installed packages:

```text
pm list
```

List registered routes:

```text
routes
```

A Framework installation without an application package may not provide a homepage.

A 404 response does not necessarily mean that framework installation has failed.

---

## Production Checklist

Before making your AWT installation publicly available:

- [ ] Install a stable framework release.
- [ ] Configure PHP 8.4 or newer.
- [ ] Enable the required PHP extensions.
- [ ] Configure HTTPS.
- [ ] Complete the installation wizard.
- [ ] Verify that request routing works correctly.
- [ ] Verify that private framework directories are protected.
- [ ] Verify that configuration and database files cannot be downloaded.
- [ ] Configure appropriate filesystem permissions.
- [ ] Disable framework debug mode.
- [ ] Disable PHP error display.
- [ ] Enable PHP error logging.
- [ ] Configure secure session cookies.
- [ ] Install packages only from trusted sources.
- [ ] Configure regular database and filesystem backups.
- [ ] Enable PHP OPcache where supported.

For standard installations, verify that the supplied `.htaccess` access restrictions are enforced by your hosting environment.

For dedicated public directory installations, verify that the document root points to `public`.

---

## Troubleshooting

| Problem | Possible solution |
| --- | --- |
| PHP requirements are not met | Select PHP 8.4 or newer in your hosting control panel. |
| Missing PHP extensions | Enable the required extensions or contact your hosting provider. |
| Installer does not appear | Check the extracted files, request routing, and existing database configuration. |
| Missing .htaccess files | Enable hidden files in your File Manager and verify archive contents. |
| Website returns 403 | Check filesystem permissions and web server access restrictions. |
| Website returns 404 | Verify request routing, rewrite support, and enabled application packages. |
| Website returns 500 | Review PHP and web server error logs. |
| SQLite connection fails | Check pdo_sqlite and database directory permissions. |
| MySQL connection fails | Verify credentials, hostname, database permissions, and pdo_mysql. |
| PostgreSQL connection fails | Verify credentials, hostname, database permissions, and pdo_pgsql. |
| Cannot upload packages | Check PHP upload limits and available disk space. |
| Cannot download packages | Check cURL, outbound HTTPS access, and hosting restrictions. |
| Package installation times out | Review PHP execution limits and hosting resource restrictions. |
| PHP cannot access framework files | Check filesystem permissions and open_basedir restrictions. |
| Login does not persist | Check HTTPS, secure cookies, and PHP session storage. |
| Installation was interrupted | Resume installation using the same browser. |
| No homepage after Framework installation | Install and enable an application package that registers a homepage. |

If your hosting provider restricts access to server configuration or PHP settings, contact their support.

---

## What's Next?

Your AWT installation is more than a foundation for a single website.

### For users

AWT provides a shared platform where a complete CMS, note-taking applications, project management tools, and other compatible applications can coexist and work together.

Additional applications can be installed without deploying a separate framework for each one.

### For developers

Applications can be built once, distributed as independent packages, and installed on any compatible AWT instance with the required dependencies.

Applications can leverage existing services, communicate with other installed applications, and extend their functionality without modifying the framework core.

### Useful resources

| Resource | Link |
| --- | --- |
| Official Website | [advancedwebtools.com](https://advancedwebtools.com/) |
| Marketplace | [store.advancedwebtools.com](https://store.advancedwebtools.com/) |
| Developer Guide | [Developer Guide](Developer-Guide) |
| Package Development | [Build Your First Package](Developer-Guide-First-Package) |
| PhpStorm Integration | [AWT Helper](https://github.com/Advanced-Web-Tools/AWT-Helper-PhpStorm) |
| GitHub Organization | [Advanced Web Tools](https://github.com/Advanced-Web-Tools) |
| Framework Releases | [GitHub Releases](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/releases) |
| Report an Issue | [GitHub Issues](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/issues) |

---

**Build once. Deploy as a package. Never touch the core.**