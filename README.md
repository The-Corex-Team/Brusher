# Brusher

**Brusher — Digital Painting Software**

> **It hurts, but it still paints.**

Brusher is a modern, independent desktop digital-painting application built with **C++ and Qt 6**.

The goal is simple:

**Give people a capable painting application that feels like a real desktop program — fast, understandable, self-contained, and without unnecessary complexity.**

Brusher is designed around the idea that digital painting software does not need to become an enormous ecosystem just to provide a good canvas, useful tools, layers, history, and a comfortable workflow.

---

## 🎨 What is Brusher?

Brusher is a digital painting and image-editing application focused on the essential tools artists actually need.

It provides a traditional desktop workflow with:

* A large painting canvas
* Brushes and brush-size control
* Eraser
* Fill tool
* Eyedropper
* Line tool
* Selection tools
* Text tool
* Move tool
* Zoom
* Layers
* Layer management
* Undo / redo history
* Filters
* Project serialization
* Image editing functionality
* Native desktop integration

Brusher is intended to remain approachable while still growing into a serious painting application.

---

## 🚀 Philosophy

Brusher follows a few simple principles.

### Keep it simple

The application should be understandable without requiring a manual the size of a book.

### Keep it fast

Painting software should respond immediately to the user.

A brush stroke should feel like a brush stroke — not like an interaction with a web application.

### Keep it desktop-native

Brusher is a real desktop application.

It is not dependent on a browser, an online account, or a permanent cloud connection.

### Keep it independent

Brusher is developed as an independent project with its own direction, implementation, and identity.

### Don't add complexity for the sake of complexity

Features should exist because they improve the painting experience — not simply because another application has them.

### Respect the user

The software should focus on the work.

No unnecessary distractions. No forced ecosystem. No requirement to build an online identity just to paint.

---

# 🖌️ Features

## Canvas

The canvas is the central part of Brusher.

It is designed for direct interaction with the artwork and supports the fundamental operations required for digital painting and image editing.

---

## Brushes

Brusher provides brush-based painting with adjustable brush size.

Brush size can be changed using:

```text
[    Decrease brush size
]    Increase brush size
```

This provides a quick keyboard-driven workflow familiar to users of established painting applications.

---

## Tools

Brusher currently contains or is designed around a collection of traditional painting and editing tools:

| Tool       | Purpose                       |
| ---------- | ----------------------------- |
| Brush      | Freehand painting             |
| Eraser     | Remove painted content        |
| Fill       | Fill an area with a color     |
| Eyedropper | Pick a color from the canvas  |
| Line       | Draw straight lines           |
| Selection  | Select portions of the canvas |
| Text       | Add text                      |
| Move       | Move content                  |
| Zoom       | Navigate the canvas           |

The tool system is designed so that additional functionality can be introduced without turning the interface into an overcrowded collection of buttons.

---

# 🗂️ Layers

Layers are an important part of the Brusher workflow.

They allow artwork to be separated into independently editable components rather than forcing everything onto one canvas surface.

Planned and existing layer functionality includes:

* Creating layers
* Removing layers
* Selecting layers
* Reordering layers
* Editing individual layers
* Working with multiple layers as part of a project

The layer system is intended to become one of the foundations of the application as Brusher develops.

---

# ↩️ History

Brusher includes a history system for editing operations.

The objective is to make experimentation safe:

**Try something → undo it → try something else.**

History is treated as a core part of the painting workflow rather than an optional extra.

---

# 🔍 Filters

Brusher provides image-processing functionality through filters.

The filter system is intended to grow over time while remaining integrated with the application's native editing workflow.

---

# 💾 Projects

Brusher supports project serialization so that artwork can be saved as an editable project rather than only being exported as a final image.

The long-term goal is to provide a proper Brusher project format capable of preserving information such as:

* Canvas information
* Layers
* Layer data
* Project metadata
* Editing information

This allows users to return to their work later without flattening the entire project into a single image.

---

# 🖥️ Technology

Brusher is written in **C++20** and uses **Qt 6**.

### Core technologies

* **C++20**
* **Qt 6**
* **Qt Widgets**
* **Qt OpenGL**
* **Qt OpenGLWidgets**
* **Qt SVG**
* **Qt Network**
* **CMake**

The project is structured as a native Qt desktop application rather than a web-based application wrapped inside a desktop shell.

---

# 🏗️ Build System

Brusher uses **CMake** as its build system.

The project uses Qt's CMake integration, including:

```text
qt_add_executable()
```

and Qt's deployment mechanisms.

Qt resources are handled through CMake/Qt resource support, including:

```text
CMAKE_AUTORCC
```

This allows application resources such as icons and other embedded assets to be compiled as part of the normal build process.

---

# 📦 Deployment

Brusher is designed to be distributed as a **self-contained desktop application**.

The deployment model aims to make installation straightforward:

```text
Brusher
├── bin/
│   └── brusher.exe
├── plugins/
│   └── platforms/
│       └── qwindows.dll
├── Qt6 DLLs
├── translations/
└── qt.conf
```

The application should not require the user to manually install Qt development components or configure the runtime environment.

---

