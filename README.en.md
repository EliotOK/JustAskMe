# JustAskMe

[中文（默认）](README.md)

JustAskMe provides structured questions through MCP form elicitation, together with
AskWithCard, an implicit skill that routes necessary questions through interactive
cards without increasing how often Codex asks, plus DiscussWithMe for involving the
user in consequential decisions and returning to execution once the next step is clear.

## Install

Prerequisites: Codex CLI (or Desktop with its CLI available), Node.js >=20.11.0,
Python >=3.10, and Git. Python 3.11+ is needed to inspect multiline TOML configuration.

```powershell
git clone https://github.com/EliotOK/JustAskMe.git
cd JustAskMe
.\Install.cmd
```

On macOS/Linux use `python3 install.py`; this revision's automated validation ran
on Windows, so other platforms still need real-machine acceptance testing.

If an earlier plugin, manual MCP registration, or matching skill conflicts:

```powershell
.\Install.cmd --migrate
```

The installer is self-contained. It stages and checks the packaged server before
registration. It also maintains a marked routing rule in the user-level
`$CODEX_HOME/AGENTS.md` (default `~/.codex/AGENTS.md`) so necessary questions
prefer cards. Repeat installs update only that managed block and preserve all
unrelated user instructions. It preserves recovery backups under
`$CODEX_HOME/just-ask-me-backups/` (default `~/.codex/just-ask-me-backups/`),
archives matching skills outside discovery directories, and preserves unrelated
marketplace entries. On failure it attempts to restore files and registrations;
any recovery failure is reported with the backup location. Legacy source files
remain available. Existing manual MCP entries in a configuration with multiline
strings require manual migration before running the installer.

Open a new Codex task, call `human_input_status`, and then ask a sample question.
A successful status check reports negotiated capabilities; actually submit a
question to verify the UI.

## Tools and discussion

- `ask_choice`: choose an option, write a reply, or submit both on the same card.
  Set `allow_free_text: false` to require a preset option.
- `ask_confirm`: submit yes/no.
- `ask_text`: submit text.
- `ask_multi_select`: select a bounded subset.
- `human_input_status`: inspect capabilities and configuration.
- `check_for_updates`: ask “Check JustAskMe for updates” to compare your installed version with the latest stable GitHub release and get its link. The check runs on demand.

A text-only choice reply returns `discussion`, with no selected option. The agent
must interpret the text: answer clarification requests first, or adopt an explicit
written decision. `answered` submissions must also be read together with any text
qualifications. Cancellation, timeout, and missing answers never constitute approval.

Use `$discuss-with-me` to enable discussion during work. The skill asks about
meaningful decisions and proceeds when sufficient information is available.

Native forms depend on client support. `HIM_FALLBACK=return` hands the question
back for chat; `http` enables a temporary browser form; `off` returns an error.
The default server timeout is 300 seconds, but client limits can end a call sooner.
System notifications depend on Codex and OS settings and are not guaranteed.
HTTP validation errors keep the form open so the user can correct their input.

## Validate

```shell
npm ci
npx playwright install chromium
npm run verify
```

This runs TypeScript checks/builds, protocol tests, the packaged server smoke test,
isolated installer tests with a simulated CLI, and real Chromium form tests.
Real Codex installation, native UI, long waits, and notifications still require
host acceptance testing. See [VALIDATION.md](VALIDATION.md) for recorded results.

The [custom license](LICENSE) permits commercial use. Only Anthropic, PBC needs prior written authorization from the copyright holder to use covered material, directly or through others acting on its behalf, for commercial AI training, knowledge distillation or other model improvement (including fine-tuning). Independent use by its customers is unaffected. Third-party terms remain in effect.
