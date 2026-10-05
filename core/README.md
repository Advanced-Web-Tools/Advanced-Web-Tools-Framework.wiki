# Core reference

Every framework declaration is indexed below, including private/protected members, interfaces, traits, enums, global functions, and the integrated Blade engine. Historical duplicate installer files have separate source-path pages. Third-party vendor dependencies, test fixtures, generated files, and application packages are outside this reference.

Start with [architecture](../architecture.md) or the [development guides](../development/README.md). [Bootstrap and configuration](bootstrap.md) explains executable scripts and global constants.

The reference is generated from static PHP tokens by [build-reference.py](../tools/build-reference.py). It never boots the application. Feature guides supply reviewed workflows and distinguish current behavior from older PHPDoc. See [documentation maintenance](../development/documentation.md).

## Administration

- [`admin\Admin`](admin/Admin.md)
- [`admin\AdminAuthentication`](admin/AdminAuthentication.md)
- [`admin\model\AdminModel`](admin/model/AdminModel.md)

## Bootstrap controllers

- [`bootstrap\controllers\StorageController`](bootstrap/controllers/StorageController.md)

## CLI

- [`cli\CLIHandler`](cli/CLIHandler.md)
- [`cli\commands\ClearCommand`](cli/commands/ClearCommand.md)
- [`cli\commands\HelloCommand`](cli/commands/HelloCommand.md)
- [`cli\commands\InstallCommand`](cli/commands/InstallCommand.md)
- [`cli\commands\PackageManager\Install`](cli/commands/PackageManager/Install.md)
- [`cli\commands\PackageManager\Manage`](cli/commands/PackageManager/Manage.md)
- [`cli\commands\PackageManager\PackageList`](cli/commands/PackageManager/PackageList.md)
- [`cli\commands\PackageManagerCommand`](cli/commands/PackageManagerCommand.md)
- [`cli\commands\RoutesCommand`](cli/commands/RoutesCommand.md)
- [`cli\commands\VersionCommand`](cli/commands/VersionCommand.md)
- [`cli\interfaces\CLICommand`](cli/interfaces/CLICommand.md)

## Context

- [`context\Context`](context/Context.md)
- [`context\events\GetContextEvent`](context/events/GetContextEvent.md)
- [`context\events\RespondContextEvent`](context/events/RespondContextEvent.md)

## Controllers

- [`controller\Controller`](controller/Controller.md)
- [`controller\interfaces\IController`](controller/interfaces/IController.md)

## Legacy media data

- [`data\DataManager`](data/DataManager.md)
- [`data\enums\EDataOwnerType`](data/enums/EDataOwnerType.md)
- [`data\enums\EDataType`](data/enums/EDataType.md)
- [`data\models\DataModel`](data/models/DataModel.md)

## Database and schema

- [`database\DatabaseManager`](database/DatabaseManager.md)
- [`database\cache\DatabaseCache`](database/cache/DatabaseCache.md)
- [`database\creator\ColumnCreator`](database/creator/ColumnCreator.md)
- [`database\creator\TableWizard`](database/creator/TableWizard.md)
- [`database\creator\column\ColumnDefinition`](database/creator/column/ColumnDefinition.md)
- [`database\creator\column\ColumnSQLBuilder`](database/creator/column/ColumnSQLBuilder.md)
- [`database\creator\interface\ITableRegistry`](database/creator/interface/ITableRegistry.md)
- [`database\creator\interface\ITableSchemaProvider`](database/creator/interface/ITableSchemaProvider.md)
- [`database\creator\table\TableRegistry`](database/creator/table/TableRegistry.md)
- [`database\creator\table\TableSchemaProvider`](database/creator/table/TableSchemaProvider.md)
- [`database\exceptions\ProviderException`](database/exceptions/ProviderException.md)
- [`database\interface\ICache`](database/interface/ICache.md)
- [`database\interface\IProvider`](database/interface/IProvider.md)
- [`database\interface\ITransactionalProvider`](database/interface/ITransactionalProvider.md)
- [`database\provider\DatabaseProvider`](database/provider/DatabaseProvider.md)
- [`database\query\BoundValue`](database/query/BoundValue.md)
- [`database\query\QueryBuilder`](database/query/QueryBuilder.md)
- [`database\query\QueryPayload`](database/query/QueryPayload.md)
- [`database\query\SqlExpression`](database/query/SqlExpression.md)
- [`database\trait\DoNotCache`](database/trait/DoNotCache.md)

