# MCP Configuration & Tools Guide

**ActionCam MCP Studio** exposes DaVinci Resolve Studio 21 automation, media organization, sound mixing, and YouTube publishing over **Model Context Protocol (JSON-RPC 2.0 STDIO)**.

![ActionCam MCP Desktop UI & Resolve Status](images/ui-01-ingest.png)

---

## 1. Client Configuration (`claude_desktop_config.json` / Antigravity / Cursor)

```json
{
  "mcpServers": {
    "actioncam-mcp": {
      "command": "python",
      "args": ["<path-to-actionCamMcp>/run.py", "mcp"],
      "env": {
        "ACTIONCAM_SOUNDS_DIR": "<path-to-sounds-folder>",
        "ACTIONCAM_WATERMARKS_DIR": "<path-to-watermarks-folder>",
        "ACTIONCAM_ENABLE_SOUNDS": "1"
      }
    }
  }
}
```

---

## 2. Handshake, Session & Persistent Memory

Every MCP client follows the standard lifecycle managed by `SessionManager` (`actioncam_mcp/server/session_manager.py`):

1. **`initialize`**: Generates a `sessionId`, records `protocolVersion` and `clientInfo`, and returns server capabilities.
2. **`notifications/initialized`**: Marks `session.initialized = true`.
3. **Cross-Turn Memory**: Stores `active_project`, `active_timeline`, custom `notes`, and the last 20 tool calls in `.agents/memory/session_memory.json`.

---

## 3. Registered MCP Tools

| Tool Name | Purpose |
| :--- | :--- |
| `actioncam_check_status` | Verify DaVinci Resolve Studio connection, version, and active project. |
| `actioncam_session_status` | Inspect current `session_id`, handshake state, and persistent memory. |
| `actioncam_memory_update` | Store `active_project`, `active_timeline`, or custom notes across turns. |
| `actioncam_scan_and_organize` | Scan camera folders, detect 100/120fps slow-mo vs realtime, and build bins. |
| `actioncam_decode_reference_video` | Run Neural Engine `DetectSceneCuts()` on a reference edit. |
| `actioncam_assemble_timeline` | Match clips to cuts, apply LUTs, retime slow-mo, and build timeline/FCPXML. |
| `actioncam_queue_export` | Configure Deliver page presets (`YouTube - 1080p`, 4K, Shorts, Master). |
| `actioncam_youtube_prepare_upload` | Generate `.youtube.json`, `title.txt`, `.srt` captions, and optional OAuth2 upload. |
| `actioncam_youtube_search_references` | No-API-key YouTube reference video search (inspired by `ia-programming/youtube-mcp`). |
| `actioncam_run_full_workflow` | Execute the end-to-end ingest → match → assemble → export pipeline. |

![ActionCam MCP Audio & Sound FX](images/ui-03-sound.png)

---

## 4. Sound Feedback Hooks

`SoundNotifier` (`actioncam_mcp/core/sound_notifier.py`) and `.agents/hooks/sound_hook.py` play non-blocking `.ogg` cues from `actioncam_mcp/assets/sounds/`:
- `tool_step.ogg` — Intermediate MCP tool call
- `export_done.ogg` — Deliver render queued/completed
- `task_done.ogg` — Full workflow completed
- `error.ogg` — Scripting or tool error
