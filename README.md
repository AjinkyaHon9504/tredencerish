# HR Workflow Designer

<div align="center">

![HR Workflow Designer Banner](public/screenshots/canvas.png)

**A visual drag-and-drop workflow designer for HR admins to build, configure, and simulate internal workflows.**

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![React Flow](https://img.shields.io/badge/React%20Flow-11-FF0072?logo=data:image/png;base64,)](https://reactflow.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## 📖 Overview

The **HR Workflow Designer** is a case study submission for the Tredence Full Stack Engineering Internship. It is a production-grade single-page application that enables HR administrators to visually design, configure, and dry-run internal workflows such as:

- 🧑‍💼 **Employee Onboarding** — from document collection to system setup
- 🏖️ **Leave Approval** — multi-tier manager/HRBP approval chains
- 📄 **Document Verification** — automated checks followed by human review

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎨 **Visual Canvas** | Drag-and-drop workflow builder powered by React Flow |
| 🧩 **5 Node Types** | Start, Task, Approval, Automated Step, End |
| 📝 **Live Config Forms** | Click any node to configure it in a real-time side panel |
| ⚡ **Automated Actions** | Dynamic action parameter forms fetched from mock API |
| 🧪 **Workflow Simulation** | BFS-based execution engine with step-by-step log |
| ✅ **Graph Validation** | Detects missing nodes, disconnected nodes, and cycles |
| 💾 **Export / Import** | Save and load workflows as JSON files |
| 🗺️ **MiniMap + Controls** | Built-in zoom, pan, and overview minimap |
| ⌨️ **Keyboard Support** | `Delete` key removes selected node |

---

## 🖼️ Screenshots

### Workflow Canvas — Employee Onboarding Workflow

![Workflow Canvas](public/screenshots/canvas.png)

> Drag nodes from the left sidebar onto the canvas, connect them by dragging between handles, and click any node to configure it in the right panel.

---

### Simulation Panel — Step-by-Step Execution Log

![Simulation Panel](public/screenshots/simulation.png)

> Hit **Run Simulation** to trigger a BFS traversal of your workflow. Each node is evaluated and logged with a `success`, `warning`, or `error` status. Structural issues (missing start/end, disconnected nodes, cycles) are caught and reported before execution.

---

## 🚀 Getting Started

### Prerequisites

- Node.js `>= 18`
- npm `>= 9`

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/hr-workflow-designer.git

cd hr-workflow-designer

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
```

Output is in `dist/` — zero TypeScript errors, tree-shaken bundle.

---

## 🏗️ Architecture

### Folder Structure

```
src/
├── api/
│   ├── automations.ts       # GET /automations mock (300ms delay)
│   └── simulate.ts          # POST /simulate mock (BFS engine)
├── components/
│   ├── canvas/
│   │   ├── WorkflowCanvas.tsx   # React Flow canvas + drag-drop
│   │   └── Sidebar.tsx          # Draggable node palette
│   ├── nodes/               # 5 custom node renderers
│   │   ├── StartNode.tsx
│   │   ├── TaskNode.tsx
│   │   ├── ApprovalNode.tsx
│   │   ├── AutomatedStepNode.tsx
│   │   └── EndNode.tsx
│   ├── forms/               # Per-node config forms
│   │   ├── NodeFormPanel.tsx    # Form router (selects form by type)
│   │   ├── StartNodeForm.tsx
│   │   ├── TaskNodeForm.tsx
│   │   ├── ApprovalNodeForm.tsx
│   │   ├── AutomatedStepNodeForm.tsx
│   │   └── EndNodeForm.tsx
│   ├── sandbox/
│   │   └── SandboxPanel.tsx     # Simulation results modal
│   └── ui/
│       ├── KeyValueEditor.tsx   # Reusable key-value pair editor
│       └── Badge.tsx
├── hooks/
│   ├── useWorkflow.ts       # Canvas state (nodes, edges, selection)
│   └── useSimulate.ts       # Simulation state
├── types/
│   └── workflow.ts          # ALL TypeScript interfaces (single source of truth)
└── utils/
    ├── validation.ts        # Graph validation (DFS cycle detection)
    └── serializer.ts        # JSON export/import
```

---

## 🧠 Key Design Decisions

### 1. Centralized Type System
All interfaces live in `src/types/workflow.ts`. Every component imports from this single file. Adding a new node type requires touching exactly two files: `workflow.ts` (add interface) and a new form component.

### 2. Separation of Concerns via Custom Hooks
- `useWorkflow` — owns all canvas state: nodes, edges, selected node ID, CRUD operations
- `useSimulate` — owns simulation state: loading, result, panel visibility
- Components are purely presentational — they receive state and callbacks as props, making them easily testable

### 3. Dynamic Form Architecture
`NodeFormPanel` is a form router — it receives the selected node and renders the appropriate typed form component. `AutomatedStepNodeForm` fetches available actions from the mock API and dynamically renders parameter inputs based on the selected action's schema.

### 4. Mock API Abstraction Layer
`src/api/` functions simulate real network delays (`300ms`, `800ms`) and return fully typed responses. Swapping to a real REST or GraphQL backend requires changing only these two files.

### 5. BFS Simulation Engine
The simulate API performs a breadth-first traversal starting from the Start node. It validates:
- Exactly one Start node exists
- At least one End node exists
- No disconnected nodes (checked via edge adjacency set)
- No cycles (detected during traversal)

---

## 🔬 Simulation — How It Works

```
1. Validate structural integrity (start node, end node, disconnected nodes)
2. Build adjacency map from edges
3. BFS from Start node:
   - Mark each visited node
   - If a node is visited twice → cycle detected → error
   - For each node, generate a timestamped SimulateStepResult
4. Return { success, steps[], summary, errors[] }
```

Each step result carries: `nodeId`, `nodeType`, `title`, `status` (`success | warning | error`), `message`, `timestamp`.

---

## 📋 Sample Workflow — Employee Onboarding

Here's a workflow you can recreate manually to test all features:

```
[Start] "Employee Onboarding"
    ↓
[Task] "Collect Documents"  (Assignee: HR Manager, Due: 3 days)
    ↓
[Approval] "Background Check"  (Approver: HRBP, Auto-approve: 5 days)
    ↓
[Automated] "Send Welcome Email"  (Action: send_email → to: employee@co.com)
    ↓
[Automated] "Update HRIS Record"  (Action: update_hris → employeeId, field, value)
    ↓
[End] "Onboarding Complete"  (Show summary: ✓)
```

Export this as JSON and re-import anytime using the **Export / Import** toolbar buttons.

---

## ✅ Requirements Checklist

- [x] All 5 node types drag onto canvas from sidebar
- [x] Clicking a node opens the correct form panel
- [x] Forms update node data in real-time (controlled components)
- [x] AutomatedStepNode loads actions from mock API (dynamic params)
- [x] "Run Simulation" opens sandbox panel
- [x] Sandbox shows step-by-step log OR validation errors
- [x] Delete key removes selected node
- [x] Export downloads `workflow.json`
- [x] Import loads workflow from JSON
- [x] `npm run build` succeeds with zero TypeScript errors
- [x] TypeScript throughout with strict types (`verbatimModuleSyntax`)

---

## 🐛 Interesting Bug I Solved

**`verbatimModuleSyntax` + TypeScript 6 breaking the build**

`tsc --noEmit` passed with zero errors, but `npm run build` (which uses `tsc -b` in composite mode) failed with 40+ errors across 18 files. The root cause: TypeScript 6 enforces that any identifier imported *only* for use as a type annotation must use `import type { ... }` syntax. Regular imports of type-only identifiers are rejected at emit time under `verbatimModuleSyntax`.

The fix was systematic — every file importing types like `NodeProps`, `Connection`, `WorkflowNodeData`, `SimulateResponse` etc. needed to be split into separate `import type` statements. Additionally, `JSX.Element` as a return type annotation threw `Cannot find namespace 'JSX'` in strict mode — replaced with `React.ReactElement`.

A second issue: **Tailwind CSS v4** (installed by npm's latest-by-default resolution) moved its PostCSS plugin from the main package to `@tailwindcss/postcss`, and replaced `@tailwind base/components/utilities` directives with a single `@import "tailwindcss"` — none of which is documented prominently, causing a cryptic PostCSS crash.

---

## 🔮 Future Improvements

- **Undo/Redo** using Zustand + Immer temporal middleware
- **Auto-layout** using `dagre` for automatic node positioning
- **Inline validation** showing error badges directly on invalid nodes
- **Persistent storage** via localStorage or a real backend (FastAPI + PostgreSQL)
- **Unit tests** with Jest + React Testing Library for hooks and forms
- **Multi-branch workflows** (conditional edges based on approval outcome)
- **Real backend** replacing the mock API layer

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| React | 18 | UI framework |
| TypeScript | 6 | Type safety |
| Vite | 4 | Build tool |
| React Flow | 11 | Canvas engine |
| Tailwind CSS | 4 | Styling |
| Lucide React | latest | Icons |
| clsx | 2 | Conditional classes |

---

## 📄 License

MIT — feel free to use this as a reference or starting point.

---

<div align="center">
Built as a case study for the <strong>Tredence Full Stack Engineering Internship</strong>
</div>
