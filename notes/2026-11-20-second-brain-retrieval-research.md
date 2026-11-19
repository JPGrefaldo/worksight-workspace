# A second brain for Claude: research and recommendation

Date: 2026-11-20. Asked by JP: the planning docs and memory keep growing and take a long time to
read. Options he named: Graphify, a vector database, a ranking algorithm, a way to pull and rank
decisions, "what we usually do", and backend / frontend categories.

Source marks: **[P]** primary page fetched and read (through a fetch helper; quotes are from its
report), **[S]** search summary only, **[L]** measured on our own files today, **[I]** my inference.

## Answer

1. The corpus is too big to load and too small to need heavy machinery. It is about 1.7 million
   tokens of Markdown. A plain local keyword index of it builds in 0.66 seconds and answers in
   under a millisecond. [L]
2. The slow part is not search technology. It is that the documents are large and decisions are
   not stored one per record, so finding one fact means reading a whole file. [L]
3. Recommended order: (a) store each decision as its own small record with a few fields, (b) add a
   local search command that returns the matching section instead of the file, ranked by status,
   authority and date, (c) measure with a fixed set of real questions, (d) add vector search only if
   the measurement shows keyword search missing things, (e) no graph database and no Graphify on
   the planning docs for now.

## What I measured on our files [L]

| Fact | Number |
|---|---|
| Markdown files in planning docs | 602 files, 6.83 MB, about 1.7 million tokens |
| Other tracked files there | 793 PNG, 119 JSON, 98 HTML |
| Files over 50 KB | 13 (largest: `team-coding-patterns-from-prs.md`, 102 KB) |
| Files with a metadata header (frontmatter) | 102 of 602 |
| Decision log (`decisions/log.md`) | 56 rows in one table |
| Other files with a "decision" heading | 74 |
| Memory for the worksight project | 62 files, 170 KB; 35 feedback, 15 project, 9 reference, 2 user |
| Its index, loaded every session | 15.3 KB, average line 244 characters, longest 693 |
| Same memory mirrored in planning docs `claude-rules/memory/` | 53 files, 127 KB |
| `worksight-workspace/CLAUDE.md` | 287 lines, 19.3 KB |
| Rules in `worksight/.claude/rules/` | 14 of 14 already load only for matching paths |

A test I ran: I built a SQLite full-text index (FTS5) of the 602 files, split at headings into
6,192 sections. Build time 0.66 s, database 13.9 MB, each query 0.2 to 0.5 ms. It found the right
section for an exact flag name and for "anvil rework line approve".

The same test shows the real problem. For the query `raw_payload`, the decision log ranked 68th
of 71 hits, although it holds JP's ruling on it. The log is one long table, so it counts as one
big section and loses to every focused section. Any tool (keyword, vector or graph) will have the
same trouble until each decision is its own record.

Two limits from the Claude Code docs matter here:

- The memory index loads only its "first 200 lines or 25KB". Ours is at 15.3 KB. Past 25 KB the
  tail stops loading with no warning. [P]
- "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce
  adherence." The workspace file is 287 lines. [P]

## What the research says

### Graphify

- For code it parses locally with no model. For Markdown it does not: "Docs, PDFs, images and
  video use your assistant's model, or a configured API key, for a semantic pass." Building a
  graph of our planning docs means a model reads all 1.7 million tokens once, and again for each
  changed file. [P]
- The "71.5x fewer tokens" figure is from the older README, on 52 mixed files, compared with
  reading every raw file. The current branch dropped that figure and has no token number for a
  document corpus. Its benchmarks are on chat-memory datasets and a code repository. [P]
- Relations it guesses are tagged INFERRED. For decisions, a guessed link is a risk. [P]
- It installs a hook that pushes Claude toward the graph before file reads and searches. That
  changes every session's behaviour. [P]
- Fit [I]: reasonable to try on the worksight code repo, where parsing is local and free. Poor fit
  for planning docs and decisions.

### Vector database

- Anthropic's own test: embeddings alone missed the right chunk 5.7% of the time; adding keyword
  search (BM25) and a short context line per chunk cut that to 2.9%; adding a reranker, 1.9%.
  Keyword search matters because embeddings miss exact identifiers ("Error code TS-999"). Our
  questions are full of identifiers: ticket ids, flag names, PR numbers. [P]
- The same post: under 200,000 tokens, skip retrieval and put everything in the prompt. We are
  8.5 times over that, so some retrieval is justified. [P]
- Claude Code itself reportedly started with a vector index and moved to plain file search,
  mainly because the index went stale and file search was good enough. [S]
