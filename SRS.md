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

This Software Requirements Specification (SRS) specifies the software requirements for Obo Blocks, version 6.0. Obo Blocks is a web application that converts Scratch-style blocks into Python code, allows editing and executing Python code in the browser via Pyodide, supports MicroPython extensions for embedded targets, and provides tooling to upload code to ESP32-based devices which includes Obo car and Obo play. This SRS covers the frontend application, the in-browser execution environment (pyodide worker), block-to-code conversion, code editing, persistence (file/workspace management), package-management features (in-app and project-level), and the ESP32 upload interface.

### 1.2 Project Scope

**Obo Blocks** is a desktop-focused web application designed for converting block-based visual programs into executable Python code and running them directly in the browser.  
Alongside browser-based execution, the system also integrates **MicroPython support for ESP32-based devices (Obo Play and Obo Car)**; enabling users to **manage files and handle in-device package management** seamlessly through the same interface.

### Core Goals
- Provide a smooth transition from **visual programming** to **text-based Python**.
- Support **in-browser Python execution** for instant learning feedback.
- Extend functionality to include **MicroPython constructs** for ESP32 boards.
- Enable **syntax-highlighted code editing** with limited autocompletion.
- Introduce **file and workspace management for connected ESP32 boards (Obo Play and Obo Car)**; allowing users to browse, upload, rename, and delete files stored on the device.
- Include an **uploader** for transferring MicroPython programs to the ESP32 hardware.
  
### Planned Expansion
- Full **React-based frontend migration** for improved modularity and maintainability.
- In-app **file management system** of the ESP32 device.
- In-app **package management system** for installing and managing MicroPython libraries on Obo Play and Obo Car devices.

### 1.5 References

