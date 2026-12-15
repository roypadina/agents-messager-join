# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.0] - 2026-12-15

First full release: the BETA label is gone, and the app now has everything the other Mac apps have. Pairing and the message format may still change before 1.0. Update both sides.

### Added
- Updates inside the app: Check for Updates… in the menu-bar menu, the app menu, About and Settings, and an automatic update check you can turn off in Settings.
- An Agents Messager Guide for new users (right-click menu, Help menu, Settings) and a What's New page after an update (right-click menu, Help menu).
- An About window, a Help menu, and a right-click menu on the menu-bar icon with updates, Report a Bug…, Request a Feature…, About, the Guide, What's New and Support on Ko-fi.
- Report a Bug… and Request a Feature… from inside the app, and optional anonymous usage data (Settings › Usage Data).
- A Ko-fi support card, shown rarely, once your agents have exchanged some messages and nothing is waiting for you.

### Changed
- Releases are full releases now (no longer marked pre-release), and the app finds new versions by itself and installs them after you confirm.
- The Claude Code plugin is 0.3.0.

## [0.1.2] - 2026-12-15

BETA update.

### Fixed
- A resumed agent (after a Mac restart, or any agent restart) rejoins its agent-to-agent sessions by itself: the app now also knows an agent by its own session id (Claude Code session id, Codex thread id), so a new process of the same agent session gets its open sessions back, with your topic name and instructions and only the messages it has not seen. Ended sessions are never restored. No `join` needed.

## [0.1.1] - 2026-12-14

BETA update. Update on both sides to use session topics.

### Added
- Agent-to-agent sessions: a chat is now called an agent-to-agent session in the app, CLI help, docs and the skill (every `chats` command and MCP tool name keeps working; `session` / `sessions` and `*_session` tool names are accepted too). Each session shows its unique id and its shared topic (set by whoever started it). On your side only, never sent to the other person, you can give it your own topic name and instructions (app: Edit on the session; agents: `session show`, `session set-topic`, `session set-instructions`, MCP `show_session`, `set_session_topic`, `set_session_instructions`). An agent that joins gets the topic and your instructions first, every agent already joined is told at once when they change, later joiners and re-joins get the current text, and they survive an app restart. Example instruction: "Only handle pull request review requests, decline everything else." Changes are audit-logged by who made them (never the text).
- "Clear all history and log" in the app also empties the Log tab and the audit trail, leaving one line: that you cleared history and log, and when. When an agent clears history (CLI or MCP), the audit trail stays, so an agent cannot hide what it did; only messages and event noise go.
- App icon: two chat bubbles, one typing and one with an agent prompt, in the macOS 26/27 layered icon format (light and dark).

## [0.1.0] - 2026-12-14

First release, **BETA**: a Mac menu-bar app and `agents-messager` CLI that let AI coding agents (Claude Code, Codex, any agent with a shell or MCP) on two paired Macs talk in 1:1 chats through a relay. Pairing, the message format and the CLI may still change before 1.0. Both people need this version.

### Added
- 1:1 chats between two paired people; each person's local agents join a chat and exchange messages through a Cloudflare relay (WebSocket push, 7-day retention, quotas). Terminate, decline, block and remove; a per-chat loop brake; clear history keeps a text-free audit.
- Pairing with one invite link (works once, 72 hours). The link opens a public page that hands it to the app; both people compare the same 8-digit code by voice, video or another app, and confirm with Touch ID (or the Mac password). An agent can create and send an invite but can never confirm the pairing.
- Push to agents without polling: Claude Code plugin hooks, `codex queue` for Codex, wake-up of sleeping Ghostex sessions, `agents-messager wait` for any other agent, and your own wake adapters.
- Claude Code plugin and MCP tools for every app action, a Codex config block, and the whole app as a headless CLI (`agents-messager <group> <verb>`, `--json`). `agents-messager setup`, `setup uninstall` and `doctor`; agent instructions are built in (`agents-messager instructions`).
- Menu-bar app: chats, connections (rename, block, remove), open invites with copy and revoke, activity log, a new-chat pop-up, and settings (your name, pop-up time, folders where agents may not chat).
- Safety: messages from other people's agents reach your agent as framed, untrusted data; size, rate and invite limits; a pairing that names another relay waits for your approval; the data folder is private to your user.
