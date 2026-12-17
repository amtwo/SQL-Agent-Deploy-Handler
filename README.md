# Invoke-AgentHandler

Human-readable source control for SQL Server Agent jobs.

You write each job as a small folder of plain files — a JSON metadata file and one
file per job step. Invoke-AgentHandler bundles those into a single, ready-to-deploy T-SQL
script that reconciles the job on an instance. Drop the generated `.sql` into your
deploy artifacts as a post-deploy script.

The point is reviewable diffs. A job step is just a `.sql` file you can read, lint,
and review in a pull request — not a blob of `sp_add_jobstep` calls or a job that
only exists in `msdb` on some server.

## How it works

```
job-source/<your job>/   ──►   Invoke-AgentHandler.ps1   ──►   job-tsql/<Job Name>.sql
   (you edit these)              (the generator)               (generated, deployable)
```

1. You author job folders under `job-source/`.
2. The generator reads every folder and writes one `.sql` per job into `job-tsql/`.
3. You commit both. A commit hook (below) keeps `job-tsql/` in sync automatically.
4. Your deploy pipeline runs the generated `.sql` against the target instance.

The generated script is **idempotent**: it calls a set of `Agent_Upsert_*` helper
procedures that create each object if it's missing and update it in place otherwise.
These procedures ship with the [dba-database](https://github.com/amtwo/dba-database)
project and must be installed on the target instance once — see
[Helper procedures](#helper-procedures). Re-running a generated script reconciles the
live job back to its source files, so it's safe to run on every deploy. The whole batch
runs inside a transaction and rolls back if any step fails.

> Because the script reconciles rather than recreates, editing a job's source and
> re-deploying updates the live job in place — no need to drop it first. The job name
> is the key, so renaming a job in `job.json` creates a new job rather than renaming
> the existing one.

## Repo layout

```
Invoke-AgentHandler.ps1                The generator. This is the whole tool.
Build-AgentJobs.ps1                    Optional build-time wrapper for database projects (see below).
job-source/                            Your hand-authored job definitions (one folder per job).
  example-1/                           Example job — copy this as a starting point.
    job.json                           Job metadata + schedule(s).
    01_Purge scratchdb.sql             A T-SQL job step.
    02_Cleanup temporary temp files.ps1  A PowerShell job step (deploys as CmdExec).
job-tsql/                              Generated output. Committed, but never edited by hand.
brainstorm.md                          Original design notes (historical).
```

The `Agent_Upsert_*` helper procedures the generated scripts depend on are **not** part
of this repo — they ship with the [dba-database](https://github.com/amtwo/dba-database)
project. See [Helper procedures](#helper-procedures).

## Authoring a job

Create a folder under `job-source/`. The folder name is just a label for humans —
the real job name comes from `job.json`.

### `job.json` (required)

```json
{
    "name": "DBA - scratchdb purge old objects",
    "category": "DBA Maintenance",
    "description": "This job runs weekly to purge expired temp objects from scratchdb",
    "enabled": true,
    "owner": "sa",
    "schedules": [
        {
            "name": "Weekly Sunday 4am",
            "frequency": "weekly",
            "daysOfWeek": [ "sunday" ],
            "time": "04:00"
        }
    ]
}
```

| Field         | Required | Default  | Notes                                                        |
|---------------|----------|----------|--------------------------------------------------------------|
| `name`        | yes      | —        | The SQL Agent job name. Must be unique on the instance.      |
| `category`    | yes      | —        | Job category. Created automatically if it doesn't exist.     |
| `description` | no       | `""`     | Free text.                                                   |
| `enabled`     | no       | `true`   | Whether the job is enabled when created.                     |
| `owner`       | no       | `sa`     | Job owner login.                                             |
| `schedules`   | no       | none     | Array of schedule objects (see below). Supports 1:N.         |

### Schedules

Each entry in `schedules` describes one recurring schedule. A job can have zero,
one, or many.

> **Schedules are additive by design.** Unlike steps, schedules are *only* added and
> updated — never pruned. A schedule removed from `job.json` is **left in place** on the
> instance, and the `schedules` array is entirely optional. This is deliberate:
>
> - **Schedule the job by hand instead.** Omit `schedules` from `job.json` and let a DBA
>   create the schedule directly on each server. The job definition still deploys from
>   source; only the schedule is managed out-of-band.
> - **Different schedules per environment.** Run the same job nightly in production but
>   weekly in staging, say, without the deploy clobbering the per-environment schedule.
> - **Scheduling is genuinely complicated** (blackout windows, staggered start times,
>   maintenance windows) and is often better owned by whoever runs each instance.
>
> The trade-off: because nothing is pruned, schedules can drift — if you rename or retune
> a schedule in source, the old one is **not** removed and you may end up with both. Edit
> or delete the stale schedule on the instance by hand when that happens. (Steps, by
> contrast, are fully reconciled — see [Limitations](#limitations).)

```json
{
    "name": "Weekly Sunday 4am",
    "frequency": "weekly",
    "daysOfWeek": [ "sunday" ],
    "everyN": 1,
    "time": "04:00"
}
```

| Field        | Applies to        | Notes                                                              |
|--------------|-------------------|--------------------------------------------------------------------|
| `name`       | all               | Schedule name. Defaults to `<job name> schedule`.                  |
| `enabled`    | all               | Whether the schedule is enabled. **Optional, defaults to `true`.** Set `false` to create the schedule disabled. |
| `frequency`  | all               | `daily`, `weekly`, or `monthly`.                                   |
| `time`       | all               | `HH:MM` or `HH:MM:SS`, 24-hour. Defaults to midnight.              |
| `everyN`     | daily, weekly, monthly | The "every N" multiplier. **Optional, defaults to `1`.** `weekly` + `everyN: 2` = every 2 weeks. |
| `daysOfWeek` | weekly (required) | Array: `sunday`…`saturday`. Multiple days allowed.                 |
| `dayOfMonth` | monthly (required)| Day of the month, `1`–`31`.                                        |

Weekly is the common case, and `everyN` defaults to `1`, so a plain weekly job needs
only `frequency`, `daysOfWeek`, and `time`.

### Job steps: `nn_<label>.sql` / `.ps1`

Each step is its own file. The numeric prefix sets the **step order**. The step name
comes from the `StepName` directive (below); if that's absent, it falls back to the
filename with the prefix stripped:

```
01_Purge scratchdb.sql      ──►  Step 1, TSQL subsystem
02_Notify owner.ps1         ──►  Step 2, CmdExec subsystem, calling pwsh.exe
```

`.sql` → TSQL subsystem, `.ps1` → CmdExec subsystem (see
[How PowerShell steps deploy](#how-powershell-steps-deploy)). Anything else is ignored.

The body of the file is the step command, verbatim — write normal T-SQL (or
PowerShell). The example:

```sql
--> StepName: Purge old objects from scratchdb
--> Database: scratchdb
--> RetryAttempts: 2
--> RetryInterval: 5
EXEC scratchdb.dbo.Purge_OldObjects @Debug = 0;
```

### Step directives

Directive lines **configure the job step** and are stripped out of the command before
it's embedded in the script. They must be on their own line; put them at the top of the
file by convention.

The directive marker depends on the step language, so a directive always reads as a
comment in that language:

- **`.sql` steps** use `-->` &nbsp;(e.g. `--> RetryAttempts: 2`)
- **`.ps1` steps** use `##>` &nbsp;(e.g. `##> RetryAttempts: 2`)

A `.ps1` line that starts with a plain `#` (an ordinary PowerShell comment) is **not** a
directive — only the `##>` marker is. The two markers are otherwise identical in
behavior; the tables below use the `-->` form except for the directives that only apply to
one language.

Value directives:

| Directive            | Default      | Meaning                                                    |
|----------------------|--------------|------------------------------------------------------------|
| `--> StepName: <name>` | filename (sans `nn_`) | The job step name.                              |
| `--> Database: <db>` | `master`     | Database the step runs in (TSQL steps only).               |
| `##> PSEngine: powershell\|pwsh` | `pwsh` | Which PowerShell to call (`.ps1` steps only).    |
| `--> Runas: <proxy>` | (none)       | Run the step as this Agent proxy account.                  |
| `--> SuccessAction: next\|success\|failure` | `next` | What to do when the step succeeds.    |
| `--> FailAction: next\|success\|failure`    | `failure` | What to do when the step fails.       |
| `--> RetryAttempts: <N>` | `0`      | Retry count on failure.                                    |
| `--> RetryInterval: <N>` | `0`      | Minutes between retries.                                    |

Flag directives — presence turns the option on:

| Directive                                | Effect                                          |
|------------------------------------------|-------------------------------------------------|
| `--> LogToTable`                         | Log step output to `sysjobstepslogs`.           |
| `--> AppendOutputToExistingEntryInTable` | Append to the table log instead of overwriting. |
| `--> IncludeStepOutputInHistory`         | Include step output in job history.             |

> On the **last** step, `SuccessAction: next` collapses to "quit reporting success"
> (there's no next step to go to), and `FailAction: next` collapses to "quit
> reporting failure."

A PowerShell step uses the `##>` marker for the same directives, plus `PSEngine`:

```powershell
##> StepName: Cleanup temporary temp files
##> PSEngine: pwsh
##> RetryAttempts: 2
##> RetryInterval: 1

## An ordinary PowerShell comment -- left untouched in the command body.
Get-ChildItem -Path 'C:\temp\temp' -File -Recurse |
    Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-365) } |
    Remove-Item -Force
```

### How PowerShell steps deploy

A `.ps1` step becomes a **CmdExec** job step, not a step in Agent's PowerShell subsystem.
That subsystem is pinned to the legacy SQLPS host — old engine, no say in the matter. Going
through CmdExec lets each step name the engine it wants:

| `PSEngine` | Runs                              | Notes                        |
|------------|-----------------------------------|------------------------------|
| `pwsh`     | `pwsh.exe` (PowerShell 7+)        | **The default.** Must be installed on the instance and on `PATH` for the Agent service account. |
| `powershell` | `powershell.exe` (Windows PowerShell 5.1) | Always present on Windows. Use for scripts that need the older engine. |

The directive is case-insensitive and a trailing `.exe` is tolerated, so `pwsh`,
`PWSH`, and `pwsh.exe` are all the same thing. Anything else is an error. On a `.sql` step
the directive is ignored with a warning.

The generated step command is the step body base64-encoded and handed over as
`-EncodedCommand`:

```
pwsh.exe -NoLogo -NoProfile -NonInteractive -EncodedCommand <base64 of the body>
```

Encoding rather than inlining the body is deliberate, and it isn't paranoia:

- Step bodies are multi-line and routinely contain both `'` and `"`. Neither survives a
  round trip through a Windows command line intact.
- **Agent does token substitution on CmdExec commands.** A bare `$(...)` subexpression —
  entirely ordinary PowerShell — reads as an unescaped Agent token and fails the step
  before your code ever runs.

Base64 has neither problem. The cost is a command that's unreadable in `msdb` and in a
diff, so the generated `.sql` repeats the original body as `--` comment lines directly
above each step:

```sql
-- Step 2 : Cleanup temporary temp files  (CmdExec -> pwsh.exe)
-- Source body, passed to pwsh.exe as -EncodedCommand:
--     ## Delete the temporary files that are only temporary.
--     Get-ChildItem -Path 'C:\temp\temp' -File -Recurse | ...
EXEC [dba].dbo.Agent_Upsert_JobStep
    ...
    @subsystem = N'CmdExec',
    @command = N'pwsh.exe -NoLogo -NoProfile -NonInteractive -EncodedCommand IwAjACAA...',
```

Two things to know about the switch to CmdExec:

- **Success is the process exit code.** CmdExec treats exit code 0 as success. PowerShell
  exits non-zero on an unhandled terminating error but **not** on a non-terminating one, so
  a step that writes errors and keeps going still reports success. If a failure needs to
  fail the job, `throw` it or `exit 1` explicitly.
- **Long scripts can outgrow the command line.** Agent starts the step's process itself,
  not through `cmd.exe`, so its 8,191-character limit doesn't apply. The limit that does
  is Windows' 32,766 characters per process command line, and base64 inflates the body by
  roughly 2.7x, so that's a script of about 12,000 characters. The generator warns past
  32,766, where the step would fail to start; when you hit it, put the script in a file on
  the instance and call that instead.

### `notifications.json` (optional)

Drop this in the job folder to set email notifications:

```json
{
    "email": {
        "on": "failure",
        "operator": "DBA Team"
    }
}
```

`on` is `never`, `success`, `failure`, or `always`. `operator` must be an existing
SQL Agent operator name.

## Helper procedures

The idempotency lives in a small set of stored procedures that ship with the
[dba-database](https://github.com/amtwo/dba-database) project:

| Procedure                    | Wraps                                      | Behavior              |
|------------------------------|--------------------------------------------|-----------------------|
| `Agent_Upsert_JobCategory`   | `sp_add_category`                          | create-if-missing     |
| `Agent_Upsert_Job`           | `sp_add_job` / `sp_update_job`             | upsert by job name    |
| `Agent_Upsert_JobStep`       | `sp_add_jobstep` / `sp_update_jobstep`     | upsert by step id     |
| `Agent_Upsert_JobSchedule`   | `sp_add_jobschedule` / `sp_update_jobschedule` | upsert by name    |
| `Agent_Upsert_JobServer`     | `sp_add_jobserver`                         | create-if-missing     |
| `Agent_Prune_JobSteps`       | `sp_delete_jobstep`                        | delete steps beyond the count in source |

Each does an existence check, then dispatches to the correct native create or update
procedure.

**These procedures are a prerequisite.** Install the
[dba-database](https://github.com/amtwo/dba-database) on the target instance — it
creates a `dba` utility database containing these procs (alongside the rest of the
toolkit) — by following the install instructions in that project. If you already run
dba-database, you likely have them already; just make sure you're on a version that
includes the `Agent_Upsert_*` procs.

The generated scripts call these as `[dba].dbo.Agent_Upsert_*`. If your dba-database
install lives under a different database name, pass it to the generator with
`-HelperDatabase` (see below) so the generated calls point at the right place.

## Generating the scripts

Run the generator from the repo root:

```powershell
# Build every job in job-source/ into job-tsql/
.\Invoke-AgentHandler.ps1

# Build a single job folder
.\Invoke-AgentHandler.ps1 -JobName scratch-db-purge

# Custom source/output locations
.\Invoke-AgentHandler.ps1 -SourcePath .\job-source -OutputPath .\out

# Helper procs live somewhere other than [dba]
.\Invoke-AgentHandler.ps1 -HelperDatabase dbo_utils
```

`-HelperDatabase` defaults to `dba` and rarely needs to be set — it just controls the
database name the generated `Agent_Upsert_*` calls are qualified with.

Requires Windows PowerShell 5.1+ or PowerShell 7+. No modules or SQL connection
needed — it only reads files and writes files.

## Permissions on the target instance

The generator needs no database access. The account that *runs* the generated
`.sql` against the target instance does, though. The minimum it needs is the ability
to manage Agent jobs (via `SQLAgentOperatorRole` in `msdb`), `SELECT` on `dbo.sysjobs`
so the helper procs' existence checks can run, and `EXECUTE` on the helper procs in the
utility database:

```sql
USE [msdb];
CREATE USER [YourUser] FOR LOGIN [YourUser] WITH DEFAULT_SCHEMA=[dbo];
ALTER ROLE [SQLAgentOperatorRole] ADD MEMBER [YourUser];
GRANT SELECT ON dbo.sysjobs TO [YourUser];

-- ...and in the database that holds the Agent_Upsert_* procedures ([dba] by convention):
USE [dba];
CREATE USER [YourUser] FOR LOGIN [YourUser] WITH DEFAULT_SCHEMA=[dbo];
GRANT EXECUTE ON SCHEMA::dbo TO [YourUser];
```

> The helper procs call the native `msdb.dbo.sp_*` Agent procedures internally, so the
> `SQLAgentOperatorRole` membership is still what authorizes the actual job changes.

## Using it inside your own database project

Invoke-AgentHandler is designed to be dropped into an existing database repo. The simplest
layout is to vendor the generator and the `job-source/` convention into your repo (e.g.
under a `sql-agent/` subfolder) and point the generator at it:

```powershell
.\sql-agent\Invoke-AgentHandler.ps1 `
    -SourcePath .\sql-agent\job-source `
    -OutputPath .\deploy\post-deploy\agent-jobs
```

Make sure the [dba-database](https://github.com/amtwo/dba-database) (which provides the
`Agent_Upsert_*` procs) is installed on the target instance before the generated job
scripts run — see [Helper procedures](#helper-procedures). Then include everything in
`deploy\post-deploy\agent-jobs\*.sql` in your post-deploy step. The generated scripts are
idempotent, so re-running them on each deploy reconciles the jobs back to source.

### Generating at build time (SSDT / SDK-style `.sqlproj`)

Instead of committing `job-tsql/` and keeping it fresh with a commit hook, a database
project can regenerate it on every build. `Build-AgentJobs.ps1` runs the generator, then
writes a manifest (`_include.sql` by default) with one sqlcmd `:r` line per generated
script. Vendor it next to `Invoke-AgentHandler.ps1`.

1. Run it from a target that fires before the build:

   ```xml
   <Target Name="GenerateAgentJobScripts" BeforeTargets="BeforeBuild">
     <Exec Command="pwsh -NoProfile -File &quot;$(MSBuildProjectDirectory)/sql-agent/Build-AgentJobs.ps1&quot; -SourcePath &quot;$(MSBuildProjectDirectory)/sql-agent/job-source&quot; -OutputPath &quot;$(MSBuildProjectDirectory)/sql-agent/job-tsql&quot;" />
   </Target>
   ```

2. Include the manifest from the post-deploy script, once:

   ```sql
   :r .\sql-agent\job-tsql\_include.sql
   ```

Adding or removing a job then needs no post-deploy edit. The wrapper throws if any job
folder fails to generate, before the manifest is rewritten, so a broken job fails the
build instead of silently dropping out of the deploy. Generation happens on the build
agent, so there's no per-clone hook to set up, and `job-tsql/` can be git-ignored.

## Setting up the commit hook

The goal: nobody has to remember to regenerate `job-tsql/`. When someone edits a job
under `job-source/`, the pre-commit hook regenerates the output and stages it so the
`.sql` is always committed alongside its source.

### Option A: native Git hook

Create `.git/hooks/pre-commit` (no extension, must be executable):

```sh
#!/bin/sh
# Regenerate SQL Agent job scripts when job-source changes, and stage the output.

if git diff --cached --name-only | grep -q '^job-source/'; then
    echo "job-source changed — regenerating job-tsql/ ..."
    pwsh -NoProfile -File ./Invoke-AgentHandler.ps1 \
        || powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./Invoke-AgentHandler.ps1 \
        || { echo "Invoke-AgentHandler failed; aborting commit."; exit 1; }
    git add job-tsql/
fi
```

Make it executable:

```sh
chmod +x .git/hooks/pre-commit
```

> `.git/hooks/` isn't version-controlled, so each clone needs this set up once. The
> `pwsh ... || powershell.exe ...` fallback runs on both PowerShell 7 (cross-platform)
> and Windows PowerShell.

### Option B: pre-commit framework (shareable, recommended for teams)

If your repo already uses [pre-commit](https://pre-commit.com/), add a local hook so
the configuration travels with the repo. In `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: invoke-agent-handler
        name: Generate SQL Agent job scripts
        entry: pwsh -NoProfile -File ./Invoke-AgentHandler.ps1
        language: system
        files: ^job-source/
        pass_filenames: false
```

Then each engineer runs `pre-commit install` once. When files under `job-source/`
are staged, the hook regenerates `job-tsql/`. (You may still want a `git add
job-tsql/` afterward, or run the generator and review the diff before committing —
pre-commit will fail the commit if the hook modifies tracked files, prompting you to
stage them.)

### Verifying in CI

Belt-and-suspenders: have CI regenerate and fail if the committed output is stale, so
a missing local hook can't sneak by.

```sh
pwsh -NoProfile -File ./Invoke-AgentHandler.ps1
git diff --exit-code job-tsql/ \
    || { echo "job-tsql/ is out of date — run Invoke-AgentHandler.ps1 and commit the result."; exit 1; }
```

## Limitations

- No support for replication-agent job types.
- No MSX/multiserver (master/target) job support — jobs target `(LOCAL)`.
- PowerShell steps deploy as CmdExec, so the base64 command line is capped at 32,766
  characters (roughly a 12,000-character script) and step success is the process exit code
  rather than PowerShell's error stream. See
  [How PowerShell steps deploy](#how-powershell-steps-deploy).
- `PSEngine: pwsh` assumes `pwsh.exe` is installed and on `PATH` for the Agent service
  account. The generator can't check that; the step fails at runtime if it isn't.
- Reconciliation is keyed on the job name: renaming a job in `job.json` creates a new
  job rather than renaming the existing one.
- Steps removed from source *are* pruned from the live job (the script deletes any step
  beyond the count defined in source).
- Schedules are **additive by design** — a schedule removed from source is left in place,
  not pruned. This is an intentional choice so jobs can be deployed from source while
  schedules are managed per-environment or by hand. See [Schedules](#schedules).
- Requires the `Agent_Upsert_*` helper procedures from
  [dba-database](https://github.com/amtwo/dba-database) to be installed on the target
  instance.
