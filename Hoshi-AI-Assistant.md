# Hoshi AI Assistant

Hoshi (ほし) is Pikura's built-in local AI assistant, powered by [Ollama](https://ollama.com). Everything runs on your machine. No data leaves your computer.

![Hoshi](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/hoshi.png)

## Requirements

- [Ollama](https://ollama.com/download) installed and running
- At least one model pulled (see below)

## Enabling Hoshi

1. Go to **Settings → Hoshi AI**
2. Toggle **Enable Hoshi**
3. Pikura connects to your local Ollama instance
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

Click the **image** button to attach the current page thumbnail to your next message. You can ask:

- "What style is this drawn in?"
- "What colors are dominant?"
- "Describe what's happening in this artwork"
- "What tools might have been used?"

### Click-to-enlarge

Click Hoshi's attached-image thumbnail to see it at full size. Useful since the compact strip preview is too small to see details.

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
| Duplicate | Right-click a session → Duplicate (preserves linked artwork) |
| Switch | Click any session in the sidebar |
| Image persistence | Vision image cached per session |

## Streaming

Responses stream token-by-token as the model generates, coalesced into smooth UI updates (~40ms batches). Click **Stop** to cancel at any time. A "Hoshi is thinking..." indicator shows in both the full tab and the compact inline-viewer panel.

## Actions from Hoshi

While chatting about an artwork you can:

| Action | Description |
|---|---|
| Favorite | Add to Local Favorites |
| Download | Download the artwork directly |
| View Artwork | Open the artwork in a new viewer tab |
| Open URL | Open the artwork or artist page on pixiv.net in your browser |
| Similar Art | Find visually similar artworks in your gallery |
| Similar Artists | Find artists with similar styles |

## Anime Image Tagger (ONNX)

A local Danbooru-style tagger for accurate anime / Pixiv tag prediction. Runs entirely offline using ONNX models.

### Supported tagger models

| Model | Description |
|---|---|
| WD SwinV2 Tagger v3 | High-accuracy Danbooru tagger |
| ML-Danbooru Caformer | Alternative Danbooru tagger |
| PixAI Tagger v0.9 | Lightweight tagger |

### Setting up the tagger

1. Go to **Settings → Hoshi AI**
2. Find the **Anime Image Tagger** section
3. Click the install chip for your preferred tagger model. It downloads from Hugging Face
4. Once installed, configure:
   - **Threshold**: minimum confidence score for tag predictions
   - **Max tags**: maximum number of tags to return
   - **Auto-tag downloads**: automatically run the tagger on every downloaded image

### Auto-tag downloaded images

When enabled, every downloaded image gets a sidecar `<filename>.tags.txt` file with predicted tags organized by category:

- Character tags
- Copyright tags
- Artist tags
- General tags
- Meta tags

### Tag suggestions in chat

The Hoshi AI panel's **Suggest tags** command uses the local ONNX tagger when enabled and installed, falling back to the vision model otherwise.

## Multi-page submission support

For multi-page artworks, a **Describe all pages** option appears in the Describe dropdown. This runs the vision model over every page of the submission instead of just the one you're viewing.

## Full View shortcut

Jump from the inline viewer's compact Hoshi panel straight to the full-size Hoshi tab, continuing the same chat session.

## Models

### Default models

| Role | Model |
|---|---|
| Text / chat | `llama3.2` |
| Vision (image analysis) | `llava` |

### Custom models

In **Settings → Hoshi AI**, enable **Use custom models** and select from the dropdown of installed models for text and/or vision.

### Curated recommended models

One-click install chips are provided for popular models. Hovering shows each model's category, description, and estimated size.

| Model | Category | Best for |
|---|---|---|
| `llama3.2` | Text | Fast general chat |
| `llama3.1` | Text | Higher quality chat |
| `llava` | Vision | Vision + text |
| `moondream` | Vision | Lightweight vision |
| `qwen2.5` | Text | Multilingual |
| `phi3` | Text | Small + fast |
| `gemma2` | Text | General purpose |
| `mistral` | Text | General purpose |

### Installing models

1. Go to **Settings → Hoshi AI → Model Management**
2. Click a recommended model chip or type a model name
3. Click **Pull**: progress bar shows download percentage
4. Click **Cancel** to abort a pull

### Managing installed models

The installed models list shows all Ollama and ONNX tagger models. For each model you can:

- **Use for chat**: set as the active text model
- **Use for vision**: set as the active vision model
- **Use for tagging**: set as the active ONNX tagger
- **Uninstall**: remove the model

## Device-aware performance

Pikura detects available CPU cores and memory at startup and scales image-fetch concurrency, decoded-image cache size, and background fetch parallelism accordingly, instead of assuming a high-end desktop.

## Chat history (2.5)

Chats live in a fast local database. The list is instant at startup.

- **Search**: filters the list as you type (archived chats are included and get an "Archived" badge).
- **Pin**: keeps a chat at the top of the list.
- **Folders**: **⋯ → New folder…** creates one; rename or delete (delete returns the chats to unfiled) from the folder header's menu. A chat's own menu has a **Move to folder** submenu.
- **Archive**: hides a chat from the normal list without deleting it. Archived chats are exempt from automatic cleanup; sending a message in one unarchives it.
- **All / Pinned / Archived** filter and **group by Date / Type** dropdowns sit under the search box.
- **Auto-cleanup**: old unpinned, unarchived chats are removed automatically.
- **Storage panel**: shows how much space Hoshi's database and images use.
- Chats from earlier versions migrate automatically on first launch.

## Per-artwork chats (2.5)

Opening an artwork doesn't create a chat. When you use Hoshi on that artwork. Ask a question, Describe, Similar. A chat for that artwork is created on the spot. Each chat keeps its own image, including downloaded and local files, so navigating the viewer doesn't change what Hoshi is looking at.

## What Hoshi can do (2.5)

Given a capable tool-calling model, Hoshi can act for you: search pixiv, find similar art and similar artists, open an artwork or an artist's gallery, download an artwork, favourite it, and suggest tags.

## Stop button (2.5)

A **Stop** button appears while an answer streams. Stopping keeps whatever was written so far.

## Model recommendations & GPU (2.5)

- Settings recommends fast non-thinking `-instruct` vision models (qwen3-vl 2b / 4b / 8b) and warns when a slower "thinking" model is selected.
- **Let Hoshi use the integrated GPU**: experimental opt-in for Ollama on Intel Arc and similar iGPUs; toggling restarts Ollama (a confirmation is shown first). The status line shows whether Ollama is actually using GPU or CPU.
- Pikura never launches the Ollama installer without asking.

## AI acceleration (2.5)

The anime tagger can run on your GPU via DirectML — **Settings → AI acceleration** (Auto / GPU (DirectML) / CPU only), roughly 3× faster than CPU in testing. Auto uses the GPU when available and falls back to the CPU.
