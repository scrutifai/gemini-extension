# ScrutifAI for Gemini CLI

Gives Gemini CLI its own computers: Linux desktops with LibreOffice, Python, a browser and other apps already installed.
You watch every computer live in your browser and can step in at any time. For bigger jobs, Gemini can lead a team of up
to three workers, each on its own computer.

## Install

```
gemini extensions install https://github.com/scrutifai/gemini-extension
```

Then start Gemini CLI and sign in to ScrutifAI in your browser (`/mcp auth scrutifai`). You need a
[ScrutifAI](https://app.scrutifai.com) account.

Try: "Use ScrutifAI to make a spreadsheet of my monthly costs and show it to me on the desktop."

## What it adds

- the `scrutifai` MCP server (`https://app.scrutifai.com/mcp`)
- `GEMINI.md`, which tells Gemini how to use a computer and how to lead a team

It has no scripts or hooks. Gemini shows you a `curl` command before it moves a file to or from your computer.

How many computers you can have on at once depends on your [plan](https://scrutifai.com/pricing). ScrutifAI is also free
to run on your own Windows PC with Docker: see [scrutifai/scrutifai](https://github.com/scrutifai/scrutifai).

- Questions: https://github.com/scrutifai/scrutifai/discussions
- Privacy: https://app.scrutifai.com/legal/privacy
- Terms: https://app.scrutifai.com/legal/terms

MIT licence. Not made by or linked to Google.
