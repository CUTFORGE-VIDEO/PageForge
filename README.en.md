# PageForge

> 🇬🇧 **English** | 🇫🇷 **[Version française (README.md)](./README.md)**
>
> Version `1.2.0` (build `3`) — updated 2026-12-10.

Cross-platform desktop word processor for **Windows 11, macOS, and Linux** built as a local alternative to Microsoft Word (excluding VBA macros), with lossless `.docx` import/export, PDF export (LibreOffice primary + **built-in standalone PDF fallback engine**), 1-click auto-updates, and an honest measured **compatibility report**.

## Why This Project Isn't "100% Word"

No word processor is. In PageForge, compatibility is an **explicit measurement**: `@pageforge/docx-io` returns a monotonic `CompatibilityReport` (`preserved`, `degraded`, `dropped`, `parts`) on every `.docx` read and write. VBA macros (`vbaProject`) are never executed or rewritten.

## Quick Start

Prerequisites: **Node.js `>= 22.19`** and **`pnpm`**. **LibreOffice** is recommended for maximum Word PDF parity ([libreoffice.org](https://www.libreoffice.org/download/), auto-detected or via `PAGEFORGE_SOFFICE`); when absent, PageForge automatically falls back to its **built-in standalone PDF engine**.

```bash
pnpm install
pnpm setup:verify                                    # Python venv + python-docx + pypdf
pnpm dev                                             # desktop app + Vite HMR
pnpm lint && pnpm typecheck && pnpm test             # ESLint/CSP + tsc + Vitest + Electron smoke
```

Additional commands:

```bash
pnpm test:unit                                       # Vitest only (includes LibreOffice PDF if soffice present)
PAGEFORGE_VERIFY_LIBREOFFICE=0 pnpm test:unit        # fast Vitest without LibreOffice conversion
pnpm smoke                                           # Electron startup smoke (PAGEFORGE_SMOKE_OK)
pnpm e2e                                             # interactive E2E tests in Electron (20 CDP scenarios)
pnpm --filter @pageforge/desktop smoke:recovery      # crash-recovery smoke test
pnpm verify:docx                                     # independent python-docx reader
pnpm verify:libreoffice                              # LibreOffice headless .docx round-trip
pnpm build                                           # production build (apps/desktop/dist/)
pnpm package:mac                                     # DMG packaging (or package:win / package:linux)
./scripts/distribute.sh                              # macOS: Developer ID sign + Apple notarization + DMG + latest.json
./scripts/publish.sh                                 # publish Git + tag + GitHub Release (CUTFORGE-VIDEO/PageForge)
```

## Key Features

- **ProseMirror Rich Editor, Live Page Mode & WYSIWYG Pagination**: **ProseMirror** engine connected via a **lossless** bidirectional bridge to `DocumentModel` (unmodified paragraphs/tables keep their raw OOXML intact), live WYSIWYG Page Mode with dynamic `Page X / N` headers/footers, direct on-page header/footer/footnote editing, formatting marks (`¶`, `Cmd/Ctrl+Shift+.`), case transforms (`Aa`), automatic hierarchical heading numbering (`1.1.1`), multi-paragraph formatting, real-time Track Changes (`<ins>`/`<del>`), margin comments, interactive ruler & tab stops, style gallery & 4 document themes, 6-tab ribbon + Outline pane, Word Pro tables (horizontal & vertical merge, repeated header rows, `cantSplit`, column sorting, extended borders, 5 preset styles), drag-and-drop images, and editable vector SVG charts.
- **Lossless `.docx` Import/Export (Smart DOM Merge)**: OOXML DOM parser/serializer (`@xmldom/xmldom` + `fflate` + `raw-merge.ts`) preserving untouched XML properties byte-for-byte, nested tables, DrawingML, charts, VML WordArt watermarks, per-section headers/footers, comments, revisions, dynamic fields (`TOC`, `INDEX`, `REF`, `PAGE`, `NUMPAGES`, `MERGEFIELD`, `IF`, `STYLEREF`), modern checkboxes, OMML equations (`m:oMath` ↔ MathML), encrypted `.docx` detection, and strict VBA rejection. **External benchmark on 64 real Microsoft Word documents**: **64/64 exact page counts** and **100.00% visual pixel/ink match**.
- **OS Integration & Secondary Formats**: Open & save `.odt`, `.rtf`, `.md` (GFM tables), `.html` (XSS-sanitized), and `.txt`; persistent recent files; native Finder file associations & drag-and-drop.
- **PDF Export (LibreOffice + Standalone Fallback)**: Uses `soffice --headless` when available, with automatic fallback to PageForge's built-in multi-page vector PDF engine (`fallback-pdf.ts`) when LibreOffice is not installed.
- **Proofing & Advanced Tools**: Hunspell spellchecker (`fr`/`en`/`de`) with right-click context menu & personal dictionary, grammar rules & thesaurus, full **CSV Mail Merge** (preview + batch `.docx`/`.pdf` export), visual **Equation Palette** (OMML/MathML), SVG charts, references (TOC, captions, cross-references, index), and document comparison (LCS diff).
- **Reliability, Security & 1-Click Updates**: Atomic disk writes, auto-recovery every 20 s via Web Worker (`docx-worker.ts`), strict IPC `PathAllowlist`, sandboxed Electron `45.6.0` renderer with strict CSP, and **1-click auto-updater** (`Cmd/Ctrl+U` or header badge; verifies SHA-256 + `codesign --verify --deep --strict` on macOS notarized DMG). No document data ever leaves your machine.

## Preview

![PageForge Native UI Preview](docs/apercu.png)

## Architecture & Packages

| Package | Role |
| --- | --- |
| `@pageforge/model` | Pure `DocumentModel`: blocks, styles/themes, pagination, sections, drawings, notes, revisions, fields, OMML↔MathML. |
| `@pageforge/docx-io` | WordprocessingML DOM parser/serializer + DrawingML + charts + `validateDocxSchema` + `CompatibilityReport`. |
| `@pageforge/formats` | Secondary formats reader/writer (`.txt`, `.md`, `.html`, `.rtf`, `.odt`). |
| `@pageforge/spell` | `/node`: Hunspell (`nspell` + `fr`/`en`/`de` dicts); `/browser`: thesaurus & grammar. |
| `@pageforge/editor-ui` | ProseMirror rich editor + lossless bridge, Ribbon, Ruler, MultiPagePreview, EquationPalette, CommentMargin, Reviews & Tools panels. |
| `@pageforge/desktop` | Electron shell: main, sandboxed preload, React renderer, IPC, recovery, PDF export, 1-click auto-updater. |

## Documentation (French detailed docs)

- [`README.md`](README.md) — French overview
- [`docs/UTILISATION.md`](docs/UTILISATION.md) — Step-by-step user guide & FAQ
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Architecture, Mermaid diagrams, Electron security
- [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) — Detailed preserved / degraded / dropped matrix
- [`docs/TESTS.md`](docs/TESTS.md) — Test strategy (**264 Vitest + 20 E2E scenarios + 64-doc Word benchmark**)
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — Phases and audit history

---

## 🐛 Report a Bug / Feature Request

Found a bug, a `.docx`/PDF fidelity edge case, or have an idea? Open an issue on GitHub:
- **[Report a Bug or Request a Feature](https://github.com/CUTFORGE-VIDEO/PageForge/issues/new/choose)**
- When reporting a bug, please include your **PageForge version**, **OS** (macOS / Windows / Linux), whether **LibreOffice** is installed (for PDF issues), and steps to reproduce.
