# Laravel Post2Site

Give an AI assistant a way to draft and preview content in your Laravel application. Publishing requires a separate confirmation.

[![Packagist](https://img.shields.io/packagist/v/n2ns/laravel-post2site?style=flat&label=Packagist&color=007ec6)](https://packagist.org/packages/n2ns/laravel-post2site)
[![Downloads](https://img.shields.io/packagist/dt/n2ns/laravel-post2site?style=flat&label=Downloads&color=2ea44f)](https://packagist.org/packages/n2ns/laravel-post2site)
[![License](https://img.shields.io/github/license/n2ns/laravel-post2site?style=flat&label=License&color=64748b)](https://github.com/n2ns/laravel-post2site/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/n2ns/laravel-post2site?style=flat&label=Stars&color=e3b341&logo=github)](#-star-history)

This is the Laravel backend for the [`n2n-post2site` MCP bridge](https://github.com/n2ns/n2n-post2site). The bridge connects your AI client to this package's authenticated HTTP API. Your application supplies a `Post2SiteAdapter` that maps drafts to its own models and public pages.

![An MCP client validates a working draft, gets approval to save it, previews it in Laravel and confirms publication separately](docs/images/publishing-workflow.svg)

The package handles API keys, staged drafts, selected assets, validation and publish confirmation. You provide the article model, public routes and publishing adapter.

**Start with [Your first publish](docs/first-publish.md)** to connect a fresh Laravel app, copy a complete text-blog adapter, and publish a real local page. The [runnable example](examples/simple-blog) includes the model, migration, signed preview, and public route; it is separate from the package's default behavior.

## Requirements

- PHP 8.2+ with Laravel 12, or PHP 8.3+ with Laravel 13 (Laravel's own minimum applies).
- A Laravel application with a database and a host adapter.

## Installation

```bash
composer require n2ns/laravel-post2site
php artisan vendor:publish --tag=post2site-config
```

Implement and bind your [host adapter](#host-adapter), or follow the [first-publish guide](docs/first-publish.md) to use the included example in a fresh app. Set `post2site.bindings.adapter` before calling the API. Then run:

```bash
php artisan migrate
php artisan post2site:key "Production MCP"
```

In your MCP client's **n2n-post2site server entry**, configure these environment variables:

```json
{
  "CONTENT_API_BASE_URL": "https://your-host/api/v1/mcp",
  "CONTENT_API_KEY": "the-key-printed-by-the-command"
}
```

These variables configure the Node.js bridge, not Laravel itself. See the [bridge setup instructions](https://github.com/n2ns/n2n-post2site#connect-your-own-website) for the command and client configuration. By default, Laravel authentication uses API keys stored in `post2site_api_keys`. For local fixtures or controlled environments, `POST2SITE_AUTH_DRIVER=static` can be used with `POST2SITE_API_KEY`.

### Verify the connection

Ask your MCP client to read `post2site://capabilities`. The bridge calls `GET /api/v1/mcp/capabilities` with the configured key. Look for `"contract": "post2site-publishing"` and, with the example adapter, `"host_profile": "simple-text-blog"`.

If you get HTTP 401, check the API key in the bridge configuration. If Laravel reports a missing adapter, check `post2site.bindings.adapter`. The [first-publish guide](docs/first-publish.md#3-create-a-key-and-discover-the-content-rules) shows how to test the HTTP endpoint directly.

⭐ If the adapter helps you publish from your own Laravel models, [star Laravel Post2Site on GitHub](https://github.com/n2ns/laravel-post2site).

## Contract

Default route prefix: `/api/v1/mcp`.

Discovery:

- `GET /capabilities`
- `GET /site-context`
- `GET /editorial-policy`

Inventory:

- `GET /inventory/resources`
- `GET /inventory/resources/{target_identifier}`
- `GET /inventory/stats`
- `POST /inventory/duplicates`

`target_identifier` may contain `/`; callers should percent-encode it in the URL path.

`GET /drafts` accepts `status`, `per_page`, and `cursor`; pass the returned `next_cursor` as `cursor` to read the next page. It is `null` on the last page.

Drafts and assets:

- `POST /working-drafts/validate`
- `GET /drafts`
- `POST /drafts`
- `GET /drafts/{draft_id}`
- `PATCH /drafts/{draft_id}`
- `POST /drafts/{draft_id}/validate`
- `GET /drafts/{draft_id}/preview`
- `POST /drafts/{draft_id}/publish`
- `POST /assets`

Example create request body for the [simple blog](examples/simple-blog). Use a unique slug that matches `target_identifier`.

```json
{
  "mode": "create",
  "target_identifier": "hello-world",
  "content_payload": {
    "title": "Hello world",
    "slug": "hello-world",
    "body": "My first local article."
  },
  "client_metadata": {}
}
```

`content_payload` is a host-declared JSON object. The package stores it, passes it to the adapter, and reports validation issues using stable field paths such as `content_payload.locales.en.title`; it does not interpret host fields.

## Host Adapter

Bind `N2ns\LaravelPost2Site\Contracts\Post2SiteAdapter`:

```php
'bindings' => [
    'adapter' => App\Post2Site\HostPost2SiteAdapter::class,
],
```

There is no default content adapter. The package fails fast until the host binds a concrete `Post2SiteAdapter`.

The adapter provides capabilities, site context, editorial policy, inventory, duplicate checks, content validation, asset extraction, selected-asset storage, preview, and publish. [BlogPostAdapter](examples/simple-blog/app/Post2Site/BlogPostAdapter.php) implements all 11 methods for a create-only text blog. Adapt its model, field rules, and URLs to your existing application; do not bind the test fixture as a real publisher.

Publish requires:

- authenticated API key
- `publish_confirmed = true`

The package validates, calls the host adapter publish method, and stores the draft publish result.

## Stored Package State

The package owns only workflow state:

- `post2site_api_keys`: database-backed API keys.
- `post2site_drafts`: staged server drafts, validation state, publish state, and host payload snapshots.
- `post2site_assets`: selected uploaded asset references and optional draft attribution.
- `post2site_indexing_submissions`: optional indexing submission bookkeeping for host integrations.

Host public content remains behind the `Post2SiteAdapter`.

## Optional Indexing

The package includes an `IndexingNotifier` binding and an IndexNow notifier. IndexNow is disabled unless `POST2SITE_INDEXNOW_ENABLED=true` and `POST2SITE_INDEXNOW_KEY` are configured. The package does not expose a generic URL submission endpoint through the MCP contract.

## Testing

```bash
composer test
composer pint:test
```

## Documentation

- [Your first publish: fresh Laravel app to a real public page](docs/first-publish.md)
- [Complete text-blog example](examples/simple-blog)
- [Companion MCP bridge](https://github.com/n2ns/n2n-post2site)
- [Architecture](docs/architecture.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## More from N2NS Lab

- [n2n-post2site](https://github.com/n2ns/n2n-post2site) — Draft and preview website content through MCP and confirm publication separately.
- [Laravel Site Stats](https://github.com/n2ns/laravel-site-stats) — Track visits and events for one or more sites in your own Laravel database.

## ⭐ Star History

<a href="https://www.star-history.com/#n2ns/laravel-post2site&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=n2ns/laravel-post2site&amp;type=Date&amp;theme=dark">
    <img src="https://api.star-history.com/svg?repos=n2ns/laravel-post2site&amp;type=Date" alt="Laravel Post2Site Star History" width="100%">
  </picture>
</a>

## License

This project is licensed under the [Apache-2.0 License](./LICENSE).

---

Built by [N2NS Lab](https://n2ns.com).
