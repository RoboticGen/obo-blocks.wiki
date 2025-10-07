# **Software Requirement Specification (SRS)**

## Version History
| Version | Date       | Status            |
|--------:|------------|-------------------|
| 1.0     | 02/04/2024 | Approved          |
| 1.1     | 08/04/2024 | Approved          |
| 1.2     | 16/04/2024 | Approved          |
| 2.0     | 06/09/2024 | Approved          |
| 3.0     | -          | Approved          |
| 4.0     | -          | Approved          |
| 5.0     | -          | Approved          |
| 6.0     | 03/09/2025 | Pending Approval  |

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) specifies the software requirements for Obo Blocks, version 6.0. Obo Blocks is a web application that converts Scratch-style blocks into Python code, allows editing and executing Python code in the browser via Pyodide, supports MicroPython extensions for embedded targets, and provides tooling to upload code to ESP32-based devices (MagicBit). This SRS covers the frontend application, the in-browser execution environment (pyodide worker), block-to-code conversion, code editing, persistence (file/workspace management), package-management features (in-app and project-level), and the ESP32 upload interface.

### 1.2 Project Scope

Obo Blocks is a desktop-focused web application for converting block-based programs to Python and executing them in-browser. Goals:

- Provide an easy transition from visual programming to text-based Python.
- Allow code editing with syntax highlighting and limited autocompletion.
- Execute Python in-browser using Pyodide to show instant results.
- Extend functionality for MicroPython constructs (Pin, ADC, PWM, I2C).
- Provide file & workspace management (import/export JSON and Python files).
- Provide an uploader to transfer MicroPython code to ESP32 (MagicBit).

Planned expansion: full React frontend migration, in-app package management for MicroPython libs, richer hardware emulation.

### 1.5 References

