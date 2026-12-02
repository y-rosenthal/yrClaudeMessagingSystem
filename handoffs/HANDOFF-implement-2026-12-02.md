# Handoff: implement the design of yrClaudeMessagingSystem (2026-12-02)

From: the Claude session that wrote the design in this repository on 2026-12-02.
To: a new chat in this repository. The owner reads the documents himself.

This file is a handoff. The design is `docs/DESIGN-v001.md`; read it in full first. Section 2 here holds the
owner's words: they are decided. Where a line is my reading or my recommendation, it says so.

## 1. What you are asked to do

1. Build the system that `docs/DESIGN-v001.md` describes, in this repository, in the order of its section 7
   (section 5 here gives a check for each step).
2. Stop after step 7 of that order. Step 8 (installing on the owner's computer, and section 6.2 of the design
   from its step 2 on) happens only at the owner's word, one step at a time.
3. Change no other repository at any time. What another repository must do is a written request to its own
   agent.

## 2. The owner's words (2026-12-02, in the design chat of this repository)

After he read the first draft of the design:

> There needs to be a way to keep this system in sync with changes to claude code itself. Add to the design a
> periodic check of the changes to claude code documented here: https://code.claude.com/docs/en/changelog .
> You can also refer to the original CHANGELOG.md on github here:
> https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md as this is the documents source of this:
> https://code.claude.com/docs/en/changelog.
>
> I would like nothing to be only on the user's computer. All skills/hooks/etc and data for this system should
> live in a repo (possibly this one) and be committed to git or live in a database or other publicly
> accessible data store. Storing data in git is probably preferable though if the volume isn't too much as
> that eliminates other dependencies.
>
> Please update the spec, commit and push. Then give me a handoff that I can use to tell another chat to
> implement the spec.

His earlier words (groups, a manager, an authority with limits, one agent chat in a repository at a time, a
central record, a log without text) are quoted in the design and in
`~/Dropbox/_yrAiCoding/yrS4/handoffs/HANDOFF-yrClaudeMessagingSystem-2026-12-02.md`, section 2. Read
that file too. It is in another repository: read it, change nothing there.

## 3. The questions that he has not answered

The design ends with 20 numbered questions, each with a recommendation. He asked for this handoff without
answering them one by one. My reading, not his decision: he wants the build to start, with the
recommendations as the working design. So:

- Build with each recommendation as the default. Do not record a recommendation as his decision, in any file.
- **In your first reply, give him the questions of the table below that block an early step, with their
  full text and the recommendation, numbered as in the design.** Build what does not depend on them while
  you wait.
- If an answer differs from the recommendation, change the design document first (a new version of the
  file), then the code.

| Question (number in the design, short text) | What depends on it | Build before the answer? |
|---|---|---|
| 3. Which git repository holds the data: (a) a private one of its own, (b) this one, (c) the manager's | Only where the real data goes. The code takes any git repository | Yes. Test with throwaway repositories |
| 4. May `yrcms` commit and push the data repository by itself? | The background push | Yes; the push is one function behind a setting |
| 17. The name `yrcms`; Python 3 with the standard library only | Every file name; the language | **No. Ask first.** |
| 18. The licence (mine: MIT) | The file `LICENSE` | Yes; add the file when he answers |
| 19. Set this repository up with `yrProject.sh`? | Who writes `AGENTS.md` and `.claude/` here | **Ask first.** If yes, he or the yrProject agent runs it; then add this repository's own rules outside yrProject's blocks |
| 8. The wall: refuse across groups; a permission prompt for a session in no group | The hook `pre-send` | Yes; test the "ask" answer first (section 6) |
| 9. A header on every message; recorded before sent; the hook refuses otherwise in the mode `on` | The hook `pre-send` | Yes |
| 20. The weekly check of the changelog | Step 7 of the build | Yes |
| 1, 2, 5, 6, 7, 10, 11, 12, 13 | The shape of the whole design | Yes |
| 14, 15, 16 (the subjexts changeover) | Nothing in the build. They matter from step 8 on | Yes |

