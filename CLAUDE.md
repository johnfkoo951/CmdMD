# CmdMD - macOS Markdown Editor

Native macOS Markdown editor built with Swift/SwiftUI. **Review-first**: launches into rendered preview; editing is secondary. Full docs in the repo README.

## Website (landing page)
Public landing page — **https://cmdmd.cmdspace.work**
- Source: separate repo `../cmdmd-web` → https://github.com/johnfkoo951/CmdMD-web (Vercel project `cmdmd`, Cloudflare CNAME `cmdmd → cname.vercel-dns.com`).
- Built with `cmdspace-web-builder` v4.3 Landing template; reuses the **real app screenshots** from `docs/images/` (synced into `cmdmd-web/assets/shots/`).
- Deploy: `cd ../cmdmd-web && vercel deploy --prod --yes`. Details in `docs/WEBSITE.md`.

## Build & Test
```bash
swift build                        # dev build
swift test                         # 52 tests
swift build --configuration release
bash scripts/package_app.sh        # → dist/CmdMD.app + dist/CmdMD-macos.zip
```

## Project Structure
```
Sources/
├── App/
│   ├── CmdMDApp.swift          # App entry, menus/shortcuts, AppDelegate (quit guard, session save)
│   └── AppState.swift          # @Observable state + actions (tabs, send, routing, session)
├── Models/
│   ├── Document.swift          # MarkdownDocument, Frontmatter (typed values), Draft
│   ├── Vault.swift             # Vault (+obsidianURL), VaultTemplate, SendOptions, RoutingRule
│   ├── Settings.swift          # AppSettings/PreviewSettings — resilient decodeIfPresent decoding
│   ├── Theme.swift             # EditorTheme (8 palettes), AppTheme, Color(hex:)
│   └── Workspace.swift         # EditorTab, FavoriteItem, FileTreeItem, TOCHeading, SessionState
├── Services/
│   ├── MarkdownRenderer.swift  # MarkdownRenderOptions pipeline, callouts(md inside), KaTeX/mermaid/hljs, HeadingSlugger/TOCBuilder, TaskLineQueue
│   ├── SyntaxHighlighter.swift # In-place attribute highlighting (undo-safe), shared Highlightr
│   ├── FileService.swift       # Load/save, frontmatter parse, encoding fallbacks
│   ├── VaultService.swift      # Security-scoped bookmarks, folder listing
│   ├── LinkedNoteResolver.swift# [[wiki-link]] resolution across roots
│   ├── NoteIndexService.swift  # Completion index (filename-only scan)
│   ├── CompletionService.swift # UTF-16 context detection ([[ / #), ranking
│   └── ExportService.swift     # HTML/PDF export (full-height PDF, load-driven)
└── Views/
    ├── ContentView.swift       # Chrome, sheets (incl. quick capture), error alert, toast
    ├── MainEditorView.swift    # Layout, breadcrumb, WelcomeView
    ├── EditorTextView.swift    # CmdMDTextView, LineNumberRulerView, LineIndex, completion popup glue, scroll-sync post
    ├── PreviewView.swift       # WKWebView + task-toggle JS bridge + scroll-sync receive
    ├── SidebarView.swift       # Files/Favorites/Drafts/Recents, batch-send context menu
    ├── InspectorView.swift     # TOC(slug-synced)/Properties/Send(+quick actions)
    ├── TabBarView.swift        # Pin, drag-reorder, dirty dot (fullText-based)
    ├── VaultManagerView.swift  # Vaults | Templates | Routing Rules manager
    ├── SendToVaultSheet.swift  # Single + batch send, template apply, indented folders
    ├── QuickCaptureView.swift  # Shared capture (menu bar + ⇧⌘M sheet)
    ├── CommandPaletteView.swift# Fuzzy matching, theme/vault commands
    ├── CompletionPopupView.swift
    ├── SettingsView.swift      # General/Editor/Preview/Vaults (no dead toggles)
    └── StatusBarView.swift     # Ln/Col, words/chars, reading time
```

## Key Behaviors
- **Send pipeline** (`AppState.sendToVault`): templates ({{title}}/{{date}}/{{time}}/{{timestamp}}/{{content}}), conflict resolution, frontmatter injection; *without* injection writes `fullText` (never drops existing frontmatter). Batch via `sendFiles`.
- **Routing rules**: `matchingRoutingRule` (priority desc, all-conditions-AND, empty = catch-all). `autoRouteCurrentDocument` = ⌃⌘T. Quick capture can auto-route.
- **Session restore**: `session.json` (open files, active tab, view mode, folder) — gated by `settings.restoreLastSession`.
- **Drafts**: persisted to `drafts.json`; edits sync live; Save As graduates a draft to a file.
- **Completion**: `[[` → note titles (NoteIndexService over folder+vaults), `#` → harvested tags. UTF-16 offsets throughout.
- **Preview tasks**: checkboxes carry `data-line`; clicks bridge back via `cmdmd` WKScriptMessageHandler → `toggleTask(atLine:)` (re-validates line before mutating).
- **Omnisearch** (⇧⌘O, `OmnisearchView`): fuzzy file-name over `linkableNotes` index + debounced content search of `currentFolder`; persistent split (`DocumentEditorView` keeps both panes mounted → instant mode toggle; `appState.splitFraction`).
- **Slugs**: `HeadingSlugger` dedupes (GitHub-style); TOC and renderer run identical sequences so anchors always match (Korean ok).
- App data: `~/Library/Application Support/CmdMD/*.json` (settings/vaults/recents/templates/rules/favorites/drafts/session).

## Shortcuts
⌘1/2/3 view modes (status-bar indicator clickable) · ⌘K palette · ⇧⌘O Omnisearch · ⌥⌘O open folder · ⇧⌘T send · ⌃⌘T auto-route · ⇧⌘M quick capture · ⌥⌘I inspector · ⌃⌘B sidebar · ⇧⌘F folder search · ⌥⌘R reload · ⌘⌃1-9 tabs

## Key Notification Names
- `.scrollToLine` (editor), `.scrollToHeading` (preview, takes a SLUG), `.openInternalLink`, `.editorDidScroll` (scroll-sync fraction)

## Deliberately Not Implemented
- WYSIWYG live preview (kept source/preview separation)
- iCloud draft sync (was a dead CloudKit stub; removed — drafts are local-only and honest about it)
