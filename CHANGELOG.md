# Changelog

Changes to the plugins in the `uehaj-marketplace` marketplace. Versions are the plugin version in
`plugins/<plugin>/.claude-plugin/plugin.json` (kept equal to the entry in `.claude-plugin/marketplace.json`).

## [Unreleased]

### Changed
- uehaj 0.8.0: `rattle-intent` can draw the contract for people who do not read the formulas: the answers the contract
  allows, found by searching a copy of its formulas in a short program and not from the body, with the searched range
  and the cases that were checked against the Rattle formulas. The new
  `references/figures.md` has the rules and suggests figures for nine contract patterns. Concrete cases now include a
  chain of calls when an answer feeds the next call, answers may be a set or a property, and, when a dialogue is
  possible, people are asked for the expected answer before they see what the contract allows.
- decision-pane 0.1.7: the README is in English (`README.md`) and Japanese (`README.ja.md`); the empty pane's setup
  hint in English points to the English section, "What to add to CLAUDE.md".

### Fixed
- uehaj 0.7.2: `rattle-intent` first checks that the proof is in force (`proved = False`, `unproved`, added axioms);
  a broken body that still builds no longer counts as a weak contract without a concrete wrong answer; the build
  script stops instead of overwriting an existing copy and keeps the build's exit code; the `.dev` command runs; and the
  request text is not sent to an outside service without permission.
- uehaj 0.7.1: `rattle-intent` no longer reads a failed proof between two contracts as a verdict; it asks for a concrete
  value that keeps only one of them.
- `run-interactive`: a working directory or `--log` path with spaces no longer breaks the command it runs in the
  other pane.

### Added
- uehaj 0.7.0: `rattle-intent`, which checks whether a proved Rattle contract matches the request, and reports the
  evidence.
- CI (`.github/workflows/check.yml`): `scripts/check-versions.py` (each plugin's version in `marketplace.json`
  equals its `plugin.json`), the gh-issue-map tests, `claude plugin validate`, the decision-pane tests.

## [decision-pane 0.1.6] - 2026-11-07

### Added
- `decision-pane`: ↩ Reopen on each settled card puts the item back to `- [ ] text`, dropping its `(承認 …)` and
  the `- 選択:` line an option button added; other child lines stay.

## [decision-pane 0.1.5] - 2026-11-07

### Added
- `decision-pane`: options. A child line `- (a) text` under an open item shows as a button; pressing it settles
  the item as OK does and adds the child line `- 選択: (a) text`, so the AI reads which option was chosen.

## [decision-pane 0.1.4] - 2026-11-07

### Fixed
- `decision-pane`: a `decisions.md` that is a link is never read, also in the working directory when the walk
  stops at the repository root (0.1.3 checked links only above it), and OK, Hold and comments look at the file
  again just before they write and leave a link or non-file alone.

## [decision-pane 0.1.3] - 2026-11-07