- Letta put a conversation history in a file and gave an agent only grep, search and open. It
  scored 74.0% on the LoCoMo memory benchmark against 68.5% for Mem0's graph variant at the time.
  Their conclusion: what matters is whether the agent can use the tool well. Vendor claim; Mem0
  has since reported a higher score with a new pipeline. [P] for Letta, [S] for the newer score.
- Fit [I]: a hosted vector database (Pinecone and the like) is ruled out. The planning docs
  contain transcripts and colleague names, and nothing from them should go to an outside
  embedding service. A local one (sqlite-vec, or qmd below) is fine, but is the second step, not
  the first.

### Knowledge graph (GraphRAG, Graphiti)

- Microsoft GraphRAG is good at questions about the whole corpus. Its own README warns that
  "GraphRAG indexing can be an expensive operation" and says the project is "largely in
  maintenance mode". [P]
- On a published benchmark, graph and plain chunks tie on simple fact lookup (60.1 against 60.9).
  The graph wins on multi-step reasoning and on summaries. [S]
- Graphiti (Zep) keeps a time window on every fact: "When information changes, old facts are
  invalidated — not deleted." It needs Neo4j or FalkorDB, and by default an OpenAI key for
  extraction and embeddings. [P]
- Fit [I]: too much machinery for 56 decisions, and the default setup sends text to an outside
  model. The idea worth taking is the time window: a decision is never deleted, it is marked
  superseded and points at its replacement. Decision-record practice says the same: "Don't alter
  existing information in an ADR. Instead ... supersede the ADR by creating a new ADR." [P]
- We already have a graph for free: ticket ids, PR numbers and file paths in the text. A table of
  "this section mentions WOR-19721" gives the useful links without any model guessing them. [I]

### Hybrid local search (qmd)

- qmd indexes Markdown folders into SQLite. Three modes: keyword, vector, and both with a local
  reranker. It has an MCP server and returns file lists or JSON for agents. Karpathy names it as
  "a good option" once an index file stops being enough. [P]
- Cost: three local models, about 2 GB together, and Node 22 or later. [P] A cloud session starts
  from an empty container, so it would download the models each time. [I]

### The index-file pattern (Karpathy's "LLM wiki")

- Keep raw sources untouched, keep a wiki the model maintains, and keep one `index.md` that lists
  every page with a one-line summary. The model reads the index first, then opens only what it
  needs. It works "surprisingly well at moderate scale (~100 sources, ~hundreds of pages)"; past
  that "you want proper search". We are at 602 files, past that mark. [P]

### What Claude Code already gives us

- Rules with a `paths:` header load only when a matching file is read or edited. Folder-level
  `CLAUDE.md` files load only when work happens in that folder. Skills load only when relevant.
  Memory topic files load on demand; only the index loads at start. [P]
- Anthropic's guidance is to keep "the smallest possible set of high-signal tokens" loaded, and to
  fetch the rest at the moment it is needed, using "folder hierarchies, naming conventions, and
  timestamps" as signals. [P]

## Best practices that apply to us

1. **Load a small map, fetch the rest on demand.** Keep always-loaded files short. Put detail
   behind path-scoped rules, skills and search.
2. **One fact, one record.** Decisions and "how we do it" rules each get their own small file or
   row, with fields. Narrative documents stay as they are.
3. **Never delete a decision.** Mark it superseded and link the replacement.
4. **Search returns a section, not a file.** Split at headings. Return path, heading and line
   range so only that part is read.
5. **Keyword first, vectors second, graph last.** Add each layer only when a measurement shows
   the layer below failing.
6. **Rank with more than text match.** Status, who decided, date and scope all count.
7. **Keep it local and rebuildable.** The index is a cache built from the Markdown. Git stays the
   source of truth. Nothing leaves the machine.
8. **Measure.** Write 25 to 30 real questions with the file that answers each, and count how often
   the right section is in the top five, before and after every change.

## Proposed design

### Decision record

One file per decision, or one row in a structured file, with these fields:

```yaml
id: D-2026-11-05-03
date: 2026-11-05
decided_by: JP                 # JP | lead | team | chief-of-staff
status: active                 # active | superseded | open
supersedes: D-2026-11-02-01    # or none
ticket: WOR-19719
area: backend                  # backend | frontend | qa | release | jira | process
kind: ruling                   # ruling | standing-practice | one-off
decision: Stop storing raw_payload.
source: HRIS-ESS-MIGRATION/wor-19721/session-2026-11-02-afternoon.md §3
```

`decisions/log.md` becomes a table generated from these records, so nothing that reads it today
breaks.

### Ranking

Score for a search hit [I], modelled on the recency, importance and relevance score from the
Generative Agents paper [P, formula read from a summary]:

