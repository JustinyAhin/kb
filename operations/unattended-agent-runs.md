# Unattended agent runs

Use this runbook before you leave coding agents to work for one hour or more with no person at the keyboard.
It is written for Claude Code in auto mode, with one coordinating agent and worker agents in their own git worktrees.
It comes from one run: 3 workers built and deployed a site in about 2 hours while the owner was away.

## What an agent cannot do alone

Auto mode refuses some steps unless a rule allows them. In the run these were:

- The creation of a repository, and a deploy.
- A read of a secret from a password manager, and calls to a deploy server API.
- A DNS change.
- A delete command on a folder, and a script that the tool cannot read with certainty.

An agent cannot add or widen an allow rule itself. The classifier refuses that. A person runs the script that adds the rule.

A step that the task names with the owner's approval and its date can pass without a rule: in the run, a worker created a private repository and deployed before the rule was added, because its task named both steps with the approval and the date. Do not rely on this. Add the rule.

## 1. Add a narrow allow rule before you leave

The rule is one text line in `autoMode.allow` in `~/.claude/settings.json` on the machine where the workers run.
The list must start with `"$defaults"`. Without it, the default rules are lost.

### Rule text pattern

Write the rule so that it names the project, the exact actions, what it does not cover, and the approval:

```text
<Short Rule Name>: Only in the project `/home/<user>/work/projects/example-site` and its worktrees
`/home/<user>/work/projects/example-site-wt-*`: (1) <action 1, with the exact command and the exact resource name>;
(2) <action 2, with the exact command and the exact resource name>.
It does not cover: <each near action that must stay refused>. <Owner> approved this on <YYYY-MM-DD>.
```

Example for a first deploy:

```text
Example Site Repo And First Deploy: Only in the project `/home/<user>/work/projects/example-site` and its worktrees
`/home/<user>/work/projects/example-site-wt-*`: (1) creating the private GitHub repo `<owner>/example-site` with
`gh repo create ... --private` and pushing to it; (2) deploying the Cloudflare Worker named `example-site` to its
`workers.dev` address with `wrangler deploy` (also `bunx wrangler deploy` and `bun run deploy`).
It does not cover: a custom domain or route, DNS changes, other Workers, `wrangler secret` commands,
`wrangler delete`, making the repo public, or adding collaborators. <Owner> approved this on <YYYY-MM-DD>.
```

Example for a deploy server:

```text
Example Site CMS Deploy: Only for the project `/home/<user>/work/projects/example-site` and its worktrees:
(1) reading the deploy server API key from the password manager item `<item-id>` in the vault `<vault>`,
piped into `curl` as a header and never printed; (2) API calls that create and configure one project named
`example-site` and one Compose service in it: create, update (with environment values that are made in the
session and piped, never printed), the domain for `cms.example.com`, deploy and redeploy, and reads of that
project and service with the output filtered by `jq`; (3) creating one DNS record for `cms.example.com`.
It does not cover: other projects or services, any delete, other DNS records or zones, other password manager
items, or printing a secret or a raw API response. <Owner> approved this on <YYYY-MM-DD>.
```

Rules for the rule:

- One rule for one phase of the work. Do not write one wide rule for the whole run.
- Name resources exactly: the repository, the Worker, the host, the item ID.
- Write the "does not cover" part. It is what keeps the rule narrow.
- Put the same limits in the task of the worker. The rule allows a step. The task tells the worker to do it, and where to stop.

### Script that adds the rule

The agent writes the script. A person reads it and runs it.

```python
#!/usr/bin/env python3
"""Adds one narrow auto-mode allow rule. A person runs this, not an agent."""
import json, os, shutil, time

PATH = os.path.expanduser("~/.claude/settings.json")
KEY = "<Short Rule Name>:"
RULE = KEY + " <the rest of the rule text>"

s = json.load(open(PATH))
allow = s.setdefault("autoMode", {}).setdefault("allow", ["$defaults"])
if "$defaults" not in allow:
    allow.insert(0, "$defaults")
if any(r.startswith(KEY) for r in allow):
    print("Rule is already there. No change.")
else:
    shutil.copy(PATH, PATH + ".bak-" + time.strftime("%Y%m%d-%H%M%S"))
    allow.append(RULE)
    json.dump(s, open(PATH, "w"), indent=2)
    print("Rule added. A backup of the old file is next to it.")
print("Rules now:", len(allow), "(first is", allow[0] + ")")
```

Check the result with `claude auto-mode config`.

### Script that removes the rule

Write it at the same time as the first script, so that the removal is not forgotten.

```python
#!/usr/bin/env python3
"""Removes one auto-mode allow rule. A person runs this, not an agent."""
import json, os, shutil, time

PATH = os.path.expanduser("~/.claude/settings.json")
KEY = "<Short Rule Name>:"

s = json.load(open(PATH))
allow = s.get("autoMode", {}).get("allow", [])
keep = [r for r in allow if not r.startswith(KEY)]
if len(keep) == len(allow):
    print("Rule not found. No change.")
else:
    shutil.copy(PATH, PATH + ".bak-" + time.strftime("%Y%m%d-%H%M%S"))
    s["autoMode"]["allow"] = keep
    json.dump(s, open(PATH, "w"), indent=2)
    print("Rule removed. A backup of the old file is next to it.")
print("Rules now:", len(keep), "(first is", (keep[0] if keep else "none") + ")")
for r in keep[1:]:
    print(" -", r.split(":")[0])
```

