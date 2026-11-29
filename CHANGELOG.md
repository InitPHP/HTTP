# Changelog

All notable changes to **initphp/http** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [5.0.1] - 2026-11-29

### Fixed

- `RetryAfter` now follows RFC 9110 §10.2.3. Delay-seconds is only a run of ASCII digits, so `-5` no longer becomes a date (it was read as an offset of 18000 seconds), and `1.5` or relative words such as `tomorrow` and `now` are ignored (`null`, so the client falls back to its backoff). All three HTTP-date formats (IMF-fixdate, RFC 850 and asctime) are read as GMT; asctime used to be read in PHP's default time zone, which shifted the delay by the zone's offset. A date whose day name does not match its date (`Mon, 21 Oct 2015 ...`) is rejected, and the two-digit year of the RFC 850 form follows the RFC's 50-year rule instead of PHP's fixed 1970 pivot.
- A request is no longer retried while the client's cURL options set `CURLOPT_INFILE`, `CURLOPT_READFUNCTION` or `CURLOPT_READDATA`. The first attempt consumes that read source, so the retry sent an empty body; now the first response is returned, or the first exception is thrown.

### Documentation

- [Client Retry](docs/Client-Retry.md), Client Configuration, the README and the `RetryPolicy` docblock describe the stricter `Retry-After` parsing and the cURL read-source rule.

## [5.0.0] - 2026-11-25

### Changed (breaking)

- **`RetryPolicy` retries only idempotent methods by default** (RFC 9110 §9.2.2: `GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`, `DELETE`). A `POST` or `PATCH` request is now sent once, even when a policy is attached. To retry them deliberately, pass the new last constructor argument `retryableMethods`, for example `new RetryPolicy(retryableMethods: [...RetryPolicy::DEFAULT_RETRYABLE_METHODS, 'POST', 'PATCH'])`. The list opens only the methods it names: the old behaviour (every method, including custom ones such as `QUERY` or `PROPFIND`) is restored only by naming each of them. New API: `RetryPolicy::DEFAULT_RETRYABLE_METHODS`, `getRetryableMethods()`, `isRetryableMethod()`.

### Fixed

- `Retry-After` is now capped at the policy's `maxDelay`. Previously a server could make the client wait for as long as it asked (`Retry-After: 3600` meant an hour).
- A request whose body is not seekable is no longer retried. The retry used to send an empty body, because the first attempt had already consumed the stream; now the first response is returned, or the first exception is thrown.

### Documentation

- New [Client Retry](docs/Client-Retry.md) page: every `RetryPolicy` argument and
  clamp, the backoff formula, `Retry-After` parsing and the sleeper seam. It is
  linked from the API reference, Client Configuration, the PSR-18 client page and
  the sidebar. The README and Client Configuration describe the idempotent-only
  retry, the non-seekable body rule and the `Retry-After` cap.
- The recipes were corrected: proxying (hop-by-hop headers are matched
  case-insensitively and by `Connection`, `Host` is not copied, a caching caveat),
  JSON responses (CORS answers only allow-listed origins instead of reflecting
  `Origin`), redirects (the session cookie is `Secure`) and file uploads (the
  server picks the name, the detected media type and a size limit are enforced).
- The `MessageTrait` anchor in the API reference was repaired.
- The deprecation notes for the `Facadeble[Interface]` aliases (README, Migration
  Guide, Facades) now say they will be removed in a future major release; they
  said 4.0, and the aliases are still present in 5.0.0.

## [4.0.0] - 2026-11-22

### Changed (breaking)

- **Requires PHP `^8.2`.** Support for PHP 7.4, 8.0 and 8.1 is dropped; CI now runs PHP 8.2, 8.3, 8.4 and 8.5.
- **Coding standard moved to PER-CS** through the shared `.php-cs-fixer.dist.php` (`composer cs-check` / `composer cs-fix`); the whole code base was reformatted.

### Fixed

- Explicit nullable types for parameters that default to `null`, removing the PHP 8.4+ implicit-nullable deprecations.

