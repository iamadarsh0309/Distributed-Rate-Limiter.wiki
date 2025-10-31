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