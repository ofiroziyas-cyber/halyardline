---
name: status
description: Show what the Halyardline plugin has on this computer (built files, sign-in, connection, leftovers of a manual install).
---

# Halyardline status

1. Run `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" status`. It reads local files only and changes nothing.
2. If the Halyardline tools are available, call `whoami` too.
3. Report both in plain words. If a manual install is still present, say that it would run beside the plugin and name what was
   found. Do not remove anything yourself.
4. If permission rules are missing, show the person the lines and the file exactly as printed. Never add them yourself and never
   edit a settings file: only the person grants permissions.
