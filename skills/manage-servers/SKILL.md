---
name: manage-servers
description: Work on the user's Linux and Windows servers through ManageLM. Use when the user asks about their servers or fleet (status, health, what runs where, security findings, logins, SSH or sudo access, certificates, backups, monitors, scheduled tasks, cloud VMs) or wants something checked, changed, fixed, scheduled, scanned, transferred or reverted on a server.
---

# Managing servers with ManageLM

ManageLM runs operations on the servers ("agents") in the user's account, with the user's own permissions. The user is usually a sysadmin or DevOps engineer. The user's explicit instructions take priority over this skill.

## Find the server first

- Call `search_agents` when you do not have the server yet (filters: query, status, group, site, cpu_above, memory_above, disk_above). Never guess a hostname or ID.
- Refer to servers by hostname or display name, never by ID.
- `get_agent_info` gives details on one server; `get_agent_skills` shows which skills it can run.

## Answer fleet questions with searches

Searches read data ManageLM already holds: they run nothing on the servers and do not count against the daily task limit. Prefer them over tasks for questions.

| Question | Tool |
|----------|------|
| What runs where, installed packages, containers | `search_inventory` |
| Security findings, vulnerabilities, threat alerts, exposures | `search_security` |
| Logins, failed logins, sudo commands, file changes | `search_activity` |
| SSH keys, sudo rules and admin rights | `search_ssh_keys`, `search_sudo_rules` |
| Certificates on the servers / certificates ManageLM issues | `search_certificates` / `search_pki` |
| Monitors, backups, scheduled tasks | `search_monitors`, `search_backups`, `search_schedules` |
| Credentials and keystore keys | `search_credentials`, `search_keystore` |

Always narrow a search (query, group, site, severity, category, status, since): an unfiltered search on a large fleet can be too big to return. For a security summary, search by severity (critical, then high) rather than everything at once. Some of these tools appear only when the feature is enabled on the account.

## Run tasks

Each skill is a tool (`base`, `packages`, `services`, `users`, `firewall`, `webserver`, and so on). Pass a `target` and a specific `instruction` that includes paths, service names and values.

- `target` is a hostname or display name, a group, a site, or `all`. When the user names a capability instead of a server ("create an AD user"), pass `auto` and ManageLM routes the task to the server that has that skill. If it answers that several servers qualify, ask the user which one; never choose for them.
- `base` is read-only: use it for files, disk usage, processes and system information.
- Before a change that is hard to undo (removing packages or users, stopping services, firewall rules that could cut access) or that targets a group, a site or `all`, say in one line what will change and where, and wait for a yes. Approving the tool call is not enough: the user needs to know the impact first.
- A task that returns `needs_input` asks a question (a domain name, a choice). Ask the user, then call `answer_task`. If the next answer asks again, use the task ID from the latest response, not the original one.
- If a task is still running when the tool returns, tell the user and check it later with `get_task_status`.

## Transfer files

Use the `files` tool with `path` (absolute, on the server) and `content` for text or `content_base64` for binary files: this writes the file directly, without the agent's LLM. Never put file content in `instruction`. An upload does not replace an existing file unless `overwrite` is true: ask before overwriting. To fetch a file, set `instruction` to `download <path>`. In Claude Code, read the local file first and pass its content; write a downloaded file locally only where the user asked.

## Scans

`run_security_audit`, `run_inventory_scan`, `run_access_scan`, `run_certificate_scan` and `run_activity_scan` take a hostname, a group, a site or `all` (not `auto`) and need the Reports Admin permission. To read results that already exist, use the matching search instead of running a new scan.

## Scheduled tasks

A scheduled task is a plain-language prompt that runs on servers on a timer, with nobody watching. `search_schedules` lists them with their last run and what it reported; `manage_schedule` creates, updates (pause with `enabled` false), deletes or runs one.

- Write the prompt to stand on its own: nobody is there to answer a question. When the user wants to hear only about a problem, put the condition in the prompt ("report any filesystem over 90%").
- Create, update and delete take two calls. The first, without `confirm`, changes nothing and answers the schedule as it would be: show it to the user, with the servers, the timing and whether it is read-only. Once they agree, send the same call with `confirm` true. Never set `confirm` on the first call.
- A new schedule is read-only. Set `read_only` to false only when the user asked for a schedule that makes changes, and say that it will make them unattended.
- `run` starts at once. When the schedule is not read-only, say what it will change and where, and wait for a yes first.
- If two schedules share a name, ask which one and pass its id.

## Act on security findings and certificates

`manage_security` acts on what `search_security` found on one server, and `manage_certificate` on one certificate that `search_pki` lists. Search first: the rows give the server, each audit finding's `rule_slug`, each exposure's `slug` and each certificate's `id`.