- Blockly (https://developers.google.com/blockly)
- Pyodide (https://pyodide.org)
- ViperIDE (https://github.com/vshymanskyy/ViperIDE)
- CodeMirror (https://codemirror.net)
- Web Serial API documentation (MDN)
- ESP32 MicroPython docs.


## 2. Overall Description

### 2.1 Product Perspective

**Obo Blocks** is a standalone, desktop-focused web application that enables users to visually create programs using block-based logic and seamlessly convert them into executable Python code. It serves as a **bridge between visual programming and text-based Python**, offering an interactive browser environment for code creation, editing, and execution.

Originally conceived as a **frontend-only learning tool** for visual to Python conversion, Obo Blocks is now evolving into a **hybrid educational platform** with integrated support for **MicroPython on ESP32-based hardware (Obo Play and Obo Car)**. This expansion allows users not only to run code directly in the browser but also to interact with real devices by managing files, installing packages, and uploading MicroPython programs to connected ESP32 boards.

The product is currently implemented as a **single-page web application** using vanilla JavaScript with Webpack bundling. The upcoming release will migrate to a **React-based architecture** for improved modularity and maintainability.

Within the broader context of the Obo Learning Suite, Obo Blocks operates as the **core programming environment** component, interfacing with:
- **Browser APIs** – for local code execution (via Pyodide or WASM-based runtimes).  
- **ESP32 device interfaces** – via Web Serial API and WebREPL for program transfer and file management.  
- **In-app package registry** – to manage MicroPython libraries for Obo Play and Obo Car devices.

#### System Context Diagram

```mermaid
graph TD
  U[User]
  BW[Blockly Workspace]
  CE[Code Editor]
  RT[Python / MicroPython Runtime]
  FM[File Manager - ESP32]
  PM[Package Manager - ESP32]
  D[ESP32 Device - Obo Play and Obo Car]
  WS[Web Serial / WebREPL]

  U --> BW --> CE --> RT
  RT --> FM
  FM --> WS --> D
  PM --> WS
  D --> FM
```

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
**Favored User Class:** Students and Teachers are the principal focus groups, as Obo Blocks is primarily an educational tool

| User Class | Description | Key Characteristics | Primary Goals |
|-------------|--------------|---------------------|----------------|
| **Students** | Beginner programmers learning Python through visual coding. | - Little to no prior programming experience.<br>- Focused on visual-to-text learning and immediate feedback.<br>- Use browser-based execution only. | - Build and run programs.<br>- Understand Python syntax through block equivalence.<br>- Gain confidence with basic programming constructs. |
| **Mentors** | Educators responsible for preparing examples and guiding learners. | - Moderate technical literacy.<br>- Require workspace import/export and sharing options.<br>- May manage student submissions in lab sessions. | - Demonstrate code examples live.<br>- Distribute and collect exercises.<br>- Validate student projects. |

### 2.4 Operating Environment

**Obo Blocks** operates entirely within a browser environment and interacts directly with ESP32 devices through modern web APIs. The software is platform-independent apart from browser support for certain APIs.

**Runtime Environment**
- **Browsers:** Modern Chromium-based browsers (Chrome ≥ 110, Edge ≥ 110) and Firefox ≥ 115.  
  - Hardware upload features (Web Serial / WebUSB / WebREPL) require **HTTPS** context and explicit user permission.  
- **Desktop Focus:** Optimized for mouse and keyboard interaction; mobile use not officially supported.

**Target Hardware**
- **ESP32-based boards**: Obo Play and Obo Car with MicroPython firmware.  

### 2.5 Design and Implementation Constraints

Development of **Obo Blocks** is subject to the following design and technical limitations:

#### A. Technical and Framework Constraints
- **Technology Stack:**  
  - Current implementation uses vanilla JavaScript bundled with Webpack.  
  - Planned migration to NextJS for modular componentization.
- **Third-Party Dependencies:**  
  - Google Blockly for visual programming workspace.  
  - Pyodide or MicroPython WASM runtimes for in-browser code execution.  
  - Web Serial or Web REPL APIs for hardware communication.
- **Browser API Limitations:**  
  - Web Serial and Web USB require secure (HTTPS) contexts and explicit user permission.  

#### B. Performance and Resource Constraints
- **Sandboxing:** Python execution via Pyodide or MicroPython WASM occurs in web workers to isolate memory and CPU usage.  
- **ESP32 Hardware Limits:** File size, memory, and library availability on the device constrain program complexity.

#### C. Security Constraints
- Executing arbitrary Python code in the browser mandates strict **sandboxing** and **time-bounded execution**.  
- Web Serial operations are user-initiated only; the application cannot auto-connect to devices.  
- Sensitive data (file contents, device identifiers) remain local to the browser; no remote storage without consent.

### 2.6 User Documentation

Deliverables:
- User guide: how to create blocks, convert to Python, run code, export/import.
- Tutorials for uploading to ESP32 and MicroPython usage.

### 2.7 Assumptions and Dependencies

Assumptions:
- Users run the app on desktop-class browsers.

## 3. System Features

### 3.1 Block-to-Python Conversion

3.1.1 Description and Priority  
- Convert visual blocks to Python code.

3.1.2 Response Sequences  
- User edits blocks; workspace change triggers code generation.  
- System converts workspace to Python and updates the code editor.

3.1.3 Functional Requirements  
- REQ-CODE-001: When the workspace changes (user drag/drop/delete), the system must generate Python code using the configured generator and display it in the code view.  
- REQ-CODE-002: Unsupported blocks must generate a clear warning and placeholder code or error marker.  
- REQ-CODE-003: Generated code must be syntactically valid for the supported Python subset.  
- REQ-CODE-004: The generator must support MicroPython-specific constructs (Pin, ADC, PWM, I2C).

### 3.2 In-browser Code Editing

3.2.1 Description and Priority  
- Allow users to upload, edit, run, and export single Python scripts directly within the browser.  

3.2.2 Response  
- User uploads a `.py` file or creates a new script in the editor.  
- The script can be edited and executed in the browser runtime.  
- The user may then export the modified script as a `.py` file if desired.

3.2.3 Functional Requirements  
- REQ-EDIT-001: Provide a browser-based code editor with Python syntax highlighting and formatting support.  
- REQ-EDIT-002: Allow users to upload a local `.py` script into the editor.  
- REQ-EDIT-003: Enable script execution within the browser using the configured runtime (Pyodide).  
- REQ-EDIT-004: Allow exporting the current script as a `.py` file to the user’s local system.  

### 3.3 Code Execution

3.3.1 Description and Priority  
- Run Python code in-browser using Pyodide in a web worker.

3.3.2 Response  
- User clicks Run → editor content is sent to worker → worker executes → output returned to console or errors displayed.

3.3.3 Functional Requirements  
- REQ-RUN-001: Use a dedicated web worker to run Pyodide to keep UI responsive.  
- REQ-RUN-002: Provide an execution timeout and stop/cancel capabilities.  
- REQ-RUN-003: Display stdout in a terminal-like output area; include error tracebacks.  
- REQ-RUN-004: Limit allowed standard library modules.

### 3.4 MicroPython Support & Hardware Integration

3.4.1 Description and Priority  
- Provide MicroPython block definitions, code generation, and compatibility for ESP32 hardware (Obo Play and Obo Car).

3.4.2 Functional Requirements  
- REQ-MP-001: Provide MicroPython-related blocks and flyouts.  
- REQ-MP-002: The generator must produce MicroPython-compatible code.  
- REQ-MP-003: Ensure generated code can execute on ESP32 devices with minimal modification.  
- REQ-MP-004: Include code patterns for basic hardware operations (GPIO, ADC, PWM).

### 3.5 ESP32 (Obo Car and Obo Play) Code Uploader

3.5.1 Description and Priority  
- Upload MicroPython scripts to a connected ESP32 hardware device using the Web Serial API.

3.5.2 Response  
- User selects device and clicks Upload → system opens serial connection → writes `.py` file → verifies contents by reading back or checksum → displays success/failure.

3.5.3 Functional Requirements  
- REQ-UPLOAD-001: Provide a device selection UI listing detected serial devices.  
- REQ-UPLOAD-002: On upload, open serial port, write file contents, and verify by reading the file back or running a verification command.  
- REQ-UPLOAD-003: Graceful handling of device busy, permission denied, timeouts, and disconnections.  
- REQ-UPLOAD-004: Support both direct `.py` file upload and batch uploads with dependencies.

### 3.6 Package Management (Project-level MicroPython)

3.6.1 Description and Priority  
- Provide a built-in MicroPython package manager for ESP32-based devices (Obo Play and Obo Car).

3.6.2 Functional Requirements  
- REQ-PM-001: Provide an in-app "MicroPython Library Manager" that allows users to select common MicroPython modules and include them during upload.  
- REQ-PM-002: Support installation of official MicroPython libraries from the micropython-lib index.  
- REQ-PM-003: Cache installed packages per device and display version information.  
- REQ-PM-004: Verify library integrity before upload and prevent redundant transfers.

### 3.7 ESP32 File Management

3.7.1 Description and Priority  
- Enable users to manage files directly on connected ESP32 boards — upload, rename, delete, and inspect code files stored in device memory.

3.7.2 Response  
- User connects device → File Manager loads directory structure from ESP32 filesystem → user performs actions (upload, rename, delete) → UI updates accordingly.

3.7.3 Functional Requirements  
- REQ-FM-001: Implement a File Manager UI displaying the ESP32 filesystem tree.  
- REQ-FM-002: Support operations such as create, delete, rename, and overwrite files on the device.  
- REQ-FM-003: Allow uploading local `.py`, `.json`, or `.txt` files to the ESP32.  
- REQ-FM-004: Display available device storage and prevent exceeding memory limits.  
- REQ-FM-005: Handle IO exceptions such as permission errors or insufficient space.

## 4. External Interface Requirements

### 4.1 User Interfaces

- Main workspace page with left-side Blockly workspace and right-side code viewer/editor and output console.
- UI standards:
  - Clear "Edit", "Run", "Stop", "Export", "Import" actions including descriptive notifications.
  - Error messages should include short explanation.

### 4.2 Hardware Interfaces

**Supported Hardware:**  
- **ESP32-based boards:** Obo Car and Obo Play.

**Connection Methods**
- Web Serial API (browser-native serial communication).  

**Hardware Interaction**
- Supports MicroPython REPL commands for:
  - Uploading `.py` files.
  - Listing, renaming, or deleting files.
  - Querying available storage space.
- Device must run **MicroPython v1.20+*.

**Physical Requirements**
- USB connection or Wi-Fi link between host and ESP32.
- Device must have serial permissions granted by the browser.

## 5. Nonfunctional Requirements

### 5.1 Performance Requirements

- UI responsiveness: workspace interactions must respond within 100ms for common actions.
- Code generation: workspace-to-code should complete within 200–500ms for typical workspace sizes.

### 5.2 Safety Requirements

- The app must prevent any action that could unintentionally modify, erase, or destabilize the ESP32’s system or file structure to connected devices. 
- Upload actions should require explicit user confirmation.
- For device writes, present an explicit warning about overwriting files on target devices.

### 5.3 Security Requirements

- No untrusted network requests from executed code unless explicitly allowed with user consent.
- For device communication, rely on browser permission dialogs and never store device credentials.
- Serve the app over HTTPS to enable Web Serial/WebUSB and Clipboard.

## 6. Other Requirements

- Accessibility: Aim for keyboard navigation (future implementation).

### Appendix A: Glossary

- Blockly: Visual programming library.
- Pyodide: Python interpreter compiled to WebAssembly to run in-browser.
- MicroPython: Python implementation for microcontrollers (ESP32).
- Workspace JSON: Serialized Blockly workspace format.
- REPL: Read-Eval-Print Loop.