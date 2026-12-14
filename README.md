# MacBook Pro (M1 Pro) — Factory Reset & Standalone Datacenter Handoff

**Date:** 2026-12-13  
**Hardware:** MacBook Pro 14" (`MacBookPro18,3`) — Apple M1 Pro (10-core), 16 GB Unified Memory, 1 TB SSD  
**Previous OS:** macOS Sequoia 15.6.1 (`24G90`)

---

## 1. Pre-Wipe Status

- **External Backup:** `/Volumes/yoshihPP/yoshih-macbook-backup-2026`
  - `01_Personal_and_Docs` (taxes, Separation Agreement, SBC PDF, Carta backup codes, LastPass export, Obsidian vault, family videos)
  - `02_Music_and_Audio` (Ableton projects, `ableton-midi-backup`, `Ableton-Organized`, `yo-samples`, Icon Collective archive)
  - `03_Photos_Organized`
  - `BACKUP_MANIFEST.md`, `BROWSE_BACKUP.html`, `WIPE_CHECKLIST.md`
- **GitHub Pushed:** `shih1/yo-illuminate` (`illuminate/github-diff-tab-a37a93`, `illuminate/fin-handoff-presets-1b35df`, `illuminate/fast-slow-updates-c16bd0`)
- **Apple Account:** Signed out prior to erase.
- **Audio Licenses:** Intentionally skipped deactivation (accepted).
- **Wipe Action:** `System Settings → General → Transfer or Reset → Erase All Content and Settings…` (after ejecting & unplugging `yoshihPP`).

---

## 2. Target Architecture: Standalone Personal AI Datacenter

Turn this M1 Pro (16 GB / 1 TB, ~5–10W idle, built-in battery UPS) into a quiet, headless, end-to-end encrypted personal AI & temporary-storage server.

### Security & Privacy Model
- **End-to-End Encrypted Transport:** **Tailscale (WireGuard)** mesh VPN between your phone, main laptop, and this MacBook. No open router ports; completely invisible to the public internet.
- **At-Rest Encryption:** **FileVault ON** (full-disk encryption) + **macOS Firewall ON** + **no iCloud Drive** on this server Mac.
- **Ephemeral / Temporary Storage:**
  - Direct API calls to Ollama / `llama-server` are stateless (no chat logs saved).
  - Open WebUI has a **Temporary Chat** toggle (no DB history written).
  - Optional **RAM disk** for truly ephemeral scratch files (vanishes completely on reboot) or a cron-purged temp folder.
- **Avoid:** Bridging through Telegram/Discord bots or SMS if you want strict E2EE (third-party servers see bot messages). Instead, ping the Mac directly over Tailscale via Open WebUI (PWA on phone) or a native OpenAI/Ollama client app (e.g., Enchanted, Pal Chat).

---

## 3. Open-Weight Model & Heretic Plan (16 GB Unified Memory)

Usable VRAM headroom is ~10–12 GB (leaving 4–6 GB for macOS + services):

| Role | Recommended Model | Approx. RAM | Notes |
|---|---|---:|---|
| Daily Q&A + Coding + Reasoning | **Qwen 3 (8B or 14B, 4-bit)** | 5–9 GB | Fast, strong reasoning & tool use |
| Writing + Vision (Screenshots/Photos) | **Gemma 3 12B (Q4)** | ~8 GB | Built-in multimodal vision |
| Lightweight / Ultra-Fast | **Llama 3.1 8B (Q4)** | ~5 GB | Great fallback, huge ecosystem |
| Local Doc Search (RAG) | **`nomic-embed-text`** | ~300 MB | Pair with Open WebUI for personal docs |

### Heretic (Abliteration) Notes
- **Serving** a pre-abliterated / Heretic-processed 8B–14B model (GGUF or MLX) on 16 GB runs at full speed—same footprint as the base model.
- **Running Heretic itself** to compute/edit weights:
  - **1B–4B (and tight 7B–8B):** Can run locally on 16 GB.
  - **12B–14B+:** Rent a cheap cloud GPU (e.g., RunPod/Modal) for ~15 minutes, run Heretic, quantize to GGUF/MLX, and pull the finished weights down to this Mac's 1 TB SSD.

---

## 4. Day-1 Fresh-Install Setup Guide

### Step 1: Base macOS Setup
1. Skip Apple Account / iCloud Drive sign-in (keep it a clean standalone server).
2. Set a strong login password.
3. Enable **FileVault**: `System Settings → Privacy & Security → FileVault → Turn On`.
4. Enable **Firewall**: `System Settings → Network → Firewall → Turn On`.
5. Enable **SSH (Remote Login)**: `System Settings → General → Sharing → Remote Login → On`.

