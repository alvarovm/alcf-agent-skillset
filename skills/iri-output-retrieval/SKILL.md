---
title: "IRI Output Retrieval"
category: iri
systems:
  - all
tags:
  - iri
  - api
  - output
  - filesystem
description: >
  Use when reading or debugging job stdout and stderr through the ALCF IRI
  filesystem API, including asynchronous tasks, partial reads, and tail.
last_verified: "2026-07"
---

## Purpose

Find and read PBS job output through the ALCF IRI filesystem API. For shared
authentication, API versions, storage access, and resource discovery, load
[IRI API fundamentals](../iri-api-fundamentals/SKILL.md).

> **Verification:** v2 request shapes below come from the ALCF guide and have
> not been live-tested as part of this update. Task ID, status, and content
> shapes shown in the example were observed with v1; confirm them against the
> v2 response before relying on them. A documented endpoint is not proof of
> its current availability.

## Prerequisites

- An IRI token and filesystem access, as described in fundamentals.
- The actual stdout and stderr paths for the job.
- The matching **storage** resource UUID for each output path, discovered as
  described in fundamentals. A compute UUID is not a filesystem UUID.

## Key Facts

### Find the output

Submission's `stdout_path` and `stderr_path` specify output locations, but the
exact filenames and directory-versus-file behavior depend on the scheduler
and submission. Inspect job details and, if necessary, list the directory to
find actual output paths. Do not assume a particular PBS filename without
checking. For container or MPI failures, check stderr as well as stdout.

### Read output and poll a task

For v2, `POST /api/v2/filesystem/head/{storage_id}` accepts JSON `path` and
`lines`; `view` accepts `path`, byte `offset`, and byte `size`; `tail` accepts
`path` and `lines`. These are asynchronous operations: poll the returned task
with `GET /api/v2/task/{task_id}`. The guide limits each task's output to
**9.5 Mb** (as written in the guide); confirm the units when sizing reads.
Bound reads and request smaller chunks for large files.

For v1, the guide shows `GET` with query parameters for these reads and
`GET /api/v1/task/{task_id}` for polling. Do not use v1 methods with v2 URLs.
The July 2026 v1 observations placed `head`/`view` text in
`task["result"]["output"]["content"]`; the guide does not establish that v2
uses the same response shape. A missing or unexpected shape is an error to
investigate, not an empty output file.

### Reading the end of a file

The guide documents v2 `tail`, but v1 `tail` returned HTTP 501 in July 2026.
Check the target version's actual response; do not assume the historical v1
result also applies to v2.

If `tail` is unavailable and the file's byte size is known independently,
request a `view` range whose **offset plus size reaches the file's EOF**; for
a last-byte window of width `N`, start at `max(0, file_size - N)`. A range
starting at zero only reaches EOF for sufficiently small files. If the file
size is unknown, `view` alone does not provide a reliable tail: obtain the
size through a verified method or read successive ranges until EOF, observing
task-size limits. Byte offsets can split a multibyte character, and the last
N bytes are not necessarily the last N lines. If byte-range behavior or EOF
cannot be established, use another authorized method to inspect the file.

## Examples

### Read first lines (v2, with explicit task errors)

Replace the path and storage UUID. This example uses the **v1-observed** task
response layout as a provisional assumption: if v2 differs, inspect its
response and adapt the parser rather than treating missing data as empty.

```python
import time
import requests
from alcf_tokens.auth import get_access_token

BASE = "https://api.alcf.anl.gov/api/v2"
HOME = "6115bd2c-957a-4543-abff-5fae52992ff2"
headers = {"Authorization": f"Bearer {get_access_token('iri')}",
           "User-Agent": "alcf-agent/1.0"}


def poll(task_id, timeout=60):
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        response = requests.get(f"{BASE}/task/{task_id}", headers=headers, timeout=10)
        response.raise_for_status()
        task = response.json()
        if not isinstance(task, dict):
            raise ValueError(f"Unexpected task response: {task!r}")
        status = task.get("status")
        if status == "completed":
            return task
        if status in ("failed", "error"):
            raise RuntimeError(f"Task {task_id} failed: {task!r}")
        time.sleep(1)
    raise TimeoutError(f"Timed out waiting for task {task_id}")


def extract_content(task):
    try:
        content = task["result"]["output"]["content"]
    except (KeyError, TypeError) as exc:
        raise ValueError(f"Unexpected task result shape: {task!r}") from exc
    if not isinstance(content, str):
        raise ValueError(f"Expected text content, got {type(content).__name__}")
    return content


response = requests.post(
    f"{BASE}/filesystem/head/{HOME}",
    json={"path": "/home/<username>/logs/<output-file>", "lines": 40},
    headers=headers, timeout=10,
)
response.raise_for_status()
task_id = response.json()["id"]  # v1-observed task-handle shape; verify for v2.
print(extract_content(poll(task_id)))
```

A request can take up to its own timeout beyond the polling deadline. Task
failures and HTTP errors should be reported to the user; a timeout is not
proof that the task failed or was canceled. Do not print access tokens.

### Other reads

Using the same `BASE`, `headers`, `poll`, and `extract_content` above, replace
`head` and its JSON body with one of these v2 requests:

| Operation | JSON body |
|---|---|
| First 200 lines | `{"path": "<path>", "lines": 200}` to `filesystem/head` |
| Last 200 lines | `{"path": "<path>", "lines": 200}` to `filesystem/tail`, if available |
| Byte range | `{"path": "<path>", "offset": 0, "size": 4096}` to `filesystem/view` |

Use the correct storage UUID for each path. The byte range shown begins at
zero; it is **not** a tail of a file longer than 4096 bytes. Result shapes for
other operations should also be checked before parsing.

## Common Pitfalls

- **No output yet:** ensure the actual path is correct; output may be delayed
  or incomplete shortly after job completion.
- **HTTP 501:** the operation is unavailable on the target service/version;
  use the conditional fallback above or another authorized method.
- **Wrong content shape:** inspect the task and version rather than assuming a
  missing result means an empty file.
- **Failed or timed-out task:** report the error; don't silently turn it into
  empty text. Check the task before retrying.
- **Only checking stdout:** examine stderr too, especially for container or
  MPI startup failures.

## See Also

- [IRI API fundamentals](../iri-api-fundamentals/SKILL.md) — auth, versions,
  storage resources, and general task behavior
- [IRI job submission](../iri-job-submission/SKILL.md) — submit and monitor jobs
- [ALCF IRI API guide](https://docs.alcf.anl.gov/services/iri-api/)