### Fixed
- `decision-pane`: the upward search for `decisions.md` stops at the repository root (the first folder with a
  `.git` directory; a worktree's `.git` file does not stop it) and takes only a regular file, not a link. Outside
  a repository it reads the working directory's own. 0.1.2 walked up to 12 folders and could read, and on OK
  write, a `decisions.md` above the repository (flagged by the security review).

## [decision-pane 0.1.2] - 2026-11-07

### Fixed
- `decision-pane`: the pane reads the nearest `decisions.md` at or above the working directory, so a session that
  cd's into a subfolder or a worktree inside the repository still shows the repository's list (it showed
  "nothing open"). OK, Hold and comments write to that same file.

### Changed
- `decision-pane`: the pane speaks English or Japanese: Claude Code's `language` setting when `/config` has
  one, else `LC_ALL` / `LANG`, else English. The marks it writes into `decisions.md` (承認, 保留, コメント, 回答)
  stay Japanese in every language, so existing files and CLAUDE.md sections keep working.

## [decision-pane 0.1.1] - 2026-11-07

### Changed
- `decision-pane`: the README says how a change reaches the AI (Claude Code attaches the diff of a file the AI
  read with the Read tool to its next turn; no separate watcher exists) and gives the CLAUDE.md section the pane
  needs, so an install does more than draw an empty pane.
- `decision-pane`: with no `decisions.md` in the working directory, the empty pane says a CLAUDE.md section is
  needed and where it is; the plugin's description says so too, where `/plugin` shows it before install.

## [uehaj 0.6.1, decision-pane 0.1.0] - 2026-11-07

### Fixed
- `uehaj` 0.6.1, `sys1grep` skill: regex terms are written `-P '/RE/'`, not `-e '/RE/'`, which sys1grep 0.5.0
  refuses (uehaj/sys1grep#244, uehaj/sys1grep#132).

### Added
- `requirements-tool` 0.48.0: a new plugin. Requirements kept as one markdown file each (YAML frontmatter), implicit
  requirement detection on every prompt (a `UserPromptSubmit` hook and the `requirements-loop` skill), deterministic lint /
  tree / guided-review / document CLIs with no dependencies (Node 23.6+), a local review server that writes verdicts back
  to the records, and `/req-init`. Texts are in Japanese. Imported from the author's own repository as a fresh copy of
  the plugin files only; its history and self-hosted requirements are not part of this repository.
- `decision-pane` 0.1.0: a pane of the open items (`- [ ]`) in `decisions.md`. ✔ OK marks an item
  `- [x] ... (承認 YYYY-MM-DD HH:MM)` and moves it to a folded settled section; ⏸ Hold marks it
  `- [~] ... (保留 ...)` and folds it into a held section, from which ▶ Resume reopens it; a comment is added as an
  indented `- コメント` line and the item stays open for the AI to answer (`- 回答:`) and refine. Cards are colored
  and marked by whose turn it is. The counts show on the status line; `/decisions` opens the pane. No model calls.
- `uehaj` 0.6.0: `hatena-x-comment-refine`. Rewrites Hatena Bookmark comments on x.com bookmarks as
  `[tag][tag] summary`. Reads the bookmark list from the user's RSS feed with a same-origin `fetch` in a
  b.hatena.ne.jp tab (verbatim, no summarizing model in between), reads each post with `get_page_text` in a
  separate tab, shows a table of drafts for approval, then fills the entry page's inline edit form by script and
  presses the site's own save button (stops if "post to Twitter" is checked; never reads the form's hidden token).
  Ends by re-reading the RSS feed and comparing tags plus comment with the approved drafts, exact match.
  Typing through the screen is kept as a fallback, with its known traps.
- `uehaj` 0.5.0: `coordinator`, invoked by hand (`/uehaj:coordinator [N]`). This session becomes a coordinator that
  writes no code: it opens N worker sessions (default 3) through herdr, `claude --bg`, or by asking the user, hands
  each the worker prompt in `references/worker-prompt.md`, and from then on assigns issues and PRs over SendMessage,
  answers the workers' questions (design details, priority, order) or brings them to the user (breaking public API,
  paid measurements, reversing an owner's decision, merging an outside contributor's PR), and has a separate subagent
  review each PR before merge. Conventions: address by name and fall back to the listed `name [ref]` when two
  sessions share a name; the first line says who and which PR or issue; a peer's message is never the user's
  approval; quote the user verbatim; one owner per branch and PR, and `gh pr view N --json state` before a push.
  State lives in `workdir/coordinator-state.md` (policy, owners, decisions taken, waiting on the user, budget) so a
  `/clear` or restart can resume. `references/launch.md` lists which ways of opening a session were checked against
  Claude Code 2.1.289 and which were not.
- `uehaj` 0.4.0: `gh-issue-map`. `tools/collect.py` reads a repository's issues and PRs with two paged GraphQL
  queries through `gh` (read-only, a hard page cap) and writes one JSON of facts only: blocked-by, parent,
  closing references, `Closes #N` in PR bodies, head / base branches, PR commits, cross-references.
  `tools/render.py` turns it into one self-contained HTML page with a table tab and a graph tab sharing the
  filters; the edges (`order` / `impl` / `stack` / `share` / `mention`, each with its source `api` / `text` /
  `name`) are derived in the page, not stored. `--branch-re` is a JavaScript regex and is checked with
  `new RegExp` in node when node is installed. A failing `gh` (not installed, not logged in, not in a repository)
  exits with gh's own message. Tests run on a fixture with no network.
- `uehaj`: `/uehaj:ri`, a short alias for `/uehaj:run-interactive`. Claude Code has no alias key in a
  skill's frontmatter, so the alias is a command file that invokes the skill with `$ARGUMENTS`.
- `uehaj` 0.3.0: `run-interactive`. A command that needs a human at the keyboard (`rm -i`, `git commit -p`,
  `git rebase -i`, an ssh password) runs in a herdr side pane wrapped in `script`, focus goes to the human,
  and `run-interactive.sh wait` returns when the wrapped command exits, with its exit code and the full log, keystrokes
  included. Run `wait` in the background and Claude resumes the moment the human answers, no "done" needed.
  Claude never answers a prompt itself. The log outlives the pane, so it can be collected after the shell exits.