## 4. How he wants the work done

- Write in plain English: short sentences, the active voice, no figurative phrases, one word for one meaning.
  Use the words of the design's section 2.
- Number every item that he must act on or answer, with one numbering for the whole reply. Give the text of a
  question or an issue with its id, never only the id.
- A decision that is his goes to him as a question with a recommendation. Do not record it as decided.
- Push, deploy and publish only when he says so, in this repository's chat. His "commit and push" of
  2026-12-02 was for the design and this handoff. Ask again for the code.
- **This repository is public on GitHub.** Put no private detail of his other repositories, no secret and no
  real message of his groups into a commit. Test data is invented.
- **Nothing is only on the computer** (his words, section 2). What you build is committed. Notes that matter
  go into the repository, not only into Claude Code's memory folder.
- Every script and every command has `-h` and `--help` that print the purpose, the usage and every option,
  and do no work.
- A project's rules go into `AGENTS.md`; `CLAUDE.md` is one line, `@AGENTS.md`. No symlink for it.
- Work to do later is a GitHub issue of this repository, not a to-do file.
- He runs several Claude sessions at once. Before a commit, check `git status` and `git log`, and add files by
  name. The branch is `master`.
- "Project" does not mean a yrProject. Do not run `yrProject.sh` yourself (question 19).
- For Claude Code's documentation, use the `claude-code-guide` agent or the pages themselves
  (`https://code.claude.com/docs/en/<page>.md`), and name the page for each fact.

**What you must not do without his word:**

1. Change a file in another repository, or start a Claude session in another repository's folder.
2. Send a message to a session of another repository. Tests use throwaway sessions that you start yourself.
3. Install the system on his computer: no `./install.sh`, no change to `~/.claude/settings.json`, no plugin
   registered for the user. Tests load the plugin for one session with `claude -p --plugin-dir PATH`.
4. Make a repository on GitHub, or change this one's visibility.
5. Create the real data repository or the group `subjexts`.

## 5. The build steps, and how to know that each is done

| Step | What | Done when |
|---|---|---|
| 1 | The base: `AGENTS.md` (the rules of section 4 here), `CLAUDE.md`, `README.md`, `LICENSE` | He answered questions 18 and 19, and the files are committed |
| 2 | `compat/FACTS.md` and `compat/versions.yml`, from the design's section 3 | Every fact of section 3 has an entry with an id, where the system uses it, how it was checked, and the words to look for |
| 3 | The tests that are still missing (section 6 here) | Each has a result in `compat/FACTS.md`. If a result breaks a part of the design, he has the changed part before you build on it |
| 4 | `yrcms` without Claude Code: the data repository (files written once, one commit for each write, the lock, the background push), the settings, `send`, `show`, `list`, `answer`, `note`, `withdraw`, `who`, `status`, `limits`, `decisions` | Automated tests pass with a throwaway data repository and a bare repository as its remote. Two `yrcms send` at the same moment make two commits and lose nothing. A text with a private key is refused. The commands that change the settings refuse to run inside a Claude Code session |
| 5 | The four hooks, the plugin (`.claude-plugin/plugin.json`, `hooks/hooks.json`, `bin/yrcms`, the skill `messaging`) | A live test with two throwaway folders as the group `sandbox` passes: a recorded request goes from one session to the other and is answered; the log has the four lines; a message to a member of another group is refused; a message with no header is refused in the mode `on` and passes in `observe`. The same test runs as `yrcms selftest --live` |
| 6 | `install.sh` (with `--remove`), `yrcms connect`, `yrcms data create`, `yrcms doctor` | Tested with `HOME` set to a throwaway folder, so that his real `~/.claude/` is not touched |
| 7 | The check of Claude Code's changes: `scripts/changelog-check.py`, `.github/workflows/claude-code-changelog.yml`, the skill `review-claude-code-changes` in this repository's `.claude/skills/`, `compat/REVIEWS.md` | The script, run by hand with `changelog-reviewed` set to an older version, prints the lines that the design's fact 20 describes. The workflow runs only after he lets you push |

