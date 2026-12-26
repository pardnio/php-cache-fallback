最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** php-cache-fallback の保守は終了しています。最終リリースは `1.0.0` です。パッケージは Packagist に残りますが、新機能、不具合の修正、セキュリティ更新は公開せず、issue と pull request も受け付けません。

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://php-cache-fallback.pardn.io/ja/">ドキュメント</a>
</p>

***

> Redis 優先の保存、ファイルへの自動切り替え、HTML のミニファイを備えた PHP キャッシュライブラリ

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `composer require pardnchiu/cache:dev-main pardnchiu/redis-cli` · [ドキュメント](./doc.ja.md)

- **Redis 優先、停止時はファイル** — 接続中は Redis で読み書きし、接続できないときはドキュメントルートの JSON ファイルに切り替わるため、キャッシュが止まりません。
- **有効期限を内蔵** — ファイルのエントリは期限を保存し、期限切れなら読み取り時に削除します。Redis のエントリは EXPIRE で管理します。
- **書き込み時に HTML をミニファイ** — 改行、字下げ、タグの間の空白を削除し、ページキャッシュを小さくします。
- **MD5 によるキーの統一** — どんなページ識別子も固定長のキーになり、ファイル名やキー名で特殊文字の問題が起きません。
- **1 回の呼び出しで掃除** — 1 つのメソッドがキャッシュディレクトリを調べ、期限切れのエントリをすべて削除します。cron にそのまま使えます。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    A[呼び出し元] --> B[PD\Cache]
    B --> C{Redis に接続中?}
    C -->|はい| D[Redis DB 1]
    C -->|いいえ| E[storage/caches の JSON ファイル]
    E --> F[期限の確認 / 削除]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/php-cache-fallback/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-cache-fallback/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-cache-fallback&cache_bust=2026-12-26" alt="php-cache-fallback contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
