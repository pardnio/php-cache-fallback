# php-cache-fallback - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- PHP 8.0 이상
- Composer
- `isConnected()`, `get($db, $key)`, `set($db, $key, $value, $expire)` 메서드가 있는 Redis 클라이언트 객체. 예: [`pardnchiu/redis-cli`](https://github.com/pardnio/php-redis-cli) 패키지의 `pardnchiu\RDB`
- `$_SERVER["DOCUMENT_ROOT"]/storage/caches` 디렉터리를 만들고 쓸 수 있을 것(파일 전환에 사용)

## 설치

### Composer 사용

```bash
composer require pardnchiu/cache:dev-main pardnchiu/redis-cli
```

위와 같이 `dev-main` 버전을 지정하세요. 릴리스 1.0.0은 Redis를 쓸 수 없을 때 `Call to undefined function PD\get_path()` 오류로 멈춥니다. Composer는 두 패키지가 모두 abandoned 상태라고 표시하지만 설치는 완료됩니다.

### 소스에서 설치

```bash
git clone https://github.com/pardnio/php-cache-fallback.git
cd php-cache-fallback
composer install
```

패키지는 PSR-4로 `PD\` 네임스페이스를 `src/` 디렉터리에 연결합니다.

## 설정

### 저장 위치

| 모드 | 위치 | 참고 |
|------|----------|-------|
| Redis | DB `1` | 키는 `md5($page)`. 만료는 Redis의 `EXPIRE` 기능이 처리합니다 |
| 파일 | `$_SERVER["DOCUMENT_ROOT"]/storage/caches/<md5>.json` | 디렉터리가 없으면 `0777` 권한으로 만듭니다. 내용은 `{"content": ..., "expire": <unix time>}` 형식입니다 |

전달한 클라이언트가 자신의 Redis 연결 설정을 읽습니다. `pardnchiu\RDB` 클래스는 `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` 변수를 참고하세요.

## 사용법

### 기본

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

Redis에 연결할 수 없으면 `RDB::isConnected()` 메서드가 `false` 값을 반환하고 같은 코드가 파일 캐시로 전환합니다. 요청 도중 Redis가 멈추면 `RDB` 클래스가 `RedisException` 예외를 던집니다.

캐시 디렉터리는 문서 루트 안에 있으므로 웹 서버에서 `/storage/` 경로의 접근을 차단하세요.

### 고급: 쓰기 실패와 정기 정리

파일 모드에서 디렉터리를 만들거나 쓸 수 없으면 `get()` 및 `set()` 메서드가 모두 `null` 값을 반환합니다. 원래 내용을 출력으로 남겨 두세요.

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

만료된 파일의 정기 정리(cron이 CLI로 실행할 때는 `DOCUMENT_ROOT` 값을 직접 설정하세요):

```php
<?php

require __DIR__ . '/vendor/autoload.php';

$_SERVER["DOCUMENT_ROOT"] = '/var/www/html';

(new PD\Cache(new pardnchiu\RDB()))->clean();
```

## API 레퍼런스

### Cache

| 메서드 | 형식 | 설명 |
|--------|-----------|-------------|
| 생성자 | `new Cache($REDIS_CLIENT = null)` | Redis 클라이언트를 받습니다. 읽고 쓸 때마다 `isConnected()` 메서드를 호출하므로 객체를 전달해야 합니다 |
| `get` | `get($page)` | Redis 모드에서는 클라이언트의 `get(1, md5($page))` 결과를 반환합니다. 파일 모드에서는 내용을 반환하고, 없거나 만료되었거나 디렉터리를 쓸 수 없으면 `null` 값을 반환합니다 |
| `set` | `set($page, $content, $expire)` | 내용을 최소화해 `$expire` 초 동안 저장합니다. 최소화한 내용을 반환하고, 파일 디렉터리를 쓸 수 없으면 `null` 값을 반환합니다 |
| `clean` | `clean()` | 캐시 디렉터리에서 만료된 JSON 파일을 모두 삭제합니다. Redis 항목에는 영향을 주지 않습니다 |

### 최소화 규칙

| 규칙 | 패턴 |
|------|---------|
| 줄바꿈과 그 뒤의 들여쓰기 제거 | `/\n[ ]*/` → `""` |
| 태그 사이의 공백 제거 | `/>[ ]*</` → `"><"` |

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
