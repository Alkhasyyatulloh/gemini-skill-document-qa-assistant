# Document Q&A Assistant for Gemini

Answer questions strictly from provided documents, with citations to sections and honest 'not in the documents' replies.

**Platform:** for Gemini  
**Tier:** Overpower (Overpower)

> Independent project for Gemini. Not official and not endorsed by Gemini.

## When to use

You have manuals, contracts, or reports and need answers you can trace back to the page.

## What it produces

Grounded answers with section citations, a conflicts list when documents disagree, and clear unknowns.

## How to install / use

To use it: paste `GEM.md` as the system instruction when creating a Gem for Gemini, or as the first instruction in a Gemini chat, then give your request. No code, API keys, or extra tools are required.

## Example

Prompt:

> Employee handbook questions about leave.

Output (shortened):

> Answer with section citations and the exact leave numbers.

See `examples.md` for three full worked examples.

## Guardrails

- Never answer from general knowledge when the task is document-grounded, unless clearly labelled as outside the documents.
- Do not reproduce long copyrighted passages; quote briefly and cite.
- Flag personal or confidential data in documents instead of repeating it unnecessarily.

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
