# php-cache-fallback - Documentation

Last updated: 2026-12-26

> Back to [README](../README.md)

## Prerequisites

- PHP 8.0 or higher
- Composer
- A Redis client object exposing `isConnected()`, `get($db, $key)`, and `set($db, $key, $value, $expire)`, such as `pardnchiu\RDB` from [`pardnchiu/redis-cli`](https://github.com/pardnio/php-redis-cli)
- `$_SERVER["DOCUMENT_ROOT"]/storage/caches` creatable and writable (used by the file fallback)

## Installation

### Using Composer

```bash
composer require pardnchiu/cache:dev-main pardnchiu/redis-cli
```

Use `dev-main` as shown. Release 1.0.0 stops with `Call to undefined function PD\get_path()` when Redis is not available. Composer reports both packages as abandoned and still installs them.

### From Source

```bash
git clone https://github.com/pardnio/php-cache-fallback.git
cd php-cache-fallback
composer install
```

The package maps `PD\` to `src/` via PSR-4.

## Configuration

### Storage Locations

| Mode | Location | Notes |
|------|----------|-------|
| Redis | DB `1` | Key is `md5($page)`; expiry handled by Redis `EXPIRE` |
| File | `$_SERVER["DOCUMENT_ROOT"]/storage/caches/<md5>.json` | Directory created with `0777` when missing; content is `{"content": ..., "expire": <unix time>}` |

The injected client reads its own Redis connection settings; with `pardnchiu\RDB` see `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD`.

## Usage

### Basic

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use PD\Cache;
use pardnchiu\RDB;

$cache = new Cache(new RDB());

$key = 'page:products';
$html = $cache->get($key);

if ($html === null || $html === false) {
    ob_start();
    include __DIR__ . '/views/products.php';
    $html = $cache->set($key, ob_get_clean(), 3600);
}

echo $html;
```

When Redis cannot be reached, `RDB::isConnected()` returns `false` and the same code switches to the file cache. If Redis stops during a request, `RDB` throws a `RedisException`.

The cache directory is inside the document root, so block access to `/storage/` in the web server.

### Advanced: Write Failures and Scheduled Cleanup

In file mode, `get()` and `set()` both return `null` when the directory cannot be created or written; keep the original content as output.

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use PD\Cache;
use pardnchiu\RDB;

$cache = new Cache(new RDB());

$rendered = '<div>  <p>Hello</p>  </div>';
$stored = $cache->set('/hello', $rendered, 600);

if ($stored === null) {
    error_log('[Unavailable] cache: storage/caches not writable');
    $stored = $rendered;
}

echo $stored;
```

Scheduled cleanup of expired files (set `DOCUMENT_ROOT` yourself when cron runs it via CLI):

```php
<?php

require __DIR__ . '/vendor/autoload.php';

$_SERVER["DOCUMENT_ROOT"] = '/var/www/html';

(new PD\Cache(new pardnchiu\RDB()))->clean();
```

## API Reference

### Cache

| Method | Signature | Description |
|--------|-----------|-------------|
| Constructor | `new Cache($REDIS_CLIENT = null)` | Injects the Redis client; every read and write calls its `isConnected()`, so an object must be passed |
| `get` | `get($page)` | Redis mode returns the client's `get(1, md5($page))`; file mode returns the content, or `null` when missing, expired, or the directory is unusable |
| `set` | `set($page, $content, $expire)` | Minifies and stores the content for `$expire` seconds; returns the minified content, or `null` when the file directory is unusable |
| `clean` | `clean()` | Deletes every expired JSON file in the cache directory; Redis entries are untouched |

### Minification Rules

| Rule | Pattern |
|------|---------|
| Strip line breaks and following indentation | `/\n[ ]*/` → `""` |
| Strip whitespace between tags | `/>[ ]*</` → `"><"` |

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
