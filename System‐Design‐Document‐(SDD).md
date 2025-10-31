# 📄 System Design Document (SDD): Distributed Rate Limiter

## 1. Introduction and Goals

This document outlines the architecture, components, and implementation plan for a **Distributed Real-Time Rate Limiter Service** designed to protect API endpoints from abuse and control traffic consumption.

### 1.1 Core Requirements
* **Low Latency:** Rate limiting decisions must be made in real-time (target < 5ms).
* **Distribution:** Must function correctly and consistently across multiple instances of the Rate Limiter service.
* **Accuracy:** Must use an algorithm that provides high accuracy, preventing short, extreme bursts of traffic.
* **Language & Tech:** Go (Golang) for the service, gRPC for communication, and Redis for state management.

***

## 2. High-Level Architecture

The system follows a classic microservice pattern, separating the business logic (the application) from the throttling logic.

### 2.1 Architecture Diagram



* **API Client (Gateway/Application):** The calling service that intercepts incoming requests and invokes the Rate Limiter Service via gRPC before passing the request to its actual handler.
* **Rate Limiter Service (Go):** The stateless microservice that handles the limit check logic and communicates with Redis. Multiple instances will run for high availability.
* **Redis Cluster (Data Store):** Used as the central, consistent source of truth for all counters and timestamps. Ensures a single limit across all distributed service instances.

***

## 3. Component Deep Dive: Rate Limiter Service

### 3.1 Rate Limiting Algorithm: Sliding Window Log (SWL)

We choose **Sliding Window Log** for its superior accuracy compared to Fixed Window or Sliding Window Counter methods.

| Feature | Detail |
| :--- | :--- |
| **Data Structure** | **Redis Sorted Set (`ZSET`)** |
| **ZSET Member** | Unique Request Identifier (or the timestamp itself) |
| **ZSET Score** | **Unix Timestamp** of the request (e.g., in milliseconds) |

### 3.2 Atomic Check and Update Logic (Pseudocode/LUA Script)

To guarantee consistency in a distributed environment, the read (**Count**) and write (**Add/Clean**) operations must be atomic. This will be implemented using a **Redis LUA script**.

```lua
-- LUA Script Logic (executed atomically on Redis)
local key = KEYS[1]
local limit = ARGV[1]
local window_duration_ms = ARGV[2]
local current_time_ms = ARGV[3]

-- 1. Remove entries older than the window duration
local cutoff_time = current_time_ms - window_duration_ms
redis.call('ZREMRANGEBYSCORE', key, 0, cutoff_time)

-- 2. Get the current count
local current_count = redis.call('ZCARD', key)

-- 3. Check limit
if current_count < limit then
    -- 4. Allowed: Add the new timestamp and set TTL
    redis.call('ZADD', key, current_time_ms, current_time_ms)
    redis.call('EXPIRE', key, window_duration_ms / 1000 + 1) -- Set TTL for cleanup
    return {1, limit - current_count - 1} -- Allowed, Remaining Hits
else
    -- 5. Denied
    return {0, 0} -- Denied, 0 Remaining Hits
end
<html>
<body>
<!--StartFragment--><html><head></head><body><h2 style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">3.3 Communication Protocol: gRPC</h2><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">We will use gRPC for efficient, contract-first communication between the Client and the Service.</p><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Service Definition:</b> <code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">RateLimitService</code></p>
Method | Request | Response | Description
-- | -- | -- | --
Check | RateLimitRequest | RateLimitResponse | Determines if a client's request should be allowed or denied.

</body></html><!--EndFragment-->
</body>
</html>
