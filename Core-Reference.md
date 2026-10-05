# Core reference

Every framework declaration is indexed below, including private/protected members, interfaces, traits, enums, global functions, and the integrated Blade engine. Historical duplicate installer files have separate source-path pages. Third-party vendor dependencies, test fixtures, generated files, and application packages are outside this reference.

Start with [architecture](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Architecture) or the [development guides](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Guides). [Bootstrap and configuration](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Bootstrap) explains executable scripts and global constants.

The reference is generated from static PHP tokens by [build-reference.py](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/wiki/tools/build-reference.py). It never boots the application. Feature guides supply reviewed workflows and distinguish current behavior from older PHPDoc. See [documentation maintenance](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Documentation).

## Browse by subsystem

- [Administration](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Administration)
- [Bootstrap controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Bootstrap-Controllers)
- [CLI](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-CLI)
- [Context](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Context)
- [Controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Controllers)
- [Legacy media data](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Legacy-Media-Data)
- [Database and schema](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Database-And-Schema)
- [Events](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Events)
- [Exceptions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Exceptions)
- [Installation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Installation)
- [Middleware](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Middleware)
- [Models](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Models)
- [Object creation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Object-Creation)
- [Package metadata](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Package-Metadata)
- [Legacy packages](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Legacy-Packages)
- [Navigation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Navigation)
- [Rendering](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Rendering)
- [HTTP responses](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-HTTP-Responses)
- [Routing](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Routing)
- [Package execution](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Package-Execution)
- [Sessions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Sessions)
- [Settings](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Settings)
- [Virtual filesystem](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Virtual-Filesystem)
- [Views](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Views)
- [Standalone functions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Standalone-Functions)

## Administration

- [`admin\Admin`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Admin)
- [`admin\AdminAuthentication`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-AdminAuthentication)
- [`admin\model\AdminModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Model-AdminModel)

## Bootstrap controllers

- [`bootstrap\controllers\StorageController`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Bootstrap-Controllers-StorageController)

## CLI

- [`cli\CLIHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler)
- [`cli\commands\ClearCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-ClearCommand)
- [`cli\commands\HelloCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-HelloCommand)
- [`cli\commands\InstallCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-InstallCommand)
- [`cli\commands\PackageManager\Install`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-PackageManager-Install)
- [`cli\commands\PackageManager\Manage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-PackageManager-Manage)
- [`cli\commands\PackageManager\PackageList`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-PackageManager-PackageList)
- [`cli\commands\PackageManagerCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-PackageManagerCommand)
- [`cli\commands\RoutesCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-RoutesCommand)
- [`cli\commands\VersionCommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-VersionCommand)
- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)

## Context

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`context\events\GetContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-GetContextEvent)
- [`context\events\RespondContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-RespondContextEvent)

## Controllers

- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`controller\interfaces\IController`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Interfaces-IController)

## Legacy media data

- [`data\DataManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-DataManager)
- [`data\enums\EDataOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataOwnerType)
- [`data\enums\EDataType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataType)
- [`data\models\DataModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Models-DataModel)

## Database and schema

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`database\cache\DatabaseCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Cache-DatabaseCache)
- [`database\creator\ColumnCreator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-ColumnCreator)
- [`database\creator\TableWizard`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-TableWizard)
- [`database\creator\column\ColumnDefinition`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Column-ColumnDefinition)
- [`database\creator\column\ColumnSQLBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Column-ColumnSQLBuilder)
- [`database\creator\interface\ITableRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableRegistry)
- [`database\creator\interface\ITableSchemaProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableSchemaProvider)
- [`database\creator\table\TableRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Table-TableRegistry)
- [`database\creator\table\TableSchemaProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Table-TableSchemaProvider)
- [`database\exceptions\ProviderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Exceptions-ProviderException)
- [`database\interface\ICache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-ICache)
- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)
- [`database\interface\ITransactionalProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-ITransactionalProvider)
- [`database\provider\DatabaseProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Provider-DatabaseProvider)
- [`database\query\BoundValue`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-BoundValue)
- [`database\query\QueryBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-QueryBuilder)
- [`database\query\QueryPayload`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-QueryPayload)
- [`database\query\SqlExpression`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-SqlExpression)
- [`database\trait\DoNotCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Trait-DoNotCache)

