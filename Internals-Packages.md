# Packages internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Package-Lifecycle)

PackageRepository reads/writes awt_package rows and disables database read caching through DoNotCache. PackageService hydrates InstalledPackage objects. PackageFacade exposes installed lookup and status management; PackageManifestFacade combines a disk manifest reader with its service. Package extends Model and stores both normalized dependency arrays and a Dependency ObjectCollection when explicitly built.

The authoritative startup metadata is the installed database record, not a fresh manifest scan. Enabled packages are ordered with system packages first in repository output, then actual dependency order is enforced by the orchestrator. Types 1/2 run; type 0 does not. Package::getInfo() labels types as System/Plugin/Theme, but runtime eligibility is simply nonzero.

ManifestReader validates JSON shape, name/version/type/dependency contracts, handles BOMs, and validates optional string/bool metadata. Dependency constraints implement wildcard, exact and AND-comparisons using version_compare, with no Composer constraint solver. Installation validates target versions but enabled-state constraints are enforced at startup. Space-stripped package folder names can collide; no explicit normalized-path collision validator exists.

Package persistence encodes dependencies before save and restores the normalized in-memory array in finally. getDependencies() also normalizes stored JSON. Package/InstalledPackage inherit Model's hydration/persistence attributes, so public metadata not present in the actual schema must not be assumed persistable. store_id accessors exist but the framework installer does not create that column.

## Component reference

- [Package-Dependency-Dependency](Internals-Package-Dependency-Dependency) — `awt_src/classes/package/dependency/Dependency.php`
- [Package-Facade-PackageFacade](Internals-Package-Facade-PackageFacade) — `awt_src/classes/package/facade/PackageFacade.php`
- [Package-Facade-PackageManifestFacade](Internals-Package-Facade-PackageManifestFacade) — `awt_src/classes/package/facade/PackageManifestFacade.php`
- [Package-Manifest-Exceptions-ManifestReaderException](Internals-Package-Manifest-Exceptions-ManifestReaderException) — `awt_src/classes/package/manifest/exceptions/ManifestReaderException.php`
- [Package-Manifest-Reader-ManifestReader](Internals-Package-Manifest-Reader-ManifestReader) — `awt_src/classes/package/manifest/reader/ManifestReader.php`
- [Package-Manifest-Reader-Interfaces-IManifestReader](Internals-Package-Manifest-Reader-Interfaces-IManifestReader) — `awt_src/classes/package/manifest/reader/interfaces/IManifestReader.php`
- [Package-Manifest-Service-ManifestService](Internals-Package-Manifest-Service-ManifestService) — `awt_src/classes/package/manifest/service/ManifestService.php`
- [Package-Manifest-Service-Interface-IManifestService](Internals-Package-Manifest-Service-Interface-IManifestService) — `awt_src/classes/package/manifest/service/interface/IManifestService.php`
- [Package-Model-InstalledPackage](Internals-Package-Model-InstalledPackage) — `awt_src/classes/package/model/InstalledPackage.php`
- [Package-Model-Package](Internals-Package-Model-Package) — `awt_src/classes/package/model/Package.php`
- [Package-Model-Repository-PackageRepository](Internals-Package-Model-Repository-PackageRepository) — `awt_src/classes/package/model/repository/PackageRepository.php`
- [Package-Model-Repository-Interfaces-IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository) — `awt_src/classes/package/model/repository/interfaces/IPackageRepository.php`
- [Package-Model-Service-PackageService](Internals-Package-Model-Service-PackageService) — `awt_src/classes/package/model/service/PackageService.php`
- [Package-Model-Service-Interface-IPackageService](Internals-Package-Model-Service-Interface-IPackageService) — `awt_src/classes/package/model/service/interface/IPackageService.php`
