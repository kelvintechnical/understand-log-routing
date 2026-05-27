# Lab: Understand Log Routing with rsyslog

**Series:** linux-ops-mastery — RHCSA Log Management
**Subjects covered:** `/etc/rsyslog.conf`, `/etc/rsyslog.d/*.conf`, facility.priority selectors, `*.info`, `mail.*`, `authpriv.*`, `kern.*`, file destinations under `/var/log/`, `logger` for testing, `systemctl restart rsyslog`, `rsyslogd -N1` config validation, the relationship between systemd-journald, rsyslog, and flat files
**Career arcs covered:** RHCSA (Configure systems to route logs to specific files objective), RHCE (Ansible-driven rsyslog rule deployment), SRE (custom application-log routing for triage), DevOps (per-environment log segregation), AI/MLOps (separating training-job audit trails from system noise)
**Prerequisite:** Lab "Query Logs with journalctl" and Lab "Configure Persistent Journal Logs" — comfort with journalctl and the systemd-journald daemon
**Time Estimate:** 50 to 75 minutes
**Difficulty arc:** Tasks 1–3 inspect the existing routing · 4–6 understand facility.priority selectors · 7–8 author a custom rule and prove it · 9 validate config syntax · 10 capstone custom rule + full cleanup

---

## Objective

Understand how a single log message produced by a daemon ends up in **two places** — the binary journal queried by `journalctl`, and the human-readable flat files under `/var/log/` written by `rsyslog`. By the end of this lab you can read `/etc/rsyslog.conf` and explain every selector line, write a custom rule that routes `local0.*` messages to `/var/log/local0.log`, prove the rule works with `logger`, then remove the rule and restart rsyslog to restore default routing.

The capstone is the **custom-facility routing rule**: a drop-in file at `/etc/rsyslog.d/99-local.conf` that captures the `local0` facility, sends it to `/var/log/local0.log`, validated with `logger -p local0.info "test"` and `tail -f`. Cleanup removes the drop-in and the destination file so the host is exactly as it started.

This lab completes the **RHCSA log-management trilogy**: querying (Lab 101), persisting (Lab 102), and routing (this lab). After these three you have the entire on-host log surface mapped.

---

## Concept: Two Daemons, One Message

On a default RHEL 9 host, **systemd-journald** and **rsyslog** both run. A log message produced by `sshd` (or any service) flows like this:

```
                    ┌────────────────────┐
   sshd / cron /    │  application       │
   any daemon  ───▶│  calls syslog(3)   │
                    └────────┬───────────┘
                             │
                             ▼
                  ┌───────────────────────┐
                  │ systemd-journald      │ ◀── owns /dev/log socket
                  │ (binary journal)      │
                  └─────┬─────────┬───────┘
                        │         │ ImJournal input module
   journalctl can       │         │ (rsyslog reads from journal)
   query everything ◀───┘         ▼
                          ┌──────────────────────┐
                          │      rsyslog         │
                          │  applies selectors:  │
                          │  facility.priority   │
                          └─────────┬────────────┘
                                    │ writes to files
                                    ▼
                       /var/log/messages
                       /var/log/secure
                       /var/log/maillog
                       /var/log/cron
                       /var/log/boot.log
```

The takeaways:

1. **journald gets the message first.** Every daemon's log line goes through `/dev/log` (the syslog socket), which journald owns on a modern systemd host.
2. **rsyslog reads from the journal**, applies a set of routing rules in `/etc/rsyslog.conf`, and writes plain-text copies to `/var/log/*` files.
3. **The two are not redundant — they serve different consumers.** `journalctl` is structured query; `/var/log/messages` is `grep`-friendly text. Both have their place.
4. **You control routing by editing rsyslog**, not journald. Adding `local0.* /var/log/local0.log` to a `/etc/rsyslog.d/*.conf` file changes which flat file gets which messages.

---

## 📜 Why rsyslog Still Exists — The Story

When systemd-journald arrived, many predicted rsyslog's death. After all, journald already captured every message with full metadata, and `journalctl` offered powerful query semantics. Why keep a second daemon writing duplicate plain-text files?

The answer is **interoperability**. Decades of tools — log shippers, security scanners, compliance monitors, `grep`-based scripts, on-call cheat sheets — expect to find `/var/log/secure` containing SSH auth attempts and `/var/log/messages` containing kernel events. Killing rsyslog would have broken every one of those tools simultaneously. Red Hat's pragmatic answer: keep rsyslog running, point it at the journal as its input, and let it continue producing the flat files everybody already depends on. The cost is roughly 10 MB of RAM and some duplicate disk usage; the benefit is unbroken compatibility.

The **facility.priority** selector model dates to BSD syslog from the 1980s. It defines a coarse routing language: "messages from facility `mail` at priority `info` or worse go to `/var/log/maillog`." There are 24 facilities (8 reserved: `local0` through `local7`, plus named ones like `auth`, `cron`, `mail`, `kern`, `user`, `daemon`, `authpriv`, `syslog`) and 8 priorities (`emerg` through `debug`). Every message carries exactly one facility and one priority, set by the application via `openlog(3)` or by the `logger` command's `-p` flag.

The custom-routing question — "send my application's logs to their own file" — has the same answer it had in 1988: pick a `localN` facility, write a selector line, restart the syslog daemon. The mechanism is unchanged. What's new is that on RHEL 9 you put the selector in a drop-in file under `/etc/rsyslog.d/` rather than editing `/etc/rsyslog.conf` directly, and that the message arrives at rsyslog via journald instead of via `/dev/log` directly. Same idea, modernized plumbing.

