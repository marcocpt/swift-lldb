# Swift-LLDB Code Architecture Preview

> **Note:** This repository is frozen and preserved for historical purposes.
> Active development has moved to [apple/llvm-project](https://github.com/apple/llvm-project).

This document provides a comprehensive architectural overview of the Swift-LLDB
codebase to help new contributors quickly understand the structure and design.

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [Repository Layout](#2-repository-layout)
3. [Core Modules (`source/`)](#3-core-modules-source)
4. [Plugin System (`source/Plugins/`)](#4-plugin-system-sourceplugins)
5. [Public API (`include/` & `source/API/`)](#5-public-api-include--sourceapi)
6. [Tools (`tools/`)](#6-tools-tools)
7. [Testing Infrastructure](#7-testing-infrastructure)
8. [Key Data Flows](#8-key-data-flows)
9. [Swift-Specific Extensions](#9-swift-specific-extensions)
10. [Build System](#10-build-system)

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            USER INTERFACE LAYER                         │
│                                                                         │
│   lldb (driver)   lldb-vscode   lldb-server   repl   Python scripts    │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────────┐
│                          PUBLIC API LAYER                               │
│                                                                         │
│   SBDebugger  SBTarget  SBProcess  SBThread  SBFrame  SBValue  ...     │
│   (include/lldb/API/  +  source/API/)                                  │
│   ↕ Python/SWIG bindings (packages/Python/lldb/)                       │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────────┐
│                         CORE MODULES LAYER                              │
│                                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │  Target  │ │  Symbol  │ │Expression│ │Breakpoint│ │DataFormatters│  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └─────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │   Core   │ │  Commands│ │Interpreter│ │   Host   │ │   Utility   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └─────────────┘  │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────────┐
│                          PLUGIN LAYER                                   │
│                                                                         │
│  Process  Platform  ObjectFile  SymbolFile  Language  ExpressionParser  │
│  DynamicLoader  ABI  Disassembler  LanguageRuntime  ScriptInterpreter  │
│  (source/Plugins/)                                                      │
└─────────────────────────────────────────────────────────────────────────┘
```

The design follows a strict **layered architecture**:

- **User Interface Layer** – end-user-facing tools that call the Public API.
- **Public API Layer** – stable, SWIG-compatible C++ classes (`SB*`) that
  shield callers from internal churn.
- **Core Modules Layer** – debugger subsystems (target model, symbol parsing,
  expression evaluation, etc.) that are always compiled in.
- **Plugin Layer** – platform/architecture/language specifics compiled as
  optional, loadable components.

---

## 2. Repository Layout

```
swift-lldb/
├── include/lldb/          # Public and private headers (mirrors source/)
│   ├── API/               # SB* public C++ API headers
│   ├── Breakpoint/
│   ├── Core/
│   ├── DataFormatters/
│   ├── Expression/
│   ├── Host/
│   ├── Interpreter/
│   ├── Symbol/
│   ├── Target/
│   ├── Utility/
│   └── lldb-*.h           # Forward declarations, enumerations, version
├── source/                # Implementation (see §3 & §4)
│   ├── API/
│   ├── Breakpoint/
│   ├── Commands/
│   ├── Core/
│   ├── DataFormatters/
│   ├── Expression/
│   ├── Host/
│   ├── Initialization/
│   ├── Interpreter/
│   ├── Plugins/           # All plugin implementations (see §4)
│   ├── Symbol/
│   ├── Target/
│   ├── Utility/
│   └── lldb.cpp           # Library entry point
├── tools/                 # Executable front-ends (see §6)
├── packages/Python/       # Python SWIG bindings & lldbsuite test helpers
├── test/                  # High-level functional tests (symlink → lldbsuite)
├── unittests/             # GoogleTest unit tests
├── lit/                   # LLVM Integrated Tester (LIT) test suites
├── docs/                  # RST/Doxygen documentation
├── cmake/                 # CMake build modules
├── scripts/               # Build, SWIG, Buildbot scripts
├── examples/              # Usage examples (Python, plugins, formatters)
├── utils/                 # LIT support, Vim integration, TableGen tools
└── third_party/           # Vendored dependencies (Python headers)
```

---

## 3. Core Modules (`source/`)

### 3.1 API

**Path:** `source/API/` | **Headers:** `include/lldb/API/`

The **Scripting Bridge (SB) API** is the stable public C++ interface.

Design constraints:
- Classes **cannot** inherit from any other class.
- Classes **cannot** contain virtual methods.
- Classes must be **SWIG-compatible** (Python bindings generated from these).
- Each class holds a single opaque pointer (pimpl) to the private
  implementation, so internal layouts can change freely.
- The interface is deliberately minimal.

Key classes: `SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`,
`SBFrame`, `SBValue`, `SBBreakpoint`, `SBSymbol`, `SBType`, `SBModule`.

### 3.2 Breakpoint

**Path:** `source/Breakpoint/`

Breakpoints are **symbolic** – they continuously re-resolve themselves as
shared libraries load/unload.

```
Breakpoint  (1)──▶(N)  BreakpointLocation
    │                         │
    │ options                 │ per-location options
    ▼                         ▼
BreakpointOptions        Address (resolved)
```

Breakpoints can be scoped to a single shared library or span all libraries.
Options (conditions, ignore counts, callbacks) can be set at the `Breakpoint`
level and then overridden on individual `BreakpointLocation`s.

### 3.3 Commands

**Path:** `source/Commands/`

Every textual command is backed by a `CommandObject` or
`CommandObjectMultiword`.

```
CommandInterpreter
    └── CommandObjectMultiword  ("thread")
            ├── CommandObject   ("thread list")
            ├── CommandObject   ("thread select")
            └── CommandObjectMultiword ("thread plan")
                    ├── CommandObject ("thread plan list")
                    └── CommandObject ("thread plan discard")
```

Commands can declare **option groups** that are logically grouped together;
the help system reads these to display structured usage text.

### 3.4 Core

**Path:** `source/Core/`

Fundamental debugger utilities shared by all other modules:

| Class / Concept | Purpose |
|---|---|
| `Debugger` | Root object; owns Targets, the command interpreter, and I/O |
| `Address` | Section-offset addressing – virtual address + owning section |
| `Broadcaster / Event / Listener` | Async event pub/sub system |
| `Communication / Connection` | Low-level I/O abstraction |
| `Mangled` | Mangled + demangled name pair |
| `SourceManager` | Source file caching and display |
| `ValueObject` | Lazy-evaluated value hierarchy for variables |
| `Module` | Represents a single shared library / executable |
| `ModuleList` | Ordered collection of Modules owned by a Target |

### 3.5 DataFormatters

**Path:** `source/DataFormatters/`

A layered subsystem that lets users control how `ValueObject`s are displayed:

```
DataVisualization (top-level manager)
    ├── TypeSummaryImpl      (one-line summary string)
    ├── TypeFormatImpl       (raw value format, e.g. hex/binary)
    ├── TypeSyntheticImpl    (synthetic children provider)
    └── TypeFilterImpl       (hide/reorder children)
```

Formatters are matched by **type name** (exact, regex, or cascade), and
are manipulated through the `type` command family.

### 3.6 Expression

**Path:** `source/Expression/`

Two complementary expression evaluation mechanisms:

1. **DWARF Expression Evaluator** – evaluates compact DWARF byte-code
   expressions embedded in debug info (location expressions, range checks,
   etc.).  Extended to support type promotion, symbolic variable references,
   assignment, and address-of operators.

2. **Clang-based JIT Evaluator** – compiles arbitrary C/C++/Objective-C
   (and Swift, via plugin) expressions with a full Clang instance.  Clang's
   identifier lookup is hooked so the compiler can resolve program symbols.
   The resulting LLVM IR is either:
   - **JIT-compiled** and executed inside the target process, or
   - **Interpreted** (IR interpreter) when JIT is unavailable.

```
User types expression
        │
        ▼
ExpressionParser (Clang or Swift plugin)
        │  parses + compiles to LLVM IR / AST
        ▼
IRInterpreter ──OR── IRExecutionUnit (JIT)
        │                    │
        ▼                    ▼
  evaluate locally    inject into target process
                             │
                             ▼
                      return result value
```

### 3.7 Host

**Path:** `source/Host/`

OS abstraction layer:

- **System info** – architecture triple, process enumeration, user info.
- **Process launching** – `ProcessLaunchInfo`, `ProcessAttachInfo`.
- **I/O primitives** – `Pipe`, `Socket`, `Terminal`.
- **NativeProcess / NativeThread** – base classes used by `lldb-server` for
  low-level, in-process debugging (as opposed to the remote protocol path).
- **File / FileSystem** – portable file operations.
- **XML** – libxml2 wrapper used for parsing plist/XML data.

### 3.8 Interpreter

**Path:** `source/Interpreter/`

Houses the `CommandInterpreter`, which:
- Drives the interactive REPL command loop.
- Dispatches commands to `CommandObject` instances.
- Tracks command history and alias expansion.
- Hosts the `ScriptInterpreter` plugin (Python or None).

### 3.9 Symbol

**Path:** `source/Symbol/`

All classes related to **debug information** and **object file layout**:

| Class | Purpose |
|---|---|
| `CompileUnit` | Source file + its functions/types/vars |
| `Function` | Function with address range + debug info |
| `Block` | Lexical / inlined block within a function |
| `Symbol` | Entry from a symbol table (may lack debug info) |
| `Type` | C/ObjC/Swift type representation |
| `Variable` | Variable (local, global, parameter) |
| `LineTable` | Maps source lines ↔ addresses |
| `ClangASTContext` | Clang type system integration |
| `SwiftASTContext` | Swift type system integration |

### 3.10 Target

**Path:** `source/Target/`

The heart of a debugging session:

```
Target (one per binary being debugged)
  ├── ModuleList        (loaded images)
  ├── BreakpointList    (user breakpoints)
  ├── WatchpointList
  └── Process (zero or one running process)
        ├── ThreadList
        │     └── Thread (one per OS thread)
        │           └── StackFrameList
        │                 └── StackFrame
        │                       ├── RegisterContext
        │                       └── VariableList
        ├── DynamicLoader (plugin)
        ├── SystemRuntime (plugin)
        ├── JITLoaderList (plugins)
        └── LanguageRuntime (plugins, one per language)
```

Also contains:
- `ABI` – calling convention, stack pointer management.
- `ExecutionContext` – baton passed to commands & formatters (Target +
  Process + Thread + Frame).
- `ThreadPlan` – cooperative stack of execution strategies (step-over,
  step-into, run-to-address, etc.).

### 3.11 Utility

**Path:** `source/Utility/`

Lowest-level building blocks with no debugger-specific dependencies:

| Facility | Classes |
|---|---|
| Path manipulation | `FileSpec` |
| Architecture | `ArchSpec` |
| Data I/O | `DataBuffer`, `DataEncoder`, `DataExtractor` |
| Logging | `Log`, `LogChannel` |
| Structured data / JSON | `StructuredData`, `JSONParser` |
| Streams | `Stream`, `StreamString`, `StreamFile` |
| Timers | `Timer` |
| Misc | `Args`, `RegularExpression`, `StringList`, `UUID` |

---

## 4. Plugin System (`source/Plugins/`)

Almost every platform-, architecture-, and language-specific feature is
implemented as a **plugin**. Plugins self-register on startup via static
initializers; the plugin manager selects the best match at runtime.

```
PluginManager (singleton)
    ├── register*(name, create_fn)   ← called by plugin static initializers
    └── create*(…)                  ← called by Core/Target when needed
```

### Plugin Categories

#### 4.1 ABI (16 implementations)
Handles calling conventions, register assignment, and return value extraction.

| ABI | Targets |
|---|---|
| `MacOSX-arm` | Apple ARM 32-bit |
| `MacOSX-arm64` | Apple ARM 64-bit |
| `MacOSX-i386` | Apple i386 |
| `SysV-arm` / `arm64` | Linux/ELF ARM |
| `SysV-hexagon` | Qualcomm Hexagon DSP |
| `SysV-i386` | Linux/ELF i386 |
| `SysV-mips` / `mips64` | MIPS |
| `SysV-ppc` / `ppc64` | PowerPC |
| `SysV-s390x` | IBM System Z |
| `SysV-x86_64` | Linux/ELF x86-64 |
| `Windows-x86_64` | Windows x86-64 |

#### 4.2 Architecture
Post-process `Instruction` lists for architecture-specific semantics:
`arm`, `mips`, `ppc64`.

#### 4.3 Disassembler
- `LLVM` – wraps LLVM MC disassembler (supports all LLVM targets).

#### 4.4 DynamicLoader
Tracks shared library loads/unloads and notifies breakpoints:

| Plugin | Platform |
|---|---|
| `MacOSX-DYLD` | macOS user space |
| `Darwin-Kernel` | macOS/iOS kernel |
| `POSIX-DYLD` | Linux / FreeBSD |
| `Windows-DYLD` | Windows |
| `Hexagon-DYLD` | Hexagon DSP |
| `Static` | Statically-linked binaries |

#### 4.5 ExpressionParser
Compiles and evaluates user expressions:

| Plugin | Language |
|---|---|
| `Clang` | C, C++, Objective-C, Objective-C++ |
| `Swift` | Swift (uses the Swift compiler library) |

#### 4.6 Instruction
Provides emulation for specific instruction sets used during single-step
and unwind assembly analysis: `ARM`, `ARM64`, `MIPS`, `MIPS64`, `PPC64`.

#### 4.7 InstrumentationRuntime
Intercepts reports from compiler-inserted sanitizer runtimes:

| Plugin | Sanitizer |
|---|---|
| `AddressSanitizer` | Memory error detection |
| `ThreadSanitizer` | Data-race detection |
| `UndefinedBehaviorSanitizer` | UB detection |
| `MainThreadChecker` | UIKit thread-safety (Apple) |
| `SwiftRuntimeReporting` | Swift runtime error reporting |

#### 4.8 JITLoader
- `GDB` – parses GDB JIT registration interface to debug JIT-compiled code.

#### 4.9 Language
Per-language type/value display helpers:

| Plugin | Language |
|---|---|
| `ClangCommon` | Shared Clang helpers |
| `CPlusPlus` | C++ name demangling, vtable inspection |
| `ObjC` | Objective-C class/method inspection |
| `ObjCPlusPlus` | Objective-C++ |
| `Swift` | Swift metadata, optionals, existentials |

#### 4.10 LanguageRuntime
High-level language runtime support (exception handling, dynamic dispatch):

| Plugin | Language |
|---|---|
| `CPlusPlus` | C++ ABI, exception unwinding |
| `ObjCLanguageRuntime` | NSObject, KVO, objc_msgSend |
| `RenderScript` | Android RenderScript |

#### 4.11 MemoryHistory
- `ASan` – reconstructs memory allocation history using AddressSanitizer's
  shadow memory.

#### 4.12 ObjectContainer
Handles archive/fat-binary formats:

| Plugin | Format |
|---|---|
| `BSD-Archive` | `.a` static libraries |
| `Universal-MachO` | macOS fat binaries |

#### 4.13 ObjectFile
Parses executable and object file formats:

| Plugin | Format |
|---|---|
| `Breakpad` | Breakpad `.sym` files |
| `ELF` | ELF (Linux/FreeBSD/Android) |
| `JIT` | In-memory JIT objects |
| `Mach-O` | macOS/iOS Mach-O |
| `PECOFF` | Windows PE/COFF |

#### 4.14 OperatingSystem
- `Python` – allows Python scripts to synthesize OS-level thread information
  (useful for user-space thread libraries or RTOS debugging).

#### 4.15 Platform
Abstracts the target operating environment (remote or local):

| Plugin | Environment |
|---|---|
| `MacOSX` | macOS (local) |
| `iOS` | iOS device (remote via debugserver) |
| `Linux` | Linux (local or remote) |
| `FreeBSD` | FreeBSD |
| `NetBSD` | NetBSD |
| `OpenBSD` | OpenBSD |
| `Android` | Android device |
| `Windows` | Windows |
| `gdb-server` | Any host via GDB remote protocol |
| `POSIX` | Shared POSIX base |

#### 4.16 Process
Provides process control (launch, attach, resume, stop, kill):

| Plugin | Mechanism |
|---|---|
| `gdb-remote` | GDB remote serial protocol (default for remote targets) |
| `Darwin` | macOS `task_for_pid` / `mach_exception` |
| `MacOSX-Kernel` | macOS/iOS kernel debugging via KDP |
| `Linux` | `ptrace` on Linux |
| `FreeBSD` | `ptrace` on FreeBSD |
| `NetBSD` | `ptrace` on NetBSD |
| `Windows` | Win32 debug APIs |
| `elf-core` | ELF core dump |
| `mach-core` | Mach-O core dump |
| `minidump` | Windows/Breakpad minidump |
| `POSIX` | Shared POSIX helpers |

#### 4.17 ScriptInterpreter
- `None` – no scripting support.
- `Python` – embeds CPython, exposes all SB API objects to scripts.

#### 4.18 StructuredData
Plugins that consume asynchronous structured data events from the process:
- `DarwinLog` – Apple's unified logging (os_log) integration.

#### 4.19 SymbolFile
Parses debug information:

| Plugin | Format |
|---|---|
| `DWARF` | DWARF 2-5 (primary format) |
| `Symtab` | Symbol-table-only (no debug info) |
| `Breakpad` | Breakpad symbol files |
| `PDB` | Microsoft PDB |
| `NativePDB` | New native PDB reader |

#### 4.20 SymbolVendor
Locates and loads symbol files:
- `ELF` – searches standard Linux paths, debuginfod.
- `MacOSX` – Spotlight/dSYM bundle lookup.

#### 4.21 SystemRuntime
- `MacOSX` – integrates with Apple's `libdispatch` (GCD) for queue-aware
  debugging.

#### 4.22 UnwindAssembly
Produces CFI (call-frame information) by analyzing function prologues when
DWARF unwind info is absent:
- `InstEmulation` – generic instruction emulator.
- `x86` – optimized x86/x86-64 prologue analyzer.

---

## 5. Public API (`include/` & `source/API/`)

```
┌─────────────────────────────────────────────────────────────────┐
│  Python script / lldb CLI / IDE adapter                        │
│                ↕                                                │
│  Python SWIG bindings  (packages/Python/lldb/)                 │
│                ↕                                                │
│  SB* C++ Classes  (include/lldb/API/ + source/API/)            │
│                ↕                                                │
│  lldb_private::* classes  (include/lldb/  + source/)           │
└─────────────────────────────────────────────────────────────────┘
```

The SB API **never** exposes `lldb_private` types directly.  Each SB object
stores either a `shared_ptr` or a raw pointer to its private counterpart and
forwards calls through it.

SWIG interface files live in `scripts/interface/` and are used to auto-generate
Python (and potentially other language) wrappers.

---

## 6. Tools (`tools/`)

| Tool | Description |
|---|---|
| `driver` | Main `lldb` command-line front-end |
| `debugserver` | macOS/iOS debug server (Mach exception + task access) |
| `lldb-server` | Unified server for Linux/remote platforms (combines gdb-server + platform) |
| `lldb-vscode` | Debug Adapter Protocol (DAP) server for VS Code and other IDEs |
| `repl` | Swift Read-Eval-Print Loop |
| `argdumper` | Dumps process arguments (used by platform launchers) |
| `darwin-debug` | Low-level macOS process launcher that stops at `main` |
| `darwin-threads` | macOS thread state inspection utility |
| `compact-unwind` | Dumps Apple compact unwind tables |
| `intel-features` | Intel MPX / PT feature support |
| `lldb-instr` | Instruments a process for recording |
| `lldb-test` | Developer utility for testing individual LLDB subsystems |

---

## 7. Testing Infrastructure

### 7.1 Unit Tests (`unittests/`)

GoogleTest-based, organized by subsystem:

```
unittests/
├── Core/
├── Disassembler/
├── Editline/
├── Interpreter/
├── Language/
├── ObjectFile/
├── Process/
├── Symbol/
├── SymbolFile/
├── Target/
├── UnwindAssembly/
├── debugserver/
└── TestingSupport/
```

Run with: `ninja check-lldb-unit`

### 7.2 Functional Tests (`test/` / `packages/Python/lldbsuite/`)

PyTest-based end-to-end tests that launch real processes.  Test files follow
the pattern `TestXxx.py` and inherit from `lldbtest.TestBase`.

Run with: `ninja check-lldb`

### 7.3 LIT Tests (`lit/`)

LLVM Integrated Tester suites for command-line, expression, and feature tests:

```
lit/
├── Breakpoint/      Expression/   Modules/     Register/   Swift/
├── Commands/        ExecControl/  Process/     Reproducer/ SwiftREPL/
├── Driver/          Interact/     Python/      Settings/   Unwind/
└── SymbolFile/      ...
```

Run with: `ninja check-lldb-lit`

---

## 8. Key Data Flows

### 8.1 Debugging Session Lifecycle

```
1. lldb binary starts → SBDebugger::Create()
2. User: "target create /path/to/binary"
   → SBDebugger::CreateTarget() → Target::Create()
   → ObjectFile plugin parses binary
   → SymbolFile plugin parses debug info
3. User: "breakpoint set -n main"
   → Breakpoint created, resolver attached
   → BreakpointLocation resolved (if symbols loaded)
4. User: "run"
   → Process plugin launched (e.g. ProcessGDBRemote)
   → DynamicLoader plugin attached
   → Breakpoints re-resolved on each dylib load
5. Process hits breakpoint → SIGSTOP / exception
   → Threads enumerated → StackFrames created on demand
   → Registers and variables available via RegisterContext
6. User: "expr myVar + 1"
   → ExpressionParser plugin (Clang/Swift) compiles expression
   → JIT or IR-interpret in process
   → Result returned as SBValue
7. User: "continue" / "quit"
```

### 8.2 Expression Evaluation

```
CommandObjectExpression::DoExecute()
        │
        ▼
Target::EvaluateExpression()
        │
        ▼
ExpressionParser (Clang or Swift plugin)
  ├── Clang: UserExpression → ClangUserExpression
  │     ├── compile with ClangASTContext
  │     ├── link with IRExecutionUnit
  │     └── run in process / IR-interpret
  └── Swift: UserExpression → SwiftUserExpression
        ├── compile with SwiftASTContext
        └── run in process
        │
        ▼
ExpressionResult → SBValue
```

### 8.3 Breakpoint Resolution

```
User sets breakpoint (name, file+line, address, regex, …)
        │
        ▼
Breakpoint + BreakpointResolver (strategy object)
        │
        ▼  (for each Module loaded now or in future)
BreakpointResolver::SearchCallback()
  ├── asks SymbolFile for matching addresses
  ├── creates BreakpointLocation(s)
  └── writes trap instruction via Process::WriteTrapAtAddress()
        │
  When process resumes and hits trap:
        ▼
ProcessGDBRemote receives stop reply
        │
        ▼
StopInfoBreakpoint created → Thread::GetStopInfo()
        │
        ▼
Breakpoint conditions / callbacks evaluated
        │
        ▼
User notified (or process auto-resumes)
```

### 8.4 Stack Unwinding

```
Thread::GetStackFrameAtIndex(n)
        │
        ▼
Unwinder (DWARF CFI, compact unwind, or assembly heuristic)
  ├── Reads .eh_frame / .debug_frame (DWARF plugin)
  ├── Reads __unwind_info (Mac compact-unwind)
  └── Falls back to UnwindAssembly plugin (prologue analysis)
        │
        ▼
RegisterContext per frame (registers restored via CFA rules)
        │
        ▼
SymbolFile resolves PC → Function + Block + Line
```

---

## 9. Swift-Specific Extensions

Swift support is added through the standard plugin infrastructure, without
modifying the core LLDB code:

| Component | Location | Purpose |
|---|---|---|
| `Language/Swift` | `source/Plugins/Language/Swift/` | Swift type display, optionals, existentials, tuples |
| `ExpressionParser/Swift` | `source/Plugins/ExpressionParser/Swift/` | Compiles Swift expressions via `libswiftCore` |
| `SwiftASTContext` | `source/Symbol/SwiftASTContext.*` | Hosts a Swift compiler AST context for type resolution |
| `SwiftRuntimeReporting` | `source/Plugins/InstrumentationRuntime/SwiftRuntimeReporting/` | Intercepts Swift runtime error reports |
| REPL | `tools/repl/` | Interactive Swift REPL built on LLDB expression evaluation |
| LIT tests | `lit/Swift/`, `lit/SwiftREPL/` | Swift-specific test suites |

The `SwiftASTContext` follows the same pattern as `ClangASTContext` – it is a
`TypeSystem` subclass that bridges between LLDB's type model and the Swift
compiler's internal type representation.

---

## 10. Build System

```
cmake/                         # Custom CMake modules
CMakeLists.txt                 # Top-level build definition
└── includes subdirectories via add_subdirectory()

Key CMake targets:
  liblldb       – shared library containing all of LLDB
  lldb          – command-line driver (links liblldb)
  lldb-server   – standalone server (static link)
  check-lldb    – run Python functional test suite
  check-lldb-unit – run GoogleTest unit tests
  check-lldb-lit  – run LIT tests
```

### Build Prerequisites

- CMake ≥ 3.13
- C++14 toolchain (clang recommended)
- LLVM + Clang sources (built together or as prebuilt)
- Swift toolchain sources (for Swift expression parser)
- Python 3 (for scripting bindings and tests)
- SWIG (for Python binding generation)

### Typical Build

```bash
mkdir myswift && cd myswift
git clone https://github.com/apple/swift.git swift
./swift/utils/update-checkout
./swift/utils/build-script -r --lldb
```

---

*For further details see [`docs/use/architecture.rst`](docs/use/architecture.rst),
[`docs/structured_data/StructuredDataPlugins.md`](docs/structured_data/StructuredDataPlugins.md),
and the inline Doxygen comments throughout the source.*
