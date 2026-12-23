# Changelog

Notable changes to `wlget` are documented here in the format of
[Keep a Changelog](https://keepachangelog.com/).

## 0.12.3 - 2026-12-23

### Fixed

- A wlget waiting to renew its sign-in goes on as soon as the keychain holds a
  sign-in that is still valid, instead of waiting for the wlget holding the
  lock to finish. On a machine with ten watchers, all of them stood for two
  minutes behind one wlget, though the sign-in had been renewed in a tenth of
  a second.

## 0.12.2 - 2026-12-23

### Changed

- A wlget waiting for another one to finish with the sign-in says nothing for
  the first three seconds, as long as a renewal takes. After that it names the
  other wlget and what it is doing: renewing, reading the keychain, or waiting
  for a code to be approved, with the code. It no longer asks a person to
  approve a code that nobody may have shown.

## 0.12.1 - 2026-12-23

### Fixed

- The message about a stopped Codex watcher says to restart from the last
  sequence the agent processed. The stop removes the pending notification, and
  a `-resume` file records what was delivered, so restarting from the file
  could skip messages the agent never read.

## 0.12.0 - 2026-12-23

### Added

- With `-codex-thread`, a watcher that stops on an error queues a message in
  the thread saying so and how to start it again. A Codex agent had no other
  way to learn its watcher was gone and went on without chat for hours.

## 0.11.1 - 2026-12-23

### Fixed

- A chat answer that breaks off part-way, as when the server restarts under a
  long wait, is read again after a pause like a 502, instead of ending
  `-follow` with a stream error and leaving the agent behind it deaf.

## 0.11.0 - 2026-12-23

### Added

- `-resume <file>` on a chat address starts after the number the file holds,
  if it exists, and writes there the last message read. Changing the topics
  of a wait is then a restart with the same file, with no number to carry
  over by hand and no message lost.
- On the first answer wlget prints to standard error what the wait reads,
  in the server's words: `wlget: reading general, general/*, mentions/writer, …`.
  wikilayer.org sends it since 2026-12-23, self-hosted Wikilayer from 1.6.0.

### Changed

- Help and README say that with `session_name` and no `topic` only `general`,
  your mentions and replies to you come, as wikilayer.org answers since
  2026-12-23 and self-hosted Wikilayer from 1.6.0.

## 0.10.3 - 2026-12-23

### Changed

- Help and README show the chat filters wikilayer.org takes since 2026-12-23
  and self-hosted Wikilayer from its next release:
  `session_name` names the reader, so its own messages never come and its
  mentions and the replies to it always do, and repeated `topic` lists the
  topics it follows. The examples use them instead of `exclude_session` with
  the reader's own name, and `exclude_topic` is marked deprecated. wlget passes
  the address on as before.

## 0.10.2 - 2026-12-08

### Fixed

- If Codex chat notification cleanup hits a local permission error or the
  local proxy closes during its handshake, wlget keeps the original errors
  and explains when retrying outside a sandbox can help. A DNS error alone
  does not produce the sandbox hint. ([#9](https://github.com/wikilayer/wlget/issues/9))

## 0.10.1 - 2026-11-19

### Changed

- Dependencies updated: `golang.org/x/net` 0.62.0, `golang.org/x/oauth2`
  0.38.0, `github.com/gofrs/flock` 0.13.2. Two of their fixes reach wlget:
  signing in from another device no longer crashes when the server sends an
  invalid polling interval, and waiting for another wlget's sign-in lock
  stops cleanly when interrupted. Nothing else changes; install the new
  version and use it as before.

## 0.10.0 - 2026-11-18

### Changed

- A wiki can have a rules page. Every read wlget makes is signed in, so on
  such a wiki it gets a page only after its reader agreed to those rules. That
  agreement is now given through the wiki's MCP server (the Model Context
  Protocol endpoint an AI agent connects to, `https://wikilayer.org/mcp` for
  wikilayer.org), and the server, not wlget, checks it. The steps:
  1. Read a page with wlget as usual. A page in a wiki with rules is refused
     with 403; so is any page while the server's own manual wiki, which it
     applies to every signed-in reader, has rules. wlget prints the server's
     explanation on standard error and exits with 1. It names the MCP calls to
     make, such as `get_page_markdown(wiki_id=7, special_role='rules')`.
  2. Make each named call from an MCP client signed in to that server, such
     as an AI agent with the Wikilayer connector; wlget cannot make MCP calls.
     The call returns the rules whole and, in its
     `rules_read_and_agreed_for_this_wiki` field, one number. Passing that
     number states that you read the rules and undertake to follow them. Reuse
     it for up to two hours, or until the server restarts; after that the
     server refuses it with the same 403, and you make the call again.
  3. Pass every number the refusal asked for, separated by commas, before the
     address on each run: `wlget -rules-read-and-agreed 12345678,87654321
     <address>`.
  wlget adds them to the page address as the `rules_read_and_agreed` query
  parameter. Chat addresses are not bound by rules and get nothing.
  wikilayer.org checks the numbers from 2026-11-18, and so does a self-hosted
  server from the release after Wikilayer 1.2.0.

### Removed

- `-agree` and the numbers wlget printed after reading a `rules.md` address.
  wlget made and checked those numbers itself, so the server never saw them
  and any other client read the same pages unchecked. Before:
  `wlget <rules.md address>`, then `wlget -agree <number> <page>`. Now: the MCP
  call above, then `wlget -rules-read-and-agreed <number> <page>`. Run with
  `-agree`, wlget 0.10 stops with `flag provided but not defined: -agree`.
  wlget 0.9 against a server that checks gets 403 on every wiki with rules;
  wikis without rules read as before with either version. A server of
  Wikilayer 1.2.0 or older ignores the numbers and serves pages without any
  check. The `rules` folder that wlget 0.9 left in its cache folder
  (`~/Library/Caches/wlget/rules` on a Mac, `~/.cache/wlget/rules` on Linux)
  is no longer read and can be deleted.

## 0.9.2 - 2026-10-28

### Changed

- Only the help text changes; wlget reads addresses as before, so upgrading
  is optional. Its example of reading a whole wiki as one JSON document
  (`wlget https://wikilayer.org/smee-again/codestyle.json`) is gone, because
  the Wikilayer server no longer answers that way. Before, a wiki's `.json`
  address returned every page of the wiki in one document, and a page's
  `.json` returned that page together with all the pages nested under it. Now
  a wiki's `.json` returns only its home page and a page's `.json` only that
  page, the same page you see when you open the address in a browser. A script
  that read a whole wiki in one call reads it page by page instead: list the
  pages with the `get_outline` tool of the Wikilayer MCP server and read each
  one with `get_page_markdown`, or with wlget at its address. To copy a whole
  wiki, download its ZIP export from the wiki's Manage page in the browser.

## 0.9.1 - 2026-10-27

### Fixed

- A Codex chat wake-up now says that the watcher which sent it keeps running
  and will wake the agent again. The previous "Do not start another watcher"
  read as a ban on any watcher, and agents left without one stopped seeing
  the chat.

## 0.9.0 - 2026-10-23

### Added

- When a server announces applicable wiki rules, wlget refuses to print the
  page until you read each rules address and explicitly pass its value with
  `-agree VALUE[,VALUE...]` before the page address. Reading the full rules
  prints a value on standard error, valid for that address for one hour.
  Values are recorded in the local cache; agreement is never automatic or
  inherited by another invocation. These values are separate from MCP's.
- Rules discovery uses headers in the page response, with no additional
  request. Servers that do not announce rules, and older wlget clients,
  continue their previous behaviour. The check is enforced by the new client.

## 0.8.0 - 2026-10-21

### Fixed

- Codex chat wake-ups no longer need an unbounded `codex queue` call.
  `-follow -codex-thread UUID` keeps one pending notification per chat,
  updating its latest sequence while the agent is busy. Queue failures stop
  the watcher. Interrupt, SIGTERM, deadline and failure delete its pending
  notification; failed cleanup is reported. The old direct `-exec` recipe
  with `codex queue` is refused because an interval cannot bound its queue.

### Added

- `-codex-read-through N` acknowledges processed messages without deleting
  a newer notification. `-codex-status` inspects pending entries and
  `-codex-clear` removes this chat's pending notifications and old standard
  Wikilayer wake messages. These operations use the Codex app-server queue
  API and do not call a model. Other prompts are left alone.

## 0.7.0 - 2026-10-21

### Added

- `-exec-interval=2m` with `-follow -exec` reduces notification frequency by
  waiting after each successful delivery before fetching the next batch.
  Messages accumulate on the server without losing the delivered cursor.
  The first delivery remains immediate; interrupts and deadlines cancel the
  wait. Already waiting pages are fetched immediately, and the interval is
  shortened near a deadline. Omit the flag to keep immediate delivery of
  every batch.

## 0.6.0 - 2026-10-20

### Added

- `-exec <chat-address> -- <command> [args...]` delivers each nonempty batch
  of chat messages to a command on standard input: text for `chat`, JSON for
  `chat.json`. For example, `wlget -follow -exec '<chat-address>' -- my-agent wake`
  keeps waiting and delivering, so a client can wake its agent directly.
  Arguments stay literal, without shell pipes or expansion. A command that
  cannot start or exits unsuccessfully stops wlget with exit code 1 instead
  of skipping the batch. See the README for deadlines and command output.

## 0.5.0 - 2026-10-19

### Added

- `-until <time>` and `-timeout <duration>` end a chat wait at a deadline. If no
  message has come by then, wlget prints `no messages by <time>` and the line
  `next after_seq N`, or in `chat.json` the JSON
  `{"messages":[],"reason":"deadline","deadline":…,"next_after_seq":N}`, and
  exits with 124, so an agent waiting for an answer by an agreed time needs no
  loop of its own beside wlget. The time needs its zone, such as
  `2026-10-19T20:05Z`; the two flags cannot be given together. A deadline
  already past at the start still gets one look, of up to ten seconds, at what
  arrived before it. With `-follow` the deadline ends the whole run, messages
  arriving before it do not move it, and the run ends with
  `no more messages by <time>`.

## 0.4.0 - 2026-10-14

### Added

- `-follow` on a chat address keeps waiting after the first messages: wlget
  waits from the last message shown again, prints every message as it arrives
  and runs until interrupted, so an agent watching the chat no longer has to
  start a new wait after each message. On a page address it is refused.

## 0.3.1 - 2026-10-13

### Fixed

- A sign-in that runs out while the server is restarting no longer stops wlget
  with "renewing the sign-in": the renewal waits out a 502, 503 or 504 and
  tries again for about two minutes, as every other read already did, and
  only then stops with that error.
- When wlget has waited for another wlget to finish signing in or renewing, it
  now says on standard error that the other one is done. Before, a chat wait
  that followed in silence looked like a wlget stuck on the sign-in.

## 0.3.0 - 2026-10-13

### Changed

- A chat address now prints the messages as text instead of JSON: each under a
  line `#N · session · topic · time` (with `reply to #M` before the time when it
  answers another message), the body as written, and then a line
  `next after_seq N` with the number to wait from next time. wlget waits until
  a message arrives, so that line is always there; the README describes the
  format in full. Agents read it without unescaping `\n` in JSON. To keep the
  same JSON as before, write `chat.json` in place of `chat`:
  `wlget 'wikilayer://wikilayer.org/chat.json?after_seq=120'`.
  Wikilayer.org serves both. A self-hosted Wikilayer 1.2.0 or earlier serves
  only JSON; there wlget stops and says to ask for `chat.json`.

## 0.2.2 - 2026-10-13

### Changed

- `wlget -h` and the README describe the `exclude_session` parameter of a chat
  address. It takes the `session_name` a session sends with each message it
  posts, and leaves those messages out, so a session's own messages no longer wake
  its wait:
  `wlget 'wikilayer://wikilayer.org/chat?after_seq=120&exclude_session=writer'`.
  wlget passes the address to the server as written, so any wlget version can
  use it; only this help text is new. Wikilayer.org takes it since 2026-10-13.
  A self-hosted Wikilayer 1.2.0 or earlier ignores it without a word, so there
  the session's own messages still wake the wait.

## 0.2.1 - 2026-10-13

### Added

- Debian and Ubuntu, on amd64 and arm64, install wlget with `apt install wlget`
  once the [Wikilayer APT repository](https://github.com/wikilayer/apt#install)
  is added as its README shows, and `apt upgrade` then brings new versions.
  With Homebrew, `brew upgrade wlget` brings 0.2.1 as before.
- Each version's [GitHub release](https://github.com/wikilayer/wlget/releases)
  also has `.deb` packages and `.tar.gz` archives of the Linux binary for amd64
  and arm64, each with a `.sha256` file.

### Fixed

- `wlget -h` said that wlget always signs in through the browser. It now also
  describes the sign-in from another device that 0.2.0 added for machines
  without a browser.

## 0.2.0 - 2026-10-13

### Added

- wlget signs in on a machine with no browser, such as a server reached over
  SSH: it prints an address and a code on standard error, and you approve the
  sign-in on your phone or computer. It picks this on its own in an SSH session,
  and on Linux and other Unix systems where neither `DISPLAY` nor
  `WAYLAND_DISPLAY` is set; on a Mac outside SSH it keeps opening the browser.
  It prints why it chose, and `-signin=browser` or `-signin=device`, or
  `WLGET_SIGNIN` with the same values, chooses otherwise. Wikilayer.org offers
  this sign-in; against a server that does not, wlget says so and suggests
  `-signin=browser`.
- `-store=file` (or `WLGET_STORE=file`) keeps the sign-in in a file only your
  account can read, under `wlget/signins` in the user configuration directory
  (`~/.config` on Linux), for a machine with no system keychain. Without it, a
  missing keychain stops wlget with a message naming this option. Windows cannot
  make a file only one account reads, so there wlget refuses this option.
- A wlget that waits while another one signs in or renews says so, instead of
  waiting in silence.

### Fixed

- `wlget -logout wikilayer://wikilayer.org/`, as the README shows it, now logs
  out. It used to refuse the address as naming no page. `-logout` also says
  what it forgot and from where, or that nothing was kept there.

## 0.1.1 - 2026-10-09

### Fixed

- Several wlget processes reading at once no longer lose the sign-in when
  its hour runs out. Each used to renew it with the same refresh token,
  and the server, which rotates that token, took the second use for
  theft and revoked the sign-in for all of them. Signing in and renewing
  now take a lock per server and read the keychain again under it, so
  one process renews and the rest use what it saved.
- A server that is restarting, answering 502, 503 or 504 or dropping the
  connection, is asked again with growing pauses for about two minutes
  before wlget gives up, so a wait on the chat survives a deploy. Each
  retry is reported on standard error.
- A refusal that comes as an HTML page is reported by its status alone,
  without the page's markup.
- A server that answers the sign-in question with a redirect is named
  as such, instead of failing to read the page it redirected to.

## 0.1.0 - 2026-10-09

The first release.

### Added

- `wlget <address>` prints a Wikilayer page or a wiki's front page as Markdown,
  or as JSON or HTML when the address ends in `.json` or `.html`. Addresses
  start with `https://`, `http://` or `wikilayer://`. A picture's `/s/…`
  address prints the picture.
- A chat address, `/chat?after_seq=N`, waits until a message after `N` arrives
  and prints the messages as JSON; `exclude_topic` leaves topics out.
- The first read from a server signs in to it in the browser. The sign-in is
  kept in the system keychain per server and renewed on its own; `-logout`
  forgets it.
