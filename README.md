# pi-managed-jobs

A slim [pi](https://pi.dev) extension for long-running shell jobs that should keep running while the agent stays responsive.

It provides:

- a `job` tool for agents (`run`, `list`, `status`, `tail`, `stop`, `retry`, `forget`)
- a quiet footer status such as `⏱ jobs 1R/3D · train-model-2605052011-a1b2`
- a small popup opened with `/job expand`
- persistent logs and metadata under `~/.pi/agent/managed-jobs`
- automatic pruning of completed jobs after 7 days by default

## Install

From a local checkout:

```bash
pi install /absolute/path/to/pi-managed-jobs
```

Or try without installing:

```bash
pi -e /absolute/path/to/pi-managed-jobs
```

## Usage

Ask pi to use the `job` tool for long-running commands, or invoke it explicitly from the agent:

```ts
job({ action: "run", command: "python train.py", name: "train-model" })
```

User commands:

```text
/job help
/job list
/job expand                 # popup; j/k scroll, q quit
/job tail <id> [lines]
/job stop <id>
/job retry <id>
/job forget <id|done|all>
```

Job IDs are informative and prefix-friendly:

```text
train-model-2605052011-a1b2
```

You can usually shorten IDs to a unique prefix or substring, e.g. `/job tail train-model`.

## Progress markers

Jobs can print structured markers that the footer/popup will pick up:

```bash
echo "JOB_STAGE fitting"
echo "JOB_PROGRESS epoch 4/20"
echo "JOB_ARTIFACT outputs/model.pt"
```

You can also pass `progressRegex` to the tool when starting a job.

## Environment variables

| Variable | Default | Meaning |
| --- | ---: | --- |
| `PI_JOB_POLL_MS` | `5000` | Poll interval for job status/log updates. |
| `PI_JOB_RETENTION_DAYS` | `7` | Auto-prune completed jobs older than this. Set `0` to disable. |
| `PI_JOB_OVERLAY_ROWS` | `12` | Number of content rows shown in the popup. |
| `PI_JOB_AUTO_FOLLOW_UP` | `1` | Send a follow-up message when a job completes. Set `0` to disable. |

## Notes

- Jobs are global to your pi agent directory, so all pi sessions see the same footer/status.
- Logs live beside job metadata in `~/.pi/agent/managed-jobs/<job-id>/`.
- The popup is intentionally minimal: open with `/job expand`, scroll with `j/k`, close with `q`.