### Step 2: 24/7 Server Power & Battery Protection
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Cap battery charge at 70-80% so 24/7 plugged-in use doesn't swell the battery
brew install --cask aldente

# Never sleep when plugged in; auto-restart after power loss
sudo pmset -c sleep 0 disksleep 0 displaysleep 10 autorestart 1 womp 1
```

### Step 3: Private E2EE Network (Tailscale)
```bash
brew install --cask tailscale
```
- Open Tailscale, sign in (with 2FA enabled on your identity provider), and install Tailscale on your phone + main laptop.
- Note this Mac's Tailscale IP (`tailscale ip -4`) or MagicDNS name.

### Step 4: Local LLM Server + Chat UI
```bash
# Install Ollama (or mlx-lm for maximum Apple Silicon speed)
brew install ollama
brew services start ollama

# Allow Tailscale / LAN access (bind to Tailscale IP or 0.0.0.0 behind firewall)
# Example: launchctl setenv OLLAMA_HOST "0.0.0.0:11434"

# Pull starter models
ollama pull qwen3:8b
ollama pull gemma3:12b
ollama pull nomic-embed-text
```

**Open WebUI (ChatGPT-style UI + Temporary Chat + RAG):**
```bash
# Run via uv (no Docker required) or Docker Desktop
brew install uv
uvx --python 3.11 open-webui serve --host 0.0.0.0 --port 3000
```
- On your phone (connected to Tailscale), open `http://<tailscale-ip>:3000` in Safari → **Share → Add to Home Screen**.

### Step 5: Optional Ephemeral RAM Disk (Vanishes on Reboot)
```bash
# Create a 2 GB RAM disk mounted at /Volumes/TempScratch
diskutil erasevolume APFS 'TempScratch' $(hdiutil attach -nomount ram://4194304)
```

---

## 5. Time Capsule: The Story of This Mac (2021–2026)

- **Chapter 1: The Studio Rig Era (2021–2022)**  
  Started with MuseScore 3, GameCube Adapter Driver, and `Pianofall` (late 2021). Across 2022 it became a full production workstation: Ableton Live 11 Suite, rekordbox 6, Soundtoys, Slate Digital, Plugin Alliance, iZotope RX 8 & Ozone 9, Native Instruments, Melodyne 5, Waves, Vital, imagiro piano 2, PaulXStretch, MiniMeters, plus early `stable-diffusion` experiments.
- **Chapter 2: Producer Turns Audio-DSP Engineer (2023–Mid 2024)**  
  Added Spitfire Audio, Slippi Launcher, RuneScape, and REAPER. Cloned `JUCE` and `frei0r`, poured **144 commits into `DynaClip`**, and packaged Mac apps with DMG Canvas.
- **Chapter 3: 3D, Video, Game Dev & ML (Late 2024–Mid 2025)**  
  Expanded into `pixel`, FL Studio 2024, Cinema 4D 2025, DaVinci Resolve, VCV Rack 2, Six Sines, Unity, `conv_tasnet_env`, Kaggle, `KisekiKeys`, `PixelComm`, and `HingeSDK`.
- **Chapter 4: The Creative Tooling Sprint (Fall 2025)**  
  Built a fleet of custom music/audio/CV tools: `velocityManatee`, `sequencerSeal`, `betterChordStacks`, `betterChordGenerator`, `betterPhase`, `InstaLevel`, `stem-leveler`, `ableton-logger`, `yoshihVideo`, `yoshihYolo`, and began `microtonal-spiral`.
- **Chapter 5: AI Agents, Microtonal Math & Side Quests (Jan–Oct 2026)**  
  Adopted Obsidian, Dia, Codex, and Cursor; pushed `microtonal-spiral` to **124 commits**; explored `emsdk`, `galaxy`, `MuseScore` source, `nanoclaw`, CapCut, Lucky Engine, Wild Fox Go, GhostPepper, MIDITrail, and `ice_maze`.
- **Chapter 6: The `yo-*` Renaissance & Grand Finale (Nov–Dec 2026)**  
  Built a personal suite of apps: `yo-illuminate` (54 commits), `yo-synth`, `yo-git`, `yo-calendar`, `yo-band-game`, `yo-figma`, `yo-documents`, `yo-galaxy-00`, `yo-activity-monitor`, `yo-game`, `dsplab-monkey`, `dsplab-simple`, `yoshihSAM`, `chris-shih`, plus Ollama, Suno Bridge, and `ableton-midi-backup`—closing out this chapter cleanly on Dec 13, 2026.
