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
## 3.3 Communication Protocol: gRPC

We will use gRPC for efficient, contract-first communication between the Client and the Service.

**Service Definition:** `RateLimitService`

| Method | Request | Response | Description |
| :--- | :--- | :--- | :--- |
| `Check` | `RateLimitRequest` | `RateLimitResponse` | Determines if a client's request should be allowed or denied. |

#### **Protobuf Schema (Draft)**

```protobuf
// go-rate-limiter/proto/rate_limiter.proto
syntax = "proto3";

package ratelimit;

// Request sent by the API Gateway to the Rate Limiter Service
message RateLimitRequest {
  string client_id = 1;     // e.g., "user_456" or "ip_192.168.1.1"
  string domain = 2;        // The endpoint/action being limited (e.g., "api.post_comment")
  int32 limit = 3;          // The maximum number of hits (e.g., 100)
  int64 window_seconds = 4; // The duration of the window in seconds (e.g., 60 for 1 minute)
}

// Response sent back to the API Gateway
message RateLimitResponse {
  bool allowed = 1;         // True if the request is allowed, false otherwise
  int32 remaining_hits = 2; // How many more requests are allowed in the current window
  int64 reset_in_seconds = 3; // Time until the current limit window resets (for client headers)
}