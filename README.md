# Mini-MSEC (MSEC-lite)

A lightweight, interview-ready re-implementation inspired by Tencent MSEC architecture.
Goal: build a runnable, modular backend service engine that demonstrates **service registration**, **service discovery**, **load balancing**, and **basic observability**, with clean engineering practices.

> This is **not** a full clone of MSEC. It is a modern, simplified “vNext” suitable for learning and showcasing backend fundamentals.

---

## 1. What problem does it solve?

In large-scale backend systems, services run with **multiple instances** and change over time (deployments, failures, scaling).
Mini-MSEC provides:

* A simple **Service Registry** so services can register & clients can discover them
* A **Client-side Load Balancer** so traffic can be routed across instances
* Basic **Health Check + Metrics** so failures can be detected and debugged
* A minimal **Admin Console API** for visibility & operations

---

## 2. High-level architecture

**Components**

1. `registry` — Service registry (register/deregister/query, heartbeat)
2. `gateway-client` — Client SDK (discovery + load balancing + call)
3. `demo-service` — Example backend service (business endpoint + health/metrics)
4. `admin-console` (optional) — Simple web UI / REST admin endpoints

**Call flow**

1. Service starts → registers `serviceName + instance(ip:port)` to `registry`
2. Service periodically sends heartbeat
3. Client requests `serviceName` → gets instance list from `registry`
4. Client selects an instance using LB policy → calls the service
5. Metrics/health endpoints help with observability and debugging

---

## 3. Tech stack (v1)

* Language: **Java 17** (can downgrade to 11 if needed)
* Build: **Maven**
* Framework: **Spring Boot** (registry + demo service)
* Networking: **HTTP/REST** (v1), then optional upgrade to Netty RPC (v2)
* Storage: in-memory (v1) → optional MySQL/Redis (v2)
* Observability: Micrometer + Actuator (basic)

> Reason: v1 must be fast to build, easy to run, and easy to explain in interviews.

---

## 4. Project milestones

### v0 (Today): Project skeleton

* [ ] Multi-module Maven structure
* [ ] Basic README + run instructions

### v1 (Core runnable version) — **Must-have**

* [ ] Registry: register/deregister/query
* [ ] Heartbeat + TTL eviction
* [ ] Demo service: `GET /hello`
* [ ] Client: discover + round-robin LB + call demo service
* [ ] Health endpoint + basic metrics

### v2 (Backend interview “power-ups”) — **Nice-to-have**

* [ ] Weighted LB / latency-aware LB
* [ ] Retry + timeout + circuit breaker (simple)
* [ ] Persistence: MySQL for registry state (optional)
* [ ] Redis cache for service list (optional)
* [ ] Netty-based RPC (optional)
* [ ] Admin console UI (optional)

---

## 5. Module responsibilities

### 5.1 `registry`

**Core APIs**

* `POST /v1/registry/register`
* `POST /v1/registry/heartbeat`
* `POST /v1/registry/deregister`
* `GET  /v1/registry/services/{serviceName}`

**Core logic**

* Keep `serviceName -> instances` in memory
* Each instance has `lastHeartbeatAt`
* Periodic sweeper evicts instances that timeout (TTL)

### 5.2 `gateway-client`

* Fetch instance list from registry
* Load balancing strategy (v1: round-robin)
* Make HTTP calls to target instance
* (v2) add timeout/retry/circuit breaker

### 5.3 `demo-service`

* `GET /hello` returns a payload with instance id
* `GET /actuator/health` for health
* `GET /actuator/metrics` for metrics

---

## 6. Repo structure (planned)

```
mini-msec/
  README.md
  pom.xml                    # parent pom
  registry/
    pom.xml
    src/main/java/...
  gateway-client/
    pom.xml
    src/main/java/...
  demo-service/
    pom.xml
    src/main/java/...
  docs/
    architecture.md
    api.md
```

---

## 7. How to run (target)

### Start registry

```bash
cd registry
mvn spring-boot:run
```

### Start two service instances

```bash
cd demo-service
mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081 --msec.instanceId=svc-1 --msec.registryUrl=http://localhost:9000"
mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8082 --msec.instanceId=svc-2 --msec.registryUrl=http://localhost:9000"
```

### Call via client

```bash
cd gateway-client
mvn -q exec:java -Dexec.args="--service=demo-service --path=/hello"
```

Expected: responses alternate between `svc-1` and `svc-2` (round-robin).

---

## 8. Interview-ready talking points

* Why service discovery is needed
* TTL eviction and heartbeat design
* Client-side LB vs server-side LB
* Failure handling: retry/timeout/circuit breaker (v2)
* Observability: what metrics matter and how to debug

---

## 9. License

MIT (or your preferred license)