### Changed
- `sys1grep`: the skill now fires on questions that ask for an interpretation ("what can be said from the WARN
  lines", "any trend", "sum it up") and reads the hits through `--summarize` instead of reading them itself.
  Measured against the previous wording on a 6,000-line log, 4 questions x 2 runs with Sonnet: the skill fired on
  6 of 6 runs of the 3 questions it should serve (previously 2 of 6) and on none of the question that shell pipes
  answer (a line count); mean cost per run fell by about 30% on the two interpretation / meaning questions and
  stayed level on the other two. Also:
  - for an interpretation of a whole set, pick the lines with a regex only (`--summarize --dedup -e '/WARN/'`): a
    meaning is a filter, and adding one dropped the minority lines from the summary;
  - `-a` / `-v` come after the `-e` or `-Q` they narrow;
  - a failed command whose last error names only the symptom: pipe its output in and list hypotheses of the cause
    (paused, switched, empty, fallback), with the symptom in `--summarize-prompt`, instead of asking why it failed;
  - runs `@uehaj/sys1grep@0.5.0-next.1`, which has `--summarize-prompt`, `--summarize-format`, `--max-cost`, `-y`
    and `--cached` (0.5.0-next.0 does not);
  - drops the "about 50 lines" break-even: an answer through `--summarize` costs no more than reading a few dozen
    lines.
- `sys1grep`: a known identifier, exception name or fixed string no longer sends Claude back to Grep. It goes into a
  regex term, `-e '/RE/' -a "meaning"`, which is matched locally with no request, so only the lines it holds for are
  asked the meaning; fewer lines sent and fewer read than Grep-then-Read. On SWE-bench Verified (30 issues, 37 runs)
  the previous wording never fired, because every issue names an identifier.

### Added
- `uehaj` 0.2.0: `sys1grep`, beside `/uehaj:semgrep`. It runs `@uehaj/sys1grep@0.5.0-next.0` (the renamed
  semgrep) through `npx`. Unlike `semgrep` it is model-invoked: Claude reaches for it on its own when a question
  is about meaning rather than a known string (why did it fail, which commit changed X, where is the key read),
  in place of Grep or reading the whole file. It chooses the deliverable first: `--summarize -Q` for an answer
  (the lines never enter Claude's context), `-n` for locations, and reads only `-C` context or a `sed -n` range
  afterwards. Covers `-g` for git commits, `--dedup` for machine logs, regex prefilters and auto-scope. Measured on
  this repository's git log (1,242 lines): 33,152 input tokens and $0.070 reading it whole, 1,272 tokens and $0.005
  through sys1grep, same answer. Key from `SYS1GREP_API_KEY` or `~/.config/sys1grep/.env`. `/uehaj:semgrep` is unchanged.
- `playground` 0.1.0: function-hook experiments drawing in a pane. `/img` shows a PNG, `/mandel`
  draws the Mandelbrot set, both through the terminal surface's `Image` element.

### Changed
- The marketplace is `uehaj-marketplace` (was `uehaj-skills`) and lives in `uehaj/uehaj-marketplace`
  (was `uehaj/skills`). Installed plugins carry the marketplace name, so an existing install is
  re-added: `/plugin marketplace remove uehaj-skills`, then add the new one.

## [0.1.7] - 2026-09-20

### Changed
- `semgrep`: after a match, do not open the whole target (that cancels the saving); read surroundings with `-C N`
  and only the remaining spots with a `sed -n` line range.

## [0.1.6] - 2026-09-20

### Changed
- `semgrep`: the first pay-off condition is now stated as "you can expect not to read the whole target after
  seeing the matches"; extract-lines tasks qualify, comprehension tasks do not.

## [0.1.5] - 2026-09-20

### Changed
- `semgrep`: step 1 now says when semgrep pays off (extract-lines task, vocabulary not greppable, more than a few
  dozen lines; break-even measured at about 50 lines) and to fall back to direct reading or grep otherwise,
  saying so in one line.

## [0.1.4] - 2026-09-20

### Changed
- `semgrep`: the git log example now folds each commit into one line with subject, body and changed file
  names (`git log --name-only --format='%x00%h %s %b' | tr ... | semgrep`). Subject lines alone miss commits
  whose subject does not mention what they changed.

## [0.1.3] - 2026-09-20

### Changed
- `semgrep`: back to explicit invocation only (`/uehaj:semgrep` or `/semgrep`); `disable-model-invocation: true`
  restored and the trigger conditions removed from the description. Evaluation showed the skill adds nothing
  when Claude picks it for tasks such as whole-codebase comprehension (same accuracy, about 50% more cost),
  so the user decides when to use it.

## [0.1.2] - 2026-09-20

### Changed
- `semgrep`: Claude can now invoke the skill on its own when the user asks to find lines by meaning
  (`disable-model-invocation` removed; trigger conditions moved into the description).
  When invoked without a slash command, the last user message is treated as the arguments.

## [0.1.1] - 2026-09-19

### Changed
- `semgrep`: arguments starting with `-` are passed to semgrep unchanged (`-r`, `-C 2`, `--level strict`, ...).
  If the user writes `-e` / `-a` / `-v` themselves, the expression is used as is.
- Marketplace renamed to `uehaj-skills` (install with `claude plugin install uehaj@uehaj-skills`).
- README: single-skill install via the skills CLI (`npx skills add uehaj/skills --skill semgrep -a claude-code -g`).

## [0.1.0] - 2026-09-19

### Added
- Marketplace `uehaj` with plugin `uehaj`.
- `/uehaj:semgrep`: grep by meaning via `@uehaj/semgrep`; falls back to `npx @uehaj/semgrep` when the CLI is not installed.
