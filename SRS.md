# SRS.md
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

## Introduction
The purpose of this document is to outline the requirements for **Obo Blocks**, a Scratch-Blocks → Python code converter with code evaluation using **Pyodide**. Obo Blocks facilitates the transition from visual programming to text-based programming for students and teachers at **Roboticgen Academy**.

## Scope
Obo Blocks converts Scratch-Blocks programs into Python, supports editing the generated code, executes Python code in-browser (Pyodide), and supports a MicroPython extension with the ability to upload code to ESP32 (MagicBit). Target users are students and teachers at Roboticgen Academy.

## Features
1. **Block-to-Code Conversion** — Convert Scratch-Blocks programs into equivalent Python code.  
2. **Code Modification** — Modify generated Python code (no backward conversion to blocks).  
3. **Code Evaluation** — Interpret Python code in the platform using Pyodide.  
4. **MicroPython Extension** — Emulate basic hardware and run MicroPython code (with Coffee Code research completion).  
5. **Web-Driven Code Uploader** — Upload generated code snippets to ESP32.
6. **Advanced File Management** — File tree, DnD uploads, multi-format support.  
7. **Package Management** — Install/manage MicroPython libraries (official/custom).  
8. **Enhanced Code Editing** — Real-time validation, completion, formatting.  
9. **Multiple Connectivity Options** — USB, Wi-Fi, Bluetooth LE, P2P.  
10. **Virtual Device Emulation** — Browser-based MicroPython environment.

## Functional Requirements

### Block-to-Code Conversion
1. Translate Scratch-Blocks → Python.  
2. Support common constructs: logic, loops, conditionals, variables, functions.  
3. Provide informative errors for unsupported blocks/invalid configs.

### Code Modification
1. Syntax highlighting when editing generated Python.  
2. Autocompletion and code suggestions.

### Code Evaluation
1. Execute Python code via Pyodide in the browser.  
2. Display standard output and errors.  
3. Sandboxed execution for security and stability.

### MicroPython Extension
1. Support basic libraries (e.g., `Pin`, `time`).

### Web-Driven Code Uploader
1. **Open Serial Port (USB)** to upload code to ESP32.  
2. **Configure Device Parameters** — Identify ESP32 among connected devices.  
3. **Upload to ESP32** — Write MicroPython file(s) and verify by reading back.  
4. **Handle I/O Exceptions** robustly.

#### Advanced File Management
1. File explorer (tree)
2. Drag and Drop (DnD) upload
3. Multi-format support (`.py`, `.mpy`, `.json`, `.md`, `.txt`, `.toml`, `.pem`)
4. File Operations - create/delete/rename/move
5. Hex viewer, UTF-8, storage stats.

#### Package Management System
1. Official index integration
2. Custom/GitHub installs
3. Dependency resolution
4. `.mpy` compilation
5. version pinning.

#### Enhanced Code Editing
1. Real-time validation (mpy-cross WASM), 
2. Code Completion
3. Advanced syntax highlighting
4. Error hints

#### Multi-Protocol Connectivity
1. WebSerial (USB)
2. Wi-Fi WebREPL
3. Bluetooth LE
4. graceful fallbacks.

#### Virtual Device Emulation
1. Browser MicroPython VM
2. Basic hardware simulation
3. Library testing
4. Offline development
5. Education mode.

## Interfaces

### User Interfaces
- **Blockly Workspace** — Build programs with blocks.  
- **Code Viewer/Editor** — Display and edit generated Python.  
- **Output Console** — Show execution output/errors.

### Hardware Interfaces
- Communicate with ESP32 to upload MicroPython code via **USB**.
- **WebSerial API**, **Web Bluetooth API**.

## Non-Functional Requirements

### Performance
1. Responsive UI.  
2. Efficient large-file handling.  
3. Real-time validation (WASM mpy-cross).  
4. Optimized package installation speeds.

### Security
1. Sandboxed code execution.  
2. Protected file operations and access control.   

### Usability
1. Intuitive UI for students/teachers.  
2. Mobile/tablet responsive.  
3. Accessibility (screen readers/keyboard).  

## Preliminary Schedule

### Development Phases
- Requirements — **1 week**  
- Design & Architecture — **3 weeks**  
- Frontend — **8 weeks**  
- Backend — **8 weeks**  
- Integration & Testing — **6 weeks**  
- Deployment — **2 weeks**

### Milestones
- Requirements ✓  
- Design & Architecture ✓  
- **Frontend**: R1.0–R5.0 ✓, R6.0 pending  
- **Backend**: R1.0–R5.0 ✓, R6.0 pending  
- Integration & Testing: Initial deployment ✓, Testing ◻︎  
- Final Deployment: ◻︎

## Appendix — Release Notes (Summary)
- **R1.0**: UI only  
- **R2.0**: Basic Python (no execution)  
- **R3.0**: Python execution  
- **R4.0**: Code modification  
- **R5.0**: MicroPython blocks  
- **R6.0**: ESP32 upload  
- **R7.0**: ViperIDE file interface  
- **R8.0**: Package management  
- **R9.0**: Enhanced editor  
- **R10.0**: Multi-protocol connectivity  
- **R11.0**: Virtual device emulation  
- **Review**: Final QA & polish

## Glossary
- **Blockly** — Google’s web-based visual programming.  
- **Scratch Blocks** — MIT blocks-based programming.  
- **Pyodide** — CPython in the browser (WASM).  
- **Python Basic Functionalities** — Variables, arithmetic, control flow, I/O.  
- **Python Code Interpretation** — Execute code snippets in browser.

## References
*   [Blocky](https://developers.google.com/blockly)
*   [Python](https://www.python.org/)
*   [Pydiode](https://pyodide.org/en/stable/)
*   [ViperIDE](https://github.com/vshymanskyy/ViperIDE)
*   [MicroPython](https://micropython.org/) - Python for Microcontrollers
*   [CircuitPython](https://circuitpython.org/) - Python for Microcontrollers
*   [CodeMirror](https://codemirror.net/) - Web-based Code Editor
*   [WebSerial API](https://web.dev/serial/) - Web Serial API Specification
*   [Web Bluetooth API](https://web.dev/bluetooth/) - Web Bluetooth API Specification
