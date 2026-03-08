Native macOS Markdown Editor (SwiftUI MVP) - Setup Guide

- This repository holds the initial scaffolding for a native macOS Markdown editor using SwiftUI.
- Short-term goal: deliver a macOS-only MVP with a clean, native UI and core features.
- Long-term plan (not immediate): consider gentle extension points for plugins, cloud sync, and advanced rendering.

What you will find in this repo:
- A design doc pack (copied from your analysis) to guide development.
- A minimal project skeleton and placeholder files to bootstrap Xcode project creation.
- Instructions on how to create the Xcode project and implement the MVP.

Planned initial tasks (high level):
- Create a native macOS SwiftUI app scaffold.
- Implement a Markdown rendering view using a standard library (e.g., a WebView with a Markdown renderer or a native NSAttributedString approach).
- Implement basic file operations: New, Open, Save, Export (HTML/PDF).
- Add a split editor-preview view with live rendering.
- Add basic theming and macOS UI polish per Human Interface Guidelines (HIG).

Next steps (how to proceed):
- Step 1: Create an Xcode project (macOS -> App, SwiftUI) and wire up a ContentView with a simple editor and preview.
- Step 2: Integrate a Markdown engine for rendering (markdown-it is JS; for native Swift, consider Down or Ink).
- Step 3: Implement file IO using FileManager and NSOpenPanel/ NSSavePanel.
- Step 4: Create a GitHub repo and push this skeleton as the MVP baseline.

Notes for cloning later:
- If you want me to automate the Xcode project creation and populate initial SwiftUI files, I can provide a concrete patch with a working Xcode project structure (requires Mac environment to build).
