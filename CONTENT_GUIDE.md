# Content authoring guide (Python Learning OS)

You are writing educational content as TypeScript data files. Quality bar: an expert Python teacher wrote it. **Every fact and every line of code must be correct.** Code is executed by `scripts/verify.ts`; a snippet that errors, is non-deterministic, or prints a memory address fails the build.

## Files & exports
- Project root: `/home/claude/python-learning-os`. Import types with a relative path, e.g. in `src/content/lessons/x.ts`: `import type { Lesson } from '../../types';`
- Topic ids come from `src/content/topics.ts` (read it). `topic` fields MUST be a valid Topic id.
- Each file exports named arrays: `lessons`, `exercises`, `quizzes`, `interview`, `projects`, `builtins`, `stdlib`, `errors`, `cheatsheets`, `glossary` (only the ones you were assigned). Types are in `src/types.ts` (read it, and read `src/content/_style-example.ts` for shape and tone).
- Keep each file under ~45 KB: split into several files (`name-1.ts`, `name-2.ts`...) — every file exports its own arrays; the app merges them.
- Do NOT edit `src/types.ts`, `scripts/*`, topics, or other agents' files. Only create your own files in your assigned folder.
- IDs must be globally unique (use the prefix you're given).

## Verify (required — loop until it prints ALL OK)
```
cd /home/claude/python-learning-os && npx tsx scripts/verify.ts src/content/<folder>/<yourfile>.ts [more files]
```
It executes your code (stdlib code in real Pyodide, `needs` packages in native Python), generates outputs into `src/content/generated/`, and reports problems. Fix every problem. Also run `npx tsc --noEmit -p tsconfig.json` only if a tsconfig exists (otherwise skip).

## Runtime rules (code runs in the browser via Pyodide, Python 3.14)
- Deterministic output only: no `time.time()`/`datetime.now()` values printed, no unseeded `random` (use `random.seed(n)` first), never print a `set` of strings or anything with hash-randomized order (use `sorted(...)`), no `id()`, no default object repr (`<Foo object at 0x...>`).
- No threads, processes, sockets, subprocess, GUI. Pyodide cannot start threads. Examples about `threading`, `multiprocessing`, `concurrent.futures` thread/process pools, `subprocess`, sockets: set `runnable: false` and `nativeVerify: true` (they are executed natively to generate the shown output; they must still be deterministic: join threads, sort results). Never use these in exercises/projects.
- `asyncio` works: top-level `asyncio.run(main())` is supported.
- Files: an in-memory/temporary file system is fine (`tempfile`, `io.StringIO`, writing a small file then reading it back). Clean up if convenient. No network access.
- `input()` is supported only through the `stdin` field (one line per call). Prefer avoiding input().
- `sqlite3` works (use `:memory:`).
- Third-party packages: put them in `needs: ['numpy']` etc. (numpy, pandas, matplotlib, scikit-learn, scipy, beautifulsoup4, pytest). Matplotlib is headless (Agg); never call `plt.show()` — figures are captured by the app. Print numbers/shapes so output is meaningful. Keep data tiny and deterministic.
- Frameworks that cannot run in a browser (Django, Flask, FastAPI/uvicorn/Pydantic servers): code examples are `runnable: false` with a hand-written `staticOutput` (be exact and conservative — only show output you are 100% sure of, e.g. response bodies/JSON). Where possible ALSO teach the underlying idea with small runnable pure-Python examples (e.g. a tiny router/dispatcher, request validation with dataclasses).
- Write code valid for Python 3.10+ and 3.14 (always parenthesize `except (A, B):`).
- Python code inside TS strings: use `String.raw` template literals for code (`code: String.raw\`print("a\nb")\``) so backslashes survive. Inside `String.raw`, avoid backticks and `${`. In normal template literals, `\n` becomes a real newline and backticks must be written `\``.
- Markdown-lite for prose fields: paragraphs, `- ` bullets, `1. ` numbered, `**bold**`, `` `inline code` ``, fenced ```python blocks, `> ` callouts (start with `> Note:` / `> Warning:` / `> Tip:`), simple pipe tables. No headings inside bodies (use section headings). No raw HTML.

## Quality rules
- **Lessons**: 3–5 sections (e.g. "What it is and why it matters", "Syntax", "How it works", "Common mistakes", "Best practices"), each 80–250 words, beginner-friendly but precise; 3–5 examples that build up (simple → realistic); one example that shows a typical error (`expectError: true`) where it teaches something; `realWorld` with concrete industry use; `takeaways` 3–6. `tags` = search keywords: function names, syntax, error names, library names, synonyms (10–20 tags).
- **Exercises**: the prompt states the exact function name / signature / printed format. `tests` print results of several cases incl. edge cases. The starter must NOT already pass. Provide 2–3 progressive hints (last hint nearly gives it away), a clean idiomatic `solution`, and a 1–2 sentence `explanation`. Difficulty mix ≈ 40% easy, 40% medium, 20% hard. Variety: write functions, fix-the-bug, predict/print output, refactor, small algorithm, real-world mini tasks. Titles must be unique and descriptive. No duplicates or near-duplicates. If `tests` is empty the learner's own printed output is compared, so the prompt must specify output exactly.
- **Quizzes**: exactly 4 distinct options, one unambiguous correct answer, no "all of the above". Mix of "what does this code print/raise", concept and best-practice questions. The explanation says why the right answer is right and why a tempting wrong one is wrong. Spread the correct answer position across 0–3. If you include `code`, make sure you are certain of its behavior (you may sanity-check with Python in Bash).
- **Interview**: realistic questions asked in Python interviews, model answers that are accurate, concise and structured (60–200 words), `followUps` where useful; `code` is optional but if present it runs and is verified.
- Sanity-check anything you're unsure about by running it with `python3` in Bash before committing it to a file.
- Don't invent library APIs. If unsure whether a function/parameter exists, leave it out.

## Additional rules (learned the hard way)
- NEVER use placeholder characters (like "§") for backticks. In prose fields written with normal template literals, escape each backtick as \` (e.g. `...use \`print()\` here`). Use `String.raw` ONLY for Python code fields. The verify script fails if a "§" remains anywhere.
- Existing content is already on disk. Before writing, run `npx tsx scripts/inventory.ts` (counts per topic) and `grep -rhoE "id: '<prefix>[^']*'" src/content` to see taken ids. NEVER reuse or overwrite another file; write NEW files with the names you were given, and continue id numbering after the highest existing one for that topic.
- Run verify ONLY on your own files (not --all). If the verify output is long, pipe it through `tail -40`.
- Keep going until verify prints ALL OK, then reply with a 3-line summary. Do not stop early because a file is large — split it into several files instead.
