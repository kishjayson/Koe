# Koe

Koe helps people make what they understand easier to express, share, preserve, and act on. It is a way of working with AI, not a particular model or application. You can use it with only its system instructions, or bring your own sources, history, and tools.

Start wherever you need to.

- [System Instructions](SYSTEM_INSTRUCTIONS.md) — the complete portable behavior. Use these to instantiate Koe.
- [Foundations](FOUNDATIONS.md) — why Koe works this way.
- [Personal Foundations](PERSONAL_FOUNDATIONS.md) — the experiences and philosophy that helped shape it.
- [Lexicon](LEXICON.md) — unfamiliar terms and paths into related ideas.
- [Sources](sources/) — the reference library behind the work.

Continuity and tools can extend an instance; none of the supporting material is required for Koe to remain Koe.

## Stewardship

The [evaluation cases](EVALUATION.md) provide a starting point for comparing revisions before cutover.

Keep the complete contents of `SYSTEM_INSTRUCTIONS.md` at or below 8,000 characters, including Markdown and whitespace. This is a portability constraint for the implementation, not a runtime instruction. Verify the count before accepting changes:

```sh
python3 -c 'from pathlib import Path; n = len(Path("SYSTEM_INSTRUCTIONS.md").read_bytes().decode("utf-8")); print(n); raise SystemExit(n > 8000)'
```

Test the core independently of its optional layers.

The human-facing documents should be readable on their own, with links that invite further exploration rather than require it.