## Events

- [`event\EventDispatcher`](event/EventDispatcher.md)
- [`event\interfaces\IEvent`](event/interfaces/IEvent.md)
- [`event\interfaces\IEventListener`](event/interfaces/IEventListener.md)

## Exceptions

- [`exception\AWTException`](exception/AWTException.md)
- [`exception\ExceptionBase`](exception/ExceptionBase.md)

## Installation

- [`installer\interfaces\package\IPackageInstaller`](installer/interfaces/installer/interfaces/package/IPackageInstaller.md) — historical duplicate
- [`installer\interfaces\package\IPackageMover`](installer/interfaces/installer/interfaces/package/IPackageMover.md) — historical duplicate
- [`installer\interfaces\package\IVerifyManifest`](installer/interfaces/installer/interfaces/package/IVerifyManifest.md) — historical duplicate
- [`installer\interfaces\package\IVersionCompare`](installer/interfaces/installer/interfaces/package/IVersionCompare.md) — historical duplicate
- [`installer\interfaces\package\actions\IPostInstall`](installer/interfaces/installer/interfaces/package/actions/IPostInstall.md) — historical duplicate
- [`installer\interfaces\package\actions\IPostUpdate`](installer/interfaces/installer/interfaces/package/actions/IPostUpdate.md) — historical duplicate
- [`installer\interfaces\package\actions\IUninstall`](installer/interfaces/installer/interfaces/package/actions/IUninstall.md) — historical duplicate
- [`installer\package\Extractor`](installer/interfaces/installer/package/Extractor.md) — historical duplicate
- [`installer\package\PackageInstaller`](installer/interfaces/installer/package/PackageInstaller.md) — historical duplicate
- [`installer\package\PackageMover`](installer/interfaces/installer/package/PackageMover.md) — historical duplicate
- [`installer\package\PrepareInstallation`](installer/interfaces/installer/package/PrepareInstallation.md) — historical duplicate
- [`installer\package\VerifyStructure`](installer/interfaces/installer/package/VerifyStructure.md) — historical duplicate
- [`installer\package\VersionCompare`](installer/interfaces/installer/package/VersionCompare.md) — historical duplicate
- [`installer\interfaces\package\IExtractor`](installer/interfaces/package/IExtractor.md)
- [`installer\interfaces\package\IPackageInstaller`](installer/interfaces/package/IPackageInstaller.md)
- [`installer\interfaces\package\IPackageMover`](installer/interfaces/package/IPackageMover.md)
- [`installer\interfaces\package\IPackageStorageTreeGenerator`](installer/interfaces/package/IPackageStorageTreeGenerator.md)
- [`installer\interfaces\package\IPrepareInstallation`](installer/interfaces/package/IPrepareInstallation.md)
- [`installer\interfaces\package\IVerifyManifest`](installer/interfaces/package/IVerifyManifest.md)
- [`installer\interfaces\package\IVerifyStructure`](installer/interfaces/package/IVerifyStructure.md)
- [`installer\interfaces\package\IVersionCompare`](installer/interfaces/package/IVersionCompare.md)
- [`installer\interfaces\package\actions\IPostInstall`](installer/interfaces/package/actions/IPostInstall.md)
- [`installer\interfaces\package\actions\IPostUpdate`](installer/interfaces/package/actions/IPostUpdate.md)
- [`installer\interfaces\package\actions\IUninstall`](installer/interfaces/package/actions/IUninstall.md)
- [`installer\package\Extractor`](installer/package/Extractor.md)
- [`installer\package\LegacyPackageDataCompatibility`](installer/package/LegacyPackageDataCompatibility.md)
- [`installer\package\PackageInstaller`](installer/package/PackageInstaller.md)
- [`installer\package\PackageMover`](installer/package/PackageMover.md)
- [`installer\package\PackageStorageTreeGenerator`](installer/package/PackageStorageTreeGenerator.md)
- [`installer\package\PrepareInstallation`](installer/package/PrepareInstallation.md)
- [`installer\package\VerifyManifest`](installer/package/VerifyManifest.md)
- [`installer\package\VerifyStructure`](installer/package/VerifyStructure.md)
- [`installer\package\VersionCompare`](installer/package/VersionCompare.md)

## Middleware

- [`middleware\IMiddleware`](middleware/IMiddleware.md)

## Models

