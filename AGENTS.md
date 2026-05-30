# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal static-site project (single `index.html` with inline JS/CSS). There are no package managers, build tools, test frameworks, or linters.

### Running the application

Serve the repo root with any static HTTP server:

```
python3 -m http.server 8765 --directory /workspace
```

Then open `http://localhost:8765` in a browser.

### Testing

There are no automated tests. Manual testing is done by:
1. Pasting sample community messages into the textarea
2. Clicking "Run AI Triage"
3. Verifying messages are classified into Critical Bugs, Feature Requests, and Customer Praise

Keywords `bug`/`broken` → Critical Bugs; `suggest`/`would be cool` → Feature Requests; everything else → Customer Praise.

### Notes

- The app loads Tailwind CSS and Google Fonts from CDNs at runtime — an internet connection is required.
- No backend or API keys are needed; the triage classifier is a client-side mock.
