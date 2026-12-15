---
title: "IRI API Fundamentals"
category: iri
systems:
  - all
tags:
  - iri
  - api
  - globus
  - authentication
description: >
  Use when authenticating to the ALCF IRI API, selecting API v2 or v1,
  discovering compute and storage resources, or interpreting asynchronous
  filesystem tasks and version-specific limitations.
last_verified: "2026-07"
---

## Purpose

Foundation for ALCF IRI API interactions: authentication, API versions,
resource discovery, filesystem access, and asynchronous tasks. For PBS jobs
or reading job output, load the corresponding skill linked below.

This is the ALCF-direct REST API, not the AmSC (`amsc-client`) API. Their
endpoints, authentication, and request shapes are not interchangeable.

> **Verification:** v2 information below follows the ALCF guide; the v1
> observations are from July 2026. Neither is a claim that every endpoint has
> been live-tested recently. Keep the existing `last_verified` date until the
> complete skill has been checked on a system.

## Prerequisites

- An ALCF account authenticated through Globus.
- Python 3.10+ and `alcf-tokens` for the preferred authentication method;
  Python examples using `requests` also require that package in the chosen
  environment. Use an existing suitable environment; obtain approval before
  creating a new one.
- Filesystem access additionally requires an allocation on at least one of
  Polaris, Sophia, or Crux, according to the guide.

## Key Facts

### API versions

The guide's primary examples use `https://api.alcf.anl.gov/api/v2`; v1 remains
available at `https://api.alcf.anl.gov/api/v1`. For status, compute, task, and
account examples the guide says to substitute the version in the URL. For
filesystem operations this substitution alone is **not** enough:

| Version | Filesystem requests | Task lookup |
|---|---|---|
| v2 | `POST` with a JSON body for all filesystem operations | `GET /api/v2/task/{task_id}` |
| v1 | Operation-specific methods and inputs; e.g. `head` and `view` use `GET` with query parameters | `GET /api/v1/task/{task_id}` |

