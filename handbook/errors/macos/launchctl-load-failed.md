---
title: launchctl can't load a service
match: 'Load failed: 5: Input/output error'
example: 'Load failed: 5: Input/output error'
links:
  - https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html
  - https://docs.brew.sh/Manpage
---

## Cause
`launchctl` could not load the service's `.plist` file.
Often the service is already loaded, or the `.plist` file is broken.
A wrong path or a duplicate `Label` inside the file can cause this too.

## Fix
1. Unload the service, then start it again:
   `brew services stop <name>` then `brew services start <name>`
2. Check the `.plist` file for errors: `plutil -lint <path-to-file.plist>`
3. Fix the file, then run `brew services start <name>` again.

Don't delete the `.plist` file to hide the error. The service will no longer start.
