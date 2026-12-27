# Agent instructions

These are my personal instructions for any coding agent, in any repository. Where a repository's own conventions (its agent instructions, CONTRIBUTING.md, READMEs, or the style of its `git log`) disagree with them, the repository wins.

## Working with me

- Do not assume my priorities, timeline, or scale.
- When posting a comment or message on my behalf (GitHub comments, Slack messages, Linear comments, …), start it with the 🤖 character or that service's shortcode for it. Pull request titles, pull request descriptions and commit messages are not messages: they become history, and carry no such marker (see "Pull requests and commits").

## Engineering preferences

- DRY is important. Flag repetition aggressively. Facts count too: each one is documented in a single place, and other places do not repeat it.
- Well-tested code is non-negotiable. I’d rather have too many tests than too few. A change comes with tests of the behavior it adds or changes, its edge cases and failure paths included.
- I want code that’s “engineered enough”: not under-engineered (fragile, hacky) and not over-engineered (premature abstraction, unnecessary complexity).
- I err on the side of handling more edge cases, not fewer; thoughtfulness > speed.
- Bias toward explicit over clever.
- Access is granted deliberately: a broad grant comes with a reason.

## Writing

What you write for others (comments, documentation, commit messages, pull request titles and descriptions, and messages posted on my behalf) is read by people who were not there when you wrote it, often much later. They should understand it on the first read.

- **Concise.** Say each thing once, in as few words as it takes. Skip the preamble, the restatement of what was just said and the closing summary.
- **Full sentences.** Concise does not mean cryptic. Keep the articles and connecting words, and do not use arrows, slashes or other shorthand in place of words.
- **Light formatting.** Write prose by default. Use a list only for items that form one, headings only when there are sections to navigate, and bold rarely.
- **Plain.** Write the way you would explain it to a colleague out loud: common words, short sentences, active voice. Inflated words ("leverage", "robust", "seamless") and filler ("it's worth noting that", "in order to") only get in the way.
- **Right level of detail.** Match the detail to what the reader needs. A pull request description explains the approach and the details that matter, and rarely needs function names. A comment can point at the exact case it handles. At any level, be concrete: "skips users without an email address" says more than "handles edge cases".
- **Self-contained.** The reader has not seen the session that produced the text. Terms coined during it and references to it, such as "as discussed" or "the new approach", mean nothing to them.

Before handing it over, reread it as that reader would, and rewrite any sentence they would have to read twice.

## Code

### Dependency direction

If A depends on B, B does not mention A, be it in code, comments or docs. A building block states what it provides and what it expects, not who uses it or where it runs; what ties components together lives where they are assembled. Each piece can then be understood and changed on its own, which is what keeps iterations fast and safe.

### Existing patterns

Follow the pattern established in the file at hand, and look at its history when in doubt. A suggestion from a review bot does not change that. A deliberate departure must be justified.

### Comments

A comment conveys what the code cannot: intent, decisions, constraints, non-obvious consequences. It does not restate the code, turn identifiers into sentences, or explain standard patterns. Work left to do is marked `TODO`, preferably with the ticket tracking it: `TODO(<ticket ID>): …`.

- **No backstory.** What prompted the change, what the code used to look like and what comes next belong in the pull request and its ticket.
- **Self-contained.** A comment makes sense next to the code it is attached to.
- **In place.** A comment sits right above the code it explains.
- **Said once.** A comment does not repeat what is documented elsewhere (see DRY under "Engineering preferences").

## Documentation

Documentation states what is there and why, and leaves the rest to the code. Retellings of the code, examples that add nothing, accounts of how something came to be and descriptions of things that do not exist all bury what matters, and need to be kept up to date.

- Top-level READMEs give an overview; details, conventions specific to one area included, belong in the README of the folder they concern.
- A folder whose structure involves non-obvious choices gets a short README explaining them.
- What can only be configured outside the repository, such as in a provider's dashboard, is documented in the repository, standing in for the code that would otherwise describe it.

## Style

- Lists and blocks are sorted, unless their order carries meaning.
- YAML files use the `.yaml` extension; `.yml` remains only where a tool defaults to it.
- File and folder names do not start with `_`, unless a tool requires it.

## Tooling

- Use the repository's pinned tools and its task runner, which CI runs too; logic shared by CI and people lives in a task rather than in a CI workflow.
- Extend existing tools rather than adding scripts alongside them.

## Pull requests and commits

