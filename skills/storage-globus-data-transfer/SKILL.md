---
title: "Globus Data Transfer on ALCF Systems"
name: alcf-globus-data-transfer
category: storage
systems: [polaris, aurora, crux]
tags: [globus, data-transfer, dtn, eagle, flare, home, hpss, cli, sdk, guest-collection]
description: >
  How to move files in and out of ALCF storage (home, Eagle, Flare, HPSS) with
  Globus — the ALCF DTN endpoint names, the CLI workflow (`globus login` →
  `globus transfer` → `globus task wait`), the Python `globus_sdk` pattern,
  sync-level / encryption / verify-checksum semantics, guest collections on
  Eagle, and the Aurora `/home` proxychains caveat. Load when transferring data
  to/from ALCF filesystems or scripting transfers from an agent.
last_verified: "2026-07"
alcf_docs_url: "https://docs.alcf.anl.gov/data-management/data-transfer/using-globus/"
globus_docs_url: "https://docs.globus.org/cli/"
---

# alcf-globus-data-transfer — Move data to and from ALCF storage with Globus

## Purpose

Use this skill to transfer files between an ALCF filesystem and another
Globus collection. Submit from your local machine; the service moves the
data directly between collections and tracks the task. For remote function
execution, use the [Globus Compute skill](../jobs-globus-compute-multiuser-endpoints/SKILL.md).

## Prerequisites

- An ALCF account for access to an ALCF mapped collection. In the Globus
  web app, use your ALCF credentials to activate the collection. A collaborator
  using an Eagle guest collection instead needs permission on that collection.
- `globus-cli` for shell workflows, or `globus-sdk` v4 and `alcf-tokens` in the
  Python client environment for the SDK example. For a headless client,
  have the user complete login and any consent prompt interactively in the
  environment where the transfer client will use those credentials.

## Key Facts

