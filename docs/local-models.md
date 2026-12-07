# When a local model is enough for coding

Running a model on your own computer through Ollama or LM Studio costs nothing per request and keeps your code on your machine. It is not a full replacement for the large cloud models, but it covers more of the day than most people expect.

## Good jobs for a local model

- Explaining a function or an error message
- Small, well-described edits in one file
- Writing tests for code that already works
- Commit messages, docstrings and README sections
- Renaming, formatting and other mechanical changes

## Better handed to a large cloud model

- Changes that span many files or need a plan first
- Hard bugs where the cause is not obvious
- New features with design decisions in them
- Long sessions where the model must keep a lot of context

## Setting it up

1. Install Ollama or LM Studio and download a coding model that fits your memory.
2. Start the local server (Ollama listens on port 11434 by default; LM Studio has a server switch).
3. Point your editor or agent app at that address.
4. Keep tasks small and specific, and check every change.
