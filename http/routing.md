---
breadcrumb:
  - HTTP Website
  - Routing
summary-order: 2; 2
---

# Routing

Routes map HTTP requests to the right controller and its method.

The default router of Berlioz Framework is the package [**berlioz/router**](../components/router.md).

## Reverse-proxy prefixes

> 🆕 **Info**: *Since version 3.3*

When a reverse proxy exposes an application under `/app` and removes that mount before forwarding the request,
configure the prefix header and the trusted direct proxy address:

```json
{
  "berlioz": {
    "proxies": {
      "trusted": ["10.0.0.1"]
    },
    "router": {
      "X-Forwarded-Prefix": true,
      "rewriteRequestUri": true
    }
  }
}
```

`X-Forwarded-Prefix` accepts `true` for the standard header, a custom header name, or `false` to disable handling.
The header is accepted only when `REMOTE_ADDR` matches the configured trust list. Use proxy IPs or CIDRs;
`*` trusts every direct peer. The proxy must overwrite client-supplied forwarding headers.

The router inherits `berlioz.proxies.trusted` unless `berlioz.router.trustedProxies` is explicitly set.
The router-specific value takes precedence, including an empty list, which trusts nobody.

### Request URI rewriting

With `rewriteRequestUri: true`, the controller's request URI and `HttpApp::getRequest()` expose the public path:
an internal `/articles?page=2` becomes `/app/articles?page=2`. URLs derived from that URI, including pagination
and self-redirects, consequently include the mount. Remove manual prefix additions when enabling this behavior.

HTTP Core appends `ForwardedPrefixMiddleware` after configured middlewares, closest to the controller:

- Route matching still uses the internal path.
- Preceding middlewares retain their original immutable request, including after downstream execution.
- A middleware returning early does not reach rewriting; the outer error handler also retains its original request.
- A rewritten request exposes the normalized mount through its `berlioz.forwarded_prefix` attribute.
- Passing that rewritten request through the middleware again does not add another prefix.

Internal paths may themselves start with the mount name. For example, internal route `/app/articles` behind mount
`/app` correctly produces public path `/app/app/articles`.

HTTP Core supplies each request's server parameters to the router before matching, even when rewriting is disabled.
Generated routes and Twig asset URLs therefore use the supplied PSR-7 context rather than unrelated `$_SERVER` values.
Custom request adapters must supply the direct peer address and forwarded header server parameters.

### Deprecated behavior and v4 transition

Starting with version 3.3, `rewriteRequestUri` defaults to **false** throughout v3 to preserve the historical path.
However, handling a valid trusted prefix without rewriting the request URI is **deprecated**.

An `E_USER_DEPRECATED` notice is emitted when such a prefix is received and rewriting is disabled, including when
the option is omitted. The request still uses its internal path in v3. Set `rewriteRequestUri: true` to adopt the
target behavior. No notice is emitted for disabled prefix handling, an untrusted peer, or an absent/invalid prefix.

In v4, rewriting will be systematic when prefix handling is enabled and a valid prefix comes from a trusted peer;
the mode that leaves the controller's request path unprefixed will no longer be supported.

### Notes for existing applications

When upgrading to version 3.3, applications already using `X-Forwarded-Prefix` must configure trusted proxies:
the header is no longer accepted
without a trust list. Rebuild configuration and container/router caches after updating dependencies, including
`berlioz/helpers` >= 1.15. Old serialized routers lack the new trust options and ignore the prefix until rebuilt.

