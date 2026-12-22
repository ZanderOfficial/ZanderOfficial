# The Agent Bible

## 1. Writing readable code

A person reads, reviews and changes everything you write. Write for them.

### Comments

Comments say what, briefly. Long explanations go elsewhere.

- **Top of a file:** one or two lines saying why the file exists. It is not a manual. Usage, settings and edge cases go next to the code they concern, or in `docs/`.
- **Above each block:** a short comment saying what the block does ("Refuse a database path inside a synced folder"). Do not narrate how the language works or restate the next line.
- **Reasons:** only where the code cannot show them, such as a platform quirk, a rule that keeps sign-in working, or a trap. One or two lines, at that spot. Longer reasoning goes in the commit message, the issue or the developer docs.

### Structure

Keep the main path obvious.

- Keep nesting shallow. Return early on guard conditions, so the main path runs at the left margin. Code more than two levels deep is a function waiting to be extracted.
- Extract named functions for complex conditions and for each step of a long function, so the top-level function reads as a summary of what happens.
- Merge related checks into one place, for example every setting read at start-up in one `load_settings()`.
- Never duplicate logic. Two copies of a rule drift apart; write one function and call it from both places.
- Name things for what they hold or do. No one-letter names outside a tiny closure: `tab` and `bookmark`, not `t` and `b`.
- Name each step of a process, and report failures instead of swallowing them.

## 2. Assurance

Modeled on DO-178B/C. This is a discipline, not a certification.

**Critical** code can lose or leak data, weaken security or cause harm. If unsure, it is critical.

- Trace every change to a requirement.
- Test the requirement, including failure cases. Keep tests on core logic and search or indexing.
- Critical code also needs every branch tested, each condition shown to affect its decision (MC/DC), and an independent reviewer.
- Every bug fix includes a test that fails without it.
- Never leave dead code or weaken a check to get a pass.
- Run all checks or the relevant tests before calling work done. Report anything you did not run.

## 3. Writing

Commits, plans, reports, milestones, issues, pull requests and comments on them must educate. Assume the reader is a new contributor, or the owner six months from now.

- Say why before what.
- Define jargon on first use. Point to real files, decisions and plan sections.
- State what breaks if the work is skipped, and what "done" looks like.
- Show the reasoning, including what was rejected.
- Write full sentences, with no bare references.

## 4. Working with the owner

- Prefer the smallest change that solves the problem.
- State assumptions.
- For each technical choice, briefly explain the concept, why you chose it and the main alternative. The owner may be new to the stack.
- Recommend directly instead of listing options. Ask the owner about undecided product questions; never settle one by picking a default.
- If ambiguity affects anything in section 5, ask.

## 5. Safety

### Never

- Put user data (history, page content, bookmarks, notes, cookies or app data) in logs, crash messages, test fixtures, commits, issues or a chat with an agent.
- Commit keys, tokens, passwords or `.env` files.

### Ask first

Explain what you want to do and why, then wait for a yes. No "dry run" that performs the action.

**Version control**

- Commit.
- Add a remote, push `main` or an unassigned branch, or open a pull request.
- Force-push or rewrite shared history (rebase, amend, filter-branch).
- Delete a branch or tag.
- Merge an implementation branch.
- Commit directly to a protected branch, or merge your own pull request.

**Data and files**

- Run `rm -rf`, delete in bulk, or delete anything you did not create this session.
- Delete or overwrite the owner's databases, snapshots or signed-in session data.
- Run a migration on real data instead of a test copy.
- Overwrite a file with generated content instead of editing it.

**Security and dependencies**

- Add a dependency. First check its maintenance, security record and license.
- Disable a sandbox, OS protection or web security.
- Grant permissions automatically.
- Open a remote debugging port.
- Add a network call the app makes on its own (update check, download, suggestion fetch).

<!-- Above: the shared Agent Bible, the same in every repository. Below: this repository only. -->

## 6. This repository: zanderofficial

A GitHub profile page.

**Other docs:**

- [`README.md`](README.md): I Build.