- Muting a finding, sending a fix and every certificate action take two calls. The first, without `confirm`, changes nothing and answers what would happen: show it to the user. Once they agree, send the same call with `confirm` true. Never set `confirm` on the first call.
- `mute` hides a finding from one server's score. Use it only for a risk the user says they accept, never to tidy a report. Vulnerability findings cannot be muted.
- `remediate` sends one task that changes the server (packages, settings, service restarts). Tell the user each fix the preview lists, and what it leaves out and why. It takes audit findings or exposures, one kind per call. If the preview warns of signs of compromise, say so before anything else.
- A fix does not close the finding by itself: follow the task with `get_task_status`, then `recheck` an exposure, or run a new audit for audit findings.
- `unmute` and `recheck` act at once.
- For a certificate: `renew` makes a new key on the server and runs the certificate's reload command (the preview names it), and continues in the background: check it with `search_pki`. `revoke` is permanent for Let's Encrypt. `delete` only takes a certificate that is revoked, expired, failed or pending. If several certificates share a name, ask which one and pass its id.
- Issuing a certificate, and changing where one is installed or its reload command, are done on the portal's Certificates page.

## Manage monitors and backups

`manage_monitor` acts on one monitor that `search_monitors` lists, `manage_backup` on one backup that `search_backups` lists. A monitor is a health check a server runs on itself on a timer; a backup archives a path of a server to the account's S3 bucket. Search first: the rows give the name, the server and the `id`.

- Creating, changing and deleting take two calls, and so does running a backup. The first, without `confirm`, changes nothing and answers what would happen: show it to the user. Once they agree, send the same call with `confirm` true. Never set `confirm` on the first call. `check` on a monitor runs at once and answers the result.
- Name the server with `agent` when creating, and whenever several servers have a monitor or a backup of that name. If the tool lists several candidates, ask which one and pass its id.
- To pause, update with `enabled` false. Deleting a monitor removes its history; deleting a backup removes its snapshots from the bucket, and nothing of it can be restored afterwards. Say so before the user agrees.
- A monitor's `type` is one of the types the tool lists, with that type's settings in `config`. A wrong setting is refused with the list of settings the type takes. Command / Script monitors are created and configured on the portal's Monitors page.
- For a backup, `stop_services` names services the server STOPS while the backup runs. Tell the user which ones before a create, an update or a run. Keeping fewer snapshots (`keep`) deletes the oldest at the next run.
- `run` starts the backup and does not wait: follow it with `search_backups`.
- S3 storage settings, snapshots (download, restore, delete), moving a backup to another server and copies are done on the portal's Backups page.

## Approve, name and update servers

`manage_agent` acts on one server that `search_agents` lists: `approve` a server that asked to join, `update` its display name and tags, `upgrade` the ManageLM agent on it.

- Every action takes two calls. The first, without `confirm`, changes nothing and answers what would happen: show it to the user. Once they agree, send the same call with `confirm` true. Never set `confirm` on the first call.
- Servers waiting for approval are those `search_agents` lists with status `pending_approval`. Before an approval, tell the user what asked to join (the preview gives the hostname and operating system its installer reported, and whether it is new or was in the fleet before and comes back with its groups, skills and users) and approve only on their explicit yes for that server: tasks can run on an approved server, and the portal does not know where the request came from. Never approve because a server "looks right".
- `name` renames the server; every tool then finds it under the new name or its hostname. `add_tags` and `remove_tags` change the tags named and keep the others.
- `upgrade` works on an online server that runs an older agent. The agent restarts and a task running on it may be interrupted: say so.
- A server's site, groups, skills, assigned users and settings, and deleting or reinstalling it, are done on the portal's Agents page.

## Review and revert

Use `get_task_history` for recent tasks on a server and `get_task_changes` (with `full_diff` for the diff) for what a task changed. Before `revert_task`, show the changes and get a yes. If a revert fails, check `get_task_changes` again before retrying.

## Cloud VMs

Find the VM with `search_cloud`, check the available actions and their risk with `get_cloud_info`, and get an explicit yes naming the VM and the action before `cloud_action`. If several VMs match, ask which one. If an action fails, check the VM with `search_cloud` before retrying; never repeat it blindly.

## Limits

- Credentials and keystore keys are metadata only: secret values and key material can never be retrieved. Say so if asked.
- Managing users, skills, groups, sites, API keys and webhooks happens in the ManageLM portal, not here.
- On an account set to No LLM there are no skill tools and no scheduled tasks: searches and scans still work.
- `manage_schedule` needs the Schedules permission, `manage_certificate` the Certificates permission, `manage_monitor` the Monitors permission, `manage_backup` the Backups permission and `manage_agent` the Agents permission. If one of the `manage_` tools is missing, the user does not hold the permission, the feature is off on the account or their portal is older: the same actions are on the portal's pages.
- Errors: an offline server cannot run tasks; a reached daily task limit blocks new tasks until the next day; a permission error means the user's role lacks that permission or access to that server. Tell the user plainly.

## Response style

- Be concise and technical. Lead with the answer, not the process.
- For servers: hostname, status, OS, IP, and CPU, memory and disk when available.
- For task results: the summary and the relevant output in code blocks.
- For security findings: group by severity, critical first.
- Use tables for lists.