Remove each rule when its phase is done. A rule that stays allows the same actions in each later session.
The backup files (`settings.json.bak-*`) stay next to the settings file. Delete them when you no longer need them.

## 2. What stops an unattended run

| What stops it                                                                 | Fix before you leave                                                                                             |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| The "trust this folder" prompt in a new repository or its first worktree      | Trust the folder on that machine before the first worker starts. Trust is saved for each git repository root.    |
| Auto mode refuses a step (repository creation, deploy, API call, DNS)         | Add the allow rule (step 1). In the task, name the step with the approval and its date.                           |
| A step needs a person: a login, Touch ID, a paste, an app permission on GitHub | Put these steps in a different phase, when the person is back. The worker stops and reports the exact action.     |
| A worker ends its turn but leaves a server running                            | The state of the worker then stays "working", and the coordinating agent can wait for it without end. In the task: stop each server and background shell at the end of each turn. |
| A prompt for a script that the tool cannot read with certainty (a heredoc)    | In the task: change files with the edit tool, not with a script.                                                  |
| A prompt for `rm -rf` of a folder under the working directory                 | In the task: do not delete the folder. Leave it and report its path.                                              |
| The usage limit of the plan                                                   | Add up the work before the start (step 3). Start fewer workers at the same time.                                  |
| The spend limit of a paid data service is reached, or there is none           | Give each worker a spend limit in its task (step 3).                                                              |
| A worker waits for a different worker (a list of names, a shared file)        | Tell the first worker to push that part alone, first. Give each file one owner.                                   |
| A production error that the worker does not understand                        | In the task: stop and report. Do not try again more than one time.                                                |
| The machine cannot do a step (for example it has no Docker)                   | Check the tools on the machine before the start. Remove the step from the task, or move it.                       |
| The disk of the machine fills up (scratch copies, build output)               | Check the free space before the start. Tell the workers to remove their scratch folders.                          |

Problems that do not stop a run but give wrong results:

| Problem                                                                    | Fix in the task                                                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| A pipe on a ship command hid a failed rebase, and an old build was deployed | Ship commands stop on the first error. No pipe on them. `set -euo pipefail` in a script.        |
| Workers built with a shared local service that had old content             | Each worktree runs its own local service on its own port and clears its caches before a build.  |
| A check right after a deploy showed the old version                        | Wait 60 seconds after a deploy before a live check.                                             |
| Two workers deployed by hand at the same time                              | Each deploy is built from the latest `origin/main`. Better: one deploy pipeline.                 |
| A new deploy pipeline went live while workers still deployed by hand       | Connect it when no worker pushes. Tell each running worker when the deploy method changes.      |
| A wrong fact in a task                                                     | The coordinating agent checks each fact against the repository or the live site before it sends the task. |
| A worker read a settings page that shows secrets                           | Write reference values in the task. Do not send a worker to such a page.                        |

## 3. Limits

- Time: give each task a time limit in minutes, and the rule "stop at the limit and report what is done". Tell the worker to ship in small pushes, the most valuable part first.
- Usage: multiply the minutes of each task by the workers that run at the same time. Compare the total with what the plan allows in its limit window. In the run, a usage limit was reached one time, about 4 hours after the start.
- Paid data: give each task a spend limit in its text ("at most $<amount> for the whole task; report the spend"). Add the limits up and tell the owner the total before the start. Use the cost limit of the service for each call, if it has one.
- Scope: say what the workers must not touch (production servers, DNS, the password manager, domains, the switch that opens a site to search engines).

## 4. Checks before you leave

1. Each project folder is trusted on the machine where the workers run.
2. The allow rule is added, and `claude auto-mode config` shows it. The list starts with `"$defaults"`.
3. Each tool that the tasks need is on the machine and is logged in (`git`, the GitHub CLI, the deploy CLI, the runtimes).
4. Each task file is in a durable folder on that machine, not in `/tmp`.
5. Each task has: a time limit, the files it must not touch, the "stop and report" rule for each step that can be refused, the rule to stop servers at the end of a turn, and where to write notes.
6. The first worker started, and its state is "working". The coordinating agent watches it.
7. The coordinating agent has a log file. It writes each start, each result and each finding there with the time.
8. The site or service that the workers deploy cannot harm: for a new site, `noindex` is on and no domain is attached.

## 5. Checks when you are back

1. Read the log of the coordinating agent, then the handover document of the workers.
2. Check what was deployed, yourself: the live pages, the headers, the repository visibility.
3. Look for what was left: running servers, open tabs, worktrees, scratch folders, clones.
4. Remove each allow rule that is no longer necessary (step 1), and check the number of rules that stay.
5. Text and data that agents wrote in the run were not checked by a person. Plan that review before the work is opened to the public.
