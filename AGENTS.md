# Project instructions for Codex

## Language
- All deliverables in this repository must be written in English (code, comments, docs, commit messages).

## Scope
- Do not restructure the provided skeleton unless explicitly requested.
- Implement only what is needed to make the provided `Main` class(es) run successfully.
- Keep changes minimal and easy to review (small diffs, small commits).

## Coding guidelines
- Prefer clear names and small, focused classes.
- Add short comments explaining the intent of each design pattern implementation.
- Avoid introducing external dependencies.

## Validation
- Compile:
  - `mkdir -p out && javac -d out $(find src -name "*.java")`
- Run:
  - `java -cp out Main`
- If multiple entry points exist, run them as well.

