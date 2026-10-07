# Responses internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Responses-and-Errors)

Response holds status code/message, header map, payload and optional forced MIME. SenderRegistry and MimeResolver are lazy static collaborators; setRegistry replaces the sender mapping. MIME resolution uses an explicit override, known file extension, supported Accept selection, then JSON fallback. A JSON array is wrapped in status/message/data before passing to a sender.

Sender implementations advertise supportedMimes and emit status/headers plus payload conversion or file streams. HTML/text/CSS/JS/media/PDF/binary handling differs from JSON/XML conversion; use the focused sender pages for exact fallbacks, checks and side effects. Binary serves file payloads when explicitly selected or mapped; unsupported MIME raises RuntimeException. File sends are not storage authorization checks by themselves.

Redirect stores a target string and inherits breadcrumb/session initialization. The web bootstrap handles it with Location and exit. Response::redirect is instead immediate and returns void. Breadcrumbs records the last rendered URI; the bootstrap updates it only after view emission. Response/Redirect branches exit earlier. HEAD uses a body-discarding output buffer around normal emission.

The bootstrap's local Exception catch can terminate with a raw Internal error message, while other uncaught errors reach the global handler. Application code should return appropriate responses for known errors rather than depend on that inconsistency.

## Component reference

- [Redirect-Redirect](Internals-Redirect-Redirect) — `awt_src/classes/redirect/Redirect.php`
- [Redirect-Breadcrumbs-BreadCrumbs](Internals-Redirect-Breadcrumbs-BreadCrumbs) — `awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php`
- [Response-Response](Internals-Response-Response) — `awt_src/classes/response/Response.php`
- [Response-Interface-ResponseInterface](Internals-Response-Interface-ResponseInterface) — `awt_src/classes/response/interface/ResponseInterface.php`
- [Response-Interface-SenderInterface](Internals-Response-Interface-SenderInterface) — `awt_src/classes/response/interface/SenderInterface.php`
- [Response-Registry-SenderRegistry](Internals-Response-Registry-SenderRegistry) — `awt_src/classes/response/registry/SenderRegistry.php`
- [Response-Resolvers-MimeResolver](Internals-Response-Resolvers-MimeResolver) — `awt_src/classes/response/resolvers/MimeResolver.php`
- [Response-Senders-AbstractSender](Internals-Response-Senders-AbstractSender) — `awt_src/classes/response/senders/AbstractSender.php`
- [Response-Senders-AudioSender](Internals-Response-Senders-AudioSender) — `awt_src/classes/response/senders/AudioSender.php`
- [Response-Senders-BinarySender](Internals-Response-Senders-BinarySender) — `awt_src/classes/response/senders/BinarySender.php`
- [Response-Senders-CssSender](Internals-Response-Senders-CssSender) — `awt_src/classes/response/senders/CssSender.php`
- [Response-Senders-HtmlSender](Internals-Response-Senders-HtmlSender) — `awt_src/classes/response/senders/HtmlSender.php`
- [Response-Senders-ImageSender](Internals-Response-Senders-ImageSender) — `awt_src/classes/response/senders/ImageSender.php`
- [Response-Senders-JsSender](Internals-Response-Senders-JsSender) — `awt_src/classes/response/senders/JsSender.php`
- [Response-Senders-JsonSender](Internals-Response-Senders-JsonSender) — `awt_src/classes/response/senders/JsonSender.php`
- [Response-Senders-PdfSender](Internals-Response-Senders-PdfSender) — `awt_src/classes/response/senders/PdfSender.php`
- [Response-Senders-TextSender](Internals-Response-Senders-TextSender) — `awt_src/classes/response/senders/TextSender.php`
- [Response-Senders-VideoSender](Internals-Response-Senders-VideoSender) — `awt_src/classes/response/senders/VideoSender.php`
- [Response-Senders-XmlSender](Internals-Response-Senders-XmlSender) — `awt_src/classes/response/senders/XmlSender.php`
