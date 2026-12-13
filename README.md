# Convograph (Conversation Graph)

> See any **claude.ai** or **ChatGPT** conversation as a branch graph — hover to preview, click to jump, and branch without losing your place.

## Summary

Convograph is a Chrome extension that turns a linear AI chat into an interactive **node graph** of every branch and alternate response. Each message becomes a node, the branch you're currently on is highlighted, and the rest of the tree stays visible and muted — so you always see *where you are* and how you got there.

Open it from the **Convograph** pill next to the chat composer, or press **⌘/Ctrl + Shift + G**.

## Features

**Visualize**
- Your whole conversation rendered as a node graph, branch points and all.
- Active path highlighted in your platform's accent color; other branches muted.
- Minimap overview, top‑to‑bottom ↔ left‑to‑right layout toggle, resizable side panel, and a full‑screen mode.
- Automatically follows the site's **dark / light** appearance.

**Navigate**
- Click a node's role chip — *You* / *Claude* / *ChatGPT* — to switch to that branch and scroll the native chat to that message.

**Search every branch**
- Open the search bar with the **magnifier icon** (top‑right) or **⌘/Ctrl + F**; close it with the icon, **✕**, or **Esc**.
- Searches the **whole conversation — every branch**, including hidden ones the native chat can't show — across message text, code, generated artifacts, uploaded‑file contents, and widget source.
- Counts **every occurrence**, not just every message; step through them with the **◂ ▸** arrows (or **Enter** / **Shift + Enter**).
- Matches stand out in the graph in a color distinct from the active path; stepping opens the node's inline reader and scrolls to and highlights each hit in turn — all on the graph, without disturbing the native chat.

**Read in place**
- Double‑click a node for an inline reader.
- Pop out draggable, resizable floating preview windows (open several at once; font size is shared across them).
- Hover image/widget thumbnails for an enlarged preview.
- Click footer attachments — generated documents, images, interactive widgets, uploaded files — to open them.

**Branch & generate**
- Edit a message, ask a follow‑up, or regenerate an answer right from the graph.
- Responses stream in live, with the conversation's model shown on the draft.

## Supported platforms

| Platform | Hosts | Notes |
| --- | --- | --- |
| **claude.ai** | `claude.ai` | Full support. Branch switching persists server‑side, jump‑to‑message works for any message in the thread, and whole‑conversation search spans every branch. |
| **ChatGPT** | `chatgpt.com`, `chat.openai.com` | Visualize every branch, edit / follow‑up / regenerate on the current branch via ChatGPT's native UI, and whole‑conversation search. ChatGPT no longer switches branches in place (its "See versions" view is read‑only), so clicking a node on another branch opens it in Convograph's preview instead. Click‑to‑jump only reaches messages currently loaded in the chat — scroll older ones into view first; search, though, reads the fetched tree, so it finds matches on every branch even when they're outside the chat's loaded window. |

## Installation

1. Open [Releases](https://github.com/flyMe686/convograph/releases) and download **`convograph-<tag>-chrome.zip`** under **Assets**. The two **Source code** archives contain uncompiled TypeScript and cannot be loaded directly in Chrome.
2. Extract the ZIP to a folder you can keep. Chrome reads the extension from this folder.
3. Open `chrome://extensions`, enable **Developer mode**, and click **Load unpacked**.
4. Select the extracted folder containing `manifest.json`, then refresh any open ChatGPT or Claude tabs.

### Build from source

For development, use Node.js 24 and npm.

```bash
git clone https://github.com/flyMe686/convograph.git
cd convograph/extension
npm ci
npm run build
```

Follow steps 3 and 4 above and select `convograph/extension/dist/`. The manifest in `extension/` is a build input.

### Build with a coding agent

Prefer to let an AI coding agent (Claude Code, Cursor, etc.) handle the build? Paste it this prompt:

> Clone https://github.com/flyMe686/convograph. In the `extension/` directory, run `npm ci` then `npm run build`. When it finishes, tell me the absolute path to `extension/dist` and walk me through loading it as an unpacked extension at `chrome://extensions`.

## Publishing

Push a version tag such as `v0.3.5` on a commit containing the [release workflow](.github/workflows/release-chrome.yml). GitHub Actions tests and builds the tagged source, then attaches the Chrome ZIP to the release. Tags with a suffix such as `v0.3.5-beta.1` create prereleases.

To add a missing ZIP to an existing release, run **Actions → Release Chrome extension → Run workflow** from `main` and enter the original tag. This preserves the release notes and any existing assets.

## License

[MIT](./LICENSE) © 2026 Liam (liamlilhy-ship-it)