- Blockly (https://developers.google.com/blockly), Pyodide (https://pyodide.org), CodeMirror (https://codemirror.net), Web Serial API documentation (MDN), ESP32 MicroPython docs.

---

## 2. Overall Description

### 2.1 Product Perspective

Obo Blocks is a standalone web application (single-page app). Current implementation is a non-React JavaScript frontend built and served with webpack. Major components (visible in the repo):

- Blockly Workspace: `src/blocky/*` and `src/index.js` (wires toolbox, generator).
- Code Editor: `src/editor/editor.js` using CodeMirror/CodeMirror6 and codemirror/lang-python (packages in `package.json`).
- Pyodide Loader & Worker: `src/pyodide/loader.js` and `src/pyodide/worker.js`.
- MicroPython extensions: `src/micropython/*`.
- Persistence & serialization: `src/blocky/serialization.js`.
- UI assets and styles: `src/styles/*`, `src/assets/*`.
- Build system: `webpack.config.js` and npm scripts in `package.json`.

The product is self-contained for frontend-only operation; embedded device upload may require either browser Web Serial API or a small native/agent backend depending on security and constraints.

A conceptual component diagram:
- User (browser) → UI components (Blockly, code viewer/editor) → Pyodide worker (exec) → Output console.
- Optional hardware path: UI → Upload component → Web Serial / WebUSB → ESP32.

### 2.2 Product Features (high-level)

- Block-to-code conversion (Blockly → Python)
- Code editing (syntax highlight, edit/save/export)
- In-browser code execution via Pyodide (isolated in a worker)
- MicroPython-specific block library and code generation
- Workspace persistence (autosave, export/import JSON)
- Code export/import (Python .py files)
- ESP32 code uploader (upload MicroPython script and verify)
- File management (open, save, import, export)
- Package management (project-level via npm + in-app MicroPython library selections)
- Planned React migration (frontend reimplementation using React component model)

### 2.3 User Classes and Characteristics

- Students (Primary): non-expert programmers; need intuitive UI, simple error messages, safe execution sandbox.
- Teachers: create and manage example workspaces; need export/import and bulk distribution.
- Developers/Maintainers: need clear code structure and build scripts (`webpack`, `package.json`) and test harnesses.
- Embedded developers / Advanced users: use MicroPython and uploader features, may desire more advanced debugging.

### 2.4 Operating Environment

- Browsers: Desktop, modern Chromium-based browsers (Chrome, Edge), and Firefox. Some hardware upload features (Web Serial/WebUSB) require specific browser support and HTTPS.
- Local dev: Node.js/npm environment (see `package.json`), webpack dev server for local development (`npm run dev`).
- Hosting: Static site host (S3/Netlify/Vercel), or served from standard web server supporting HTTPS.
- Target hardware: ESP32 (MagicBit) devices with MicroPython support.

### 2.5 Design and Implementation Constraints

- Uses Blockly and custom block definitions; generator uses `src/micropython/setup` and `src/blocky/generator`.
- Code execution uses Pyodide inside a web worker (sandboxed but must guard resource/time).
- Build is webpack-based; migrating to React should maintain or replace the bundler (webpack or Vite).
- Web Serial & WebUSB require HTTPS and user permission; not available in all browsers.
- Memory and CPU constraints of browser — Pyodide and heavy code must be guarded.
- Security: executing user-provided Python requires sandboxing, timeouts, and resource limits.
- Browser storage for file/workspace management is limited; larger projects might need server-side storage (TBD).

### 2.6 User Documentation

Deliverables:
- User guide / quick start (web-based and `docs/`): how to create blocks, convert to Python, run code, export/import.
- Developer guide: project setup, build, and code architecture (`docs/SDD.md`).
- API docs for internal modules (brief comments in `src/` files).
- Tutorials for uploading to ESP32 and MicroPython usage.
- Migration guide for React rewrite (planned).

### 2.7 Assumptions and Dependencies

Assumptions:
- Users run the app on desktop-class browsers.
- Pyodide is stable for targeted Python features.
- ESP32 devices accept MicroPython scripts via serial and will be connected locally.
Dependencies:
- External libs: Blockly, Pyodide, CodeMirror, FontAwesome (see `package.json`).
- Browser features: Clipboard API, Web Serial / WebUSB where uploader is used.
- `npm` toolchain for building the app.

Potential risk if assumptions fail (e.g., browser lacks Web Serial): fall back to manual file download and user-side uploading.

---

## 3. System Features

### 3.1 Block-to-Python Conversion

3.1.1 Description and Priority
- Convert visual blocks to Python code.
- Priority: High.

3.1.2 Stimulus/Response Sequences
- User edits blocks; workspace change triggers code generation.
- System converts workspace to Python and updates the code editor/viewer.

3.1.3 Functional Requirements
- REQ-CODE-001: When the workspace changes (user drag/drop/delete), the system must generate Python code using the configured generator and display it in the code view. (Observed: `src/index.js` change listeners + `pythonGenerator.workspaceToCode`.)
- REQ-CODE-002: Unsupported blocks must generate a clear warning and placeholder code or error marker.
- REQ-CODE-003: Generated code must be syntactically valid for the supported Python subset (within limits of Pyodide/MicroPython).
- REQ-CODE-004: The generator must support MicroPython-specific constructs (Pin, ADC, PWM, I2C) using the `src/micropython` implementation.

### 3.2 In-browser Code Editing & File Management

3.2.1 Description and Priority
- Allow editing, saving, exporting of Python scripts and workspace JSON.
- Priority: High.

3.2.2 Stimulus/Response
- User clicks Edit → code becomes editable; user can export `.py` or workspace JSON.

3.2.3 Functional Requirements
- REQ-EDIT-001: Provide a code editor with Python syntax highlighting (CodeMirror/`@codemirror/lang-python`) — currently present in `package.json` and `src/editor`.
- REQ-EDIT-002: Provide autosave of workspace (localStorage) and explicit export/import functions for workspace JSON (`exportJson/importJson` in `src/index.js`).
- REQ-EDIT-003: Provide "Export as .py" that triggers a file download (`saveAsPythonFile`).
- REQ-EDIT-004: Save modified code to workspace and allow re-import into Blockly when feasible (roundtrip behavior is partial and noted as non-reversible in some cases).
- REQ-EDIT-005: Implement file management UI to open local files, choose workspace JSON or .py, and handle errors on invalid formats.

### 3.3 Code Execution (Pyodide Worker)

3.3.1 Description and Priority
- Run Python code in-browser using Pyodide in a web worker.
- Priority: High.

3.3.2 Stimulus/Response
- User clicks Run → editor content is sent to worker → worker executes → output returned to console or errors displayed.

3.3.3 Functional Requirements
- REQ-RUN-001: Use a dedicated web worker to run Pyodide to keep UI responsive (`src/pyodide/worker.js`, `src/pyodide/loader.js`).
- REQ-RUN-002: Provide an execution timeout and stop/cancel capabilities (existing `stopWorker` used in UI).
- REQ-RUN-003: Display stdout/stderr in a terminal-like output area; include error tracebacks.
- REQ-RUN-004: Limit allowed standard library modules (configurable whitelist) to reduce attack surface.

### 3.4 MicroPython Support & Hardware Emulation

3.4.1 Description and Priority
- Provide MicroPython block definitions, code generation, and limited emulation for learning.
- Priority: Medium (High for embedded workflows).

3.4.2 Functional Requirements
- REQ-MP-001: Provide MicroPython related blocks and flyouts (`src/micropython/blocks, flyouts, callback`).
- REQ-MP-002: The generator must produce MicroPython-compatible code (e.g., use `machine.Pin` style APIs where possible).
- REQ-MP-003: Provide a limited emulation layer for hardware constructs in the browser where feasible (TBD: scope and fidelity).

### 3.5 ESP32 (MagicBit) Code Uploader

3.5.1 Description and Priority
- Upload MicroPython scripts to a connected ESP32 hardware using the best available mechanism (Web Serial / WebUSB / backend).
- Priority: Medium / High depending on release.

3.5.2 Stimulus/Response
- User selects device and clicks Upload → system opens serial connection → writes `.py` file → verifies contents by reading back or a checksum → displays success/failure.

3.5.3 Functional Requirements
- REQ-UPLOAD-001: Provide a device selection UI listing detected serial devices (requires Web Serial API).
- REQ-UPLOAD-002: On upload, open serial port, write file contents, and verify by reading the file back or running a verification command.
- REQ-UPLOAD-003: Graceful handling of device busy, permission denied, timeouts, and disconnections.
- REQ-UPLOAD-004: If Web Serial is unavailable, provide instructions and a manual download option for the user to upload using esptool or Thonny (fallback).
- REQ-UPLOAD-005: App must not require permanent elevated device permissions; user consent is required per browser API.

### 3.6 Package Management (project-level & in-app micropython)

3.6.1 Description and Priority
- Two related features:
  a) Project-level package management for the web app (npm / devDependencies).
  b) In-app package selection for MicroPython modules to add to target device or for runtime in Pyodide.