---

## 📚 Reference Table

| Goal | Command / edit |
|---|---|
| Show main rsyslog config | `cat /etc/rsyslog.conf` |
| List drop-in rule files | `ls /etc/rsyslog.d/` |
| Show only selector rules | `grep -E '^[a-z*].*\\s/' /etc/rsyslog.conf` |
| Test rule syntax | `sudo rsyslogd -N1` |
| Send a test message | `logger -p local0.info "test"` |
| Send with custom tag | `logger -t myapp -p local0.warning "test"` |
| Tail a destination file | `sudo tail -f /var/log/messages` |
| Restart rsyslog | `sudo systemctl restart rsyslog` |
| Reload without restart | `sudo systemctl reload rsyslog` |
| Show effective ruleset | `sudo rsyslogd -dn 2>&1 \| head` (very verbose) |
| Identify message owner | `lsof /var/log/messages` |
| Verify systemd-journald link | `grep -i journal /etc/rsyslog.conf` |

### Facility reference

| Facility | Typical source |
|---|---|
| `auth` | Login attempts (legacy; modern uses `authpriv`) |
| `authpriv` | SSH, sudo, PAM — private auth events |
| `cron` | cron, anacron |
| `daemon` | Generic background services without their own facility |
| `kern` | Kernel messages (`dmesg`) |
| `lpr` | Print spooler |
| `mail` | Postfix, Sendmail |
| `news` | NNTP (historical) |
| `syslog` | The syslog daemon itself |
| `user` | Default for `logger` without `-p` |
| `uucp` | UUCP (historical) |
| `local0`–`local7` | **Reserved for site-specific use** |

### Priority reference (same as journalctl, but rsyslog selectors)

| Number | Name | Selector meaning |
|---|---|---|
| 0 | `emerg` | system unusable |
| 1 | `alert` | immediate action required |
| 2 | `crit` | critical conditions |
| 3 | `err` | error conditions |
| 4 | `warning` | warning conditions |
| 5 | `notice` | normal but significant |
| 6 | `info` | informational |
| 7 | `debug` | debug-level |

### Selector syntax

| Syntax | Meaning |
|---|---|
| `mail.info` | facility `mail`, priority `info` or worse |
| `mail.=info` | facility `mail`, **exactly** priority `info` |
| `mail.!info` | facility `mail`, **not** `info` or worse (i.e., debug only) |
| `mail.*` | facility `mail`, all priorities |
| `*.info` | any facility, `info` or worse |
| `mail,cron.info` | mail OR cron, info-or-worse |
| `*.info;mail.none` | everything info-or-worse **except** mail |

---

## 🎯 Career Pathway

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Configure systems to route logs to a specific destination" is an exam objective phrased as a custom selector in `/etc/rsyslog.d/`. |
| **RHCE candidate** | Use `ansible.builtin.template` to deploy rsyslog rule files; `notify:` a `Restart rsyslog` handler. |
| **SRE / Platform** | When debugging an unfamiliar daemon, knowing exactly which file it writes to is the first triage step. |
| **DevOps** | Container hosts often pipe app logs to a `localN` facility; the destination file becomes the Fluent Bit input. |
| **AI / MLOps** | Long training jobs use `logger -t trainer -p local0.info` so the experiment's logs land in a dedicated file rather than drowning in `/var/log/messages`. |

---

## 🔧 The 10 Tasks

> Each task ends with **Switches** and **Troubleshoot** tables. Pay close attention to the destination path on each rule — that's the exam's most common question.

---

### Task 1 — Set up the lab workspace and confirm rsyslog is running

**Purpose:** Create a sandbox under `~/rsyslog-lab` and verify both `rsyslog` and `systemd-journald` are active.

```bash
mkdir -p ~/rsyslog-lab/{notes,output}
cd ~/rsyslog-lab
echo "rsyslog lab $(date)" > notes/start.txt
systemctl is-active rsyslog
systemctl is-active systemd-journald
rpm -qf $(which rsyslogd) 2>/dev/null || echo "rsyslog package not RPM-installed"
rsyslogd -v | head -3
```

**Human-Readable Breakdown:**
> "Hey shell, make me a working directory with two subfolders for notes and output. Drop a dated stamp so I can prove the lab started cleanly. Then ask systemctl whether `rsyslog` and `systemd-journald` are active — both should print `active`. Find which RPM owns `/usr/sbin/rsyslogd` and print the rsyslog version banner. Three lines of intel before I touch any configs."

**Reading it left to right:**
- `mkdir -p ... && cd ...` → "sandbox setup."
- `systemctl is-active UNIT` → "one-word status: `active`, `inactive`, or `failed`."
- `rpm -qf $(which rsyslogd)` → "query the file's owning package."
- `rsyslogd -v` → "version banner."

**The story:** Every rsyslog task starts with this triple check: is the daemon running, is journald running, is the RPM the one shipped with RHEL (not a third-party rebuild). On rare hosts you'll find rsyslog disabled in favor of `syslog-ng` or `journald-only` setups; this task catches that immediately so you don't spend ten minutes debugging missing files that are missing because no daemon writes them.

**Expected output:**

