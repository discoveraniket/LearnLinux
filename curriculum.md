# curriculum.md — Ground-Up Practical Linux Roadmap

> Ordered systematically from first principles. Move to the next module only when the previous module's core commands feel natural to type without looking them up.

---

## Phase 1: Terminal Fluency & Filesystem (Months 1–2)

### Module 1.1 — The Shell, Paths & Navigation
- **Mental Model:** What a shell (`bash`) actually is (a command interpreter, not "the OS"), current working directory, the single rooted filesystem tree (`/`), absolute vs. relative paths, `.` and `..`, `~`.
- **Core Muscle Memory:** `pwd`, `ls`, `ls -la`, `cd`, `Tab` completion, `Ctrl+L` (clear), `Ctrl+C` (interrupt).
- **Readline Shortcuts:** `Ctrl+A`, `Ctrl+E`, `Ctrl+U`, `Ctrl+R`.

### Module 1.2 — Consulting Manuals & Inspecting Files
- **Mental Model:** Everything in Linux has documentation locally; how to read a `man` page (`NAME`, `SYNOPSIS`, `OPTIONS`, `EXIT STATUS`), `type` / `which` (builtins vs. binaries).
- **Core Muscle Memory:** `man <cmd>`, `<cmd> --help`, `cat`, `less` (navigation + `/search` + `q`), `head`, `tail`, `file`.
- **Standard Practice:** Use `less` instead of `cat` for large files; inspect file types with `file` rather than trusting extensions.

### Module 1.3 — Safe File & Directory Manipulation
- **Mental Model:** Creating, copying, moving/renaming, and unlinking files; why `rm` is permanent (no Trash bin in the CLI).
- **Core Muscle Memory:** `mkdir -p`, `touch`, `cp`, `cp -r`, `mv`, `rm` (in `sandbox/` only).
- **Standard Practice:** Always check `pwd` before `rm`, inspect targets with `ls` first, quote paths with spaces (`"my file.txt"`).

### Module 1.4 — Streams, Redirection & Pipes
- **Mental Model:** Standard streams (`stdin` = 0, `stdout` = 1, `stderr` = 2) and composing small single-purpose tools via pipes (`|`).
- **Core Muscle Memory:** `>`, `>>`, `2>`, `|`, `wc -l`, `sort`, `uniq`.
- **Standard Practice:** Understand overwrite (`>`) vs. append (`>>`) before running; combine small tools instead of looking for one giant flag.

### Module 1.5 — Users, Ownership & Permissions
- **Mental Model:** Multi-user security model (`user`, `group`, `others`), `r`/`w`/`x` meanings on **files vs. directories**, why `sudo` exists and when *not* to use it.
- **Core Muscle Memory:** `whoami`, `id`, `ls -l`, `chmod` (symbolic `u+x` and octal `755`/`644`), `chown`.
- **Standard Practice:** Principle of least privilege; never blindly `chmod 777`.

---

## Phase 2: Search, Text & Developer Workflow (Months 3–6)
- **2.1 Searching Content & Files:** `grep -rn`, `find` (safe usage, `-type`, `-name`, `-mtime`), basic regex.
- **2.2 Terminal Editing:** `nano` → `vim`/`nvim` core motions and editing.
- **2.3 Shell Environment & Customization:** `PATH`, environment variables (`export`), `~/.bashrc`, aliases vs. functions.
- **2.4 Archives, Remote & Version Control:** `tar`, `ssh`, `scp`/`rsync`, `git` CLI workflow.

---

## Phase 3: Sysadmin, Troubleshooting & Automation (Months 6–12)
- **3.1 Processes & Resources:** `ps aux`, `top`/`htop`, `kill`/`pkill`, `df -h`, `du -sh`, `free -h`.
- **3.2 Services & System Logs:** `systemctl` status/start/restart/enable, `journalctl` filtering.
- **3.3 Modern Networking:** `ip a`, `ip r`, `ss -tulpn`, `ping`, `curl`, DNS basics (`dig` / `resolvectl`).
- **3.4 Bash Scripting:** Shebang (`#!/usr/bin/env bash`), strict mode (`set -euo pipefail`), quoting `"$var"`, conditionals, loops, exit codes.

---

## Phase 4: Mastery & Real Ownership (Year 1+)
- **4.1 Dotfiles & OS Reproducibility:** Git-tracked configuration for Zorin/Ubuntu/Linux desktop.
- **4.2 Containers & Isolation:** Docker fundamentals, volumes, networks, debugging containers.
- **4.3 Scheduled Automation & Text Pipelines:** `systemd` timers / `cron`, `sed`, `awk`.
- **4.4 CLI-First Troubleshooting:** Diagnosing boot, permissions, disk, network, and package issues from first principles.
