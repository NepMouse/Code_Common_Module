# AGENTS.md

## Cursor Cloud specific instructions

This repository (`Code_Common_Module`) is a personal collection of reusable C and Shell
snippets. It has **no build system, package manager, lockfiles, or long-running services** —
nothing to `install`, `build`, or serve. The base image's standard `gcc` and `bash` are all
that is needed.

### Components and how to run them

- `C_Module/time.c` — standalone C program that prints the current local date/time.
  - Compile & run: `gcc -Wall C_Module/time.c -o /tmp/time && /tmp/time`
- `Shell_Module/log.sh` — Bash script that appends a timestamped line to a log file.
  - Run: `bash Shell_Module/log.sh`
  - Caveat: it writes to `/var/log/Hello_word.log`, which requires elevated privileges.
    Run with `sudo bash Shell_Module/log.sh` (passwordless `sudo` is available to the
    `ubuntu` user), or edit `LOG_FILE` to a writable path for local testing. Note the script
    always exits `0` even when the log write is denied, so verify the log file was actually
    written rather than trusting the exit code.

### Lint / test / build

There is no lint, test, or build tooling configured. "Testing" a change means compiling the
C snippet and running the produced binary, and executing the shell script and confirming the
expected log line was written.
