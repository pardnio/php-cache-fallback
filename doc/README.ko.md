최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** php-cache-fallback은 더 이상 유지보수되지 않으며 최종 릴리스는 `1.0.0`입니다. 패키지는 Packagist에 남아 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않으며 issue와 pull request도 더 이상 받지 않습니다.

***

<p align="center">
<strong>REDIS WHEN IT'S UP, FILES WHEN IT'S DOWN!</strong>
</p>

<p align="center">
<a href="https://packagist.org/packages/pardnchiu/cache"><img src="https://img.shields.io/packagist/v/pardnchiu/cache?include_prereleases&style=for-the-badge" alt="Packagist"></a>
<a href="https://packagist.org/packages/pardnchiu/cache"><img src="https://img.shields.io/packagist/dt/pardnchiu/cache?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://packagist.org/packages/pardnchiu/cache"><img src="https://img.shields.io/packagist/l/pardnchiu/cache?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://php-cache-fallback.pardn.io/ko/">문서</a>
</p>

***

> Redis 우선 저장, 파일 시스템 자동 전환, HTML 최소화를 갖춘 PHP 캐시 라이브러리

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `composer require pardnchiu/cache:dev-main pardnchiu/redis-cli` · [전체 문서](./doc.ko.md)

- **Redis 우선, 중단 시 파일** — 연결되어 있을 때는 Redis에서 읽고 쓰며, 연결되지 않으면 문서 루트의 JSON 파일로 전환하므로 캐시가 멈추지 않습니다.
- **만료 기능 내장** — 파일 항목은 만료 시간을 저장하고 만료되면 읽을 때 삭제하며, Redis 항목은 EXPIRE로 관리합니다.
- **쓸 때 HTML 최소화** — 줄바꿈, 들여쓰기, 태그 사이의 공백을 제거해 페이지 캐시를 줄입니다.
- **MD5 키 정규화** — 어떤 페이지 식별자도 고정 길이 키로 바뀌므로 파일 이름과 키 이름에서 특수 문자 문제가 생기지 않습니다.
- **호출 한 번으로 정리** — 메서드 하나가 캐시 디렉터리를 검사해 만료된 항목을 모두 제거하므로 cron 작업에 바로 쓸 수 있습니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[호출자] --> B[PD\Cache]
    B --> C{Redis 연결됨?}
    C -->|예| D[Redis DB 1]
    C -->|아니요| E[storage/caches의 JSON 파일]
    E --> F[만료 확인 / 정리]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/php-cache-fallback/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-cache-fallback/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-cache-fallback&cache_bust=2026-12-26" alt="php-cache-fallback contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
