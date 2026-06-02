# Technical Design: Note Visualization App

## 1. Overview

A web application that allows users to write notes in Markdown and visualizes the content as interactive, structured diagrams — including knowledge graphs, mind maps, timelines, and tag clusters.

---

## 2. Goals

- Parse Markdown notes into structured data
- Visualize relationships, headings, tags, and links between notes
- Provide an intuitive split-pane: editor on the left, visualization on the right
- Support multiple visualization modes

---

## 3. Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Frontend                         │
│                                                         │
│  ┌──────────────┐   ┌────────────┐   ┌───────────────┐  │
│  │  Markdown    │──▶│   Parser   │──▶│  Visualizer   │  │
│  │  Editor      │   │  Engine    │   │  (Canvas/SVG) │  │
│  └──────────────┘   └────────────┘   └───────────────┘  │
│                           │                             │
│                    ┌──────▼──────┐                      │
│                    │  Note Store │                      │
│                    │  (IndexedDB)│                      │
│                    └─────────────┘                      │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Tech Stack

| Layer            | Technology                          | Reason                                      |
|------------------|-------------------------------------|---------------------------------------------|
| Framework        | Next.js 14 (App Router)             | SSR, file-based routing, React ecosystem    |
| Language         | TypeScript                          | Type safety across parser + visualization   |
| Markdown Editor  | CodeMirror 6                        | Extensible, performant, syntax highlighting |
| Markdown Parser  | `unified` + `remark` + `mdast`      | AST-based, composable plugin pipeline       |
| Visualization    | D3.js + React                       | Fine-grained SVG control, force graphs      |
| Local Storage    | IndexedDB via `idb`                 | Persist notes client-side                   |
| Styling          | Tailwind CSS                        | Utility-first, fast iteration               |
| State Management | Zustand                             | Lightweight, minimal boilerplate            |
| Testing          | Vitest + React Testing Library      | Unit + component tests                      |

---

## 5. Core Modules

### 5.1 Markdown Editor (`/src/components/editor/`)

- Built on **CodeMirror 6** with Markdown language support
- Live syntax highlighting for headings, links, tags (`#tag`), and wikilinks (`[[Note]]`)
- Debounced update emits parsed AST on every keystroke

### 5.2 Parser Engine (`/src/lib/parser/`)

Transforms raw Markdown into a structured `NoteGraph` object.

**Pipeline:**

```
Raw Markdown
     │
     ▼
  remark().parse()          → mdast (Markdown AST)
     │
     ▼
  extractHeadings()         → hierarchical outline
     │
     ▼
  extractLinks()            → [[wikilinks]], [url](links)
     │
     ▼
  extractTags()             → #tag tokens
     │
     ▼
  extractCodeBlocks()       → language-annotated blocks
     │
     ▼
  NoteGraph { nodes, edges }
```

**Data Model:**

```ts
interface NoteNode {
  id: string;
  type: 'heading' | 'tag' | 'link' | 'codeblock' | 'note';
  label: string;
  depth?: number;       // heading level (h1–h6)
  language?: string;    // for code blocks
  position: Position;   // line/col in source
}

interface NoteEdge {
  source: string;
  target: string;
  type: 'contains' | 'links-to' | 'tagged-with';
}

interface NoteGraph {
  nodes: NoteNode[];
  edges: NoteEdge[];
}
```

### 5.3 Visualizer (`/src/components/visualizer/`)

Pluggable visualization modes, all consuming `NoteGraph`:

| Mode            | Description                                              | D3 Layout           |
|-----------------|----------------------------------------------------------|---------------------|
| **Mind Map**    | Radial tree rooted at the note title                     | `d3.tree()` radial  |
| **Force Graph** | Nodes as entities, edges as relationships (links/tags)  | `d3.forceSimulation` |
| **Outline**     | Collapsible heading hierarchy                            | `d3.hierarchy()`    |
| **Tag Cloud**   | Tag frequency rendered as word cloud                     | `d3-cloud`          |
| **Timeline**    | Dates extracted from note (ISO, natural) on a time axis  | `d3.scaleTime()`    |

**Component Tree:**

```
<VisualizerPanel>
  ├── <ModeSelector />          ← tabs: MindMap | Graph | Outline | Tags | Timeline
  ├── <SVGCanvas>               ← pan/zoom via d3-zoom
  │     └── <ActiveVisualization graph={noteGraph} />
  └── <NodeTooltip />           ← on hover: shows node details
```

