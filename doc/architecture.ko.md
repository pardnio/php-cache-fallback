# php-cache-fallback - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[호출자] --> B[PD\Cache]
    R[Redis 클라이언트 예: pardnchiu\RDB] --> B
    B --> C{연결됨?}
    C -->|예| D[Redis DB 1]
    C -->|아니요| E[DOCUMENT_ROOT/storage/caches]
    E --> F[md5.json 파일]
    B --> G[만료 항목 정리]
    G --> E
```

## 모듈: Cache

`PD\Cache` 클래스는 작업마다 전달받은 클라이언트가 연결되어 있는지 묻고 Redis 또는 파일을 사용합니다.

```mermaid
graph TB
    subgraph Cache
        K[md5 키] --> SW{연결됨?}
        SW -->|예| RG[DB 1에서 client->get / set]
        SW -->|아니요| DIR[디렉터리 존재 및 쓰기 권한 확인]
        DIR -->|실패| NUL[null 반환]
        DIR -->|성공| FS[JSON 파일 읽기 / 쓰기]
        FS --> EXP{만료됨?}
        EXP -->|예| DEL[삭제 후 null 반환]
        EXP -->|아니요| OUT[내용 반환]
        MIN[HTML 최소화] --> K
    end
    IN[set 호출] --> MIN
    GET[get 호출] --> K
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant Caller
    participant Cache
    participant Redis
    participant FileSystem
    Caller->>Cache: get(page)
    Cache->>Redis: isConnected()
    alt 연결됨
        Cache->>Redis: get(1, md5)
        Redis-->>Cache: 내용 / false
    else 연결 안 됨
        Cache->>FileSystem: md5.json 읽기
        FileSystem-->>Cache: 내용 + expire
        Cache->>Cache: 만료되었으면 파일 삭제
    end
    Cache-->>Caller: 내용 / null
    Caller->>Cache: set(page, html, ttl)
    Cache->>Cache: HTML 최소화
    alt 연결됨
        Cache->>Redis: set(1, md5, html, ttl)
    else 연결 안 됨
        Cache->>FileSystem: {content, expire} 쓰기
    end
    Cache-->>Caller: 최소화한 내용 / null
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
