---
title: apt or dpkg is already running
match: 'Could not get lock /var/lib/dpkg/lock-frontend\. It is held by process \d+'
example: 'E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 1234 (apt)'
links: https://manpages.debian.org/bookworm/apt/apt-get.8.en.html
---

## Cause
Another `apt`, `dpkg` or `unattended-upgrades` process already holds the lock.
Only one program may change the installed packages at a time, so this one stopped.

## Fix
1. Wait until the other process is done, then try your command again. This
   shows whether `apt` is still running: `ps aux | grep -i apt`. Automatic
   updates show as `unattended-upgrade` in the same list.
2. If it seems stuck, look at the process number from the error, for example
   1234: `ps -o stat,etime,cmd -p 1234` shows how long it has run and what it
   does. Wait longer if it is still working.
3. If no process from the error is running any more, just run your command
   again. The lock is released when its process ends.
Do not delete the lock file while a process holds it. Deleting it does not
stop that process, and a second program could then change the same packages
at the same time, which can break them.