Custom router implementations and overrides must also account for the
[public contract changes](../components/router.md#notes-for-custom-routers).

## Basic declaration

You can add PHP attributes to the methods of your controllers, like this:

```php
use Berlioz\Http\Core\Attribute as Berlioz;

class MyController
{
    #[Berlioz\Route('/my-route')]
    public function methodName()
    {
        // ...
    }
}
```

The framework only reads the attributes of the controllers listed in the `controllers` configuration key:

```json
{
  "controllers": [
    "App\\Controller\\MyController"
  ]
}
```

Accepted arguments on route attributes:

- `path`: path of the route *(type: string)*
- `defaults`: an array of default values of attributes *(type: array)*
- `requirements`: an array of attribute requirements *(type: array)*
- `name`: name of the route *(type: string|null)*
- `method`: a method or an array of HTTP methods accepted by the route *(type: string|array|null)*
- `host`: a host or an array of hosts accepted by the route *(type: string|array|null)*
- `priority`: priority of the route *(type: int)*
- any other named argument: option for the application, for example `acceptQuery` *(type: mixed)*

Example with some options:

```php
use Berlioz\Http\Core\Attribute as Berlioz;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}', name: 'myRoute', defaults: ['attr' => 'foo'])]
    public function methodName()
    {
        // ...
    }
}
```

## QUERY method

> 🆕 **Info**: *Since version 3.4*

Routes accept the HTTP `QUERY` method defined by [RFC 10008](https://www.rfc-editor.org/info/rfc10008/): a safe and
idempotent request carrying its query in the body. Unlike `POST`, it can be retried automatically. Routes without
`method` accept `QUERY` too.

The query is read from the request body, parsed according to its `Content-Type`. RFC 10008 requires the server to
reject a `QUERY` request without `Content-Type` or whose content does not match it: declare `acceptQuery` (see below)
to have it checked, or do it in the controller.

JSON and URL-encoded bodies are parsed. A `multipart/form-data` body is not: PHP only parses it for `POST` requests,
so the parsed body of such a `QUERY` request is empty.

```php
use Berlioz\Http\Core\Attribute as Berlioz;
use Psr\Http\Message\ServerRequestInterface;

class ContactController
{
    #[Berlioz\Route('/contacts', method: ['GET', 'QUERY'], acceptQuery: ['application/json'])]
    public function search(ServerRequestInterface $request): array
    {
        $criteria = $request->getParsedBody() ?? $request->getQueryParams();

        // ...
    }
}
```

### Accepted query formats

The `acceptQuery` option lists the media types accepted in the body of `QUERY` requests. It is a string or an array
of media ranges ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.1) syntax), with optional parameters:

```php
#[Berlioz\Route('/rfc-index', method: 'QUERY', acceptQuery: [
    'application/sql; charset="UTF-8"',
    'application/jsonpath',
    'text/*',
])]
```

- Media types and parameter names are case-insensitive.
- Parameter values are tokens or quoted strings; quoted strings may contain `;` and escaped characters
  (`profile="urn:example;a=b"`, `foo="a\"b"`).
- The only wildcards are `*/*` and `type/*`; `*/json` or `application/j*` are invalid.