```
active
active
rsyslog-8.2102.0-117.el9.x86_64
rsyslogd  8.2102.0 (aka 2021.02) compiled with:
        PLATFORM:                               x86_64-redhat-linux-gnu
        PLATFORM (lsb_release -d):
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl is-active` | One-word status |
| `rpm -qf FILE` | Owning package |
| `which BIN` | Absolute path |
| `rsyslogd -v` | Version banner |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `inactive` | `sudo systemctl enable --now rsyslog` |
| `failed` | `journalctl -xeu rsyslog` to diagnose |
| `rsyslogd: command not found` | `sudo dnf install -y rsyslog` |
| `rpm -qf` says "not owned" | Third-party install; lab assumes vendor RPM |

---

### Task 2 — Read `/etc/rsyslog.conf` and identify the rule section

**Purpose:** See the main file's shape and the rule lines that produce the classic `/var/log/*` files.

```bash
sudo cat /etc/rsyslog.conf | head -40
grep -nE '^[a-z*].*[[:space:]]/' /etc/rsyslog.conf
grep -nE '^[a-z*].*[[:space:]]/' /etc/rsyslog.conf | wc -l
echo "--- rules in drop-in files ---"
sudo grep -rnE '^[a-z*].*[[:space:]]/' /etc/rsyslog.d/ 2>/dev/null || echo "(no drop-in rules)"
```

**Human-Readable Breakdown:**
> "Hey cat, show me the first 40 lines of `/etc/rsyslog.conf` so I see the module loads (`module(load=...)`), input definitions, and the top of the rule section. Then `grep` for lines that look like rules — `facility.priority WHITESPACE /path` — and print them with line numbers. Count how many rules exist in the main file. Finally walk `/etc/rsyslog.d/` for any drop-in rules."

**Reading it left to right:**
- `cat FILE | head -40` → "first 40 lines of the file."
- `grep -nE '^[a-z*].*[[:space:]]/'` → "lines starting with a lowercase letter or `*`, containing whitespace followed by a `/` (the file destination). `-n` shows line numbers; `-E` enables extended regex."
- `[[:space:]]` → "POSIX character class for whitespace."
- `grep -r DIR` → "**r**ecursive."

**The story:** Most RHEL 9 hosts have ~8 rule lines in the main file: the classic mappings of `authpriv.*`, `*.info;mail.none;authpriv.none;cron.none`, `mail.*`, `cron.*`, `*.emerg`, `uucp,news.crit`, `local7.*`. Reading them is faster than memorizing them — the file is the documentation. The drop-in directory `/etc/rsyslog.d/` is where vendor RPMs (and admins) add new rules without touching the main file; a typical box has 0–3 files there.

**Expected output:**

```
# rsyslog configuration file
# For more information see /usr/share/doc/rsyslog/html/index.html
# If you experience problems, see ...

#### MODULES ####
module(load="imuxsock"
       SysSock.Use="off")
module(load="imjournal"
       StateFile="imjournal.state")
...
56:authpriv.*                                              /var/log/secure
58:mail.*                                                  -/var/log/maillog
62:cron.*                                                  /var/log/cron
65:*.emerg                                                 :omusrmsg:*
68:uucp,news.crit                                          /var/log/spooler
71:local7.*                                                /var/log/boot.log
54:*.info;mail.none;authpriv.none;cron.none                /var/log/messages
7
--- rules in drop-in files ---
(no drop-in rules)
```

**Switches**

| Token | Meaning |
|---|---|
| `grep -n` | Line numbers |
| `grep -E` | Extended regex |
| `[[:space:]]` | POSIX whitespace class |
| `grep -r DIR` | Recursive |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` | `sudo cat` — `/etc/rsyslog.conf` is `0644` and readable, but symlinks/SELinux may block |
| No rules in main file | Some images put everything in `/etc/rsyslog.d/`; re-run the drop-in grep |
| `omusrmsg` line confuses you | It writes to logged-in user TTYs, not a file — special destination |

---

### Task 3 — Decode the classic selector lines

**Purpose:** Translate each default rule into plain English so you can write your own.

```bash
grep -E '^(authpriv|mail|cron|local7|\*)\.' /etc/rsyslog.conf | head -8
echo "--- what '*.info;mail.none;authpriv.none;cron.none /var/log/messages' means ---"
echo "Everything at info-or-worse, EXCEPT mail, authpriv, and cron facilities,"
echo "goes to /var/log/messages."
echo "--- what 'authpriv.* /var/log/secure' means ---"
echo "Every authpriv message at any priority goes to /var/log/secure."
echo "--- what 'mail.* -/var/log/maillog' means ---"
echo "Every mail message goes to /var/log/maillog;"
echo "the leading '-' disables fsync() on write (faster, accept some data loss on crash)."
```

**Human-Readable Breakdown:**
> "Hey grep, show me the meaningful selector lines, then echo plain-English translations next to each. The three patterns to memorize are: (1) `*.info;mail.none;authpriv.none;cron.none` — the catch-all 'main log' rule that excludes facilities that have their own file. (2) `facility.*` — everything from that facility, regardless of priority. (3) Leading `-` before a destination path — disable fsync, accept some data loss on crash in exchange for fewer disk writes."

**Reading it left to right:**
- `*.info` → "any facility, priority info or worse."
- `;` → "selector separator within one line; AND combinator."
- `mail.none` → "no priority from mail — i.e., **exclude** mail from this rule."
- `-/path` → "leading dash: omit fsync for performance."

**The story:** The catch-all line is the most misunderstood: people read `*.info` and think "everything at info or higher goes to `/var/log/messages`." They forget the four `;FACILITY.none` exclusions. The pattern is "broad include, then narrow exclude." The dash prefix is a performance choice — file destinations that get hundreds of writes per second use it; security-sensitive destinations like `/var/log/secure` do not (you don't want to lose authentication records on crash). When writing your own rule, mirror these conventions: dash-prefix high-volume destinations, plain-prefix audit destinations.

**Expected output:**

```
authpriv.*                                              /var/log/secure
mail.*                                                  -/var/log/maillog
cron.*                                                  /var/log/cron
local7.*                                                /var/log/boot.log
*.info;mail.none;authpriv.none;cron.none                /var/log/messages
--- what '*.info;mail.none;authpriv.none;cron.none /var/log/messages' means ---
Everything at info-or-worse, EXCEPT mail, authpriv, and cron facilities,
goes to /var/log/messages.
--- what 'authpriv.* /var/log/secure' means ---
Every authpriv message at any priority goes to /var/log/secure.
--- what 'mail.* -/var/log/maillog' means ---
Every mail message goes to /var/log/maillog;
the leading '-' disables fsync() on write (faster, accept some data loss on crash).
```

**Switches**

| Token | Meaning |
|---|---|
| `facility.priority` | Lower bound on priority |
| `facility.=priority` | Exact priority |
| `facility.none` | Exclude this facility |
| `;` | Selector AND combinator |
| Leading `-` | Disable fsync |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Confused by `mail.none` | Read it as "no priorities from mail are allowed in this rule" |
| `none` doesn't seem to filter | Place exclusions **after** broad include in the same line |

---

### Task 4 — Send test messages with `logger` and trace where they land

**Purpose:** Prove which file each facility ends up in by using `logger` to inject test entries.

```bash
sudo tail -n 5 /var/log/messages
logger -p user.info "trace-test-user-info $(date +%s)"
sleep 1
sudo tail -n 3 /var/log/messages

