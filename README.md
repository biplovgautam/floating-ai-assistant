# Floating AI Assistant

A lightweight, cross-platform AI assistant built with **Tauri** and **Rust**, designed to float on your desktop like a messenger bubble. The goal is to have a draggable, always-on-top chat icon that opens a popup AI assistant whenever you need it.

---

## Current Status

- Rust and Tauri development environment is set up.
- Project scaffolded using `pnpm create tauri-app`.
- Dependencies for Fedora Linux installed (GTK4, WebKitGTK, libsoup, etc.).
- Successfully compiled the base Tauri app (dev environment running).

---

## Next Steps

1. Turn the Tauri window into a **floating, draggable, always-on-top bubble**.
2. Add a **popup chat interface** that opens near the floating icon.
3. Integrate **LangChain + Groq API** for AI conversations.
4. Render messages with **Markdown support**.
5. Implement conversation **history management** and API key setup.
6. Prepare cross-platform builds (`.rpm`, `.deb`, `.exe`, `.dmg`) for distribution.

---

## Tech Stack

- **Frontend:** React + TypeScript (lightweight, minimal UI)
- **Backend:** Rust (Tauri)
- **AI Logic:** LangChain + Groq API
- **Package Manager:** pnpm
- **OS Support:** Linux (Fedora), Windows, macOS (future)