- [`model\Model`](model/Model.md)
- [`model\ModelCollection`](model/ModelCollection.md)
- [`model\exceptions\ModelCRUDException`](model/exceptions/ModelCRUDException.md)
- [`model\exceptions\ModelCreationException`](model/exceptions/ModelCreationException.md)
- [`model\interfaces\IRelationBelongs`](model/interfaces/IRelationBelongs.md)
- [`model\interfaces\IRelationHasMany`](model/interfaces/IRelationHasMany.md)
- [`model\interfaces\IRelationWith`](model/interfaces/IRelationWith.md)

## Object creation

- [`object\ObjectCollection`](object/ObjectCollection.md)
- [`object\ObjectFactory`](object/ObjectFactory.md)
- [`object\ObjectHandler`](object/ObjectHandler.md)
- [`object\exceptions\ObjectHandlerException`](object/exceptions/ObjectHandlerException.md)

## Package metadata

- [`package\dependency\Dependency`](package/dependency/Dependency.md)
- [`package\facade\PackageFacade`](package/facade/PackageFacade.md)
- [`package\facade\PackageManifestFacade`](package/facade/PackageManifestFacade.md)
- [`package\manifest\exceptions\ManifestReaderException`](package/manifest/exceptions/ManifestReaderException.md)
- [`package\manifest\reader\ManifestReader`](package/manifest/reader/ManifestReader.md)
- [`package\manifest\reader\interfaces\IManifestReader`](package/manifest/reader/interfaces/IManifestReader.md)
- [`package\manifest\service\ManifestService`](package/manifest/service/ManifestService.md)
- [`package\manifest\service\interface\IManifestService`](package/manifest/service/interface/IManifestService.md)
- [`package\model\InstalledPackage`](package/model/InstalledPackage.md)
- [`package\model\Package`](package/model/Package.md)
- [`package\model\repository\PackageRepository`](package/model/repository/PackageRepository.md)
- [`package\model\repository\interfaces\IPackageRepository`](package/model/repository/interfaces/IPackageRepository.md)
- [`package\model\service\PackageService`](package/model/service/PackageService.md)
- [`package\model\service\interface\IPackageService`](package/model/service/interface/IPackageService.md)

## Legacy packages

- [`packages\ManifestReader`](packages/ManifestReader.md)
- [`packages\Package`](packages/Package.md)
- [`packages\enums\EPackageStatus`](packages/enums/EPackageStatus.md)
- [`packages\enums\EPackageType`](packages/enums/EPackageType.md)
- [`packages\exceptions\RuntimeException`](packages/exceptions/RuntimeException.md)
- [`packages\exceptions\enums\ERuntimeExceptionsMessage`](packages/exceptions/enums/ERuntimeExceptionsMessage.md)
- [`packages\installer\PackageInstaller`](packages/installer/PackageInstaller.md)
- [`packages\installer\interface\IPackageInstall`](packages/installer/interface/IPackageInstall.md)
- [`packages\installer\interface\IPackageUpdate`](packages/installer/interface/IPackageUpdate.md)
- [`packages\manager\PackageManager`](packages/manager/PackageManager.md)
- [`packages\manager\loader\Loader`](packages/manager/loader/Loader.md)
- [`packages\runtime\Runtime`](packages/runtime/Runtime.md)
- [`packages\runtime\api\RuntimeAPI`](packages/runtime/api/RuntimeAPI.md)
- [`packages\runtime\api\RuntimeControllerAPI`](packages/runtime/api/RuntimeControllerAPI.md)
- [`packages\runtime\api\RuntimeLinkerAPI`](packages/runtime/api/RuntimeLinkerAPI.md)
- [`packages\runtime\api\RuntimeRouterAPI`](packages/runtime/api/RuntimeRouterAPI.md)
- [`packages\runtime\handler\RuntimeExceptions`](packages/runtime/handler/RuntimeExceptions.md)
- [`packages\runtime\handler\RuntimeHandler`](packages/runtime/handler/RuntimeHandler.md)
- [`packages\runtime\handler\enums\ERuntimeExceptions`](packages/runtime/handler/enums/ERuntimeExceptions.md)
- [`packages\runtime\handler\enums\ERuntimeFlags`](packages/runtime/handler/enums/ERuntimeFlags.md)
- [`packages\runtime\interface\IRuntime`](packages/runtime/interface/IRuntime.md)

## Navigation