The [ALCF collection guide](https://docs.alcf.anl.gov/data-management/data-transfer/using-globus/#alcf-globus-collections)
provides these collection IDs. Use collection-relative paths; the prefix
you see on a compute or login node may differ.

| Collection | UUID | Path in the collection |
|---|---|---|
| `alcf#dtn_home` | `9032dd3a-e841-4687-a163-2720da731b5b` | `/<username>` (Polaris, Crux, and Sophia agile-home) |
| `alcf#dtn_eagle` | `05d2c76a-e867-4f67-aa57-76edeb0beda0` | `/eagle/<project>` |
| `alcf#dtn_grand` | `3caddd4a-bb35-4c3d-9101-d9a0ad7f3a30` | `/grand/<project>` |
| `alcf#dtn_flare` | `f39a7a0f-5bfc-46ce-9615-ba9f8592814f` | `/<project>` (Aurora project data) |
| `alcf#dtn_hpss` | `bed0e34e-c7fa-4e8c-b291-8f70e634371e` | Path in your HPSS archive; verify it before submitting |

- **Aurora `/home`:** start Globus Connect Personal on an Aurora login node
  through proxychains; `alcf#dtn_home` is the separate agile-home filesystem.
- **HPSS:** set up `~/.hpss/.ktb_<username>` before using `alcf#dtn_hpss`.
  See the [HPSS guide](https://docs.alcf.anl.gov/data-management/filesystem-and-storage/hpss/#globus)
  for account setup and keytab errors.
- **Eagle guest collections:** a project PI with an active ALCF account can
  create a guest collection. Access managers can grant permissions on an
  existing collection. See [Eagle data sharing](https://docs.alcf.anl.gov/data-management/acdc/eagle-data-sharing/)
  for setup and collaborator access.
- **Sync level** controls which files are copied: `exists` (`0`) copies
  missing files only; `size` (`1`) also copies files of a different size;
  `mtime` (`2`) uses the source modification time; `checksum` (`3`) compares
  content checksums. `mtime` is useful for incremental copies when timestamps
  reliably reflect changes.
- **Checksum verification and encryption** are independent of sync level.
  Verification checks data that was transferred; it does not select files to
  copy. The current CLI enables `--verify-checksum` by default; the SDK
  example requests verification explicitly. `--encrypt-data` requests
  encryption in transit, which a collection can also require by policy.
- **Transfers are asynchronous.** Keep the task ID. A wait timeout does not
  cancel the transfer; inspect the same task before trying again.

## Examples

### CLI — submit a recursive transfer and wait

Replace `myproject` with your Eagle project. Set `GLOBUS_DESTINATION` to the
receiving collection UUID and use a destination path you can write to.
A recursive transfer copies the source directory's contents into the
specified destination directory.

```bash
(
    SRC='05d2c76a-e867-4f67-aa57-76edeb0beda0'  # alcf#dtn_eagle
    DST="${GLOBUS_DESTINATION:?Set GLOBUS_DESTINATION to the receiving collection UUID}"
    globus login || exit $?

    TASK=$(globus transfer \
        "${SRC}:/eagle/myproject/runs/" "${DST}:/incoming/runs/" \
        --recursive --sync-level mtime --preserve-timestamp \
        --label 'Eagle runs' --jmespath 'task_id' --format=UNIX) || exit $?
    printf 'Transfer task ID: %s\n' "$TASK"

    if ! globus task wait "$TASK" --timeout 3600; then
        globus task show "$TASK"
        exit 1
    fi
)
```

For exact CLI syntax for multiple path pairs in one task, see the
[CLI batch input reference](https://docs.globus.org/cli/reference/transfer/#batch-input).

### Python SDK — transfer from Eagle to Flare

Authorize both mapped collections at login with the same aliases used in
the Python client. See the [token skill](../software-alcf-tokens/SKILL.md)
for explicit collection UUIDs and scope suffixes.

```bash
alcf-tokens login --authorize-transfer eagle --authorize-transfer flare
```

Replace `my-eagle-project` and `my-flare-project` with your project directory
names. Use the collection path `/<project>` for Flare.

```python
import globus_sdk
from alcf_tokens.auth import get_transfer_authorizer

client = globus_sdk.TransferClient(
    authorizer=get_transfer_authorizer(["eagle", "flare"]),
)
transfer = globus_sdk.TransferData(
    source_endpoint="05d2c76a-e867-4f67-aa57-76edeb0beda0",
    destination_endpoint="f39a7a0f-5bfc-46ce-9615-ba9f8592814f",
    label="Eagle runs to Flare",
    sync_level="mtime",
    verify_checksum=True,
    preserve_timestamp=True,
)
transfer.add_item(
    source_path="/eagle/my-eagle-project/runs/",
    destination_path="/my-flare-project/runs/",
    recursive=True,
)
transfer.add_filter_rule(method="exclude", type="file", name="*.tmp")

task_id = client.submit_transfer(transfer)["task_id"]
print(f"Submitted transfer {task_id}")
finished = client.task_wait(task_id, timeout=3600, polling_interval=15)
status = client.get_task(task_id)["status"]
if status == "ACTIVE" and not finished:
    raise TimeoutError(f"Wait timed out for {task_id}; the task is still active")
if status != "SUCCEEDED":
    raise RuntimeError(f"Transfer {task_id} has status {status}; inspect the task before retrying")
print(f"Transfer {task_id} succeeded")
```

### Aurora `/home` — Globus Connect Personal

On a fresh **Aurora login node** session, ensure no proxy variables are
exported by your shell startup files. Run setup, visit the URL it prints,
and paste the authorization code back into the terminal. Give the personal
collection a name.

```bash
/soft/tools/proxychains/bin/proxychains4 \
    -f /soft/tools/proxychains/etc/proxychains.conf \
    /soft/tools/globusconnect/globusconnect -setup --no-gui
```

In the same terminal, start the personal collection with the default
home-only access. Find it by name in the Globus web app.

```bash
/soft/tools/proxychains/bin/proxychains4 \
    -f /soft/tools/proxychains/etc/proxychains.conf \
    /soft/tools/globusconnect/globusconnect -start &
```

Use `alcf#dtn_flare` for ordinary Aurora project transfers. If you specifically
need your personal collection to access a Flare project directory, follow
[the Aurora guide's optional `-restrict-paths` instructions](https://docs.alcf.anl.gov/aurora/data-management/moving_data_to_aurora/globus/#home-file-system).

## Common Pitfalls

- **`ConsentRequired`:** run the exact `globus session consent ...` command
  from the CLI error, including any grouped scopes, then retry submission.
  For SDK auth, authorize the requested collections with `alcf-tokens`.
- **Collection not found:** use the ALCF collection list or search with
  `globus endpoint search 'alcf#dtn_eagle'` (substitute the collection name).
  Confirm the UUID before using the result.
- **Guest collection access denied:** ask the PI or access manager to check
  which Globus identity has permission and whether it has read or write access.
- **Wait returned unsuccessfully:** check `globus task show "$TASK"` using
  the printed ID (substitute the ID if `TASK` is out of scope). An active or
  inactive task can still be unresolved; report success only once the task
  status is `SUCCEEDED`.
- **An existing destination file was skipped but differs from the source:**
  select a sync level that detects the difference, such as `checksum` when
  timestamps cannot be trusted. Checksum verification alone does not force a
  skipped file to be copied.

## See Also

- [ALCF Using Globus guide](https://docs.alcf.anl.gov/data-management/data-transfer/using-globus/) — collection IDs and paths
- [ALCF AI Testbed data management](https://docs.alcf.anl.gov/ai-testbed/data-management/data-management-overview/) — Testbed-specific collections
- [Globus CLI reference](https://docs.globus.org/cli/)
- [Globus Python SDK documentation](https://globus-sdk-python.readthedocs.io/)
