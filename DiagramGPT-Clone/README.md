# DiagramGPT Clone

Text-to-diagram plotter. Describe a process in plain words — Groq drafts the Mermaid, this sheet plots it. Single-file app, no backend, no tracking.

## Run it

Open `index.html` in a browser, or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8000
```

1. Click **Settings**, paste your Groq API key (free at [console.groq.com/keys](https://console.groq.com/keys)), pick a model, Save.
2. Write a prompt, hit **Plot diagram**.

## Stack

- Vanilla HTML/CSS/JS, single `index.html`
- [mermaid.js v10](https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js) via CDN (only external dep besides the Groq API)
- Groq chat completions: `https://api.groq.com/openai/v1/chat/completions`

## Features

- Natural-language → Mermaid via Groq (`llama-3.3-70b-versatile` default, 5 models)
- Live render with editable Mermaid source + re-plot
- Copy / SVG / PNG export
- Paper + blueprint (dark) themes, responsive, keyboard shortcut (`Cmd/Ctrl+Enter` to generate)
- API key in `localStorage` only — never logged, only sent to `api.groq.com`
