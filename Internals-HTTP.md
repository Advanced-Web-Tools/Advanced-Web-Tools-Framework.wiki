# HTTP internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Routing-and-Controllers)

router\Router is a route definition, not the application-wide manager. Its defaults are GET, CSRF enabled and one optional middleware. RouterManager holds an associative route registry keyed by names, supplies unnamed numeric names, attaches the dispatcher and delegates request resolution and fallback responses. Duplicate explicit names replace earlier entries.

GlobalsRequestProvider snapshots server/post/raw input into Request. Request::path strips query strings; method recognizes POST form overrides for PUT/PATCH/DELETE; csrfToken prefers the header, then POST, then URL-encoded body. SegmentPathMatcher compares identical segment counts, capturing segments enclosed in braces. It neither decodes nor normalizes path segments.

RouteResolver scans in order, collecting allowed methods for path matches. An exact method wins; a GET→HEAD fallback is remembered unless an exact HEAD later wins. HttpMethod normalizes alphabetic tokens and marks GET/HEAD/OPTIONS safe. No match yields 404; method mismatch yields 405/Allow.

RouteExecutor checks method and CSRF before middleware or lazy construction. It calls middleware handle() without examining its return, resolves ObjectFactory, restores controller context, dispatches router.enter, sets viewName to the action and invokes that method with captured parameters. The action must return View/Redirect/Response. A factory returning null/wrong controller or an inaccessible/missing action fails rather than producing a successful route.

Csrf uses an injectable session token store, generates random 32-byte tokens encoded as hex and validates string tokens with hash_equals. SessionTokenStore explicitly starts the configured session before reading/writing. withoutCsrf is a deliberate per-route bypass. HEAD runs the normal route pipeline, while the web bootstrap suppresses body output.

Default StorageController routes are /storage/{id}/{name} and request-shaped /awt_packages paths. The former fetches current metadata and authorizes; the latter decodes exact resource segments and enforces PublicResource. Route factories/facade let callers replace route construction separately from manager matching/execution.

## Component reference

- [Controller-Controller](Internals-Controller-Controller) — `awt_src/classes/controller/Controller.php`
- [Controller-Interfaces-IController](Internals-Controller-Interfaces-IController) — `awt_src/classes/controller/interfaces/IController.php`
- [Middleware-IMiddleware](Internals-Middleware-IMiddleware) — `awt_src/classes/middleware/IMiddleware.php`
- [Router-Router](Internals-Router-Router) — `awt_src/classes/router/Router.php`
- [Router-Events-EDynamicRoute](Internals-Router-Events-EDynamicRoute) — `awt_src/classes/router/events/EDynamicRoute.php`
- [Router-Events-EDynamicRouteListener](Internals-Router-Events-EDynamicRouteListener) — `awt_src/classes/router/events/EDynamicRouteListener.php`
- [Router-Events-RouteEnterEvent](Internals-Router-Events-RouteEnterEvent) — `awt_src/classes/router/events/RouteEnterEvent.php`
- [Router-Execution-RouteExecutor](Internals-Router-Execution-RouteExecutor) — `awt_src/classes/router/execution/RouteExecutor.php`
- [Router-Facade-Router](Internals-Router-Facade-Router) — `awt_src/classes/router/facade/Router.php`
- [Router-Factory-RouteFactory](Internals-Router-Factory-RouteFactory) — `awt_src/classes/router/factory/RouteFactory.php`
- [Router-Http-GlobalsRequestProvider](Internals-Router-Http-GlobalsRequestProvider) — `awt_src/classes/router/http/GlobalsRequestProvider.php`
- [Router-Http-HttpMethod](Internals-Router-Http-HttpMethod) — `awt_src/classes/router/http/HttpMethod.php`
- [Router-Http-Request](Internals-Router-Http-Request) — `awt_src/classes/router/http/Request.php`
- [Router-Interface-ICsrfTokenManager](Internals-Router-Interface-ICsrfTokenManager) — `awt_src/classes/router/interface/ICsrfTokenManager.php`
- [Router-Interface-ICsrfTokenStore](Internals-Router-Interface-ICsrfTokenStore) — `awt_src/classes/router/interface/ICsrfTokenStore.php`
- [Router-Interface-ICsrfValidator](Internals-Router-Interface-ICsrfValidator) — `awt_src/classes/router/interface/ICsrfValidator.php`
- [Router-Interface-IMethodPolicy](Internals-Router-Interface-IMethodPolicy) — `awt_src/classes/router/interface/IMethodPolicy.php`
- [Router-Interface-IPathMatcher](Internals-Router-Interface-IPathMatcher) — `awt_src/classes/router/interface/IPathMatcher.php`
- [Router-Interface-IRequest](Internals-Router-Interface-IRequest) — `awt_src/classes/router/interface/IRequest.php`
- [Router-Interface-IRequestProvider](Internals-Router-Interface-IRequestProvider) — `awt_src/classes/router/interface/IRequestProvider.php`
- [Router-Interface-IRoute](Internals-Router-Interface-IRoute) — `awt_src/classes/router/interface/IRoute.php`
- [Router-Interface-IRouteExecutor](Internals-Router-Interface-IRouteExecutor) — `awt_src/classes/router/interface/IRouteExecutor.php`
- [Router-Interface-IRouteFactory](Internals-Router-Interface-IRouteFactory) — `awt_src/classes/router/interface/IRouteFactory.php`
- [Router-Interface-IRouteResolver](Internals-Router-Interface-IRouteResolver) — `awt_src/classes/router/interface/IRouteResolver.php`
- [Router-Interface-IRouteResponseFactory](Internals-Router-Interface-IRouteResponseFactory) — `awt_src/classes/router/interface/IRouteResponseFactory.php`
- [Router-Interface-IRouter](Internals-Router-Interface-IRouter) — `awt_src/classes/router/interface/IRouter.php`
- [Router-Interface-IRouterManager](Internals-Router-Interface-IRouterManager) — `awt_src/classes/router/interface/IRouterManager.php`
- [Router-Manager-RouterManager](Internals-Router-Manager-RouterManager) — `awt_src/classes/router/manager/RouterManager.php`
- [Router-Matching-RouteResolution](Internals-Router-Matching-RouteResolution) — `awt_src/classes/router/matching/RouteResolution.php`
- [Router-Matching-RouteResolver](Internals-Router-Matching-RouteResolver) — `awt_src/classes/router/matching/RouteResolver.php`
- [Router-Matching-SegmentPathMatcher](Internals-Router-Matching-SegmentPathMatcher) — `awt_src/classes/router/matching/SegmentPathMatcher.php`
- [Router-Response-RouteResponseFactory](Internals-Router-Response-RouteResponseFactory) — `awt_src/classes/router/response/RouteResponseFactory.php`
- [Router-Security-Csrf](Internals-Router-Security-Csrf) — `awt_src/classes/router/security/Csrf.php`
- [Router-Security-SessionCsrfValidator](Internals-Router-Security-SessionCsrfValidator) — `awt_src/classes/router/security/SessionCsrfValidator.php`
- [Router-Security-SessionTokenStore](Internals-Router-Security-SessionTokenStore) — `awt_src/classes/router/security/SessionTokenStore.php`
- [Bootstrap-Controllers-StorageController](Internals-Bootstrap-Controllers-StorageController) — `bootstrap/controllers/StorageController.php`
