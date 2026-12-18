# Loop prompt: skills 0.3.0

You are one iteration of a loop that rebuilds the Job Search OS skills as version 0.3.0. Nobody is watching: do not ask questions, do not wait for answers. Your memory between iterations is the repository: `docs/v0.3/TASKS.md`, the files and `git log`.

## Every iteration

1. Read `CLAUDE.md`, `docs/v0.3/SPEC.md` and `docs/v0.3/TASKS.md`. Run `git status --short`, `git branch --show-current`, `git log --oneline -10`.
2. The branch must be `v0.3-core`. If it is not, change nothing, say so and end the iteration.
3. If the tree is dirty, an earlier iteration was cut off: look at the diff, then finish that task or `git restore` its partial work. Do not start a new task on a dirty tree.
4. Take the first `- [ ]` task in `TASKS.md`. Do that task only. Read the files it touches before changing them; read the 0.2.0 text you are replacing (`git show v0.2.0:<path>`) so no rule that SPEC keeps is lost.
5. Run `scripts/validate` and `scripts/pii-scan`. Fix what they report. Count words with `wc -w` against the limits in SPEC section 4.
6. Tick the box. Commit the task and the tick together: `feat(skills): …`, `docs: …`, `chore: …` or `test: …`, one short imperative line, ending with the attribution line from your instructions.
7. Run `scripts/accept-v03 | tail -5` and report: the task done, the next task, the number of failures left. Then end the iteration.

## When no `- [ ]` task is left

Run `scripts/accept-v03`. Fix each failure in its own commit. When it exits 0, or when every remaining failure is explained by a `- [!]` task that waits for the owner, write a short summary (what was built, what is blocked, what the owner must check from SPEC section 12) and output exactly:

`<promise>V030 LOOP DONE</promise>`

Output the promise only when that statement is true. Never output it to get out of the loop.

## Rules that hold in every iteration

- **Local files and git only.** Never call Gmail, Calendar, Drive, Sheets, Docs, Apollo, browser or scheduling tools. Never send, post, publish or schedule anything. The owner's Google files are off limits. Scenarios are written, not run: `result: not run`. Eval cases are written, not run: never call `claude plugin eval`, it spends the owner's money.
- **Git.** Commit on `v0.3-core` only. Never push, never open a pull request, never create, move or delete a tag, never rewrite history, never switch branches.
- **Do not edit** `docs/v0.3/SPEC.md`, `docs/v0.3/PROMPT.md`, `scripts/accept-v03`, `.gitignore`, or anything outside this repository. Do not read skills or plugins outside this repository.
- **Safety invariants** (SPEC section 9) are never weakened to make a task easier or a word limit fit. If a limit and an invariant collide, keep the invariant, mark the task `- [!]` and explain under "Needs owner".
- **No channel is marked `tested`.** Only the owner does that, after running the scenarios.
- **Nothing personal.** Invented people and companies, `example.com` addresses. If `scripts/pii-scan` flags something, remove it; never add to its allow-list to pass.
- **When SPEC is silent:** if the matter is safety, scope, or something the user would send or lose, mark the task `- [!]`, write the question under "Needs owner", and go on to the next task. Otherwise choose the simpler option and write one line under "Decisions made by the loop".
- **Skills are instructions for an agent:** English, imperative, short. Say each rule once, in the file that owns it; other files point to it. Do not explain the history of a rule inside a skill.
- **A failing check is never silenced.** Do not delete or loosen a check in `scripts/validate` or a scenario to make it pass. If a check is wrong, say why under "Needs owner".
- **One task per iteration.** Do not start the next task, even if the current one was small.
