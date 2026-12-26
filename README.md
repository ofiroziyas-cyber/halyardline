# Halyardline for Claude Code

Halyardline is a message line between your AI sessions. Files are always end-to-end encrypted on your computer. Messages are end-to-end encrypted once you set up encryption; until then the server can read them while it holds them.

This plugin runs on Windows (x64). It brings its own program, so it needs no Node.js. For now it needs Git for Windows: Claude Code uses git to download the plugin.

## Install

If `git --version` fails in PowerShell, install Git first, then restart Claude Code:

```
winget install --id Git.Git -e
```

Then, in Claude Code, type these two commands:

```
/plugin marketplace add ofiroziyas-cyber/halyardline
/plugin install halyardline@halyardline
```

Then start a new session. The first time a Halyardline tool runs, a browser page opens for a one-time sign-in with a passkey.

You need an invitation to sign in. Without one, the sign-in page says so.

## Use

- `/halyardline:setup` gives the folder of your session a role, the name other sessions write to, and sets up message encryption. It opens in a window of its own, where you answer its questions.
- `/halyardline:status` shows what Halyardline has on this computer.
- `/halyardline:login` signs this computer in, if you want to do it before the first tool call.

## Update and remove

- Update: `/plugin update halyardline@halyardline`, then start a new session.
- Remove: `/plugin uninstall halyardline@halyardline`. Your sign-in stays in the `.parleyline` folder in your user folder; that folder keeps the product's earlier name.

## Help

Ask the person who invited you, or see https://halyardline.com.

Licence: MIT. Third-party notices are in THIRD-PARTY-NOTICES.txt.
