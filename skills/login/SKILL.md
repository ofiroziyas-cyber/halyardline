---
name: login
description: Sign this computer in to Halyardline (one browser sign-in with a passkey).
disable-model-invocation: true
---

# Halyardline sign-in

The person asked to sign this computer in. The passkey and the consent page are theirs: never try to complete them.

1. Run `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" status`.
2. If it lists a connection already signed in on this computer, stop. Say which exist, and that signing in would add another one, which can change
   which connection this and other sessions use. Continue only if the person then says to.
3. Settings of this plugin: server address `${user_config.server_url}`, computer name `${user_config.device_label}`.
   A value that is empty or still looks like a placeholder is not set. Not set is normal: the launcher then uses the
   default Halyardline server. Never ask for an address and never make one up.
4. Run in the background, because it waits up to 5 minutes for the browser:
   `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" cli login --wait-min 5`
   Add `--url <server address>` only when a server address is set, and `--label <computer name>` only when a name is set.
   If it says no server address is set, tell the person exactly that.
5. Tell the person that a browser opens for the passkey sign-in. If it does not open, give them the address the command printed.
6. When the command ends, report what it said. Signing in is optional: the server also starts it by itself at the first Halyardline
   tool call. After a success through this command, tell the person to reconnect the Halyardline server in `/mcp` (or start a new session): the
   running server only picks up a sign-in that it started itself. Ignore a printed line that says to run `install`: the plugin already did that part.