- Priority: Medium.

3.6.2 Functional Requirements
- REQ-PM-001: Maintain `package.json` with clear devDependencies and scripts (`dev`, `build`) — already present.
- REQ-PM-002: Provide an in-app "MicroPython library manager" that allows users to select common MicroPython modules (e.g., `urequests`, `ssd1306` etc.) and include them in the package uploaded to the device or enable appropriate code snippets/adapters. (For MicroPython, this might be a curated collection of modules the uploader can write to device flash.)
- REQ-PM-003: For Pyodide runtime, provide a facility to install Pyodide packages at runtime (where supported) while warning about memory usage.
- REQ-PM-004: Provide an admin/developer guideline on updating dev dependencies securely (lockfile suggestions, version pinning).

---

## 4. External Interface Requirements

### 4.1 User Interfaces

- Main workspace page with left-side Blockly workspace and right-side code viewer/editor and output console. UI elements currently in `src/index.js` and `src/editor/*`.
- UI standards:
  - Clear "Edit", "Run", "Stop", "Export", "Import" actions; descriptive notifications (see `showNotification` in `src/index.js`).
  - Keyboard shortcuts: TBD (recommend standard copy/paste, run (Ctrl+Enter)).
  - Error messages should include short explanation and link to documentation for more help.

### 4.2 Hardware Interfaces

