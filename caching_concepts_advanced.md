# Caching Concepts – Advanced Guide with System Design

  

## 🚀 What is Caching?

Caching stores frequently accessed data in a faster storage layer to reduce latency and improve performance.

  

---

  

## 🏗️ System Design: End-to-End Caching Flow

  

```mermaid

flowchart LR

    User --> LB[Load Balancer]

    LB --> App1[App Server 1]

    LB --> App2[App Server 2]

  

    App1 -->|Check| LocalCache1[Local Cache]

    App2 -->|Check| LocalCache2[Local Cache]

  

    App1 -->|Miss| GlobalCache[Redis Cluster]

    App2 -->|Miss| GlobalCache

  

    GlobalCache -->|Miss| DB[(Database)]

  

    DB --> GlobalCache

    GlobalCache --> App1

    GlobalCache --> App2

```

  

### ✅ Flow Explanation

1. User request hits Load Balancer

2. App server checks **local cache** (fastest)

3. If not found → check **global cache (Redis)**

4. If still not found → query **database**

5. Result is cached and returned

  

---

  

## 🌍 System Design: CDN + Backend Cache

  

```mermaid

flowchart TD

    User --> CDN

    CDN -->|Cache Hit| User

    CDN -->|Miss| App

    App --> Cache

    Cache -->|Miss| DB

    DB --> Cache

    Cache --> App

    App --> CDN

    CDN --> User

```

  

### ✅ Key Idea

- CDN handles **static data** (images, JS, CSS)

- Backend cache handles **dynamic data**

  

---

  

## ⚡ Read Flow (Step-by-Step)

  

```mermaid

sequenceDiagram

    participant U as User

    participant A as App

    participant C as Cache

    participant D as DB

  

    U->>A: Request

    A->>C: Read

    alt Cache Hit

        C-->>A: Data

    else Cache Miss

        A->>D: Fetch

        D-->>A: Data

        A->>C: Update Cache

    end

    A-->>U: Response

```

  

---

  

## ✍️ Write Strategies (System View)

  

### 1. Write Through

  

```mermaid

flowchart LR

    App --> Cache --> DB

```

  

### 2. Write Around

  

```mermaid

flowchart LR

    App --> DB

    DB --> Cache

```

  

### 3. Write Back

  

```mermaid

flowchart LR

    App --> Cache

    Cache -->|Async Batch| DB

```

  

---

  

# 🔄 Cache Invalidation (Very Important)

  

Cache invalidation ensures data is fresh and consistent.

  

## ❗ Why It Matters

- Cache is NOT source of truth

- Stale data = incorrect results

  

---

  

## 🧩 Invalidation Methods

  

### 1. TTL (Time To Live)

  

- Each cache entry has expiry time

- After expiry → treated as invalid

  

✅ Simple and widely used  

❌ Can serve stale data until expiry

  

```mermaid

flowchart LR

    Data --> Cache

    Cache -->|Expires after TTL| Removed

```

  

---

  

### 2. Lazy Invalidation

  

- Expired data is removed only when accessed

  

✅ Efficient (no periodic cleanup)  

❌ Wastes space temporarily

  

Flow:

1. Request comes

2. Check cache

3. If expired → delete and fetch fresh data

  

---

  

### 3. Eager Invalidation (Active)

  

- Cache updated/removed immediately when DB changes

  

```mermaid

flowchart LR

    Update --> DB

    DB --> InvalidateCache

    InvalidateCache --> Cache

```

  

✅ Strong consistency  

❌ Expensive at scale

  

---

  

### 4. Write Through (Implicit Invalidation)

  

- Cache updated along with DB

  

✅ Always consistent  

❌ Slower writes

  

---

  

### 5. Cache Aside (Read-Through Pattern)

  

- App controls cache

  

Flow:

1. Read → check cache

2. Miss → fetch DB

3. Update cache

  

✅ Flexible  

❌ Manual invalidation needed

  

---

  

### 6. Event-Based Invalidation

  

- Use events (Kafka, queues)

- When DB updates → publish event → invalidate cache

  

```mermaid

flowchart LR
    DBUpdate --> EventQueue
    EventQueue --> CacheInvalidator
    CacheInvalidator --> Cache

```

  

✅ Scalable and real-time  

❌ Complex setup

  

---

  

## ⚖️ Invalidation vs Eviction

  

| Aspect        | Invalidation              | Eviction              |
|--------------|---------------------------|-----------------------|
| Purpose      | Remove stale data         | Free space            |
| Trigger      | Data change / expiry      | Cache full            |
| Example      | TTL, events               | LRU, LFU              |

  

---

  

## ⚠️ Common Pitfalls

  

- Misconfigured TTL → stale or excessive DB load

- Cache stampede (many requests miss simultaneously)

- Over-caching dynamic data

  

---

  

## ✅ Best Practices

  

- Use multi-layer caching (CDN + Redis + Local)

- Prefer TTL + event-based invalidation

- Monitor cache hit ratio

- Handle cache misses gracefully

  

---

  

## 🎯 Final Takeaway

  

- Caching improves performance drastically

- Invalidation is the hardest problem

- Choose strategy based on consistency vs performance trade-off

  

---

  