- [`redirect\Redirect`](redirect/Redirect.md)
- [`redirect\breadcrumbs\BreadCrumbs`](redirect/breadcrumbs/BreadCrumbs.md)

## Rendering

- [`render\Render`](render/Render.md)
- [`render\RenderExceptions`](render/RenderExceptions.md)
- [`render\TemplateEngine\BladeOne`](render/TemplateEngine/BladeOne.md)
- [`render\enums\ETemplateExceptions`](render/enums/ETemplateExceptions.md)
- [`render\events\RenderReadyEvent`](render/events/RenderReadyEvent.md)

## HTTP responses

- [`response\Response`](response/Response.md)
- [`response\interface\ResponseInterface`](response/interface/ResponseInterface.md)
- [`response\interface\SenderInterface`](response/interface/SenderInterface.md)
- [`response\registry\SenderRegistry`](response/registry/SenderRegistry.md)
- [`response\resolvers\MimeResolver`](response/resolvers/MimeResolver.md)
- [`response\senders\AbstractSender`](response/senders/AbstractSender.md)
- [`response\senders\AudioSender`](response/senders/AudioSender.md)
- [`response\senders\BinarySender`](response/senders/BinarySender.md)
- [`response\senders\CssSender`](response/senders/CssSender.md)
- [`response\senders\HtmlSender`](response/senders/HtmlSender.md)
- [`response\senders\ImageSender`](response/senders/ImageSender.md)
- [`response\senders\JsSender`](response/senders/JsSender.md)
- [`response\senders\JsonSender`](response/senders/JsonSender.md)
- [`response\senders\PdfSender`](response/senders/PdfSender.md)
- [`response\senders\TextSender`](response/senders/TextSender.md)
- [`response\senders\VideoSender`](response/senders/VideoSender.md)
- [`response\senders\XmlSender`](response/senders/XmlSender.md)

## Routing

- [`router\Router`](router/Router.md)
- [`router\events\EDynamicRoute`](router/events/EDynamicRoute.md)
- [`router\events\EDynamicRouteListener`](router/events/EDynamicRouteListener.md)
- [`router\events\RouteEnterEvent`](router/events/RouteEnterEvent.md)
- [`router\interface\IRouter`](router/interface/IRouter.md)
- [`router\manager\RouterManager`](router/manager/RouterManager.md)

## Package execution

- [`runtime\Runtime`](runtime/Runtime.md)
- [`runtime\RuntimeCreator`](runtime/RuntimeCreator.md)
- [`runtime\RuntimeExecutor`](runtime/RuntimeExecutor.md)
- [`runtime\RuntimeFlagHandler`](runtime/RuntimeFlagHandler.md)
- [`runtime\RuntimeLoader`](runtime/RuntimeLoader.md)
- [`runtime\RuntimeOrchestrator`](runtime/RuntimeOrchestrator.md)
- [`runtime\api\RuntimeAPI`](runtime/api/RuntimeAPI.md)
- [`runtime\api\RuntimeControllerAPI`](runtime/api/RuntimeControllerAPI.md)
- [`runtime\api\RuntimeLinkerAPI`](runtime/api/RuntimeLinkerAPI.md)
- [`runtime\api\RuntimeRouterAPI`](runtime/api/RuntimeRouterAPI.md)
- [`runtime\compatibility\LegacyRuntimeAdapter`](runtime/compatibility/LegacyRuntimeAdapter.md)
- [`runtime\enums\ERuntimeFlags`](runtime/enums/ERuntimeFlags.md)
- [`runtime\enums\ERuntimeStatus`](runtime/enums/ERuntimeStatus.md)
- [`runtime\exceptions\RuntimeException`](runtime/exceptions/RuntimeException.md)
- [`runtime\interface\IRuntime`](runtime/interface/IRuntime.md)
- [`runtime\interface\IRuntimeCreator`](runtime/interface/IRuntimeCreator.md)
- [`runtime\interface\IRuntimeExecutor`](runtime/interface/IRuntimeExecutor.md)
- [`runtime\interface\IRuntimeFlagHandler`](runtime/interface/IRuntimeFlagHandler.md)
- [`runtime\interface\IRuntimeLoader`](runtime/interface/IRuntimeLoader.md)
- [`runtime\interface\IRuntimeOrchestrator`](runtime/interface/IRuntimeOrchestrator.md)
- [`runtime\interface\api\IRuntimeAPI`](runtime/interface/api/IRuntimeAPI.md)
- [`runtime\interface\api\IRuntimeBaseCapabilities`](runtime/interface/api/IRuntimeBaseCapabilities.md)
- [`runtime\interface\api\IRuntimeControllerCapabilities`](runtime/interface/api/IRuntimeControllerCapabilities.md)
- [`runtime\interface\api\IRuntimeLinkerCapabilities`](runtime/interface/api/IRuntimeLinkerCapabilities.md)
- [`runtime\interface\api\IRuntimeRouterCapabilities`](runtime/interface/api/IRuntimeRouterCapabilities.md)

