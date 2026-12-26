# php-cache-fallback - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    A[呼び出し元] --> B[PD\Cache]
    R[Redis クライアント（例: pardnchiu\RDB）] --> B
    B --> C{接続中?}
    C -->|はい| D[Redis DB 1]
    C -->|いいえ| E[DOCUMENT_ROOT/storage/caches]
    E --> F[md5.json ファイル]
    B --> G[期限切れを削除]
    G --> E
```

## モジュール: Cache

`PD\Cache` は操作のたびに、渡されたクライアントが接続中かどうかを確認し、Redis かファイルのどちらかを使います。

```mermaid
graph TB
    subgraph Cache
        K[md5 キー] --> SW{接続中?}
        SW -->|はい| RG[DB 1 で client->get / set]
        SW -->|いいえ| DIR[ディレクトリの存在と書き込み権限を確認]
        DIR -->|失敗| NUL[null を返す]
        DIR -->|成功| FS[JSON ファイルの読み書き]
        FS --> EXP{期限切れ?}
        EXP -->|はい| DEL[削除して null を返す]
        EXP -->|いいえ| OUT[内容を返す]
        MIN[HTML のミニファイ] --> K
    end
    IN[set の呼び出し] --> MIN
    GET[get の呼び出し] --> K
```

## データの流れ

```mermaid
sequenceDiagram
    participant Caller
    participant Cache
    participant Redis
    participant FileSystem
    Caller->>Cache: get(page)
    Cache->>Redis: isConnected()
    alt 接続中
        Cache->>Redis: get(1, md5)
        Redis-->>Cache: 内容 / false
    else 未接続
        Cache->>FileSystem: md5.json を読み取る
        FileSystem-->>Cache: 内容 + expire
        Cache->>Cache: 期限切れならファイルを削除
    end
    Cache-->>Caller: 内容 / null
    Caller->>Cache: set(page, html, ttl)
    Cache->>Cache: HTML をミニファイ
    alt 接続中
        Cache->>Redis: set(1, md5, html, ttl)
    else 未接続
        Cache->>FileSystem: {content, expire} を書き込む
    end
    Cache-->>Caller: ミニファイした内容 / null
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