### 5.4 Note Store (`/src/lib/store/`)

- All notes persisted to **IndexedDB** using `idb`
- In-memory state managed by **Zustand**
- Supports multi-note workspace: a note can link to another note via `[[wikilinks]]`

```ts
interface NoteStore {
  notes: Map<string, Note>;
  activeNoteId: string | null;
  createNote: (title: string) => Note;
  updateNote: (id: string, content: string) => void;
  deleteNote: (id: string) => void;
  getGraph: (id: string) => NoteGraph;          // single note graph
  getWorkspaceGraph: () => NoteGraph;            // cross-note link graph
}
```

---

## 6. Data Flow

```
User types in Editor
        │
        ▼ (debounce 200ms)
updateNote(id, content)
        │
        ▼
Parser.parse(content) → NoteGraph
        │
        ▼
Zustand store.setGraph(graph)
        │
        ▼
Visualizer re-renders with new graph
        │
        ▼
D3 simulation updates SVG nodes/edges
```

---

## 7. Directory Structure

```
note-visualization-app/
├── src/
│   ├── app/                        # Next.js App Router pages
│   │   ├── page.tsx                # Main editor + visualizer layout
│   │   └── layout.tsx
│   ├── components/
│   │   ├── editor/
│   │   │   ├── MarkdownEditor.tsx  # CodeMirror wrapper
│   │   │   └── EditorToolbar.tsx
│   │   ├── visualizer/
│   │   │   ├── VisualizerPanel.tsx
│   │   │   ├── ModeSelector.tsx
│   │   │   ├── SVGCanvas.tsx
│   │   │   ├── MindMap.tsx
│   │   │   ├── ForceGraph.tsx
│   │   │   ├── Outline.tsx
│   │   │   ├── TagCloud.tsx
│   │   │   └── Timeline.tsx
│   │   └── sidebar/
│   │       └── NoteList.tsx
│   ├── lib/
│   │   ├── parser/
│   │   │   ├── index.ts            # Main parse() entry point
│   │   │   ├── extractHeadings.ts
│   │   │   ├── extractLinks.ts
│   │   │   ├── extractTags.ts
│   │   │   └── types.ts            # NoteNode, NoteEdge, NoteGraph
│   │   ├── store/
│   │   │   ├── noteStore.ts        # Zustand store
│   │   │   └── db.ts               # IndexedDB (idb) wrapper
│   │   └── utils/
│   │       └── dateExtractor.ts    # For timeline mode
│   └── styles/
│       └── globals.css
├── docs/
│   └── tech-design.md
├── public/
├── package.json
├── tsconfig.json
└── README.md
```

---

## 8. Key Design Decisions

### Why client-side only (no backend)?
Notes are personal and potentially sensitive. Keeping everything in IndexedDB avoids server infrastructure and keeps data private. A sync layer (e.g., GitHub Gists, S3) can be added later as an optional plugin.

### Why `unified`/`remark` over `marked` or `markdown-it`?
`remark` produces a typed **mdast** AST, making it trivial to traverse and extract structured data (headings, links, tags) without regex hacking.

### Why D3 over a charting library (e.g., Recharts, Nivo)?
Note graphs are irregular and dynamic — D3's force simulation and custom SVG control are essential. Higher-level libraries don't expose the primitives needed.

### Why CodeMirror 6 over Monaco?
CodeMirror 6 is significantly lighter (~100KB vs ~5MB for Monaco), fully modular, and better suited for embedded editors in split-pane layouts.

---

## 9. Future Enhancements

- **Export** — export visualization as PNG/SVG
- **Cloud Sync** — optional GitHub Gists or Notion integration
- **AI Summarization** — LLM-powered note summaries shown as tooltip overlays
- **Backlinks Panel** — shows all notes that link to the currently active note
- **Search** — full-text search across all notes with highlighted graph results
- **Collaboration** — real-time multi-user editing via CRDTs (Yjs)
- **Plugins** — custom parser plugins to support custom block types (e.g., `:::mermaid`)

---

## 10. Milestones

| Milestone | Scope                                              | Target |
|-----------|----------------------------------------------------|--------|
| M1        | Editor + Markdown parser + Outline visualization   | Week 2 |
| M2        | Force Graph + Mind Map + Tag Cloud                 | Week 4 |
| M3        | Multi-note workspace + wikilinks + cross-note graph | Week 6 |
| M4        | Timeline mode + IndexedDB persistence              | Week 7 |
| M5        | Polish, export, performance optimization           | Week 9 |