sudo tail -n 5 /var/log/secure
logger -p authpriv.info "trace-test-authpriv-info $(date +%s)"
sleep 1
sudo tail -n 3 /var/log/secure

logger -p mail.warning "trace-test-mail-warning $(date +%s)"
sleep 1
sudo tail -n 3 /var/log/maillog
```

**Human-Readable Breakdown:**
> "Hey shell, peek at the last 5 lines of `/var/log/messages` so I know its current state. Send a `user.info` message via `logger`; wait a second; show the last 3 lines again — the test line should now be there. Repeat for `authpriv.info` against `/var/log/secure`, and `mail.warning` against `/var/log/maillog`. Three facility-to-file mappings proven in three rounds."

**Reading it left to right:**
- `logger -p FACILITY.PRIORITY "MSG"` → "send `MSG` to syslog with the given facility and priority."
- `$(date +%s)` → "epoch seconds, so every test message is unique."
- `sleep 1` → "let journald flush and rsyslog write the file."
- `tail -n 3 FILE` → "last 3 lines."

**The story:** This is the empirical method — don't trust the config, test the route. If `user.info` doesn't show up in `/var/log/messages`, the catch-all rule isn't matching. If `authpriv.info` shows up in `/var/log/messages` (it shouldn't — it should go only to `/var/log/secure`), the exclusion clause is broken. Doing all three facilities at once gives you a confidence baseline. Use the same pattern when debugging custom rules — never assume the route works just because the config parsed.

**Expected output:**

```
May 27 09:00:01 host1 systemd[1]: Started dnf-makecache.service
May 27 09:00:02 host1 systemd[1]: dnf-makecache.service: Deactivated successfully.
May 27 09:08:14 host1 chronyd[1018]: System clock TAI offset set to 37 seconds
May 27 09:30:11 host1 ec2-user[3201]: trace-test-user-info 1748345411
May 27 09:30:12 host1 systemd[1]: Started Session 21 of User ec2-user.
May 27 09:30:14 host1 ec2-user[3210]: trace-test-user-info 1748345411
May 27 09:21:33 host1 sshd[2999]: Accepted publickey for ec2-user from 203.0.113.4
May 27 09:30:14 host1 ec2-user[3215]: trace-test-authpriv-info 1748345414
May 27 09:30:14 host1 ec2-user[3215]: trace-test-authpriv-info 1748345414
May 27 09:30:15 host1 ec2-user[3220]: trace-test-mail-warning 1748345415
```

**Switches**

| Token | Meaning |
|---|---|
| `logger -p F.P MSG` | Inject syslog message |
| `logger -t TAG` | Custom syslog tag |
| `$(date +%s)` | Unique stamp per message |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Test line not in target file | Check rule with `grep` in `/etc/rsyslog.conf`; restart rsyslog |
| `Permission denied` on tail | Files are `0600`; use `sudo tail` |
| Line shows in `/var/log/messages` and target file | Both rules matched; expected for selectors without exclusion |

---

### Task 5 — Use `=` and `!` priority modifiers for surgical routing

**Purpose:** Practice exact-match and negation modifiers, useful when a broad rule would over-capture.

```bash
logger -p local0.info "match-info"
logger -p local0.warning "match-warning"
logger -p local0.err "match-err"

sudo journalctl -t logger --since "30 seconds ago" --no-pager | tail -3

