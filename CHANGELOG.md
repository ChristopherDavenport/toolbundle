# Changelog

All user-visible changes to this library. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [Semantic Versioning](https://semver.org/); before v1.0.0 minor
versions may break the API.

## v0.0.5 - 2026-12-28

- **Breaking.** The module requires Go 1.26 (was 1.25), as openresponses
  does from v0.0.28. A module that requires this one has to declare Go 1.26
  too.
- Dependencies: agentskill v0.0.15, up from v0.0.14; agenttool,
  agenttool/mcpclient and agenttool/mcpserver v0.0.52, up from v0.0.32.

## v0.0.4 - 2026-12-05

- Dependencies: agenttool v0.0.29 to v0.0.32 (with `mcp`'s
  agenttool/mcpclient and agenttool/mcpserver), agentskill v0.0.12 to
  v0.0.14, and openresponses v0.0.17 to v0.0.22. No entry changes from
  the bump alone.

## v0.0.3 - 2026-11-03

- Fixed: `mcp` required agenttool/mcpserver v0.0.18, which serves no
  facts, so a tool's facts claim never reached an MCP client that takes
  the server's claims, and the client decided its calls by name (#3).
  It now requires v0.0.29, and a test serves a claiming tool to a
  client dialling with `mcpclient.WithClaims()`, so a selection that
  falls below v0.0.20 fails.
- Added: the `mcp` command serves the bundle's description as the
  server's instructions, the text the skill's frontmatter carries, so
  an MCP client finds the same guidance a model reading the skill does
  (#5). Before, the server gave none, and a client such as Claude Code
  found the tools by their names alone. `mcpserver.Options.Instructions`
  given to `mcp.CommandWith` wins. `Program.Description` carries the
  description to a command.
- Added: `<name> facts <command line>` prints what a call would touch,
  the tool's facts claim, without running it, so a host that reads the
  shell decides a bundle's call on what it touches as it would the same
  tool in process or over MCP (#4). The command is agenttool `cli`'s
  (`cli.Runner.Facts`, agenttool v0.0.29); a hidden tool answers it by
  name, as it runs. `help` and the skill mark each command whose tool
  makes a facts claim.
- Added: `export-skill` warns when it pre-approves a tool that makes a
  facts claim, since `allowed-tools` grants the command by name and a
  host that honours it runs every call without deciding it on what it
  touches. README's "What does not translate" says so.
- Changed: `facts` is a command of the program's own, beside
  `export-skill`, `version`, `help` and `schema`, so `Main` refuses to
  start a bundle with a tool or a `Command` of that name. A breaking
  change for such a bundle.
- Dependencies: agenttool, agenttool/mcpserver and agenttool/mcpclient
  (a test-only dependency of `mcp`) v0.0.29, agentskill v0.0.12 and
  openresponses v0.0.17. The usage `cli` renders, and so the skill,
  now gives exit status 4, an `--answer` that did not fit, and says
  how to answer a form with a note.

## v0.0.2 - 2026-10-07

- Added: `Bundle.Commands`, program commands of the author's own,
  recognised only as the first argument beside `export-skill` and
  `version` and left out of the skill. A `Command` runs with a
  `Program`, the bundle's name, version, visible tools and standard
  streams, after the startup checks and before the tools are closed.
  A command named as one of the program's own, as a tool or as another
  command is refused at startup.
- Added: the nested module `github.com/ChristopherDavenport/toolbundle/mcp`,
  whose `mcp.Command()` serves the bundle's visible tools over MCP on
  stdio through `agenttool/mcpserver`, so one binary is both the
  program and the server: `<name> mcp`. It is released with the root
  as `mcp/vX.Y.Z`, and the MCP SDK reaches only the programs that use
  it.
- Departs from
  [agenttool#71](https://github.com/ChristopherDavenport/agenttool/issues/71),
  which left an MCP mode out of v1 and spelt it `--mcp-stdio`: it is a
  program command, `mcp`, like `export-skill` and `version`, and it
  lives in a nested module rather than the root, so the root still
  never depends on the MCP SDK.
- Dependencies: `mcp` requires agenttool/mcpserver v0.0.18 and the MCP
  Go SDK v1.8.0; the root's are unchanged.

## v0.0.1 - 2026-10-07

- Added: `Main` runs a `Bundle` of agenttool tools as one program
  through `agenttool/cli`, with `export-skill <dir>`, which writes the
  Agent Skill that teaches a model to call it, `version`, and `--ask`
  for a person at the terminal. `Use` and `Uses` put tools in a bundle,
  with the options `PreApproved`, `Example`, `Stateful` and `Hidden`.
  The bundle's name, its skill, its tool names and its examples are
  checked at startup. This is the `toolbundle` part of
  [agenttool#71](https://github.com/ChristopherDavenport/agenttool/issues/71).
- Dependencies: agenttool v0.0.17, whose usage leads with flags and
  gives object fields and maps flags of their own, and agentskill
  v0.0.11.
