# 🐶🔎 Fetchy

**Lost a photo? Just describe it.** 📸✨
Fetchy finds your photos and files by what's inside them, on your Android phone or your computer. Everything stays on your device. 🔒

> 🎯 Type or say what you're looking for, and Fetchy fetches it: *"people"*, *"the beach"*, *"a dog in the park"*.

<p align="center">
  <img src="docs/screenshots/first-launch.png" width="19%" alt="First launch: analysing the photos 🔄">
  <img src="docs/screenshots/folder-filter.png" width="19%" alt="Choosing folders 📁">
  <img src="docs/screenshots/search-results.png" width="19%" alt="Results grid 🖼️">
  <img src="docs/screenshots/trier.gif" width="19%" alt="Sorting results 🪄">
  <img src="docs/screenshots/swipe.gif" width="19%" alt="The swipe game 👆">
</p>

> 🧪 The pictures show the mobile app, with sample photos (people, pets, places, music). 🙈

## ✨ What Fetchy does

- 🗣️ **Search by meaning.** Describe a photo, or dictate it. No file name needed.
- 🎮 **Teach it.** A quick swipe game, and a sort mode on the grid, shape the next results.
- 🧹 **Clean up.** Mark a photo as *off topic*, *less relevant*, or *more relevant* for a word. A ↶ *Undo* is always there.
- 📁 **Choose where to look.** Filter by folder, date, place or type.
- 🔐 **Private by design.** No account, no cloud, no upload.

## 🧩 Two apps, one design

Fetchy has two sides, built from the same design system: same screens, same words, same gestures.

| | Status | Stack | Role |
| :--- | :--- | :--- | :--- |
| 📱 **Mobile** (`android/`) | 🟢 in use | Kotlin, Jetpack Compose | Search the photos on your phone, offline |
| 💻 **Desktop** (Go, `cmd/`, `domain/`, …) | 🚧 in progress | Go, gRPC, Python specialists | Scan folders with supervised concurrent workers, read their content, index it |

The code is different (Kotlin on one side, Go on the other), but the behavior is the same. A search, a correction or a *Hors sujet*? It works the same way everywhere. 🤝

### 📱 Mobile (Android)

- 🧠 **Local AI.** A SigLIP 2 model turns photos and words into vectors, so photos and text meet in the same space. No network needed.
- 🎙️ **Voice, offline.** Dictation with Vosk. The mic turns red while it listens. 🔴
- 🖼️ **Results grid.** The closest photos first, then *Moins proches* (less close) on demand.
- 🪄 **Sort mode.** ✕ off topic, ↑ more relevant, ↓ less relevant, with a blue outline that traces the time left to undo. ⏳

### 💻 Desktop (Go)

The desktop side does the same job on your computer's folders:

1. 🚶 **Scan** a folder and its subfolders with supervised workers. File types are read from their first bytes, not their extension.
2. ⚡ **Store** the basics straight away, so a file can be found by its name before the analysis ends.
3. 🧑‍🔬 **Analyze** each file with a specialist: PDF text, audio transcription, image description.
4. 🧾 **Enrich** the record, so the file is searchable by what it contains.

A free sentence can become a search plan without any model: `domain/query` reads the request and turns it into filters. 🧭 For now, it understands French.

### ⚙️ Under the hood: concurrency

The desktop side is a single Go process built like a small distributed system, without the network:

- 🛡️ **Supervisor.** Every worker runs in its own goroutine. A panic is recovered, the worker restarts after a delay, and the rest keeps running. One `cancel()` stops everything cleanly.
- 🚰 **Backpressure.** Stages talk through bounded channels. When the specialists are slow, the pressure flows back up to the scanner, which slows down: memory stays flat, from 10 thousand files to 10 million.
- 🌳 **Parallel tree walk, deadlock-free.** Scanners share one queue of folders and feed it themselves. When it is full, a scanner explores the folder itself instead of waiting. A `WaitGroup` counts the folders left, so the end of the scan is known exactly.
- 🧩 **Sidecar specialists.** Python processes (PDF, audio, image) are started and watched by Go and reached over gRPC. On Linux, the kernel kills them if Go dies (`Pdeathsig`): no orphans.
- 📦 **Batching.** Results are flushed by size or by timeout, with a short lock and a buffer swap.
- 📊 **Observability.** Heartbeats, CPU and memory of every process, and the fill level of every channel.
- ✅ **CI.** Tests with the race detector, `golangci-lint`, `govulncheck` and benchmarks.

<p align="center">
  <img src="docs/screenshots/engine-backpressure.gif" width="420" alt="Backpressure: slow specialists fill jobChan, then eventChan, and the scanners pause 🚰">
</p>

▶️ Interactive version, with pause, replay, steps, panic and stop: open [docs/engine/index.html](docs/engine/index.html) in a browser.

Details in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

The Go code mirrors what the Android app does, on top of Go's strengths with files, folders and concurrency. A desktop interface will follow the same design system. 🎨

## 🏗️ Principles

- 🔒 **Private by default.** No account, no server, no upload.
- 👀 **Read-only.** Your library is never modified or deleted.
- 🏃 **Fast first.** A file is findable by its name right away; deeper analysis makes it better later.
- 🧠 **Your corrections count.** What you mark as right or wrong is remembered and used.
- 🎨 **One design, two platforms.**

## 🗂️ Repository layout

```
android/        📱 Android app (Kotlin, Compose)
cmd/ domain/ …  💻 Go program: scanner, analysis, search plans
runtime/        ⚙️ Supervisor, workers, pipeline
services/       🐍 Python specialists (PDF, audio, image)
proto/          🔌 gRPC contracts
docs/           📚 Architecture, sequence, performance, query, catalog
```

## 🚀 Getting started

- 📱 **Android:** from `android/`, run `./gradlew testDebugUnitTest`, then `./gradlew assembleDebug`. The APK lands in `android/app/build/outputs/apk/debug/app-debug.apk`.
- 💻 **Desktop:** see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). `go run ./cmd/query "…"` tries the plain-language search without an index.

## 🕰️ History

Fetchy started as a chat server, with rooms, moderation and authentication. That version lives on the `archive/chat` branch. 💬➡️🔎