- text match (keyword score, with the heading and path weighted above the body);
- status: superseded records drop out unless asked for; open ones are flagged;
- authority: a JP ruling outranks a lead's, which outranks an inference by a session;
- scope: same ticket first, then same area, then everything else;
- recency: a gentle decay, so a newer ruling wins a tie.

### "What we usually do"

- 35 of the 62 worksight memories are feedback, which is exactly "how JP wants it done". Tag each
  with an area. Those that apply to a kind of file become path-scoped rules, so they load only
  for that work.
- `team-coding-patterns-from-prs.md` (102 KB) and `tooling/pr-review-patterns-team.md` (60 KB)
  are the largest candidates to split by backend and frontend.
- The gap ledger already counts recurring gaps. The same count ("seen in N pull requests") is the
  frequency signal for ranking a practice.

### Steps

| Step | What | Effort | Needs |
|---|---|---|---|
| 1 | Write 25 to 30 test questions with their answer files | half a day | JP's review of the questions |
| 2 | Convert the 56 log rows into records; generate `log.md` from them | half a day | JP's go, it changes chief-of-staff files |
| 3 | A `bin/brain` search command: SQLite FTS5, sections, metadata ranking, ticket-mention links. Builds in under a second, so it also works in cloud sessions with nothing to sync | one day | nothing new installed |
| 4 | Shorten the memory index lines; split the two largest pattern files by area | half a day | JP's go |
| 5 | Run the test questions. If keyword search misses, add vectors on the laptop (qmd or sqlite-vec) | only if needed | about 2 GB of local models |
| 6 | Separately, try Graphify on the worksight code repo | optional | a trial in a scratch clone |

## Prototype, same day [L]

JP said "Build prototype". Built: `bin/brain` (search command) and `brain/questions.json` (32 test
questions). Usage and limits are in `brain/README.md`. It reads the decision log row by row at
index time, so step 2 (converting the log file itself) was not needed for the prototype and no
planning-docs file was changed.

| Measure | Result |
|---|---|
| Records | 5,575 from 627 files (57 decisions, 33 open questions, 67 memories) |
| Rebuild after a file changes | about 0.8 s |
| A search on a current index | about 0.12 s, including Python start-up |
| Answer in the top 5, text match only | 26 of 32 |
| Answer in the top 5, full ranking | 27 of 32 (top 1: 21 of 32) |

The five not in the top 5: one needs two steps (find the pull request, then look up who approved
it; `bin/brain ticket 14701` does the second step), and four use different words from the
document. Those four are what vector search would be for. Caveat: I wrote the questions after
reading the answers and tuned three general settings on them, so these numbers are optimistic.

## Not verified

- I did not install or run Graphify, qmd, Graphiti or GraphRAG. Their claims are from their own
  pages.
- No published benchmark covers a corpus like ours (planning documents of this size). Step 1 is
  how we find out.
- Graphify's latest release number and date were not found. qmd's licence and its use of
  sqlite-vec came from a summary of a truncated page.
- The story that Claude Code dropped its vector index comes from secondary write-ups.
- The Generative Agents formula details (decay 0.995, equal weights) came from a summary.
- My keyword test used four queries. It shows speed and the decision-log problem, not accuracy.

## Sources

- Graphify: https://github.com/Graphify-Labs/graphify , older README
  https://raw.githubusercontent.com/safishamsi/graphify/main/README.md , benchmarks
  https://github.com/Graphify-Labs/graphify/blob/v8/BENCHMARKS.md
- Anthropic, Contextual Retrieval: https://www.anthropic.com/news/contextual-retrieval
- Anthropic, Effective context engineering for AI agents:
  https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Claude Code memory docs: https://code.claude.com/docs/en/memory
- Karpathy, LLM Wiki: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- qmd: https://github.com/tobi/qmd
- sqlite-vec: https://github.com/asg017/sqlite-vec
- Graphiti: https://github.com/getzep/graphiti
- Microsoft GraphRAG: https://github.com/microsoft/graphrag , https://microsoft.github.io/graphrag/
- Letta, Benchmarking AI agent memory: https://www.letta.com/blog/benchmarking-ai-agent-memory
- Generative Agents (Park et al., 2023): https://arxiv.org/abs/2304.03442
- Decision records: https://github.com/joelparkerhenderson/architecture-decision-record ,
  https://adr.github.io/adr-templates/
- Graph against chunks benchmark, secondary:
  https://venturebeat.com/ai/stop-graphing-everything-when-graphrag-actually-beats-vector-rag ,
  https://arxiv.org/abs/2502.11371
- Claude Code and vector indexes, secondary:
  https://officechai.com/ai/claude-researcher-explains-how-agentic-search-performed-better-than-rag-for-code-generation/