# 🪟 Windows

The Windows version is built as a native x64 desktop application.

The current development environment uses:

* Qt 6.8.3
* MSVC 2022
* x64
* C++20

Windows deployment produces a self-contained application package containing Brusher, the required Qt runtime libraries, plugins, translations, and configuration.

The Windows application is also packaged with a proper installer.

---

# 🐧 Linux

Linux is part of Brusher's cross-platform direction.

The intended distribution model is a self-contained application package, including an AppDir-based deployment where appropriate.

The goal is to make Brusher usable across Linux systems without requiring users to manually reconstruct the application's Qt runtime environment.

---

# 🍎 macOS

macOS is also part of the project's cross-platform architecture.

The project uses Qt's native application-bundle support:

```text
MACOSX_BUNDLE
```

with the goal of producing a normal macOS application bundle and distributable image where appropriate.

---

# 🌍 Cross-Platform

Brusher is designed around a common codebase targeting:

* Windows
* Linux
* macOS

The objective is to keep the application itself consistent across platforms while allowing platform-specific deployment and integration where necessary.

---

# 📐 Architecture

Brusher is structured as a native Qt application with a separation between the user interface, painting functionality, project handling, and supporting systems.

The architecture is intended to remain maintainable as the application grows.

Major areas include:

```text
Application
│
├── User Interface
│   ├── Main Window
│   ├── Toolbars
│   ├── Panels
│   └── Dialogs
│
├── Canvas
│   ├── Painting
│   ├── Tools
│   ├── Selection
│   └── Zoom
│
├── Layers
│   ├── Layer Management
│   └── Layer Rendering
│
├── History
│   └── Undo / Redo
│
├── Filters
│   └── Image Processing
│
├── Project System
│   ├── Loading
│   ├── Saving
│   └── Serialization
│
└── Platform / Deployment
    ├── Windows
    ├── Linux
    └── macOS
```

The architecture will continue to evolve as the application becomes more sophisticated.

---

# 🧰 Development

A major goal of the project is to maintain a **real software-engineering workflow**.

Brusher is not intended to be assembled through a collection of generated snippets.

The project uses:

* C++
* CMake
* Qt
* Structured source code
* Native resource handling
* Reproducible builds
* Automated deployment
* Platform-specific packaging

Build and deployment logic should remain part of the project itself rather than depending on undocumented manual steps.

---

# 📁 Project Structure

A simplified structure looks like:

```text
Brusher/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   ├── ...
│   └── ...
├── resources/
│   ├── icons/
│   └── ...
├── CMake/
│   └── ...
└── README.md
```

The exact structure may evolve as development continues.

---

# 🩹 Brusher 2.0 — Bruised

Brusher 2.0 carries the codename:

## **Bruised**

> **It hurts, but it still paints.**

The name represents the project's attitude toward development.

Software development is messy.

Builds break. APIs change. Deployment fails. Bugs appear. Things occasionally hurt.

But the project keeps moving.

Brusher 2.0 is intended to represent a substantial step forward from the original application rather than simply being another version number.

The focus is on improving the foundations of Brusher while expanding its actual painting capabilities.

---

# 🎯 Long-Term Goals

Brusher is intended to grow into a complete desktop painting application while preserving its original philosophy.

Long-term areas include:

* More advanced brush engines
* Better brush customization
* Improved layer functionality
* More powerful selections
* Better project management
* Additional filters
* Improved image processing
* Better canvas navigation
* More keyboard shortcuts
* Tablet/stylus support
* More sophisticated project serialization
* Improved performance
* Better cross-platform support
* More native desktop integration
* Improved accessibility
* A cleaner and more refined interface

The objective is **not** to implement every possible feature.

The objective is to implement the *right* features well.

---

# 🔐 Independence

Brusher is designed as an independent desktop application.

Its fundamental workflow should remain available locally:

```text
User
 │
 ▼
Brusher
 │
 ├── Canvas
 ├── Tools
 ├── Layers
 ├── History
 └── Projects
```

The application should not require an online service merely to perform basic creative work.

Your painting belongs on your computer.

---

# 🧠 Why Brusher?

Because painting software should be about **painting**.

A good application should start quickly, provide the tools you need, stay out of the way, and let you concentrate on the canvas.

Brusher aims to provide exactly that.

No unnecessary complexity.

No artificial barriers.

No dependency on an enormous ecosystem.

Just a desktop application for creating things.

---

# 📜 License

Brusher's licensing information is maintained with the project source.

See the repository's license file for the current terms.

---

# 🤝 Contributing

Contributions, bug reports, ideas, testing, and technical discussion are welcome.

When contributing, please keep the project's core philosophy in mind:

> **Simple. Native. Fast. Independent.**

Features should solve real problems and improve the user experience rather than adding complexity without purpose.

---

# ⭐ Project Status

Brusher is actively developed.

The project is still evolving, and some functionality may change significantly between releases.

The current development focus is on building a solid foundation that can support the application's long-term goals.

---

## Brusher

**Digital Painting Software**

**C++20 · Qt 6 · CMake · Cross-Platform**

> **It hurts, but it still paints.**
