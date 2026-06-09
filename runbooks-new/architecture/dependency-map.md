# Dependency Map

## Purpose

Shows which services depend on which components.

Use this document to understand:

* What a service needs to run
* What may be affected when a dependency fails

---

## Parent Set

Services:

* Parent API
* Registration API
* Webhook API
* Notification Services

Depends On:

```text
Database
Dragonfly Cache
External Secrets
Gateway
```

If a dependency fails:

| Dependency | Impact                                        |
| ---------- | --------------------------------------------- |
| Database   | Registration, webhook, notifications may fail |
| Dragonfly  | Slow responses, cache errors                  |
| Gateway    | Users cannot access APIs                      |

---

## Authentication

Depends On:

```text
Database
Dragonfly Cache
External Secrets
Gateway
```

Impact:

```text
Users may not be able to log in.
```

---

## Microservices

Services:

* Onboarding
* SMS Campaign
* Report Scheduler
* Data Import
* Email Summary

Depends On:

```text
Database
Dragonfly Cache
External Secrets
Gateway
```

Impact:

```text
Affected microservice may stop working.
```

---

## Queue Consumers

Depends On:

```text
Database
Dragonfly
LavinMQ
```

Impact:

```text
Background jobs stop processing.

Examples:
- Emails not sent
- SMS not sent
- Reports not generated
```

---

## SuperAdmin

Depends On:

```text
Database
Dragonfly
Gateway
```

Impact:

```text
Admin operations may fail.
```

---

## Agentcis V2

Depends On:

```text
MongoDB
LavinMQ
Gateway
```

Impact:

```text
V2 services may stop processing events.
```

---

## Shared Dependencies

| Dependency       | Used By                                          |
| ---------------- | ------------------------------------------------ |
| Database         | Most services                                    |
| Dragonfly        | Parent, Authentication, Microservices, Consumers |
| LavinMQ          | Queue Consumers, Agentcis V2                     |
| Gateway          | All public services                              |
| NFS Storage      | Services using shared storage                    |
| Argo CD          | Deployments                                      |
| Kubernetes       | Entire platform                                  |

---

## Troubleshooting Order

```text
Gateway
    ↓
Application
    ↓
Dragonfly
    ↓
LavinMQ
    ↓
Database
    ↓
Storage
    ↓
Kubernetes
```

Always check the closest layer first before moving deeper.

---

**Last Updated:** 2026-06-09