Use the same version for an operation and its task lookup. See the [v1
OpenAPI spec](https://api.alcf.anl.gov/api/v1/openapi.json), [v2 OpenAPI
spec](https://api.alcf.anl.gov/api/v2/openapi.json), and [Swagger
UI](https://api.alcf.anl.gov/). Verify the relevant schema when using fields
not shown in the guide.

### Authentication

Use `alcf-tokens` in a suitable existing environment; see the
[alcf-tokens skill](../software-alcf-tokens/SKILL.md) for installation,
authentication, refresh, and troubleshooting. For IRI:

```bash
alcf-tokens login iri
alcf-tokens test-token iri
access_token=$(alcf-tokens get-token iri)
```

```python
from alcf_tokens.auth import get_access_token

headers = {"Authorization": f"Bearer {get_access_token('iri')}",
           "User-Agent": "alcf-agent/1.0"}
```

The guide says access tokens last 48 hours and retrieval refreshes expired
tokens; refreshed tokens are authorized for up to seven days before manual
re-authentication is required. Initial login needs interactive authentication.
Protect token caches and do not expose tokens in logs or source files.

The `alcf_facility_api_globus_token.py` helper is **deprecated** in the guide.
Existing users may still use its `authenticate` and `get_access_token`
commands; prefer `alcf-tokens` for new examples. The previous v1 observation
was that both methods used the same IRI scope for compute, filesystem, and
account operations. Status endpoints (`/status/*` and `/facility`) were
observed to be public.

### Resource discovery and paths

Compute operations use a **compute resource UUID**; filesystem operations use
a **storage resource UUID**. Query `GET /api/v2/status/resources` to discover
current resource IDs and availability. IDs below are previous v1 observations,
not a guarantee of current support:

| Resource | Type | UUID |
|---|---|---|
| Polaris | compute | `55c1c993-1124-47f9-b823-514ba3849a9a` |
| Crux | compute | `8b9b42f7-572a-4909-8472-a0453436304c` |
| Aurora | compute | `0325fc07-6fb7-4453-b772-3d5030b2df72` |
| Sophia | compute | `9674c7e1-aecc-4dbb-bf01-c9197e027cd6` |
| Home | storage | `6115bd2c-957a-4543-abff-5fae52992ff2` |
| Eagle | storage | `1c3ad9d4-2e91-42bc-becb-72b1fde1235c` |

The existence of a compute resource in discovery does not imply job submission
is supported on it. Resolve the appropriate storage ID for the requested path:

| Filesystem | Documented paths |
|---|---|
| Home | `/home` |
| Eagle | `/eagle`, `/lus/eagle` |
| Flare | `/flare`, `/lus/flare/projects` |
| Grand | Target Eagle with `/lus/eagle/clone/g2/projects/` |

Actual access is subject to the identity's authorization and the filesystem's
path restrictions. The July 2026 v1 observations also reported a per-identity
allowlist; confirm current restrictions if a path is rejected.

### Asynchronous filesystem tasks

Filesystem operations return a task ID, not file contents. Poll the matching
version's `GET /task/{task_id}` until completion and inspect its result. Bound
the wait, check both HTTP and task failures, and handle unexpected response
shapes. The guide states a **9.5 Mb output limit per task**; confirm the intended
units with the service when sizing reads. See the
[output-retrieval skill](../iri-output-retrieval/SKILL.md) for a polling and
content example.

### Historical v1 filesystem observations (July 2026)

These are observations for v1 at that time, **not v2 implementation
claims**. An endpoint in the guide or OpenAPI spec is not proof of current
live availability. The guide now documents v2 `tail` and `checksum`; check the
service before relying on them.

| v1 operation | Observed outcome |
|---|---|
| `ls`, `head`, `view`, `mkdir`, `rm`, `chmod`, `chown` | Worked |
| `tail`, `stat`, `checksum`, `upload`, `download` | Returned HTTP 501 |
| `cp`, `mv`, `compress`, `extract`, `symlink` | Not verified |

## Examples

### Discover resources (public)

```python
import requests

response = requests.get(
    "https://api.alcf.anl.gov/api/v2/status/resources",
    headers={"User-Agent": "alcf-agent/1.0"},
    timeout=30,
)
response.raise_for_status()
for resource in response.json():
    print(resource["name"], resource["id"])
```

### Submit a directory listing task (v2)

```python
import requests
from alcf_tokens.auth import get_access_token

BASE = "https://api.alcf.anl.gov/api/v2"
EAGLE = "1c3ad9d4-2e91-42bc-becb-72b1fde1235c"
headers = {"Authorization": f"Bearer {get_access_token('iri')}",
           "User-Agent": "alcf-agent/1.0"}
response = requests.post(
    f"{BASE}/filesystem/ls/{EAGLE}",
    json={"path": "/eagle/<project>"}, headers=headers, timeout=30,
)
response.raise_for_status()
print(response.json())  # Task handle; poll /task/{task_id} for results.
```

Replace `<project>` with an authorized project. The guide's v1 `ls` example
uses `GET` and a `path` query parameter instead.

## Common Pitfalls

- **Mixing versions:** v2 filesystem requests are POST/JSON, not the v1 GET,
  PUT, or DELETE forms. Use the matching version's task endpoint.
- **HTTP 403 `error code: 1010`:** a July 2026 observation associated this
  Cloudflare response with default `urllib` User-Agent strings. Try an
  application-specific User-Agent; other 403 responses may have other causes.
- **Wrong UUID or path:** use a storage resource and an authorized path for
  filesystem requests, not a compute UUID.
- **`IdentityMismatchError`:** check which application owns the token cache
  before replacing credentials. The guide lists separate `alcf_tokens` and
  legacy helper caches; follow the token skill's troubleshooting and obtain
  user approval before removing a cache.
- **Uncertain operation support:** distinguish documented request shapes from
  dated v1 observations; verify the target version before relying on an
  endpoint.

## See Also

- [IRI job submission](../iri-job-submission/SKILL.md) — PBS job operations
- [IRI output retrieval](../iri-output-retrieval/SKILL.md) — read job output
- [ALCF IRI API guide](https://docs.alcf.anl.gov/services/iri-api/)
- [alcf-tokens skill](../software-alcf-tokens/SKILL.md)
