# Installation internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Package-Lifecycle)

FrameworkInstallService validates all seven input strings, refuses DB_TYPE != '', tests PDO connectivity, creates core tables/settings and then writes awt_db.php. The command afterward prompts for optional admin and package-manager registration. It cannot roll back all migrations and has no reinstall/reset option.

PackageInstaller composes extractor, mover, storage generator, repository and asset linker. Archive extraction checks ZIP status; the package directory is the root manifest or one immediate child. Manifest/version/dependency/structure validation precedes movement. New package metadata defaults ordinary status to disabled; update preserves omitted optional metadata and does not enforce a version increase.

Data files are moved/copied into package-owned public storage, registered in awt_storage and linked to icon/preview URLs when unambiguous. install.php/update.php is loaded through ObjectHandler after metadata and storage changes. Existing installer/actions bool return values are ignored; absent legacy package/install interfaces are still referenced in alternate branches. Package events fire only after the hook returns. Extraction cleanup runs in finally after extract returns successfully; extraction itself may leave work if it throws before that try.

Uninstaller validates positive ID/name, loads and deletes the model, then runs every cleanup step and collects errors. Default cleanup handles owned storage, package files, resource maps and tables. PackageFacade::removePackage(purge=false) supplies only file/resource steps, while CLI remove uses all default steps. Cleanup ordering and database cascades can affect which records remain discoverable afterward; no reverse-dependency protection or automatic IUninstall hook call is enforced.

Some legacy installer helpers/interfaces are empty or unused. They are referenced as existing contracts, not promoted to an alternate supported workflow. Installation and updates can produce partial filesystem/database state, and removal can return false after deleting the package record.

## Component reference

- [Installer-Events-PackageInstalledEvent](Internals-Installer-Events-PackageInstalledEvent) — `awt_src/classes/installer/events/PackageInstalledEvent.php`
- [Installer-Events-PackageInstalledListener](Internals-Installer-Events-PackageInstalledListener) — `awt_src/classes/installer/events/PackageInstalledListener.php`
- [Installer-Events-PackageUpdatedEvent](Internals-Installer-Events-PackageUpdatedEvent) — `awt_src/classes/installer/events/PackageUpdatedEvent.php`
- [Installer-Framework-FrameworkInstallService](Internals-Installer-Framework-FrameworkInstallService) — `awt_src/classes/installer/framework/FrameworkInstallService.php`
- [Installer-Interfaces-Package-IExtractor](Internals-Installer-Interfaces-Package-IExtractor) — `awt_src/classes/installer/interfaces/package/IExtractor.php`
- [Installer-Interfaces-Package-IPackageInstaller](Internals-Installer-Interfaces-Package-IPackageInstaller) — `awt_src/classes/installer/interfaces/package/IPackageInstaller.php`
- [Installer-Interfaces-Package-IPackageMover](Internals-Installer-Interfaces-Package-IPackageMover) — `awt_src/classes/installer/interfaces/package/IPackageMover.php`
- [Installer-Interfaces-Package-IPackageStorageTreeGenerator](Internals-Installer-Interfaces-Package-IPackageStorageTreeGenerator) — `awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php`
- [Installer-Interfaces-Package-IPackageUninstaller](Internals-Installer-Interfaces-Package-IPackageUninstaller) — `awt_src/classes/installer/interfaces/package/IPackageUninstaller.php`
- [Installer-Interfaces-Package-IPrepareInstallation](Internals-Installer-Interfaces-Package-IPrepareInstallation) — `awt_src/classes/installer/interfaces/package/IPrepareInstallation.php`
- [Installer-Interfaces-Package-IVerifyManifest](Internals-Installer-Interfaces-Package-IVerifyManifest) — `awt_src/classes/installer/interfaces/package/IVerifyManifest.php`
- [Installer-Interfaces-Package-IVerifyStructure](Internals-Installer-Interfaces-Package-IVerifyStructure) — `awt_src/classes/installer/interfaces/package/IVerifyStructure.php`
- [Installer-Interfaces-Package-IVersionCompare](Internals-Installer-Interfaces-Package-IVersionCompare) — `awt_src/classes/installer/interfaces/package/IVersionCompare.php`
- [Installer-Interfaces-Package-Actions-IPostInstall](Internals-Installer-Interfaces-Package-Actions-IPostInstall) — `awt_src/classes/installer/interfaces/package/actions/IPostInstall.php`
- [Installer-Interfaces-Package-Actions-IPostUpdate](Internals-Installer-Interfaces-Package-Actions-IPostUpdate) — `awt_src/classes/installer/interfaces/package/actions/IPostUpdate.php`
- [Installer-Package-Extractor](Internals-Installer-Package-Extractor) — `awt_src/classes/installer/package/Extractor.php`
- [Installer-Package-PackageAssetLinks](Internals-Installer-Package-PackageAssetLinks) — `awt_src/classes/installer/package/PackageAssetLinks.php`
- [Installer-Package-PackageInstaller](Internals-Installer-Package-PackageInstaller) — `awt_src/classes/installer/package/PackageInstaller.php`
- [Installer-Package-PackageMover](Internals-Installer-Package-PackageMover) — `awt_src/classes/installer/package/PackageMover.php`
- [Installer-Package-PackageStorageTreeGenerator](Internals-Installer-Package-PackageStorageTreeGenerator) — `awt_src/classes/installer/package/PackageStorageTreeGenerator.php`
- [Installer-Package-PrepareInstallation](Internals-Installer-Package-PrepareInstallation) — `awt_src/classes/installer/package/PrepareInstallation.php`
- [Installer-Package-VerifyManifest](Internals-Installer-Package-VerifyManifest) — `awt_src/classes/installer/package/VerifyManifest.php`
- [Installer-Package-VerifyStructure](Internals-Installer-Package-VerifyStructure) — `awt_src/classes/installer/package/VerifyStructure.php`
- [Installer-Package-VersionCompare](Internals-Installer-Package-VersionCompare) — `awt_src/classes/installer/package/VersionCompare.php`
- [Uninstaller-PackageUninstaller](Internals-Uninstaller-PackageUninstaller) — `awt_src/classes/uninstaller/PackageUninstaller.php`
- [Uninstaller-Cleanup-PackageFilesCleanup](Internals-Uninstaller-Cleanup-PackageFilesCleanup) — `awt_src/classes/uninstaller/cleanup/PackageFilesCleanup.php`
- [Uninstaller-Cleanup-ResourceCleanup](Internals-Uninstaller-Cleanup-ResourceCleanup) — `awt_src/classes/uninstaller/cleanup/ResourceCleanup.php`
- [Uninstaller-Cleanup-StorageCleanup](Internals-Uninstaller-Cleanup-StorageCleanup) — `awt_src/classes/uninstaller/cleanup/StorageCleanup.php`
- [Uninstaller-Cleanup-TableCleanup](Internals-Uninstaller-Cleanup-TableCleanup) — `awt_src/classes/uninstaller/cleanup/TableCleanup.php`
- [Uninstaller-Interfaces-IPackageCleanup](Internals-Uninstaller-Interfaces-IPackageCleanup) — `awt_src/classes/uninstaller/interfaces/IPackageCleanup.php`
- [Uninstaller-Interfaces-IPackageUninstaller](Internals-Uninstaller-Interfaces-IPackageUninstaller) — `awt_src/classes/uninstaller/interfaces/IPackageUninstaller.php`
- [Uninstaller-Interfaces-Actions-IUninstall](Internals-Uninstaller-Interfaces-Actions-IUninstall) — `awt_src/classes/uninstaller/interfaces/actions/IUninstall.php`
