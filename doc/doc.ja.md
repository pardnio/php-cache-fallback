# php-cache-fallback - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- PHP 8.0 以上
- Composer
- `isConnected()`、`get($db, $key)`、`set($db, $key, $value, $expire)` を持つ Redis クライアントのオブジェクト。例: [`pardnchiu/redis-cli`](https://github.com/pardnio/php-redis-cli) の `pardnchiu\RDB`
- `$_SERVER["DOCUMENT_ROOT"]/storage/caches` を作成でき、書き込めること（ファイルへの切り替えで使用）

## インストール

### Composer を使う

```bash
composer require pardnchiu/cache:dev-main pardnchiu/redis-cli
```

上のとおり `dev-main` を指定してください。リリース 1.0.0 は、Redis を使えないときに `Call to undefined function PD\get_path()` で停止します。Composer は両方のパッケージが abandoned であると表示しますが、インストールは完了します。

### ソースから

```bash
git clone https://github.com/pardnio/php-cache-fallback.git
cd php-cache-fallback
composer install
```

パッケージは PSR-4 で `PD\` を `src/` に対応させています。

## 設定

### 保存先

| モード | 場所 | 補足 |
|------|----------|-------|
| Redis | DB `1` | キーは `md5($page)`。期限は Redis の `EXPIRE` で管理します |
| ファイル | `$_SERVER["DOCUMENT_ROOT"]/storage/caches/<md5>.json` | ディレクトリがない場合は `0777` で作成します。内容は `{"content": ..., "expire": <unix time>}` です |

渡したクライアントが、自分の Redis 接続設定を読み取ります。`pardnchiu\RDB` の場合は `REDIS_HOST`／`REDIS_PORT`／`REDIS_PASSWORD` です。

## 使い方

### 基本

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

Redis に接続できないとき、`RDB::isConnected()` は `false` を返し、同じコードがファイルキャッシュに切り替わります。リクエストの途中で Redis が停止した場合、`RDB` は `RedisException` をスローします。

キャッシュのディレクトリはドキュメントルートの中にあるため、Web サーバーで `/storage/` へのアクセスを禁止してください。

### 応用: 書き込みの失敗と定期的な削除

ファイルモードでは、ディレクトリを作成できないか書き込めない場合、`get()` と `set()` はどちらも `null` を返します。元の内容を出力として残しておいてください。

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

期限切れファイルの定期的な削除（cron が CLI で実行する場合は `DOCUMENT_ROOT` を自分で設定します）:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

$_SERVER["DOCUMENT_ROOT"] = '/var/www/html';

(new PD\Cache(new pardnchiu\RDB()))->clean();
```

## API リファレンス

### Cache

| メソッド | 書式 | 説明 |
|--------|-----------|-------------|
| コンストラクター | `new Cache($REDIS_CLIENT = null)` | Redis クライアントを受け取ります。読み書きのたびに `isConnected()` を呼び出すため、オブジェクトを渡す必要があります |
| `get` | `get($page)` | Redis モードではクライアントの `get(1, md5($page))` の結果を返します。ファイルモードでは内容を返し、存在しない、期限切れ、またはディレクトリを使えない場合は `null` を返します |
| `set` | `set($page, $content, $expire)` | 内容をミニファイして `$expire` 秒間保存します。ミニファイした内容を返し、ファイル用のディレクトリを使えない場合は `null` を返します |
| `clean` | `clean()` | キャッシュディレクトリにある期限切れの JSON ファイルをすべて削除します。Redis のエントリには影響しません |

### ミニファイのルール

| ルール | パターン |
|------|---------|
| 改行とその後の字下げを削除 | `/\n[ ]*/` → `""` |
| タグの間の空白を削除 | `/>[ ]*</` → `"><"` |

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