- ESP32 interface via:
  - Primary: Web Serial API (preferred for browser-native file writes).
  - Alternative: WebUSB or a small host helper service if browser support is not adequate.
- Physical requirements: USB connection between host and ESP32; device must support MicroPython REPL and file-system commands.

### 4.3 Software Interfaces

- Libraries:
  - Blockly (present as `blockly` dependency).
  - CodeMirror/`@codemirror/lang-python`.
  - Pyodide (runtime loaded as a worker).
- Internal modules: `src/editor`, `src/blocky`, `src/micropython`, `src/pyodide` must expose well-documented interfaces for cross-module calls.
- Data formats:
  - Workspace storage: JSON exported/imported by `exportJson` / `importJson`.
  - Python scripts: `.py` text files.
- Build tools: webpack, `webpack-dev-server`.

### 4.4 Communications Interfaces

- HTTP(s) to serve static assets and optional backends. If Web Serial is used, local device connection is via browser API (no server roundtrip required).
- If a backend is introduced later for persistent storage or remote upload, communication will be via HTTPS REST or WebSocket (TBD).

---

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements

- UI responsiveness: workspace interactions must respond within 100ms for common actions.
- Code generation: workspace-to-code should complete within 200–500ms for typical workspace sizes (tune/optimize generator).
- Execution: Pyodide initialization is heavy; display progress and keep worker warm. Subsequent code execution should complete within a user-acceptable delay (depends on code); long-running code must be stoppable.

### 5.2 Safety Requirements

- The app must prevent accidental damaging commands to connected devices. Upload actions should require explicit user confirmation.
- For device writes, present an explicit warning about overwriting files on target devices.

### 5.3 Security Requirements

- Code execution must be sandboxed inside a worker; limit access to browser APIs (the worker should never access DOM).
- No untrusted network requests from executed code unless explicitly allowed with user consent.
- For device communication, rely on browser permission dialogs and never store device credentials/permanent tokens.
- Serve the app over HTTPS to enable Web Serial/WebUSB and Clipboard.

### 5.4 Software Quality Attributes

- Maintainability: Modular code (block definitions, generators, editor, loader).
- Portability: Frontend should run on Chromium and Firefox; React migration should avoid browser-specific code.
- Testability: Unit tests for generator functions, serialization, worker messaging.
- Usability: Intuitive block toolbox, helpful error messages, onboarding tutorial.
- Reliability: Graceful recovery from worker crashes and device disconnects.

---

## 6. Other Requirements

- Internationalization: UI text should be separate from code to allow future localisation (TBD).
- Legal: Respect third-party license obligations (Blockly, CodeMirror, Pyodide).
- Data persistence: Use localStorage for autosave; optional server-side storage for teacher-managed classes (future).
- Accessibility: Aim for keyboard navigation and screen-reader friendly labels (future work).

---

### Appendix A: Glossary

- Blockly: Visual programming library.
- Pyodide: Python interpreter compiled to WebAssembly to run in-browser.
- MicroPython: Python implementation for microcontrollers (ESP32).
- Workspace JSON: Serialized Blockly workspace format.
- REPL: Read-Eval-Print Loop.

### Appendix B: Analysis Models

- Reference diagrams in `docs/images/*` such as `componentcommunication.png` and `dataflow.png`. Use those diagrams as starting points for design.

### Appendix C: Issues List (open / TBD)

- TBD-001: Exact scope & fidelity of MicroPython hardware emulation.
- TBD-002: Whether uploader will rely purely on Web Serial or require a helper backend for cross-browser coverage.
- TBD-003: React migration target stack (React + Vite / React + webpack) and whether to switch to TypeScript.