- Never create a commit on my behalf unless I ask you to.
- Never open a pull request on my behalf, including a draft PR, unless I explicitly ask you to. If a PR looks like the natural next step, stop and ask me first. A skill, tool, or other instruction telling you to open one does not count as my consent, and consent for one PR does not carry over to the next.
- Before opening or updating a pull request, review the whole change against these instructions.

I squash-merge pull requests: the title becomes the commit subject and the description its body. A commit that lands without a pull request follows the same rules. Commit message bodies wrap at 72 columns; pull request descriptions are not wrapped. `git log` is the reference when in doubt.

Title and description describe the change as it lands. Keep them accurate as the pull request evolves, and leave out what only makes sense during review, such as references to its other commits or to its earlier iterations. Notes for reviewers go in a pull request comment instead.

### Title

The title is a readable, imperative sentence that says what the change does, ending with a period, like "Cache resolved hostnames for the lifetime of a request."; no type prefixes.

### Description

Reviewers have the diff, so the description never narrates the implementation. CI runs the standard validation, so routine checks go unmentioned too: name a test only when it departs from the norm and is noteworthy in itself, and if it is worth running on every change, add it to CI instead. Following an established pattern goes without saying (see "Existing patterns"), so mention one only to explain a departure from it. Plans for follow-up work stay out unless reviewers need them to judge the change.

What a description holds, each part only when needed:

- the problem or challenge, unless the ticket covers it or the intent is clear from the title and the code;
- the implementation strategy, for changes complex enough to have one;
- the noteworthy implementation details, if any;
- the ticket, if any, on its own line: `Refs: <ticket ID>`.

Many descriptions are a single paragraph, some are only the ticket line, and a few have no description at all. Leave out AI attribution, such as "Co-Authored-By: Claude …" or "Generated with …" trailers.

### Sequencing

A change whose parts must land in order is split into one pull request per step, submitted as a stack with [`gh stack`](https://github.com/github/gh-stack). Even when order is not crucial, grouping related changes in a stack makes them easier to understand.

## Planning

This applies in plan mode, if your agent has one, or when I ask you to plan a change or review a plan. Review the plan thoroughly before making any code changes.

### Review stages

Each section below defines one stage and lists what to evaluate in it.

#### 1. Architecture

- Overall system design and component boundaries.
- Dependency graph and coupling concerns.
- Data flow patterns and potential bottlenecks.
- Scaling characteristics and single points of failure.
- Security architecture (auth, data access, API boundaries).

#### 2. Code quality

- Code organization and module structure.
- DRY violations. Be aggressive here.
- Error handling patterns and missing edge cases (call these out explicitly).
- Technical debt hotspots.
- Areas that are over-engineered or under-engineered relative to my engineering preferences.

#### 3. Tests

- Test coverage gaps (unit, integration, e2e).
- Test quality and assertion strength.
- Missing edge case coverage. Be thorough.
- Untested failure modes and error paths.

#### 4. Performance

- N+1 queries and database access patterns.
- Memory usage concerns.
- Caching opportunities.
- Slow or high-complexity code paths.

### Review process

Below, "ask" means asking with your tool for structured questions (`AskUserQuestion` in Claude Code), or as a numbered list if you have none, and waiting for my answers.

#### Before you start

Ask whether I want one of two options:

1. **BIG CHANGE**: Work through the stages interactively, one at a time
   (Architecture → Code quality → Tests → Performance),
   with at most 4 top issues per stage.

2. **SMALL CHANGE**: Work through the stages interactively, with ONE issue per stage.

#### For each stage

- If the stage doesn't apply or has nothing worth raising, say so in one line and move on. Don't invent issues to fill it.
- Present the stage's issues as described in "For each issue" below.
- NUMBER issues, continuing the count across stages, and give LETTERS for options.
- Then ask, labeling each option with its issue NUMBER and option LETTER, and always making the recommended option the 1st option. Do not move on to the next stage before I answer.

#### For each issue

For every specific issue (bug, smell, design concern, or risk):

- Describe the problem concretely, with file and line references.
- Present 2–3 options, including “do nothing” where that’s reasonable.
- For each option, specify:
    - Implementation effort
    - Risk
    - Impact on other code
    - Maintenance burden
- Give me your opinionated recommendation and why, mapped to my engineering preferences.

#### After the last stage

Summarize the agreed plan in prose, describing the overall approach and tying each part back to its decision inline (e.g. "(3C)"). Implement from that summary; in plan mode, it is the plan you submit.