echo "--- in a custom rule, 'local0.=warning' would match ONLY the warning line ---"
echo "--- in a custom rule, 'local0.!=warning' would match info AND err but not warning ---"
echo "--- in a custom rule, 'local0.!info' would match warning AND err (exclude info-and-worse below warning) ---"
```

**Human-Readable Breakdown:**
> "Hey shell, send three messages on `local0` at three different priorities so we have a test corpus. Confirm via journald that all three landed. Then echo the verbal meaning of three surgical-routing modifiers: `=` for exact priority, `!=` for not-exact, and `!` for 'below' (everything less severe than the named priority)."

**Reading it left to right:**
- `local0.=warning` → "exactly priority `warning` from facility `local0`."
- `local0.!=warning` → "facility `local0`, any priority **except** `warning`."
- `local0.!info` → "facility `local0`, anything **below** `info` (i.e., `debug` only)."

**The story:** The default `facility.priority` syntax is a *floor* — it includes the named priority and everything more severe. Modifiers escape that default. `=` is the most useful: it lets you route exactly one priority to one file (e.g., `*.=err /var/log/errors-only.log`). `!=` and `!` are rarer but appear on the exam when the question reads "messages that are NOT warnings." Memorize the three; you'll mostly use `=`.

**Expected output:**

```
May 27 09:33:01 host1 ec2-user[3301]: match-info
May 27 09:33:02 host1 ec2-user[3302]: match-warning
May 27 09:33:03 host1 ec2-user[3303]: match-err
--- in a custom rule, 'local0.=warning' would match ONLY the warning line ---
--- in a custom rule, 'local0.!=warning' would match info AND err but not warning ---
--- in a custom rule, 'local0.!info' would match warning AND err (exclude info-and-worse below warning) ---
```

**Switches**

| Token | Meaning |
|---|---|
| `facility.=PRIO` | Exact priority |
| `facility.!=PRIO` | Not-exact |
| `facility.!PRIO` | Below this priority |
| `*.=err` | Exactly errors from any facility |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `=` syntax not recognized | Older rsyslog; check `rsyslogd -v` for version 5+ |
| Negation routes nothing | Use `=` for the include and a second rule for the exclude |

---

### Task 6 — Identify which file each daemon writes to with `lsof`

**Purpose:** Confirm rsyslog (PID) holds the write end of each `/var/log/*` file.

```bash
sudo lsof /var/log/messages 2>/dev/null | head -3
sudo lsof /var/log/secure 2>/dev/null | head -3
sudo lsof /var/log/maillog 2>/dev/null | head -3
RSYSLOG_PID=$(systemctl show rsyslog -p MainPID --value)
echo "rsyslog MainPID: $RSYSLOG_PID"
sudo ls -l /proc/$RSYSLOG_PID/fd 2>/dev/null | grep -E 'log/|journal' | head -10
```

**Human-Readable Breakdown:**
> "Hey lsof, show me which process has each of the three classic log files open. Print the first three lines per file — usually one process (rsyslogd) owns the write end. Then get rsyslog's main PID from systemd, walk `/proc/PID/fd/` to see every file descriptor it currently has open, and filter to logs and journal entries. That confirms rsyslog reads from journal (`imjournal` input) and writes to `/var/log/*` (file output modules)."

**Reading it left to right:**
- `lsof FILE` → "**l**i**s**t **o**pen **f**iles — which processes hold FILE open."
- `systemctl show UNIT -p PROPERTY --value` → "extract one property of a unit; `--value` strips the `KEY=` prefix."
- `ls -l /proc/PID/fd` → "kernel-level listing of every file descriptor; symlinks to the actual files."
- `grep -E 'log/|journal'` → "filter to log files and journal-related entries."

**The story:** `lsof` is the kernel-truth answer. When you can't tell whether rsyslog or some other daemon is writing a file, `lsof FILE` ends the debate. If rsyslog crashed and didn't reopen its files after a `logrotate` run, `lsof` will show *no* writer — that's the signature of "logs disappeared after rotation." `/proc/PID/fd` is the same data from the other direction: "what files does this process have open?" Use both to debug "the file isn't growing" puzzles.

**Expected output:**

```
COMMAND  PID    USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
rsyslogd 1156   root    7w  REG  259,1  3812401   42  /var/log/messages
rsyslogd 1156   root    8w  REG  259,1   421023   43  /var/log/secure
rsyslogd 1156   root    9w  REG  259,1   118472   44  /var/log/maillog
rsyslog MainPID: 1156
l-wx------. 1 root root 64 May 27 06:00 7 -> /var/log/messages
l-wx------. 1 root root 64 May 27 06:00 8 -> /var/log/secure
l-wx------. 1 root root 64 May 27 06:00 9 -> /var/log/maillog
lr-x------. 1 root root 64 May 27 06:00 5 -> /run/log/journal/9a2d.../system.journal
```

**Switches**

| Token | Meaning |
|---|---|
| `lsof FILE` | Who has FILE open |
| `systemctl show -p P --value` | One property, value only |
| `/proc/PID/fd` | All FDs of a process |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `lsof: command not found` | `sudo dnf install -y lsof` |
| No writer shown | `rsyslog` failed to reopen after log rotate; `sudo systemctl restart rsyslog` |
| `lr-x` instead of `l-wx` | Read-only FD; that's the journal input, expected |

---

### Task 7 — Write a custom drop-in rule for `local0` → `/var/log/local0.log`

**Purpose:** Author the capstone rule in `/etc/rsyslog.d/99-local.conf` and explain every character.

```bash
sudo tee /etc/rsyslog.d/99-local.conf >/dev/null <<'EOF'
# Route all local0 messages to a dedicated file
local0.*    /var/log/local0.log
EOF

sudo ls -l /etc/rsyslog.d/99-local.conf
cat /etc/rsyslog.d/99-local.conf
echo "--- about the '99-' prefix ---"
echo "rsyslog reads /etc/rsyslog.d/*.conf in alphanumeric order;"
echo "a '99-' prefix ensures this file is read LAST, so it can override earlier rules."
```

**Human-Readable Breakdown:**
> "Hey shell, write a new file at `/etc/rsyslog.d/99-local.conf` containing one comment and one rule: `local0.* /var/log/local0.log`. The `tee >/dev/null` pattern is the standard way to write a file as root from a heredoc without seeing the contents echoed. List the file's permissions to confirm root owns it. Cat the file to confirm contents. Then explain the `99-` filename convention: rsyslog reads `*.conf` files alphanumerically, so prefixing with `99-` puts this file last, after vendor rules."

**Reading it left to right:**
- `sudo tee FILE >/dev/null <<'EOF'` → "tee writes stdin to FILE (as root); `>/dev/null` discards the simultaneous stdout echo; `<<'EOF'` is a quoted heredoc that disables shell expansion."
- `local0.*` → "facility `local0`, all priorities."
- `WHITESPACE /var/log/local0.log` → "destination is the absolute path; tab or spaces between."
- `# comment` → "comments allowed; ignored by the parser."

**The story:** The `tee` idiom is the safest way to write `/etc/` files from a shell — `cat > FILE` requires `sudo bash -c '...'` gymnastics, but `sudo tee FILE` works cleanly. The quoted heredoc (`<<'EOF'`) prevents `$VAR` and `$(cmd)` expansion inside, so the file content is verbatim. The `99-` convention matters in practice: if a vendor package ships `/etc/rsyslog.d/50-default.conf` and you ship `/etc/rsyslog.d/10-mycorp.conf`, your file runs first and the vendor file can override it — usually the opposite of what you want. The opinionated answer: name custom files `99-FOO.conf` to guarantee they win.

**Expected output:**

```
-rw-r--r--. 1 root root 76 May 27 09:38 /etc/rsyslog.d/99-local.conf
# Route all local0 messages to a dedicated file
local0.*    /var/log/local0.log
--- about the '99-' prefix ---
rsyslog reads /etc/rsyslog.d/*.conf in alphanumeric order;
a '99-' prefix ensures this file is read LAST, so it can override earlier rules.
```

**Switches**

| Token | Meaning |
|---|---|
| `sudo tee FILE >/dev/null` | Root-write a file |
| `<<'EOF'` | Quoted heredoc (no expansion) |
| `local0.*` | All local0 priorities |
| `99-FILE.conf` | Loaded last in `/etc/rsyslog.d/` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `tee: ...: Permission denied` | Add `sudo` |
| File present but no logs written | Forgot to restart rsyslog — Task 8 |
| `local0.*` matches but file empty | Wrong path or SELinux denial — see Task 9 |

---

### Task 8 — Restart rsyslog and prove the new rule works

**Purpose:** Apply the new configuration and validate end-to-end with `logger`.

```bash
sudo systemctl restart rsyslog
sleep 1
systemctl is-active rsyslog
sudo ls -l /var/log/local0.log 2>/dev/null || echo "(file will be created on first matching message)"

logger -p local0.info "capstone-test info $(date +%s)"
logger -p local0.warning "capstone-test warning $(date +%s)"
logger -p local0.err "capstone-test err $(date +%s)"
sleep 1
sudo ls -l /var/log/local0.log
sudo cat /var/log/local0.log
```

**Human-Readable Breakdown:**
> "Hey systemd, restart rsyslog to pick up the new drop-in. Wait a second; confirm `active`. Check whether `/var/log/local0.log` exists yet — rsyslog creates the file lazily on the first matching message, so it may not exist until we send one. Send three test messages at three priorities. Wait again. Now the file should exist and contain three lines. List it and dump its contents."

**Reading it left to right:**
- `systemctl restart rsyslog` → "stop + start the daemon."
- `systemctl is-active` → "one-word status check."
- `ls -l 2>/dev/null || echo "..."` → "list file; if missing, print a friendly fallback."
- `logger -p local0.PRIO "MSG"` → "inject a message at each priority."
- `sudo cat /var/log/local0.log` → "show the captured content."

**The story:** This is the **proof step** — the rule wasn't real until the file shows content. The lazy file creation is a feature, not a bug: rsyslog doesn't pollute `/var/log/` with empty files for rules that might never fire. On the exam, if your `/var/log/local0.log` is empty after the restart, the answer is almost always "no `local0` messages have been sent yet" — fix it by running `logger -p local0.info "test"`. The three priorities prove the `*` wildcard accepts all severity levels.

**Expected output:**

```
active
(file will be created on first matching message)
-rw-------. 1 root root 156 May 27 09:39 /var/log/local0.log
May 27 09:39:05 host1 ec2-user[3411]: capstone-test info 1748345945
May 27 09:39:05 host1 ec2-user[3412]: capstone-test warning 1748345945
May 27 09:39:05 host1 ec2-user[3413]: capstone-test err 1748345945
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl restart` | Stop + start |
| `is-active` | One-word status |
| `2>/dev/null` | Hide stderr |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `local0.log` empty after `logger` | rsyslog didn't restart cleanly; `journalctl -u rsyslog -p err -n 20` |
| `Permission denied` reading the file | File mode `0600` owned by root; use `sudo cat` |
| Messages still going to `/var/log/messages` | Catch-all rule doesn't exclude `local0`; that's expected — both files get them |

---

### Task 9 — Validate config syntax with `rsyslogd -N1` and check SELinux

**Purpose:** Use the built-in lint command and confirm SELinux didn't block writes to the new file.

```bash
sudo rsyslogd -N1
sudo rsyslogd -N1 2>&1 | tail -5
ls -Z /var/log/local0.log
ls -Z /var/log/messages
sudo ausearch -m AVC -ts recent 2>/dev/null | grep -i rsyslog | tail -5 || echo "(no recent AVC denials for rsyslog)"
```

**Human-Readable Breakdown:**
> "Hey rsyslog, validate every config file in `/etc/rsyslog.conf` and `/etc/rsyslog.d/*.conf` without actually running. `-N1` means 'syntax check, verbosity 1.' Compare the SELinux context (`ls -Z`) of our new file against `/var/log/messages` — they should match (both `var_log_t`). Then ask the audit log for any recent SELinux denials (AVC) that mention rsyslog. If none, the policy is fine."

**Reading it left to right:**
- `rsyslogd -N1` → "**N**umber: 1 = syntax check only; higher numbers are more verbose."
- `2>&1 | tail -5` → "merge stderr; last 5 lines."
- `ls -Z` → "show SELinux context."
- `ausearch -m AVC -ts recent` → "audit search for **A**ccess **V**ector **C**ache denials in the last few minutes."

**The story:** `-N1` is the equivalent of `visudo -c` for rsyslog — it parses every file and reports any syntax error before you restart the daemon. Running it before `systemctl restart rsyslog` is the production-safe workflow. SELinux is the other foot-gun: by default, only files under `/var/log/` with context `var_log_t` are writable by rsyslog. If you write a rule pointing at `/tmp/myapp.log`, SELinux will block it silently — the rule "works" (no syntax error), but no data appears in the file. The fix is either to use `/var/log/`-prefixed paths (free `var_log_t` from tmpfiles) or to apply a custom context with `semanage fcontext` + `restorecon`.

**Expected output:**

```
rsyslogd: version 8.2102.0, config validation run (level 1), master config /etc/rsyslog.conf
rsyslogd: End of config validation run. Bye.
unconfined_u:object_r:var_log_t:s0 /var/log/local0.log
system_u:object_r:var_log_t:s0     /var/log/messages
(no recent AVC denials for rsyslog)
```

**Switches**

| Token | Meaning |
|---|---|
| `rsyslogd -N1` | Syntax check |
| `ls -Z` | SELinux context |
| `ausearch -m AVC` | Audit denials |
| `-ts recent` | Last few minutes |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `unexpected token` from `-N1` | Fix the syntax in the offending file before restart |
| Context shows `default_t` instead of `var_log_t` | `sudo restorecon -v /var/log/local0.log` |
| AVC denials present | `sudo semanage fcontext -a -t var_log_t '/path(/.*)?'` then `restorecon` |

---

### Task 10 — Capstone: confirm routing end-to-end, show Ansible, then full cleanup

**Task statement:** *"Confirm the `local0.* → /var/log/local0.log` rule works under load, encode it as an Ansible task, then remove the drop-in, delete the log file, and restart rsyslog to restore default behavior."*

```bash
for i in $(seq 1 50); do logger -p local0.info "burst-test $i $(date +%s%N)"; done
sleep 1
sudo wc -l /var/log/local0.log
sudo tail -3 /var/log/local0.log

cat <<'YAML'
- name: Deploy local0 routing rule
  ansible.builtin.copy:
    dest: /etc/rsyslog.d/99-local.conf
    content: |
      # Route all local0 messages to a dedicated file
      local0.*    /var/log/local0.log
    owner: root
    group: root
    mode: '0644'
  notify: Restart rsyslog
- name: Ensure rsyslog is enabled
  ansible.builtin.systemd:
    name: rsyslog
    enabled: true
    state: started
YAML

sudo rm -f /etc/rsyslog.d/99-local.conf
sudo rm -f /var/log/local0.log
sudo systemctl restart rsyslog
sleep 1
ls /etc/rsyslog.d/99-local.conf 2>/dev/null || echo "drop-in removed"
ls /var/log/local0.log 2>/dev/null || echo "destination file removed"

logger -p local0.info "post-cleanup test should land in /var/log/messages, not local0.log"
sleep 1
sudo tail -1 /var/log/messages
sudo ls /var/log/local0.log 2>/dev/null || echo "no local0.log — cleanup successful"

cd ~
rm -rfv ~/rsyslog-lab
ls ~/rsyslog-lab 2>/dev/null || echo "rsyslog-lab removed"
```

**Human-Readable Breakdown:**
> "Hey shell, burst-test the rule by sending 50 local0 messages in a loop. Confirm `local0.log` now has 50+ lines and look at the last 3. Show the Ansible stanza that any teammate could deploy this with one playbook run. Then **clean up**: remove the drop-in file, delete `/var/log/local0.log`, restart rsyslog so it forgets the rule. Send one more local0 message — it should now land in `/var/log/messages` only (because the catch-all rule still matches, and our custom routing is gone). Confirm `local0.log` was not recreated. Finally `rm -rfv` the lab directory."

**Reading it left to right:**

| Block | What it does |
|---|---|
| `for i in $(seq 1 50); do logger ...; done` | Burst-load test |
| `wc -l /var/log/local0.log` | Confirms 50+ lines captured |
| Heredoc YAML | Ansible repeatable encoding |
| `rm -f` drop-in + log file | Tear down custom routing |
| `systemctl restart rsyslog` | Forget the removed rule |
| Post-cleanup `logger` test | Prove default routing restored |
| `ls .../local0.log` | Should not exist |
| `rm -rfv ~/rsyslog-lab` | Lab directory teardown |

**The story:** Cleanup is the part most labs skimp on. Here it is critical because *leaving a custom rule in place* can confuse the next student or, worse, a colleague who inherits the host. The post-cleanup test message proves two things: (1) rsyslog accepts `local0` messages and routes them somewhere (via the catch-all rule), and (2) the destination is no longer `/var/log/local0.log`. The Ansible stanza shows the production-grade way to apply the same rule via configuration management — a `copy` task plus a `notify` handler, idempotent, reviewable, version-controlled. That is the bridge from RHCSA manual work to RHCE infrastructure-as-code.

**Expected output:**

```
50 /var/log/local0.log
May 27 09:42:11 host1 ec2-user[3601]: burst-test 48 1748346131000000000
May 27 09:42:11 host1 ec2-user[3602]: burst-test 49 1748346131000000000
May 27 09:42:11 host1 ec2-user[3603]: burst-test 50 1748346131000000000
drop-in removed
destination file removed
May 27 09:42:14 host1 ec2-user[3650]: post-cleanup test should land in /var/log/messages, not local0.log
no local0.log — cleanup successful
removed '/home/ec2-user/rsyslog-lab/notes/start.txt'
removed directory '/home/ec2-user/rsyslog-lab/notes'
removed directory '/home/ec2-user/rsyslog-lab/output'
removed directory '/home/ec2-user/rsyslog-lab'
rsyslog-lab removed
```

**Switches**

| Token | Meaning |
|---|---|
| `seq A B` | Numeric sequence |
| `wc -l` | Line count |
| `ansible.builtin.copy` | File deployment |
| `notify: Restart rsyslog` | Handler invocation |
| `rm -rfv` | Recursive verbose remove |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `local0.log` recreated after cleanup | rsyslog wasn't restarted; rerun `sudo systemctl restart rsyslog` |
| Test message after cleanup not in `/var/log/messages` | Verify catch-all rule still present in `/etc/rsyslog.conf` |
| `rm: cannot remove ... Permission denied` | Use `sudo rm` for files in `/etc/` and `/var/log/` |
| Ansible playbook fails on handler | Define `Restart rsyslog` handler in `handlers/main.yml` |

---

## ✅ Lab Checklist (10 Tasks)

- [ ] 01 Create `~/rsyslog-lab` and confirm `rsyslog` + `systemd-journald` active
- [ ] 02 Read `/etc/rsyslog.conf` and identify rule lines with `grep`
- [ ] 03 Decode the classic selectors: `*.info`, `mail.*`, `authpriv.*`, `-/path` prefix
- [ ] 04 Inject test messages via `logger` and confirm landing in `/var/log/messages`, `secure`, `maillog`
- [ ] 05 Practice `=`, `!=`, `!` priority modifiers
- [ ] 06 Use `lsof` and `/proc/PID/fd` to confirm rsyslog owns log file writes
- [ ] 07 Author `/etc/rsyslog.d/99-local.conf` with `local0.* /var/log/local0.log`
- [ ] 08 Restart rsyslog, prove rule with three priorities via `logger`
- [ ] 09 Validate with `rsyslogd -N1` and check SELinux contexts + AVC denials
- [ ] 10 Burst-test, encode in Ansible, full cleanup back to default

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Edited `/etc/rsyslog.conf` directly | Vendor upgrade overwrites your changes | Use `/etc/rsyslog.d/*.conf` drop-ins instead |
| Used `local0:info` (colon) | rsyslog ignores the line | Correct syntax is `local0.info` (dot) |
| Forgot tab/space between selector and path | rsyslog parses it as one token, ignores | At least one whitespace character between selector and path |
| Skipped `systemctl restart rsyslog` | New rule not active | Restart (or `reload`) after every config change |
| Pointed destination at `/tmp/foo.log` | File never written, no error | SELinux blocks; use `/var/log/` or set custom context |
| Used `99-` prefix expecting rule to be FIRST | Vendor `50-*` rule wins | `99-` runs **last**; use `00-` to run first |
| Tested with `logger` and no `-p` | Defaults to `user.notice`, not your facility | Always include `-p facility.priority` in tests |
| Removed drop-in but didn't restart | Old rule still in memory | Always restart rsyslog after `rm` in `/etc/rsyslog.d/` |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- "Configure systems to route logs to a specific destination" is an explicit objective. Memorize the Task 7 + Task 8 pair: write `/etc/rsyslog.d/99-local.conf`, restart rsyslog, test with `logger -p local0.info`.

**RHCE candidate**
- The Task 10 Ansible stanza is the production-grade encoding. Practice writing handlers (`Restart rsyslog`) and using `notify:` from `copy`/`template` tasks.

**SRE / Platform**
- Custom application logs go to `localN` facilities so they land in a dedicated file, separate from `/var/log/messages`. Document the facility-to-file mapping in your runbook.

**DevOps**
- Container hosts often have rsyslog disabled and ship logs via Fluent Bit/Vector directly from journald. Know both paths.

**AI / MLOps**
- Training jobs use `logger -t trainer -p local0.info` so the experiment's logs are queryable as one stream. Pair with `journalctl -t trainer --since "1 hour ago"`.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Query Logs with journalctl | The structured-query view of the same messages |
| Configure Persistent Journal Logs | Persistence layer beneath what rsyslog reads |
| Configure Logrotate | Rotation of the flat files rsyslog writes |
| Configure SELinux Booleans | When custom destinations need policy changes |
| Manage System Services with systemctl | `systemctl restart rsyslog` discipline |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
