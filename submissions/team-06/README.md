# OS Workbench

OS Workbench is a concurrent job processing platform with a live dashboard. It accepts more work than it can
run at once, keeps the extra jobs in a bounded queue, and runs them on real worker threads. The dashboard shows
every step from real engine events: which jobs wait, which worker runs each job, and how each job ends.

It was built for CCIP504, Operating Systems and System Programming. All 25 published tests (T01-T25) pass.

## Architecture

```mermaid
flowchart TB
    UI["Browser dashboard<br/>Live, Tests, Results"]
    WEB["Flask server<br/>HTTP API and live event stream"]
    TC["Test Center<br/>T01-T25 and E26"]

    subgraph ENGINE["Engine"]
        Q["Bounded queue<br/>waiting jobs only"]
        S["Scheduler<br/>FCFS or priority"]
        W["Worker threads<br/>one job each, sleep when idle"]
        R["Shared data<br/>counter, result file, resources A and B"]
        E["Event bus<br/>numbered record of every step"]
    end

    CH["Child process<br/>helper.py"]

    UI -->|jobs and settings| WEB
    WEB -->|live events| UI
    WEB --> TC
    WEB -->|submit| Q
    TC -->|test jobs| Q
    Q --> S
    S --> W
    W -->|locks| R
    W <-->|JSON over pipes| CH
    Q --> E
    W --> E
    E --> WEB
```

The engine does not depend on the web part. The dashboard only sends requests and displays the events it receives.

## How it works

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Queued: accepted
    [*] --> Rejected: invalid, too big or queue full
    Queued --> Running: a worker is free
    Running --> Completed: result saved
    Running --> Failed: error saved
    Completed --> [*]
    Failed --> [*]
```

1. **Submit.** The engine checks each job. A valid job gets a unique ID and enters the queue. A bad job, an impossible request or a full queue is rejected with a reason.
2. **Schedule.** The scheduler picks the next job by first come, first served, or by priority. A lower number runs first, and equal priorities keep their arrival order.
3. **Run.** A free worker thread takes the job. Idle workers sleep in `Condition.wait()` and wake up when work arrives, so there is no polling loop.
4. **Finish.** The job ends as Completed or Failed. A failed job releases its resources, and the other jobs continue.
5. **Stop.** A graceful stop refuses new jobs, finishes the accepted ones, joins the workers and closes the files.

### Job types

| Job | What it does |
|---|---|
| Timed wait | Waits for a chosen time |
| CPU | Adds to a shared counter, with a lock around each addition |
| File | Appends one line to a shared file, or writes, syncs and reads back a file |
| Child process | Sends numbers to a separate process and receives the sum, or an exit code if it fails |

## The dashboard

| Page | What it shows |
|---|---|
| **Live** | A job map from the waiting line to the workers, a timeline for each worker, resource usage and the event log. Jobs, scheduling policy, worker count and queue size are controlled here |
| **Tests** | All published tests with their input, expected result, observed result and trace. Tests run one by one or all together, and export as CSV or JSON |
| **Results** | Measured results from the test runs, including the benchmark comparison |

## Operating system ideas in the project

- **Race condition:** without a lock, two threads lose counter updates (T19). With the lock, the result is always correct.
- **Deadlock:** two jobs that lock A and B in opposite orders block each other (T20). Normal jobs always lock in one order: `A -> B -> result_file -> counter -> engine lock -> event bus lock`.
- **Budgets:** a job that needs more units or memory than are free waits at the head of the queue. Later jobs do not overtake it.
- **Process communication:** the parent and child process exchange JSON over stdin and stdout pipes.

## Benchmark

Twelve jobs of 250 ms each, first come, first served. Each value is the median of three runs (T17).

| Workers | Elapsed (s) | Throughput (jobs/s) | Mean queue wait (ms) |
|---|---|---|---|
| 1 | 3.044 | 3.94 | 1392 |
| 2 | 1.523 | 7.88 | 634 |
| 4 | 0.762 | 15.76 | 254 |

Four workers are about four times faster here because the waits overlap.

## Known limits

- More workers speed up waiting and file jobs, not CPU jobs: those share one lock, and Python runs one thread of bytecode at a time.
- Unit and memory budgets are logical limits. They do not allocate memory.
- Queued jobs and the event log are kept in memory, so restarting the server clears them. Test results stay on disk.

## Project structure

| Path | Content |
|---|---|
| `workbench/engine/` | Queue, scheduler, workers, locks, budgets and the child process helper |
| `workbench/testcenter/` | T01-T25, E26, and the isolated faulty code for T19 and T20 |
| `workbench/web/` | HTTP API, live events and the dashboard |
| `tests/` | Automated checks for the engine and the web API |
| `evidence/` | Exported test results (CSV and JSON) and their trace files |

**Built with:** Python 3.15, Flask, psutil, plain JavaScript, GSAP and Chart.js. After installation it works offline.

## Run

| Action | Command |
|---|---|
| Install | `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` |
| Start | `.venv/bin/python wb.py start`, then open http://127.0.0.1:5050 |
| Test | `.venv/bin/python wb.py test` (while the server runs) |
| Reset | `.venv/bin/python wb.py reset` |
| Stop | `.venv/bin/python wb.py stop` |
