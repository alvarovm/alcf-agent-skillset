---
title: "IRI Job Submission"
category: iri
systems:
  - all
tags:
  - iri
  - api
  - job-submission
  - pbs
  - compute
description: >
  Use when submitting, listing, inspecting, or canceling PBS jobs through the
  ALCF IRI API, including job resources, attributes, and status filters.
last_verified: "2026-07"
---

## Purpose

Submit and monitor PBS jobs through the ALCF-direct IRI REST API. For
credentials, API versions, and resource discovery, first load
[IRI API fundamentals](../iri-api-fundamentals/SKILL.md); for stdout and
stderr, use [IRI output retrieval](../iri-output-retrieval/SKILL.md).

> **Verification:** v2 examples follow the ALCF guide and have not been
> live-tested as part of this update. Previous read-only status/list flows
> were tested on v1; submit, cancel, and update flows were doc/spec-derived,
> not live-tested. Do not retry an uncertain submission blindly: check job
> status first to avoid duplicate jobs.

## Prerequisites

- An IRI token obtained with `alcf-tokens` (see fundamentals).
- An active project allocation and appropriate queue on the target system.
- The target **compute** resource UUID, resolved through resource discovery.

## Key Facts

The guide lists **Aurora, Polaris, and Crux** as supported compute resources.
Its primary examples use v2; for these compute operations, the guide says v1
uses the same paths and methods after substituting `/api/v1` for `/api/v2`.
Requests use a Bearer token and JSON where a body is supplied.

| Action | v2 method and path |
|---|---|
| Submit | `POST /api/v2/compute/job/{resource_id}` |
| List/filter | `POST /api/v2/compute/status/{resource_id}` |
| Inspect | `GET /api/v2/compute/status/{resource_id}/{job_id}` |
| Cancel | `DELETE /api/v2/compute/cancel/{resource_id}/{job_id}` |

Submission is a JSON request, not the separate AmSC/GraphQL workflow. The
following fields appear in the guide's job example:

| Field | Purpose |
|---|---|
| `executable`, `arguments` | Program and argument list |
| `name` | Job name |
| `stdout_path`, `stderr_path` | Output locations; confirm actual resulting paths |
| `environment` | Environment variables |
| `resources.node_count` | Requested node count |
| `resources.cpu_cores_per_process` | CPU cores requested per node (PBS `ncpus`); if omitted, the guide says each node gets all its CPU cores |
| `attributes.duration` | Wall time in seconds |
| `attributes.queue_name`, `attributes.account` | PBS queue and project allocation |
| `attributes.custom_attributes` | Scheduler-specific attributes, including filesystems |

For Aurora, the guide specifies `{"filesystems": "flare"}` as
`custom_attributes`; its Polaris example uses `{"filesystems": "home:eagle"}`.
Choose paths, queue, and resource settings appropriate to the target system.
For system queue limits, consult the current system guide rather than relying
on a hard-coded table.

The earlier v1 spec also listed `directory`, `pre_launch`, `post_launch`,
`process_count`, `processes_per_node`, `gpu_cores_per_process`,
`exclusive_node_use`, `memory`, and `reservation_id`. Check the target
version's OpenAPI schema and system behavior before relying on these fields or
defaults. The same applies to the previously listed v1 job-update endpoint,
which is not covered by the current guide.

## Examples

### Submit a Polaris job (v2)

Replace the placeholders with authorized values. Ensure the output directory
exists and use the queue and filesystem settings appropriate for your system.
This request submits a real job when run.

```python
import requests
from alcf_tokens.auth import get_access_token

BASE = "https://api.alcf.anl.gov/api/v2"
POLARIS = "55c1c993-1124-47f9-b823-514ba3849a9a"
headers = {"Authorization": f"Bearer {get_access_token('iri')}",
           "User-Agent": "alcf-agent/1.0"}
body = {
    "executable": "/bin/bash",
    "arguments": ["-lc", "echo Start; sleep 10; echo End"],
    "name": "my_job",
    "stdout_path": "/home/<username>/logs",
    "stderr_path": "/home/<username>/logs",
    "resources": {"node_count": 1},
    "attributes": {
        "duration": 300,
        "queue_name": "<queue>",
        "account": "<project>",
        "custom_attributes": {"filesystems": "home:eagle"},
    },
}
response = requests.post(f"{BASE}/compute/job/{POLARIS}",
                         json=body, headers=headers, timeout=30)
response.raise_for_status()
print(response.json())  # Save the returned job ID and output locations.
```

A login shell (`-lc`) can be useful when the workload needs the site's module
initialization; test its environment on the target system.

### List and filter jobs

This example reuses `BASE`, `POLARIS`, and `headers` above. The guide supports
`historical`, `limit`, and `offset` query parameters and optional JSON filters:
`states`, `owner`, `jobIds`, `queue`, and `accountingId`. Filters can be
combined. Use `historical=true` to include completed jobs.

```python
response = requests.post(
    f"{BASE}/compute/status/{POLARIS}",
    params={"historical": "true", "limit": 10, "offset": 0},
    json={"states": ["active"], "queue": "<queue>"},
    headers=headers, timeout=30,
)
response.raise_for_status()
print(response.json())
```

The earlier v1 status observations returned a list with job IDs and nested
`status.state` / `status.exit_code`. Confirm the response shape for the
chosen API version before parsing it.

### Inspect one job

Use the job ID returned by submission or listing, and reuse the variables
above.

```python
job_id = "<jobid>"
response = requests.get(f"{BASE}/compute/status/{POLARIS}/{job_id}",
                        params={"historical": "true"}, headers=headers, timeout=30)
response.raise_for_status()
print(response.json())
```

### Cancel one job

This changes remote state; run it only for a job the user has asked to cancel.
Reuse `job_id`, `BASE`, `POLARIS`, and `headers` above.

```python
response = requests.delete(f"{BASE}/compute/cancel/{POLARIS}/{job_id}",
                           headers=headers, timeout=30)
response.raise_for_status()
if response.status_code == 204:
    print("Job canceled")
else:
    print(response.text)
```

The guide documents HTTP `204 No Content` on successful cancellation. Do not
call `.json()` on that empty response.

## Common Pitfalls

- **Wrong wall-time unit:** `attributes.duration` is seconds, not minutes.
- **Wrong resource:** submit with a compute UUID, not a storage UUID.
- **Wrong filesystems or queue:** use values for the target system and project;
  Aurora's guide example uses `flare`, not the Polaris `home:eagle` example.
- **Ambiguous submit timeout:** the job might have been accepted; inspect jobs
  before attempting another submission.
- **Assumed output filename or response shape:** inspect the returned job
  details and the actual output location; v1 observations do not establish
  every v2 response shape.

## See Also

- [IRI API fundamentals](../iri-api-fundamentals/SKILL.md) — authentication,
  versions, resources, and tasks
- [IRI output retrieval](../iri-output-retrieval/SKILL.md) — stdout and stderr
- [ALCF IRI API guide](https://docs.alcf.anl.gov/services/iri-api/)
- [Globus Compute multiuser endpoints](../jobs-globus-compute-multiuser-endpoints/SKILL.md)
  — a separate function-execution service