An invalid media range throws a `Berlioz\Http\Core\Exception\HttpAppException`, rendered as an internal server
error. Like any route option, `acceptQuery` can be declared on a [group of routes](#group-of-routes) and is inherited
by its routes.

When the option is defined, the default [`AcceptQueryMiddleware`](middleware.md#default-middlewares):

- adds the `Accept-Query` header to the responses of the route, whatever the request method, so clients can discover
  the accepted formats with `GET`, `HEAD` or `OPTIONS`. The previous example sends:
  `Accept-Query: "application/sql";charset="UTF-8", "application/jsonpath", "text/*"`;
- rejects `QUERY` requests with a **400 Bad Request** when the `Content-Type` is missing or malformed, including a
  list of values or a wildcard (`*/*`, `application/*`), which are not media types;
- rejects `QUERY` requests with a **415 Unsupported Media Type** when the content type matches none of the media
  ranges. Parameters are ignored for matching: with the previous example, `application/sql; charset=latin1` is
  accepted.

Error responses are rendered by the [error handler](error-handler.md) and keep the `Accept-Query` header.
The middleware does not check that the content is consistent with its type: an unparsable body is the controller's
responsibility (400 Bad Request, or 422 Unprocessable Content for a valid but unprocessable query).

Without the option, nothing is checked and no header is sent.

### Caching

Responses to `QUERY` requests are cacheable only by caches that include the request body and its metadata in the
cache key (RFC 10008, section 2.7). Caches keyed only on the URL, as is usual for `GET`, must not store them: check
your reverse proxy or CDN configuration before enabling caching, or send `Cache-Control: no-store`.

### Deployment notes

- `QUERY` is not a CORS-safelisted method: browsers send a preflight `OPTIONS` request for cross-origin calls.
- Reverse proxies, web application firewalls or web servers may reject unknown methods: check they let `QUERY`
  through. The PHP built-in web server answers `501 Not Implemented` to `QUERY` requests.

## Route with attributes

You can add some dynamic attributes to your routes. Attributes are named and must be enclosed in `{` and `}`.

Attributes are passed in a **PSR-7** `ServerRequest` object, given as an argument of the controller method. They are
accessible with the `getAttribute()` method.

```php
use Berlioz\Http\Core\Attribute as Berlioz;
use Berlioz\Http\Message\ServerRequest;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}')]
    public function methodName(ServerRequest $request)
    {
        $request->getAttribute('attr'); // Value of 'attr' attribute in the path

        // ...
    }
}
```

### Requirement mask

You can define a requirement mask for a specific attribute. It's very useful to limit internal errors, for example if
you need only `int` values for an attribute.

The `requirements` option accepts only an array as value. The key represents the attribute name, and the value a regex
mask.

```php
use Berlioz\Http\Core\Attribute as Berlioz;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}', requirements: ['attr' => '\\d+'])]
    public function methodName()
    {
        // ...
    }
}
```

### Priority

In some cases, you need to set a priority between routes, because the global masks of 2 routes compete, like these
routes:

```php
use Berlioz\Http\Core\Attribute as Berlioz;
use Berlioz\Http\Message\ServerRequest;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}')]
    public function methodName(ServerRequest $request)
    {
        // ...
    }

    #[Berlioz\Route('/my-route/new')]
    public function methodName2()
    {
        // ...
    }
}
```

To define the priority of a route, add the `priority` option to the route with an `int` value. The greater the value,
the higher the priority of the route (default value: **-1**). In our example, to give priority to the second route:

```php
use Berlioz\Http\Core\Attribute as Berlioz;
use Berlioz\Http\Message\ServerRequest;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}', priority: 0)]
    public function methodName(ServerRequest $request)
    {
        // ...
    }

    #[Berlioz\Route('/my-route/new', priority: 1)]
    public function methodName2()
    {
        // ...
    }
}
```

### Default values

You can define default values in an option of the route, in case you generate the route without specifying an
attribute.

The `defaults` option accepts only an array as value. The key represents the attribute name, and the value the default
value.

```php
use Berlioz\Http\Core\Attribute as Berlioz;
use Berlioz\Http\Message\ServerRequest;

class MyController
{
    #[Berlioz\Route('/my-route/{attr}', defaults: ['attr' => 'new'])]
    public function methodName(ServerRequest $request)
    {
        // ...
    }
}
```

### Group of routes

For routes with the same parameters, you can define a route group attribute on the controller.

Example:

```php
use Berlioz\Http\Core\Attribute as Berlioz;

#[Berlioz\RouteGroup('/root-path', requirements: ['id' => '\d+'])]
class MyController
{
    // ...
}
```

All the parameters will be merged with the parameters of the route, except the path, which will be concatenated with the
path of the route. This includes `requirements`, `defaults`, `method`, and `host` restrictions.

> 🆕 **Info**: *Since version 3.1*
>
> Host restrictions declared on a `RouteGroup` are inherited by all child routes.

## Declaration of routes in configuration

You can also declare routes in your configuration. To do so, create a `routes.json` file in your configuration
directory.

An example of a `routes.json` file:

```json
{
    "routes": [
        {
            "path": "/my-route",
            "context": [
                "My\\Project\\Controller\\MyController",
                "myMethod"
            ]
        },
        {
            "path": "/my-route/{attribute}",
            "requirements": {
                "attribute": "\\d+"
            },
            "priority": 0,
            "context": [
                "My\\Project\\Controller\\MyController",
                "mySecondMethod"
            ]
        }
    ]
}
```
