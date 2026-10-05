# Storage, resources, cache, and transient files

The VFS has separate responsibilities. Resource resolves internal package files. PublicResource restricts public HTTP assets. Storage/StorageManager coordinate persistent files and awt_storage metadata. Cache pools persist reusable arrays. TransientStorage manages framework cache/temp files.

## Internal and public resources

Resource accepts a filename, relative path, or Package:relative/path. Filename-only lookup searches recursively, so use explicit paths when names repeat. Missing/invalid aliases return null unless must is true. Context defaults to an event-supplied package; explicit context/aliases avoid dependence on a previous runtime’s context. Resource cache keys include the package root path.

PublicResource resolves the exact requested path and checks containment, extension, and allowed public directories: assets, public, views/assets, data, css, js, images, fonts, videos, or audio. PHP source, hidden paths, root configuration, traversal, and links outside the package are blocked. Treat allowed files inside those public directories as public. Web server routing must actually reach the controller for these rules to apply.

## Persistent storage

Storage defaults to a local filesystem service and a manager/repository with package-owner strategy. Pass constructor collaborators to replace those boundaries. Upload accepts a single PHP upload entry with name/tmp_name/error/size and requires a real uploaded file. normalizeMultiFileArray is spelled `normaliseMultiFileArray()` in this API and converts the nested PHP multi-upload shape to single-file entries.

Registration uses random physical names preserving extensions/display names. Ownership selects placement strategy; the default facade wires the package owner strategy. Moves, renames, and deletes attempt restoration when persistence fails; copies avoid overwriting and clean failed results. Metadata registration uses a transaction, but files and database cannot be one transaction across a process crash. Multi-upload is sequential and not all-or-nothing.

Stored middleware names must resolve to no-argument classes implementing IMiddleware. Authorization runs before HTTP delivery and Storage::download even with cached metadata. Returning false denies storage access. Resolution failures deny access. Route middleware has different return handling.

The installer preserves legacy awt_data records and media paths for @data alongside canonical awt_storage registration. These formats are not interchangeable.

## Cache and transient files

Cache::get returns an array or false. Pool configuration applies to new entries; entries preserve the validation policy used when written. Directory snapshots record nested names/metadata. HASH detects content changes even when timestamp resolution is insufficient; MODIFIED compares timestamps and size. Missing watched paths are tracked so later creation invalidates the entry. Old/corrupt cache payloads are misses.

Cache/configuration writes use a temporary file and atomic replacement. Transient pools are cache/temp; subpool selection is relative to the base pool. Reject traversal/absolute names. JSON array content is JSON-encoded, whereas PHP/cache arrays use PHP return format. Recursive scans exclude directory-link cycles.

Core references: [Resource](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Resource), [PublicResource](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-PublicResource), [Storage](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Storage), [CachePool](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-CachePool), [TransientStorage](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorage). See [VFS implementation notes](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/docs/vfs.md).

## Example: resolve and cache a package catalogue

Run after directory constants/autoloading are available and Hello contains data/catalogue.json:

```php
$resources = new \vfs\resource\Resource('Hello');
$path = $resources->get('data/catalogue.json', must: true);
$pool = \vfs\cache\Cache::pool('hello-catalogue');
$pool->createConfig(\vfs\cache\enums\ECacheValidation::HASH, [$path]);
$data = $pool->getCache('catalogue');
if ($data === false) {
    $data = json_decode(file_get_contents($path), true, 512, JSON_THROW_ON_ERROR);
    $pool->setCache('catalogue', $data);
}

$temp = (new \vfs\transient\TransientStorage())->setPool('temp')->setSubPool('hello');
$entry = $temp->createFile('catalogue-preview', \vfs\transient\enums\ETransientType::JSON, $data);
```

For a real HTTP upload to an installed package, use `Storage::upload($_FILES['file'], EOwnerType::PACKAGE, ownerId: $packageId, ownerName: 'Hello')` after validating the application’s file policy.