After step 7: give him a numbered report (what is built, what each test showed, what is open), and wait for
his word for step 8.

## 6. What is tested, and what you test first

Tested on 2026-12-02 with Claude Code 2.1.334 (the design's section 3, facts 1 to 7). The test folders were
in the scratchpad of the design chat and are gone. This is how they worked, so that you can repeat them:

- **A throwaway session that stays open:** `claude --bg` refuses a folder that nobody trusted. `claude -p`
  skips the trust dialog. Keep it open by feeding its input from a pipe that stays open:

  ```bash
  cd "$T" && { printf '%s\n' '{"type":"user","message":{"role":"user","content":"PROMPT"}}'; sleep 170; } \
    | claude -p --model haiku --name cms-test --input-format stream-json --output-format stream-json \
        --verbose --allowedTools "SendMessage,ListAgents" > out.jsonl 2>&1
  ```

  Put a prompt after `--`, or the tool list first: `--allowedTools` takes every word that follows.
- **Hooks for the test** go into `$T/.claude/settings.json` (they load in a scratchpad folder), or into the
  plugin that `--plugin-dir` loads. A hook that appends its standard input to a file shows what it received.
- **The other end** is your own session: call `SendMessage` to the name you gave with `--name`, and the
  throwaway session answers to your session's name.
- A scratchpad folder loads no `CLAUDE.md`. For a test that needs one, use another throwaway folder.
- `SendMessage` returns `msg_id`. The incoming text is
  `<cross-session-message from="uds:.../PID.sock" from-name="NAME" from-mode="prompting">`.
- `claude agents --json` gave `cwd`, `kind`, `name`, `pid`, `sessionId`, `startedAt`, `status`.

**Not tested. Test these in step 3:**

1. The four hooks fire when a plugin carries them (`hooks/hooks.json`), and `bin/yrcms` of the plugin is on
   the `PATH` of the Bash tool.
2. The `PreToolUse` answer `permissionDecision: "ask"` for `SendMessage`: does the owner get a prompt? What
   happens in a `claude -p` session, where nobody answers?
3. Does any hook see Claude Code's notice that a message was held or refused?
4. Does a session that was already running get the hooks of a plugin that is installed later? (Test with a
   throwaway session and a throwaway `HOME`, not with his sessions.)
5. What `claude agents --json` shows for a session in a git worktree and in a subfolder.
6. How long a hook takes that finds the member of a folder with `git remote get-url origin`. Keep the answer
   in `~/.local/state/yrcms/` so that a hook is fast.
7. macOS: he has none to hand as far as I know. Write nothing that needs Linux, and say what is not tested.

## 7. Things to know

- **The state:** the design and this handoff are committed and pushed (branch `master`). Nothing else exists
  in this repository. Nothing of the system is installed anywhere.
- **Design choices that are easy to get wrong:**
  1. A hook hands the agent facts that the system worked out. It never passes on text that another agent
     wrote (no subject, no message text).
  2. The data repository is not a member, and no session works in it. Only `yrcms` writes and commits there.
  3. A member is known by the `origin` of its git repository, not by a path.
  4. The system never starts a Claude session in a member. Only `yrcms selftest --live` starts sessions, in
     temporary folders.
  5. A hook that fails lets the session go on.
- **The session names of his repositories change.** Use `claude agents --json` or `ListAgents`. You need none
  of them for the build.
- **To ask the yrS4 agent something** (you should not need to before step 8): get his word first; then send
  its session a message, and say that you changed nothing in yrS4.
- yrS4 records the move of this design here as its D69. When the system is built, the yrS4 agent and the
  yrProject agent each get a recorded request (the design's section 6); you do not edit their files.

## 8. What to give him

In your first reply:

1. The questions of section 3 that block a step (17 and 19), with their text and recommendation, and the
   list of the others with one line each, so that he can answer any of them.
2. What you start with while he answers.

Then one numbered report at the end of each build step: what was built, what the tests showed, what you
decided by yourself and why, and what waits for him.
