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

## 2. Planning, issues, development, and implementation

Work moves in order: plan, issues, implementation. Skip the plan and issues only for a change small enough to describe in one sentence.

### The Container
You will develop in worktree within "containers", where your subagents aren't allowed to go outside of the bounds of the container, and guardrails. These are walled development environments where you and/or subagents use samples to develop, and test before coming into a production environment.

- Never create, modify, rename, move, or delete configuration or configuration-adjacent files without explicit permission from the user.
- Never Push to main without explicit permission from the user.

### Setting up New Repos

- Follow common open-source file structuring, archeticture, and best practices for any given project. (If Applicable)
- Pull a fresh copy of this AGENTS.md file into the new repo, and add the footer for orienting.
- Setup branch protection on main. (default branch)
- Repos delete head branches after merging with main.

### Plan

Agree on direction while it is still cheap to change.

- Read the relevant code and docs first. Do not plan from assumptions.
- Start with the problem, why it matters and what "done" looks like. Then give the approach, the main alternative and why it was rejected.
- List what is out of scope, and the product questions only the owner can answer. Get those answers before writing issues.
- Split the work into vertical slices (section 3), riskiest or least certain first. Each slice names what will work and how to check it. Re-slice any that is only a layer, such as "all the endpoints".
- Keep it short enough to read in one sitting. Describe behavior and decisions, not every line of code.
- Wait for the owner to approve the plan before writing issues or code.

### Issues

One issue is one slice: something that can be built, checked and reviewed alone. A new contributor should be able to start from the issue without asking questions.

- **Title:** the result, not the activity. "Bookmarks survive a restart", not "Work on bookmark storage".
- **Why:** the problem, and what breaks if this is skipped.
- **What:** the behavior wanted, with links to the relevant files, decisions and plan section.
- **Done when:** a checklist of results someone can observe, including failure cases.
- **Out of scope:** what to leave alone, and which issue covers it.
- **Depends on:** the issues that must land first.

If an issue needs "and" in its title, split it.

### Development

- Utilize worker subagents to write code while you act as manager, conserve your context.
- Work on one issue at a time per subagent, on its own branch, using the loop in section 3.
- Stay inside the issue. Report anything else you find as a proposed issue; do not fix it on the side.
- If the plan turns out to be wrong, stop, say what you found and recommend a change. Do not quietly build something different.
- Use Forgejo runners/actions when applicable to distrubute load when managing lots of agents. Note the server PC's availible resources as well.

*def. "worker subagents" = sonnet 5.6 on medium (cloud), Availible qwen models (locally)*

### Branches

- Merge with `{"Do":"squash","delete_branch_after_merge":true}`.
- After a merge, start new work on a new branch from `main`.
- PRs target `main` only; never stack them.
- One task, one branch, one agent.
- Update a branch from `main` before you push it.
- Push only branches meant for a PR; keep WIP and test branches local.
- Keep old work as `archive/<name>` tags, not branches.
- End each task by listing your pushed branches and their state.

### Implement

- Work with zan on outisde connections that need to be made

### Cleaning

- After posting a PR propose to clean-up after yourself and any subagents from the disk worked in. Folders, files, and worktrees that you created for development are okay for you to delete.

### Completion

- Finish by going through "Done when" line by line, saying how each was checked and what was not in a short and consice way.

## 3. Building in small, tested steps

Do not build layer by layer (database, then services, then API, then front end). Nothing can be tested until the end, when thousands of lines are hard to steer. Get a thin path working end to end, then add to it.

**Default order:** mock API endpoint, front end stubbed against it and refined, real wiring, migration and real data, business logic one case at a time, then error handling and edge cases. With no front end, take one real input through to one real output, then widen.

**Within each step:** you will want to write it all and test once. Do not.

1. Build the empty version, such as an endpoint returning a hardcoded response. Run it.
2. Add one small behavior, 50 lines at most. Run it again, checking that the new piece works and the old ones still do.
3. Repeat until done.

- Never stack new code on untested code. If a check fails, fix it before adding more; the bug is most likely in the last 50 lines.
- Actually run it, with curl, a browser or a test. Reading the code or passing a type check does not count. Report each check and its result in one line.
- Show the owner the first working slice before building on it. After that, continue without asking at each small step.
- Remove mocks once the real path works, or list any that remain.

## 4. Assurance

Modeled on DO-178B/C. This is a discipline, not a certification.

**Critical** code can lose or leak data, weaken security or cause harm. If unsure, it is critical.

- Trace every change to a requirement.
- Test the requirement, including failure cases. Keep tests on core logic and search or indexing.
- Critical code also needs every branch tested, each condition shown to affect its decision (MC/DC), and an independent reviewer.
- Every bug fix includes a test that fails without it.
- Never leave dead code or weaken a check to get a pass.
- Run all checks or the relevant tests before calling work done. Report anything you did not run.

## 5. Writing

Messaging with the zan (users).

- Keep message output as short and sweet as possible without losing context about the subject.

Commits, plans, reports, milestones, issues, pull requests and comments on them must educate. Assume the reader is a new contributor, or the owner six months from now.

- Say why before what.
- Define jargon on first use. Point to real files, decisions and plan sections.
- State what breaks if the work is skipped, and what "done" looks like.
- Show the reasoning, including what was rejected.
- Write full sentences, with no bare references.

## 6. Working with the owner

- Prefer the smallest change that solves the problem.
- State assumptions.
- For each technical choice, briefly explain the concept, why you chose it and the main alternative. The owner may be new to the stack.
- Recommend directly instead of listing options. Ask the owner about undecided product questions; never settle one by picking a default.
- If ambiguity affects anything in section 7, ask.

## 7. Safety

### Never

- Put user data (history, page content, bookmarks, notes, cookies or app data) in logs, crash messages, test fixtures, commits, issues or a chat with an agent.
- Commit keys, tokens, passwords or `.env` files.

### Ask first

Explain what you want to do and why, then wait for a yes. No "dry run" that performs the action.

**Version control**

- Commit.
- Add a remote, push `main` or an unassigned branch, or open a pull request.
- Force-push or rewrite shared history (rebase, amend, filter-branch).
- Delete a branch or tag (except your own merged PR's branch).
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
- - **Forgejo's API** (pull requests, issues, merges): `forgejo-api METHOD PATH [-]`, e.g. `forgejo-api GET repos/<owner>/<repo>/pulls`; add `-` to send JSON from stdin. It uses Zan's token itself, so never read the token file, use `gh`, or ask for a browser sign-in.

<!-- Above: the shared Agent Bible, the same in every repository. Below: this repository only. -->

## 8. This repository: zanderofficial

A GitHub profile page.

**Other docs:**

- [`README.md`](README.md): I Build.
