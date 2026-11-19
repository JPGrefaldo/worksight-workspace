# brain: search before reading

`bin/brain` is a local search over the planning docs, the memory files and this repo's `notes/`.
It answers with the section that matches (file, line range, heading), so a session reads 20 lines
instead of an 80 KB file. Prototype, 2026-11-20. The research behind it is in
`notes/2026-11-20-second-brain-retrieval-research.md`.

```
bin/brain where should the read-only Heroku token be stored
bin/brain "HRIS_ESS_PAUSED" --kind qa
bin/brain raw_payload --ticket WOR-19724 --area backend
bin/brain decisions --ticket WOR-19720 --who JP --since 2026-11-10
bin/brain decisions encryption licence number
bin/brain usual                      # standing practices (feedback memories) by area
bin/brain usual jira evidence
bin/brain ticket WOR-19724           # or a PR number: bin/brain ticket 14701
bin/brain eval -v                    # run the test questions
bin/brain stats
```

Add `--json` for absolute paths and line numbers, `--explain` to see how a score was built.

## What it indexes

| Source | What | How it is cut |
|---|---|---|
| planning docs | every tracked `.md` | one record per heading section; long sections are cut at blank lines |
| `decisions/log.md` | each table row | one record per decision: date, who decided, tickets |
| `decisions/open.md` | each table row | one record per open question |
| memory | planning docs' `claude-rules/memory/`, plus auto memory not mirrored there | one record per file |
| this repo | `notes/**/*.md` | sections |

Each record gets a kind (decision, open, memory, qa, ticket, review, research, runbook, meeting,
process, note, doc) from its path, an area (backend, frontend, fullstack, general) from its words,
a date, and the tickets and pull requests it mentions.

## Limits to know

- **Keyword search only.** It matches words and their stems, not meaning. If the first try misses,
  ask again with the words the document would use. Quoted text is matched as a phrase.
- **Area is a keyword guess.** It is wrong often enough on short records. A memory file can state
  it: add `area: backend` to its frontmatter and that wins.
- **Superseded is only detected** from the words "superseded by" or "moot", or a `superseded/`
  folder. The decision log has no status column yet.
- **One question, one hop.** "Who approved the raw payload PR" needs two steps: search for the PR,
  then `bin/brain ticket 14701`.
- **Nothing is written to any repo.** The index is a cache at `~/.cache/worksight-brain/index.db`,
  rebuilt in about a second whenever a source file changes.
- Needs `python3` with SQLite FTS5. Checked on the laptop (WSL). Not yet run in a cloud session.

## The test questions

`brain/questions.json` holds real questions and where the answer is:

```json
{"q": "where should the read-only Heroku token be stored",
 "answers": [{"path": "decisions/log.md", "has": "HEROKU_API_KEY"}, {"path": "notes/heroku-token.md"}]}
```

A question counts as answered when a result's path contains `path` and, if `has` is given, its
text contains `has`. `bin/brain eval` prints how many are answered in the top 1, 3 and 5, once with
text match alone and once with the full ranking.

Claude wrote the first 32 after reading the answers, so the score flatters the tool. JP's own
questions, written from memory, are the fair test. Add them here and re-run after any ranking
change.
