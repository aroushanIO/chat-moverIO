# Chat Mover

Move selected Claude conversations into new chats on another AI service, export them as JSON or Markdown, or archive them in Neon Postgres. Each transfer gives the destination a transcript to continue from. Native message history, edit branches, and uploaded files stay in Claude. Full mode includes artifact text when Chat Mover can read it.

## Install in Chrome

1. [Download the extension ZIP](docs/chat-mover-extension.zip) and unzip it, or clone this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder containing `manifest.json`. In a clone, select `extension/`.
4. Sign in to Claude and to the destination you want to use in the same Chrome profile.

## Move your first chat

1. Open **More options**, load your chats, and select one or two. Use **Download** to inspect a local export first.
2. Choose a destination. Turn off automatic sending if you want to review each message in the destination before sending it.
3. Review the transfer count and estimated tokens. **Full** keeps the readable transcript, while **Medium** and **Short** omit parts to fit a smaller budget. Token estimates use roughly four characters per token and can differ from provider counts.

For a bulk transfer, use a destination shortcut in the popup. The **Plan** view routes different kinds of chats to different destinations. Its presets are built-in starting points that you can edit before running the plan.

## Destinations

| Destination | What it does |
| --- | --- |
| ChatGPT, DeepSeek | Opens a new chat for each selected Claude conversation. |
| Qwen, Kimi, GLM, Le Chat, HuggingChat | Uses generic chat-page controls. Live compatibility is unverified. |
| Open WebUI | Connects to a local instance at `http://localhost:3000/` by default. |
| Neon | Archives chats and messages in Postgres. Re-running the archive updates existing entries. |
| JSON, Markdown | Saves files locally. |

## Data handling

Chat Mover reads chats using your signed-in Claude session and caches parsed conversations in Chrome extension storage. Use **Clear cache** to remove those saved conversation copies. If you choose to remember a Neon connection string, it is also saved in extension storage.

When recommendations are enabled, Chat Mover uses Chrome's on-device model when available and falls back to keyword matching. The popup has a separate, opt-in setting that can send a short question to the destination AI about your interests **before** transfer confirmation. Selected conversation text and any memory you choose to include go to the destination when sent. Chat Mover has no transfer server.

## Development and testing

The extension lives in `extension/`. `app.js` handles transfers, `core.js` handles parsing, formatting and routing, and `injectors.js` interacts with the destination's chat interface.

```sh
cd tests
npm install
npm test
```

Automated tests cover parsing, routing, payloads and Neon SQL. Browser mock pages are in `tests/mock/`. Live transfer behavior depends on Claude's internal endpoints and on the destination's current interface.

## Research

The design draws on Abhishek Roushan's preprints [From Learned Signals to Reusable Workflows in Multi-Agent Systems](https://doi.org/10.5281/zenodo.25174362) and [How Agents Learn Private Languages in Signaling Games](https://doi.org/10.5281/zenodo.25174346). Chat Mover approves a batch once, routes it in code, and includes a legend when it uses compact speaker labels.