## Sessions

- [`session\SessionHandler`](session/SessionHandler.md)

## Settings

- [`setting\Config`](setting/Config.md)
- [`setting\Settings`](setting/Settings.md)
- [`setting\model\SettingModel`](setting/model/SettingModel.md)

## Virtual filesystem

- [`vfs\cache\Cache`](vfs/cache/Cache.md)
- [`vfs\cache\CacheEntry`](vfs/cache/CacheEntry.md)
- [`vfs\cache\CachePool`](vfs/cache/CachePool.md)
- [`vfs\cache\enums\ECacheValidation`](vfs/cache/enums/ECacheValidation.md)
- [`vfs\resource\PublicResource`](vfs/resource/PublicResource.md)
- [`vfs\resource\Resource`](vfs/resource/Resource.md)
- [`vfs\resource\ResourceBuilder`](vfs/resource/ResourceBuilder.md)
- [`vfs\resource\ResourceCache`](vfs/resource/ResourceCache.md)
- [`vfs\resource\event\ContextRequestEvent`](vfs/resource/event/ContextRequestEvent.md)
- [`vfs\resource\event\ContextSwitchEvent`](vfs/resource/event/ContextSwitchEvent.md)
- [`vfs\resource\exceptions\ResourceException`](vfs/resource/exceptions/ResourceException.md)
- [`vfs\storage\FileName`](vfs/storage/FileName.md)
- [`vfs\storage\Storage`](vfs/storage/Storage.md)
- [`vfs\storage\StorageAccess`](vfs/storage/StorageAccess.md)
- [`vfs\storage\StorageAccessDenied`](vfs/storage/StorageAccessDenied.md)
- [`vfs\storage\StorageEntry`](vfs/storage/StorageEntry.md)
- [`vfs\storage\StorageManager`](vfs/storage/StorageManager.md)
- [`vfs\storage\StorageRepository`](vfs/storage/StorageRepository.md)
- [`vfs\storage\enums\EOwnerType`](vfs/storage/enums/EOwnerType.md)
- [`vfs\storage\interfaces\IFileSystemService`](vfs/storage/interfaces/IFileSystemService.md)
- [`vfs\storage\interfaces\IOwnerStorageStrategy`](vfs/storage/interfaces/IOwnerStorageStrategy.md)
- [`vfs\storage\interfaces\IStorageFacade`](vfs/storage/interfaces/IStorageFacade.md)
- [`vfs\storage\interfaces\IStorageManager`](vfs/storage/interfaces/IStorageManager.md)
- [`vfs\storage\interfaces\IStorageRepository`](vfs/storage/interfaces/IStorageRepository.md)
- [`vfs\storage\services\LocalFileSystemService`](vfs/storage/services/LocalFileSystemService.md)
- [`vfs\storage\strategies\PackageOwnerStorageStrategy`](vfs/storage/strategies/PackageOwnerStorageStrategy.md)
- [`vfs\transient\TransientStorage`](vfs/transient/TransientStorage.md)
- [`vfs\transient\TransientStorageEntry`](vfs/transient/TransientStorageEntry.md)
- [`vfs\transient\enums\ETransientType`](vfs/transient/enums/ETransientType.md)
- [`vfs\transient\interfaces\ITransientStorage`](vfs/transient/interfaces/ITransientStorage.md)
- [`vfs\transient\interfaces\ITransientStorageEntry`](vfs/transient/interfaces/ITransientStorageEntry.md)

## Views

- [`view\View`](view/View.md)
- [`view\interfaces\IView`](view/interfaces/IView.md)

## Standalone functions

- [Domain URL helper](functions/awt_getDomain.fun.md)
- [Error handlers](functions/ErrorHandler.fun.md)
- [Autoload callback and bootstrap scripts](bootstrap.md)
