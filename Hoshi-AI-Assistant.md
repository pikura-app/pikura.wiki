# Hoshi AI Assistant

Hoshi (ほし) is Pixora's built-in local AI assistant, powered by [Ollama](https://ollama.com). Everything runs on your machine — no data leaves your computer.

## Requirements

- [Ollama](https://ollama.com/download) installed and running
- At least one model pulled (see below)

## Enabling Hoshi

1. Go to **Settings → Hoshi AI**
2. Toggle **Enable Hoshi**
3. Pixora connects to your local Ollama instance
4. The status bar shows "Hoshi is ready" when connected

## Chatting with Hoshi

### From the inline artwork viewer

1. Open any artwork in the viewer
2. Click the **Hoshi** button in the toolbar
3. The chat panel opens alongside the artwork
4. Hoshi automatically receives the artwork's context:
   - Title, artist name
   - All tags
   - Dimensions and page count
   - Current page thumbnail (for vision queries)

### Asking about the image

Click the **📎 image** button to attach the current page thumbnail to your next message. You can ask:

- "What style is this drawn in?"
- "What colors are dominant?"
- "Describe what's happening in this artwork"
- "What tools might have been used?"

### Standalone sessions

You can also open Hoshi independently (without an artwork open) from the sidebar.

## Sessions

Conversations are saved as named sessions and persist across restarts.

| Feature | Details |
|---|---|
| Auto-naming | Session title inferred from your first message |
| Grouped by date | Today / Yesterday / This Week / Earlier |
| Rename | Right-click a session → Rename |
| Delete | Right-click a session → Delete |
| Switch | Click any session in the sidebar |
| Image persistence | Vision image cached per session |

## Streaming

Responses stream token-by-token as the model generates. Click **Stop** to cancel at any time.

## Actions from Hoshi

While chatting about an artwork you can:

- ❤️ **Favorite** — add to Local Favorites
- ⬇️ **Download** — download the artwork directly

## Models

### Default models

| Role | Model |
|---|---|
| Text / chat | `llama3.2` |
| Vision (image analysis) | `llava` |

### Custom models

In **Settings → Hoshi AI**, enable **Use custom models** and enter any Ollama model name for text and/or vision.

### Installing models

1. Go to **Settings → Hoshi AI**
2. Type a model name in the install box (e.g. `llama3.1`, `moondream`)
3. Click **Pull** — progress bar shows download percentage
4. Click **Cancel** to abort a pull

### Suggested models

| Model | Best for |
|---|---|
| `llama3.2` | Fast general chat |
| `llama3.1` | Higher quality chat |
| `llava` | Vision + text |
| `moondream` | Lightweight vision |
| `qwen2.5` | Multilingual |
| `phi3` | Small + fast |
| `gemma2` | General purpose |
| `mistral` | General purpose |

### Managing installed models

The installed models list shows all models available in your local Ollama. You can delete models you no longer need from this list.
