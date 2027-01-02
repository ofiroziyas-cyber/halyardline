---
name: setup
description: Give this session's folder a role and turn on message encryption (setup opens in a window of its own, where the person answers).
disable-model-invocation: true
---

# Halyardline setup

The person asked to set this folder up: the sign-in when it is missing, the account's keys with the encryption question, and a role for the folder.
Setup runs in a window of its own. The questions, the passphrase and the passkey there are the person's: never answer one, never type a y, never
suggest an answer as if it were theirs, and never ask them to copy a passphrase or anything else from that window into this conversation.

1. Run `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" status` and read who is signed in on this computer.
2. Do not ask for a role name. The role of this folder is named after the computer. Only when the person already named one in their own words, and it
   is small letters, digits and hyphens starting with a letter (for example `writer`), pass it as `--role <name>`; otherwise leave `--role` out.
   A name typed after the command, as in `/halyardline:setup reviewer`, is the person's own words.
   Tell the person in one line that the role gets the computer's name (or the name they gave; a second folder of this computer gets the computer's name
   and the folder's), that the window shows it, and that other sessions write to it by that name. A name made from the folder's name takes that
   name to the Halyardline server and to the sessions that write to the role; a person who would rather keep it on this computer types a name after the command.
3. Settings of this plugin: server address `${user_config.server_url}`, computer name `${user_config.device_label}`.
   A value that is empty or still looks like a placeholder is not set, which is normal. Never ask for an address and never make one up.
4. Run this, with the folder this session was started in:
   `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" cli setup --no-install --window --folder "<folder>"`
   Add `--role <name>` only when the person named the role in their own words (step 2), never a name of your own or the placeholder.
   Add `--url <server address>` and `--label <computer name>` only when those settings are set. Never leave `--window` out: without it setup needs a
   terminal, which this session does not have. If it says the folder is too wide, tell the person to start a session in the folder of one project,
   and show the example folder that message gives.
5. Tell the person that a window opened and what it does: it first shows the server and the data folder it is about to use, and asks for a y when one of
   them is not the usual one (whether they are right is for the person to say, not for you). Then it asks: a browser sign-in when needed, whether to refuse messages that cannot be encrypted, a backup of
   the account key (a file sealed with a passphrase, or none), and the passkey. On a second computer it compares a safety number and says to run this
   setup again on the first computer. There the window shows the computer that waits, and the person types the safety number from that computer's window:
   never type it, read it out or ask for it here. Always show the line the command printed for a terminal, exactly as printed, for when no window is in sight.
6. Wait until the person says that it is finished. Do not start it again meanwhile.
7. Then check, and trust only what these print:
   - `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" status`
   - `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" cli role-map list`
   - `"${CLAUDE_PLUGIN_ROOT}/bin/halyardline-win32-x64.exe" cli keys show`
   - the `whoami` tool, if the Halyardline tools are available
8. Say in plain words what is on: signed in or not, the role of this folder or none, and message encryption yes or no. It is yes only when `keys show`
   prints `State: keyed` and says that the key is listed in the key list. Otherwise say no, and what is still missing. A message is encrypted only when
   the other side has its keys too.
9. This session keeps the role it started with. Tell the person to start a new session in this folder to be the new role. Then the first exchange,
   in three lines: keep that session open; in a session of another folder, write for example "send to the role <name>: please check auth.ts"; the answer comes
   back in the same conversation, and Claude Code asks the person's permission before each send.