## Events

- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)
- [`event\interfaces\IEventListener`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEventListener)

## Exceptions

- [`exception\AWTException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-AWTException)
- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Installation

- [`installer\interfaces\package\IPackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-IPackageInstaller) — historical duplicate
- [`installer\interfaces\package\IPackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-IPackageMover) — historical duplicate
- [`installer\interfaces\package\IVerifyManifest`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-IVerifyManifest) — historical duplicate
- [`installer\interfaces\package\IVersionCompare`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-IVersionCompare) — historical duplicate
- [`installer\interfaces\package\actions\IPostInstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-Actions-IPostInstall) — historical duplicate
- [`installer\interfaces\package\actions\IPostUpdate`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-Actions-IPostUpdate) — historical duplicate
- [`installer\interfaces\package\actions\IUninstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Interfaces-Package-Actions-IUninstall) — historical duplicate
- [`installer\package\Extractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-Extractor) — historical duplicate
- [`installer\package\PackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-PackageInstaller) — historical duplicate
- [`installer\package\PackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-PackageMover) — historical duplicate
- [`installer\package\PrepareInstallation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-PrepareInstallation) — historical duplicate
- [`installer\package\VerifyStructure`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-VerifyStructure) — historical duplicate
- [`installer\package\VersionCompare`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Installer-Package-VersionCompare) — historical duplicate
- [`installer\interfaces\package\IExtractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IExtractor)
- [`installer\interfaces\package\IPackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageInstaller)
- [`installer\interfaces\package\IPackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageMover)
- [`installer\interfaces\package\IPackageStorageTreeGenerator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageStorageTreeGenerator)
- [`installer\interfaces\package\IPrepareInstallation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPrepareInstallation)
- [`installer\interfaces\package\IVerifyManifest`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyManifest)
- [`installer\interfaces\package\IVerifyStructure`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyStructure)
- [`installer\interfaces\package\IVersionCompare`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVersionCompare)
- [`installer\interfaces\package\actions\IPostInstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-Actions-IPostInstall)
- [`installer\interfaces\package\actions\IPostUpdate`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-Actions-IPostUpdate)
- [`installer\interfaces\package\actions\IUninstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-Actions-IUninstall)
- [`installer\package\Extractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-Extractor)
- [`installer\package\LegacyPackageDataCompatibility`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-LegacyPackageDataCompatibility)
- [`installer\package\PackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageInstaller)
- [`installer\package\PackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageMover)
- [`installer\package\PackageStorageTreeGenerator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageStorageTreeGenerator)
- [`installer\package\PrepareInstallation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PrepareInstallation)
- [`installer\package\VerifyManifest`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-VerifyManifest)
- [`installer\package\VerifyStructure`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-VerifyStructure)
- [`installer\package\VersionCompare`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-VersionCompare)

## Middleware

- [`middleware\IMiddleware`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Middleware-IMiddleware)

## Models

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)
- [`model\ModelCollection`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-ModelCollection)
- [`model\exceptions\ModelCRUDException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCRUDException)
- [`model\exceptions\ModelCreationException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCreationException)
- [`model\interfaces\IRelationBelongs`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationBelongs)
- [`model\interfaces\IRelationHasMany`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationHasMany)
- [`model\interfaces\IRelationWith`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationWith)

## Object creation

- [`object\ObjectCollection`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectCollection)
- [`object\ObjectFactory`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`object\exceptions\ObjectHandlerException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-Exceptions-ObjectHandlerException)

## Package metadata