## [3.1.0] - 2026-06-20

### Added

- **PSR-7 v2 support.** `psr/http-message` constraint widened to `^1.0 || ^2.0`.
- **Stateless `ServerRequest::createFromGlobals()`** that accepts optional `$server/$get/$post/$cookies/$files` arrays and never caches its result. Safe under Swoole, RoadRunner, Octane, FrankenPHP.
- **Content-Type-aware body parsing** in `createFromGlobals` (JSON / urlencoded / multipart).
- **nginx + php-fpm header fallback** in `createFromGlobals` for environments without `apache_request_headers()`.
- **`Client::withTimeout()` / `withConnectTimeout()` / `withFollowRedirects()` / `withCurlOptions()`** for production-grade configuration.
- **Opt-in HTTP client resilience layer** — `Client::withRetryPolicy()` / `setRetryPolicy()` / `getRetryPolicy()` enable automatic retry of transient failures (connection errors, timeouts, and the retryable status set `408/425/429/500/502/503/504`) with exponential backoff, bounded jitter, a max-attempts cap, and `Retry-After` support. New `InitPHP\HTTP\Client\Retry\` namespace: `RetryPolicy` (config value object), `Backoff` (exponential + equal-jitter calculator), `RetryAfter` (RFC 7231 header parser), `Sleeper`/`SleeperInterface` (injectable pacing). The single cURL attempt is exposed as a protected `Client::transport()` seam for testing/overriding. **Backward compatible: with no policy attached the client stays single-attempt** and still returns (never throws) 4xx/5xx per PSR-18.
- **`Facadable` trait and `FacadableInterface`** — canonical names replacing the misspelled `Facadeble[Interface]` (old names kept as `@deprecated` aliases).
- **`docs/` directory** with PSR-7/17/18 guides, emitter walk-throughs, recipes, status-code reference and an upgrade guide.
- **Comprehensive `tests/Unit/` suite** complementing the upstream PSR integration tests.
- **GitHub Actions CI** matrix covering PHP 7.4 – 8.4 (PHPUnit + PHPStan).
- **PHPStan level 5** static analysis with a baseline of intentional ignores.
- Packagist metadata enrichment (description, keywords, homepage, support links).
- Composer scripts: `composer test`, `composer test:coverage`, `composer phpstan`, `composer ci`.
- EditorConfig, CHANGELOG, contributor-friendly docblocks across `src/`.
- `http-interop/http-factory-tests` dev-dep widened to `^1.1 || ^2.0` so the CI matrix can install the v1 line on PHP 7.4 / 8.0 (the v2 line requires PHP 8.1+).

### Changed (breaking)

- **`Request::createFromGlobals()` removed.** Use `ServerRequest::createFromGlobals()`.
- **`Request::_parameters` bag removed.** All of `__get/__set/__isset/all/get/has/merge/sendRequest` are gone. Use `getParsedBody()` / attributes / explicit `(new Client())->sendRequest($request)`.
- **Custom `InitPHP\HTTP\Message\Interfaces\*` interfaces removed.** Type-hint against `Psr\Http\Message\*Interface` directly. The old interfaces forced mutator contracts that conflicted with PSR-7 immutability.
- **`Client::sendRequest()`** no longer special-cases the concrete `Request` class or silently JSON-encodes a `_parameters` bag.
- **`Client::prepareRequest()`** (used by the verb helpers and `fetch()`) no longer accepts `array`, `DOMDocument`, `SimpleXMLElement`, or "any object". Body must be `string | resource | StreamInterface | null`. The `send_request()` helper still encodes arrays/`toArray()` objects as JSON.
- **`Client` default timeout** changed from 0 (no timeout) to 30 s; default connect timeout 10 s. Pass `->withTimeout(0)` to keep the legacy infinite wait.
- **`Response::redirect()`** always sets `Location`; `Refresh` is added on top when a non-zero delay is requested.
- **`Response::json()`** uses `JSON_THROW_ON_ERROR`; unencodable payloads now raise `InvalidArgumentException` instead of silently producing `false`. Content-Type is `application/json; charset=utf-8`.
- **`UploadedFile::__construct()` `$size` is now `?int`**, matching the PSR-7 nullable contract.
- **`UploadedFile::getSize(): ?int`**, matching the PSR-7 contract.
- **`Stream::__toString()` no longer throws** under any circumstance, per PSR-7's hard requirement.
- **`Stream::write()` string backend** now obeys `fwrite()` semantics (overwrite from cursor, advance position). The legacy prepend-at-position-0 behaviour is gone.
- **`Stream::str2resorce()` renamed** to `Stream::stringToResource()` (private). Materialised detach handle now preserves cursor position.
- **`RequestTrait::updateHostFormUri()` renamed** to `updateHostFromUri()`.
- **HTTP version whitelist widened** to accept `2`, `2.0`, `3`, `3.0` (alongside `1.0` and `1.1`).
- **Native return types added for PSR-7 v2 covariance** on seven methods:
  `Stream::close(): void`, `Stream::seek(...): void`, `Stream::rewind(): void`,
  `MessageTrait::getHeader($name): array`,
  `UploadedFile::getStream(): StreamInterface`, `UploadedFile::moveTo(...): void`,
  `Uri::__toString(): string`.
  Required by PHP 7.4 + PSR-7 v2 (`Declaration must be compatible with ...`
  fatal at class load); PHP 8.0+ accepted the untyped signatures silently
  but the fix is uniform across all supported PHP versions.
  No call-site change is required (the existing `@return` PHPDoc lines
  already documented these types), but subclass overrides must match the
  new signatures or stay untyped.

### Fixed

- 500 reason phrase corrected from `'Internal ServerRequest Error'` to `'Internal Server Error'`.
- `Stream::isEmpty()` / `isNotEmpty()` return `false` for streams whose size is null (pipes, sockets), instead of mis-classifying them as empty.
- `Emitter` reason-phrase status-line check uses `!== ''` so a literal `'0'` reason is preserved.
- `Emitter` raises `EmitHeaderException` (not `EmitBodyException`) when `headers_sent()` is true.
- `Client` sets `CURLOPT_POSTFIELDS` for body-bearing methods (POST/PUT/PATCH/DELETE) even when the body is empty, so cURL doesn't silently downgrade the request.
- `Client::sendRequest()` wraps the response body in `php://temp` instead of an in-memory PHP string, avoiding OOM on multi-megabyte downloads.
- `UploadedFile::moveTo()` survives partial-write iterations and retries until the chunk is flushed.
- `ServerRequest::normalizeFiles()` recurses into arbitrarily nested file input names (`file[parent][child][…]`).
- `send_request()` (global helper) requires a URL when the first arg is a method string instead of silently sending to `null`.
- `tests/Unit/FixtureServerTrait` exposes the loopback host through a static method instead of a trait constant, so the unit suite loads on PHP 7.4 / 8.0 / 8.1 (trait constants are a PHP 8.2+ feature).
- `static-analysis.yml` workflow now runs PHPStan with `--memory-limit=512M`, matching the `composer phpstan` script — the default 128 MiB triggered an OOM under PHP 7.4 during local reproduction.

### Removed (in addition to breaking changes above)

- `Request::__set/__get/__isset/all/get/has/merge/sendRequest/createFromGlobals` and the static singleton property that backed `createFromGlobals`.
- `Client::sendRequest`'s `instanceof Request` branch.
- `Client::prepareRequest`'s `DOMDocument`/`SimpleXMLElement`/`toArray()`/`get_object_vars()` cascade.
- `src/Message/Interfaces/` directory (six custom interfaces).

### Deprecated

- `InitPHP\HTTP\Facade\Interfaces\FacadebleInterface` (use `FacadableInterface`).
- `InitPHP\HTTP\Facade\Traits\Facadeble` (use `Facadable`).

Both will be removed in 4.0.

## [2.x] - prior releases

See Git history for entries prior to this changelog.
