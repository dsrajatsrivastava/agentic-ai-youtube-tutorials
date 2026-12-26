# Layer 6 - Cache

## A. Introduction

A cache reduces repeated work and latency. It must be identity/tenant-aware and must not cache state-changing results.

## B. Enterprise Architecture Perspective

Enterprise caching requires TTL, bounded capacity, invalidation, consistency, metrics and distributed isolation. Customer data is never stored globally without authorization context.

## C. Actual Repository Implementation

`src/cache/ttl_cache.py` provides an in-memory ordered TTL cache with tenant keys, hit/miss counters and invalidation.

`CustomerCareAgent` caches product detail results under tenant `public` and product ID. It does not cache orders, approvals, tickets or sessions.

## D. Code-Level Understanding

`get()` checks expiry and increments hits/misses. `set()` adds the value and evicts oldest entries above capacity. `invalidate()` removes one tenant key or all tenant keys.

## E. Basic vs Enterprise

**Starter Pack:** local thread-safe bounded cache.

**Enterprise:** Redis/distributed cache, cache consistency, encryption, tenant partitioning and metrics.

## F. Practical Demonstration

Request a product twice. The first should be a cache miss and the second a hit. Tenant separation tests use `tenant-a` and `tenant-b`.

## G. Failure and Troubleshooting

Stale data can be returned after expiry or source updates. Use invalidation after policy/data changes. Never expose a cached approval/execution response.

## H. Interview Preparation

- Cache key design.
- TTL versus invalidation.
- Tenant isolation.
- Cache stampede.
- Consistency trade-offs.

## I. YouTube Teaching Instructions

Open `src/cache/ttl_cache.py` and `CustomerCareAgent`. Run `test_cache_router.py`.

## J. PPT Preparation

Slides: purpose, key, TTL, hit/miss, isolation, invalidation, enterprise extension and prohibited cached values.