- [`package\dependency\Dependency`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency)
- [`package\facade\PackageFacade`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Facade-PackageFacade)
- [`package\facade\PackageManifestFacade`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Facade-PackageManifestFacade)
- [`package\manifest\exceptions\ManifestReaderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Exceptions-ManifestReaderException)
- [`package\manifest\reader\ManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-ManifestReader)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)
- [`package\manifest\service\ManifestService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Service-ManifestService)
- [`package\manifest\service\interface\IManifestService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Service-Interface-IManifestService)
- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`package\model\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Package)
- [`package\model\repository\PackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-PackageRepository)
- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)
- [`package\model\service\PackageService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Service-PackageService)
- [`package\model\service\interface\IPackageService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Service-Interface-IPackageService)

## Legacy packages

- [`packages\ManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-ManifestReader)
- [`packages\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Package)
- [`packages\enums\EPackageStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageStatus)
- [`packages\enums\EPackageType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageType)
- [`packages\exceptions\RuntimeException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Exceptions-RuntimeException)
- [`packages\exceptions\enums\ERuntimeExceptionsMessage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Exceptions-Enums-ERuntimeExceptionsMessage)
- [`packages\installer\PackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-PackageInstaller)
- [`packages\installer\interface\IPackageInstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-Interface-IPackageInstall)
- [`packages\installer\interface\IPackageUpdate`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-Interface-IPackageUpdate)
- [`packages\manager\PackageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Manager-PackageManager)
- [`packages\manager\loader\Loader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Manager-Loader-Loader)
- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`packages\runtime\api\RuntimeControllerAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeControllerAPI)
- [`packages\runtime\api\RuntimeLinkerAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeLinkerAPI)
- [`packages\runtime\api\RuntimeRouterAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeRouterAPI)
- [`packages\runtime\handler\RuntimeExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-RuntimeExceptions)
- [`packages\runtime\handler\RuntimeHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-RuntimeHandler)
- [`packages\runtime\handler\enums\ERuntimeExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeExceptions)
- [`packages\runtime\handler\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeFlags)
- [`packages\runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Interface-IRuntime)

## Navigation

- [`redirect\Redirect`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Redirect)
- [`redirect\breadcrumbs\BreadCrumbs`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Breadcrumbs-BreadCrumbs)

## Rendering

- [`render\Render`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Render)
- [`render\RenderExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-RenderExceptions)
- [`render\TemplateEngine\BladeOne`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-TemplateEngine-BladeOne)
- [`render\enums\ETemplateExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Enums-ETemplateExceptions)
- [`render\events\RenderReadyEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Events-RenderReadyEvent)

## HTTP responses

- [`response\Response`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response)
- [`response\interface\ResponseInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-ResponseInterface)
- [`response\interface\SenderInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-SenderInterface)
- [`response\registry\SenderRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Registry-SenderRegistry)
- [`response\resolvers\MimeResolver`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Resolvers-MimeResolver)
- [`response\senders\AbstractSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-AbstractSender)
- [`response\senders\AudioSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-AudioSender)
- [`response\senders\BinarySender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-BinarySender)
- [`response\senders\CssSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-CssSender)
- [`response\senders\HtmlSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-HtmlSender)
- [`response\senders\ImageSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-ImageSender)
- [`response\senders\JsSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-JsSender)
- [`response\senders\JsonSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-JsonSender)
- [`response\senders\PdfSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-PdfSender)
- [`response\senders\TextSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-TextSender)
- [`response\senders\VideoSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-VideoSender)
- [`response\senders\XmlSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-XmlSender)

## Routing

