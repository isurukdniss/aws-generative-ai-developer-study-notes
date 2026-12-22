# Amazon API Gateway Notes

> 🖼️ **Prefer pictures?** The [API Gateway visual guide](../visual-guides/api-gateway.md) has diagrams of everything in these notes.

Study notes on **Amazon API Gateway** for the AIP-C01 exam, written from the [API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) (checked December 2026). In GenAI architectures, API Gateway is the front door: it authenticates callers, validates and throttles requests, streams model output and fronts Lambda, Step Functions and other AWS services.

> **Recent changes:** REST APIs now support **response streaming** (Nov 2025), **private integrations with ALBs** (Nov 2025), use as an **AgentCore Gateway target** (Dec 2025) and **JWT authorizers** (Nov 2026). **API Portal** (Nov 2026) discovers and documents APIs across an organization.

---

## Contents
1. [API types: REST, HTTP and WebSocket](#1-api-types-rest-http-and-websocket)
2. [Limits to remember](#2-limits-to-remember)
3. [Endpoint types and custom domains](#3-endpoint-types-and-custom-domains)
4. [Integrations](#4-integrations)
5. [Response streaming](#5-response-streaming)
6. [Access control](#6-access-control)
7. [Request validation and data transformation](#7-request-validation-and-data-transformation)
8. [Throttling, usage plans and API keys](#8-throttling-usage-plans-and-api-keys)
9. [Caching](#9-caching)
10. [Stages, deployments and canary releases](#10-stages-deployments-and-canary-releases)
11. [Private APIs and private integrations](#11-private-apis-and-private-integrations)
12. [WebSocket APIs](#12-websocket-apis)
13. [Security extras](#13-security-extras)
14. [Monitoring](#14-monitoring)
15. [API Gateway in GenAI architectures](#15-api-gateway-in-genai-architectures)
16. [Exam cues and traps](#16-exam-cues-and-traps)

---

## 1. API types: REST, HTTP and WebSocket

| Feature | **REST API** | **HTTP API** |
|---|---|---|
| Positioning | Full feature set | Minimal features, **lower price**, lower latency |
| Endpoint types | Edge-optimized, Regional, **Private** | Regional only |
| Auth | IAM, **resource policies**, Cognito, Lambda authorizers, JWT (new) | IAM, Lambda authorizers, JWT (incl. Cognito) |
| API keys, usage plans, per-client throttling | **Yes** | No |
| Request validation, body transformation (VTL) | **Yes** | No (parameter mapping only) |
| Caching | **Yes** | No |
| AWS WAF | **Yes** | No |
| Canary releases, custom gateway responses, test invoke | **Yes** | No |
| X-Ray tracing, execution logs, access logs to Firehose | **Yes** | No (access logs to CloudWatch only) |
| Mock integrations | **Yes** | No |
| **Response streaming** | **Yes** | No |
| Private integrations | NLB, ALB | NLB, ALB, **Cloud Map** |
| Automatic deployments | No | **Yes** |
| Mutual TLS, custom domains, CORS | Yes | Yes |

- **Rule:** pick **REST** when you need API keys, per-client throttling, request validation, WAF, caching, private endpoints or streaming. Otherwise **HTTP** is cheaper and simpler.
- **WebSocket API:** persistent two-way connections for real-time chat and push notifications. See [section 12](#12-websocket-apis).

---

## 2. Limits to remember

| Item | REST | HTTP | WebSocket |
|---|---|---|---|
| Integration timeout | 50 ms – **29 s** (Regional and private can be raised, at the cost of throttle quota; edge-optimized can't) | **30 s** max, fixed | 29 s |
| Payload | **10 MB** | 10 MB | 128 KB message, **32 KB frames** |
| Connection | — | — | **2 h** max duration, **10 min** idle |
| Account throttle (per Region, all API types) | **10,000 RPS**, burst **5,000** (2,500 / 1,250 in some newer Regions) | | 500 new connections/s |
| Stages per API | 10 | 10 | 10 |
| Resources / routes per API | 300 | 300 | 300 |
| Authorizers per API | 10 | 10 | 10 |
| Cache TTL | Default 300 s, max 3,600 s; 1 MB cached response | — | — |
| Mapping template size | 300 KB | — | 300 KB |
| API keys per account per Region | 10,000 | — | — |
| Usage plans per account per Region | 300 | — | — |
| Lambda authorizer response timeout | — | 10 s | 8 KB result |
| Streamed response | Up to **15 min**; idle timeout 5 min (Regional/private), 30 s (edge) | — | — |

---

## 3. Endpoint types and custom domains

- **Edge-optimized** (REST default): requests go through the nearest **CloudFront** POP. For geographically spread clients. ACM certificates for edge-optimized custom domains must be in **us-east-1**.
- **Regional:** clients in the same Region, or put **your own CloudFront distribution** in front for more control. Certificate in the API's Region.
- **Private:** reachable only from a VPC through an **interface VPC endpoint** (`execute-api`). See [section 11](#11-private-apis-and-private-integrations).
- **Custom domain names:** ACM certificate (or imported), base path mappings or multi-level API mappings, and **routing rules** (route by header and/or path). You can **disable the default `execute-api` endpoint** so clients must use the custom domain.
- **Dual-stack** (IPv4 + IPv6) endpoints and **TLS 1.3** on Regional endpoints; enhanced **security policies** for REST.
- **Multi-Region:** Route 53 health checks for **DNS failover** between Regional APIs.

---

## 4. Integrations

| Type | What it does |
|---|---|
| **`AWS_PROXY`** (Lambda proxy) | Passes the whole request to Lambda; Lambda returns `statusCode`, `headers`, `body`. Simplest and most common |
| **`AWS`** (non-proxy) | Calls any AWS service action (e.g. **EventBridge `PutEvents`**, **Step Functions `StartExecution`**, SQS, DynamoDB, Kinesis, S3) with **mapping templates**. No Lambda needed |
| **`HTTP_PROXY`** / **`HTTP`** | Forward to an HTTP endpoint, with or without transformation |
| **`MOCK`** | API Gateway returns a response itself (testing, CORS preflight) |
| **Private** | Reach NLB, ALB (or Cloud Map for HTTP APIs) inside a VPC through a **VPC link** |

- **Async Lambda from REST:** set the integration request header **`X-Amz-Invocation-Type: Event`**. API Gateway returns immediately and Lambda processes in the background (useful for long jobs that exceed 29 s).
- **Errors:** API Gateway relays Lambda errors to the client; it doesn't retry. Map them with integration responses or **gateway responses** (customize 4XX/5XX returned by API Gateway itself).
- **Cross-account** Lambda integrations and Lambda authorizers are supported (resource-based policy on the function).
- **Proxy resource** `{proxy+}` with method `ANY` sends all paths to one integration.

---

## 5. Response streaming

- Set the integration's **response transfer mode** to **`STREAM`** (default `BUFFERED`). Works for **REST APIs only**, all endpoint types, with `HTTP_PROXY` or `AWS_PROXY` integrations.
- For Lambda, API Gateway calls **`InvokeWithResponseStream`** using a different URI ending in **`/response-streaming-invocations`**. The function writes a metadata JSON, a delimiter, then the raw payload.
- **Why:** lower **time to first byte** for chatbots, **server-sent events**, responses **over 10 MB**, and running **past the 29 s timeout** (up to 15 min) without a quota increase.
- **Not available with streaming:** endpoint caching, content encoding, VTL response transformation.
- Idle timeout: 5 min Regional/private, 30 s edge-optimized.

---

## 6. Access control

| Method | Use for |
|---|---|
| **IAM (SigV4 / SigV4a)** | AWS principals: internal services, other accounts, roles |
| **Resource policies** (REST) | Allow or deny by AWS account, IP range, VPC or **VPC endpoint** (`aws:SourceVpce`); required for private APIs |
| **Cognito user pool authorizer** (REST) | App users signed in with Cognito; scopes per method |
| **JWT authorizer** | Validate OIDC/OAuth 2.0 tokens (Cognito, Okta, Entra ID…) without code: issuers, audiences, scopes, claims. HTTP APIs, and REST APIs since Nov 2026 |
| **Lambda authorizer** | Custom logic. **TOKEN** (bearer token in a header) or **REQUEST** (headers, query strings, stage variables, context). Returns an **IAM policy**; results can be cached (default 300 s, max 1 h). Can call **Amazon Verified Permissions** for fine-grained rules |
| **Mutual TLS** | Clients present certificates from your truststore (S3) |

- **API keys are not an authorization mechanism.** Use them only to identify clients for usage plans; pair them with IAM, Cognito, JWT or Lambda authorizers.

---

## 7. Request validation and data transformation

- **Request validators** (REST): check required parameters (query string, headers, path) and/or validate the **body against a JSON Schema model**. Invalid requests get **HTTP 400** before reaching the backend, which saves compute and cost.
- **Mapping templates** (VTL, REST non-proxy): reshape the request or response body, for example to call an AWS service directly or to translate between a client format and a model's format.
- **Parameter mapping:** rename or add headers, query strings and paths (REST and HTTP).
- **Binary media types** for images and files; **content encoding** (gzip) with a minimum compression size.
- **CORS:** enable per resource (REST) or per API (HTTP). Lambda proxy integrations must return CORS headers themselves.

---

## 8. Throttling, usage plans and API keys

- **Token bucket** algorithm: steady-state **rate** plus **burst**. Exceeding limits returns **HTTP 429 Too Many Requests**. Limits are targets, applied best-effort.
- **Four levels**, narrowest wins:
  1. AWS Regional limits (fixed).
  2. **Per-account**, per Region: 10,000 RPS / 5,000 burst (raisable).
  3. **Per-API, per-stage** and per-method limits.
  4. **Per-client** limits through **usage plans**.
- **Usage plans** (REST): attach API keys to stages and methods with a **throttle** (rate, burst) and a **quota** (requests per day, week or month). Used to sell API tiers or give each tenant or partner its own limits.
- API keys come from the `x-api-key` header (or a Lambda authorizer via `usageIdentifierKey`).

---

## 9. Caching

- REST only, per stage. Cache size from **0.5 GB** up; billed per hour.
- **TTL** default **300 s**, max **3,600 s**, 0 disables. Cached responses up to 1 MB. Optional encryption.
- Per-method overrides; cache keys can include headers and query strings. Clients can send `Cache-Control: max-age=0` to invalidate (if allowed by IAM).
- Watch **`CacheHitCount`** / **`CacheMissCount`**.
- Not compatible with response streaming. For GenAI, caching only helps **identical** requests; use semantic caching for similar prompts.

---

## 10. Stages, deployments and canary releases

- A **deployment** is a snapshot of the API; a **stage** (`dev`, `prod`) points to a deployment with its own settings (logging, throttling, caching, variables). HTTP APIs can **auto-deploy**.
- **Stage variables:** per-stage key-value pairs, for example to point stages at different Lambda aliases (`function:myfn:${stageVariables.alias}`). Changing them needs a stage update, so they're **not** the tool for runtime model switching (use AppConfig).
- **Canary release** (REST): send a percentage of a stage's traffic to a new deployment, compare metrics, then **promote** or disable. Alternatively shift traffic on the **Lambda alias** with CodeDeploy.

---

## 11. Private APIs and private integrations

- **Private API** (inbound private): only reachable from VPCs through an **interface VPC endpoint for `execute-api`** (PrivateLink), or from on-premises via Direct Connect/VPN to that endpoint.
  - A **resource policy is required**, typically allowing specific `aws:SourceVpce` or `aws:SourceVpc` values. Add a **VPC endpoint policy** for a tighter perimeter.
  - With **private DNS** on, call the API by its normal URL; custom domain names for private APIs are supported.
- **Private integration** (outbound private): the API reaches backends in a VPC (NLB, ALB; Cloud Map for HTTP APIs) through a **VPC link**. The API itself can still be public.

---

## 12. WebSocket APIs

- Routes: **`$connect`** (authorize here, store the connection ID), **`$disconnect`** (clean up), **`$default`** (fallback), plus custom routes chosen by a **route selection expression** such as `$request.body.action`.
- Backends push messages to clients by calling the **`@connections`** management API (`POST` to a connection ID). Store connection IDs in **DynamoDB**.
- Limits: **2-hour** maximum connection, **10-minute idle** timeout, 128 KB messages in 32 KB frames, 500 new connections per second.
- Auth: IAM or a **Lambda authorizer on `$connect`**.
- Use when the server must push updates (agent progress, notifications). For one-way token streaming of a chat answer, **REST response streaming** is simpler.

---

## 13. Security extras

- **AWS WAF** (REST): SQL injection and XSS rules, IP sets, geo-blocking, **rate-based rules**, bot control. Use it for public chatbots.
- **Mutual TLS** for client authentication; **backend client certificates** so backends can verify API Gateway.
- **Shield** for DDoS protection (Standard is automatic; edge-optimized APIs benefit from CloudFront).
- **CloudTrail** records API Gateway management calls.

---

## 14. Monitoring

- **CloudWatch metrics:** `Count`, `4XXError`, `5XXError`, **`Latency`** (total time in API Gateway) vs **`IntegrationLatency`** (backend time), `CacheHitCount`, `CacheMissCount`. WebSocket adds connection and message counts.
  - High `Latency` but normal `IntegrationLatency` → overhead in API Gateway (authorizers, transformations). High `IntegrationLatency` → slow backend or model.
- **Logs:** **execution logs** (REST: errors, traces, authorizer results; levels ERROR or INFO) and **access logs** (who called what, customizable with `$context` variables; to CloudWatch, or Firehose for REST). Needs an account-level CloudWatch role.
- **X-Ray** tracing (REST) to follow a request through API Gateway, Lambda and Bedrock calls.

---

## 15. API Gateway in GenAI architectures

| Pattern | How API Gateway is used |
|---|---|
| **Chatbot front door** | REST API + **WAF** + **Cognito/JWT** auth + request validation → Lambda → Bedrock |
| **Streaming chat** | REST API **`STREAM`** mode + Lambda (`/response-streaming-invocations`) calling **`ConverseStream`**, emitting SSE frames from `contentBlockDelta` events. Log time to first content in access logs |
| **Per-tenant or partner limits** | **Usage plans + API keys** for throttles and quotas; token budgets in your Lambda with `CountTokens` |
| **Cheap input checks before the model** | **Request validators** with JSON Schema enforce required fields and size limits before any compute or token spend |
| **No-Lambda integrations** | Direct `AWS` integrations to **EventBridge `PutEvents`**, Step Functions or SQS for async GenAI jobs |
| **Long jobs** | Return quickly and process asynchronously: `X-Amz-Invocation-Type: Event`, Step Functions, or Bedrock `StartAsyncInvoke`; or stream past 29 s |
| **Model switching** | API Gateway → Lambda adapter + **AppConfig** (not stage variables, which need redeploys) |
| **Agents and tools** | A REST API can be an **AgentCore Gateway target**, turning existing APIs into MCP tools |
| **Real-time agent updates** | **WebSocket API** with `@connections` and connection IDs in DynamoDB |
| **Internal-only GenAI APIs** | **Private API** + interface VPC endpoint + resource policy |
| **Safe releases** | Canary stages, or Lambda alias traffic shifting with CodeDeploy |
| **Feedback collection** | API Gateway → Lambda → DynamoDB |

---

## 16. Exam cues and traps

- **"API keys, per-client throttling, request validation, WAF, caching or private endpoint"** → **REST API**. **"Simple, cheapest, JWT"** → HTTP API.
- **"Reject malformed payloads before compute"** → request validator with a JSON Schema model (REST).
- **"Different limits per customer or partner"** → usage plans + API keys (REST).
- **API keys used as security** → wrong; use IAM, Cognito, JWT or Lambda authorizers.
- **"Requests take longer than 29 s"** → response streaming, async invocation, a timeout increase (Regional/private REST), or ALB/ECS. HTTP APIs are capped at 30 s.
- **"Stream the model's answer without WebSockets"** → REST `STREAM` transfer mode with a Lambda proxy integration.
- **"429 Too Many Requests"** → throttling (account, stage, method or usage plan) or Lambda concurrency.
- **"Only reachable from our VPC"** → private API + `execute-api` interface endpoint + resource policy. **"Backend is in a private VPC"** → private integration with a VPC link.
- **Edge-optimized custom domain certificate** → ACM in **us-east-1**.
- **"Switch models without redeploying"** → AppConfig, not stage variables.
- **"Measure backend vs gateway latency"** → `IntegrationLatency` vs `Latency`.
- **"Push progress updates to the browser"** → WebSocket API with `@connections`.