- [`router\Router`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Router)
- [`router\events\EDynamicRoute`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Events-EDynamicRoute)
- [`router\events\EDynamicRouteListener`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Events-EDynamicRouteListener)
- [`router\events\RouteEnterEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Events-RouteEnterEvent)
- [`router\interface\IRouter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Interface-IRouter)
- [`router\manager\RouterManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Manager-RouterManager)

## Package execution

- [`runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Runtime)
- [`runtime\RuntimeCreator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeCreator)
- [`runtime\RuntimeExecutor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeExecutor)
- [`runtime\RuntimeFlagHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeFlagHandler)
- [`runtime\RuntimeLoader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeLoader)
- [`runtime\RuntimeOrchestrator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeOrchestrator)
- [`runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeAPI)
- [`runtime\api\RuntimeControllerAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeControllerAPI)
- [`runtime\api\RuntimeLinkerAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeLinkerAPI)
- [`runtime\api\RuntimeRouterAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeRouterAPI)
- [`runtime\compatibility\LegacyRuntimeAdapter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Compatibility-LegacyRuntimeAdapter)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\enums\ERuntimeStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeStatus)
- [`runtime\exceptions\RuntimeException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Exceptions-RuntimeException)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)
- [`runtime\interface\IRuntimeCreator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeCreator)
- [`runtime\interface\IRuntimeExecutor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeExecutor)
- [`runtime\interface\IRuntimeFlagHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeFlagHandler)
- [`runtime\interface\IRuntimeLoader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeLoader)
- [`runtime\interface\IRuntimeOrchestrator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeOrchestrator)
- [`runtime\interface\api\IRuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeAPI)
- [`runtime\interface\api\IRuntimeBaseCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeBaseCapabilities)
- [`runtime\interface\api\IRuntimeControllerCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeControllerCapabilities)
- [`runtime\interface\api\IRuntimeLinkerCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeLinkerCapabilities)
- [`runtime\interface\api\IRuntimeRouterCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeRouterCapabilities)

## Sessions

- [`session\SessionHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Session-SessionHandler)

## Settings

- [`setting\Config`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Config)
- [`setting\Settings`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Settings)
- [`setting\model\SettingModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Model-SettingModel)

## Virtual filesystem

- [`vfs\cache\Cache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Cache)
- [`vfs\cache\CacheEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-CacheEntry)
- [`vfs\cache\CachePool`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-CachePool)
- [`vfs\cache\enums\ECacheValidation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Enums-ECacheValidation)
- [`vfs\resource\PublicResource`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-PublicResource)
- [`vfs\resource\Resource`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Resource)
- [`vfs\resource\ResourceBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-ResourceBuilder)
- [`vfs\resource\ResourceCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-ResourceCache)
- [`vfs\resource\event\ContextRequestEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextRequestEvent)
- [`vfs\resource\event\ContextSwitchEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextSwitchEvent)
- [`vfs\resource\exceptions\ResourceException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Exceptions-ResourceException)
- [`vfs\storage\FileName`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-FileName)
- [`vfs\storage\Storage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Storage)
- [`vfs\storage\StorageAccess`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageAccess)
- [`vfs\storage\StorageAccessDenied`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageAccessDenied)
- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\StorageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageManager)
- [`vfs\storage\StorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageRepository)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)
- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)
- [`vfs\storage\interfaces\IOwnerStorageStrategy`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IOwnerStorageStrategy)
- [`vfs\storage\interfaces\IStorageFacade`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageFacade)
- [`vfs\storage\interfaces\IStorageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageManager)
- [`vfs\storage\interfaces\IStorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageRepository)
- [`vfs\storage\services\LocalFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Services-LocalFileSystemService)
- [`vfs\storage\strategies\PackageOwnerStorageStrategy`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Strategies-PackageOwnerStorageStrategy)
- [`vfs\transient\TransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorage)
- [`vfs\transient\TransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorageEntry)
- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)
- [`vfs\transient\interfaces\ITransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorage)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Views

- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)
- [`view\interfaces\IView`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-Interfaces-IView)

## Standalone functions

- [Domain URL helper](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Functions-Awt-GetDomain-Fun)
- [Error handlers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Functions-ErrorHandler-Fun)
- [Autoload callback and bootstrap scripts](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Bootstrap)
