# HorizonForbiddenCheats – Launcher

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0891b2?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-7c3aed?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-db2777?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-ea580c?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

*Version 1.0.0*

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Capabilities](#key-capabilities)
3. [Getting Started Quickly](#getting-started-quickly)
4. [Configuration Guide](#configuration-guide)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [How to Contribute](#how-to-contribute)
8. [Legal Notice & License](#legal-notice--license)

---

## Project Overview

The **HorizonForbiddenCheats‑Launcher** is a lightweight, cross‑platform front‑end designed to manage, launch, and update the HorizonForbiddenCheats suite in a safe and reproducible manner. The repository contains the source code for the launcher itself, a set of helper scripts, and the configuration framework that enables users to tailor the experience to their own workflow.

The launcher is built with **C# (.NET 7)** and uses **AvaloniaUI** for a modern, native look on Windows, macOS, and Linux. It abstracts away the low‑level details of locating the game installation, handling version checks, and launching the appropriate modules, so users can focus on the gameplay experience rather than the mechanics of starting the tool.

> **Why a dedicated launcher?**
> • Centralised version control – the launcher automatically checks for updates and applies them without manual file replacement.
> • Environment isolation – each run occurs in a sandboxed process with clearly defined environment variables.
> • Extensibility – developers can plug in additional modules, scripts, or UI extensions via a well‑documented plugin system.

The project is open source, community‑driven, and welcomes contributions ranging from bug reports to full‑blown feature additions. All contributions are expected to follow the guidelines described later in this document.

---

## Key Capabilities

| Capability | Description | Benefit |
|------------|-------------|---------|
| **Automatic Version Detection** | The launcher reads the current version of the HorizonForbiddenCheats core from the installation folder and compares it with the latest release metadata hosted on the official repository. | Guarantees you are always running the most recent, stable build without manual checks. |
| **One‑Click Update Process** | When a newer version is available, the launcher downloads the required assets, verifies their integrity using SHA‑256 checksums, and replaces the old files atomically. | Minimises downtime and eliminates the risk of corrupted updates. |
| **Cross‑Platform UI** | Powered by AvaloniaUI, the UI adapts to native look‑and‑feel on Windows, macOS, and major Linux desktop environments. | Provides a consistent experience regardless of the operating system. |
| **Configurable Profiles** | Users can create multiple launch profiles, each with its own set of command‑line arguments, environment variables, and optional pre‑launch scripts. | Enables distinct setups for testing, development, or production use cases. |
| **Plugin Architecture** | The launcher exposes a simple `IPlugin` interface; external assemblies placed in the `Plugins` directory are loaded at runtime. | Encourages community extensions such as custom logging, telemetry, or UI widgets. |
| **Robust Logging** | All operations are logged to a rotating file system (`logs/launcher-YYYY-MM-DD.log`) with configurable verbosity levels (Info, Debug, Error). | Facilitates troubleshooting and provides a clear audit trail. |
| **Self‑Contained Distribution** | The compiled binary bundles the .NET runtime, meaning the end‑user does not need to install any additional frameworks. | Simplifies deployment on machines without developer tools installed. |
| **Secure Communication** | All network traffic (updates, metadata fetches) uses HTTPS with certificate validation, and optional client‑side certificate authentication is supported. | Protects against man‑in‑the‑middle attacks and ensures authenticity of downloaded assets. |

---

## Getting Started Quickly

Below is a step‑by‑step guide that walks you through obtaining a working copy of the launcher, configuring it for the first time, and launching the HorizonForbiddenCheats suite.

### 1. Prerequisites

| OS | Minimum Requirements | Additional Notes |
|----|----------------------|------------------|
| **Windows 10 (1809) or newer** | 64‑bit CPU, 2 GB RAM, 500 MB free disk space | No extra runtime required – the bundled .NET runtime is used. |
| **macOS 11 (Big Sur) or newer** | Apple Silicon **or** Intel 64‑bit, 2 GB RAM, 500 MB free disk space | Requires the `dotnet` host to be executable; the binary includes it. |
| **Linux (Ubuntu 20.04+, Fedora 34+, Arch)** | 64‑bit CPU, 2 GB RAM, 500 MB free disk space, glibc 2.31+ | Ensure `libicu` and `libssl` are installed (most desktop distros provide them by default). |

> **Tip:** The launcher works on any platform that can run .NET 7.0. If you are using a less common distribution, verify that the required native libraries are present.

### 2. Clone the Repository

```bash
git clone https://github.com/YourOrganization/HorizonForbiddenCheats-Launcher.git
cd HorizonForbiddenCheats-Launcher
```

### 3. Build the Launcher

The project uses the standard .NET CLI. If you prefer an IDE, Visual Studio 2022 (Windows) or Rider (cross‑platform) will also work.

```bash
# Restore dependencies and build the solution
dotnet restore
dotnet build -c Release
```

The compiled executable will be located at `src/HorizonForbiddenCheats.Launcher/bin/Release/net7.0/<platform>/HorizonForbiddenCheats.Launcher`.

### 4. First‑Run Configuration

When you launch the binary for the first time, a wizard will appear:

1. **Locate Game Directory** – Browse to the folder where the HorizonForbiddenCheats core files are installed. The launcher validates the presence of required DLLs and configuration files.
2. **Select Default Profile** – Choose a profile name (e.g., “Default”) and optionally enable “Auto‑Update”.
3. **Set Environment Variables** – If you need custom variables (e.g., `HF_DEBUG=1`), add them now; they can be edited later.

All of this information is persisted to `config/launcher-settings.json` in the same directory as the executable.

### 5. Launch the Application

```bash
# Windows
.\HorizonForbiddenCheats.Launcher.exe

# macOS / Linux
./HorizonForbiddenCheats.Launcher
```

The UI will display the current version, update status, and a **Launch** button. Clicking **Launch** starts the HorizonForbiddenCheats core with the arguments defined in the selected profile.

### 6. Updating

If an update is available, the launcher will display a banner with a **Download & Install** button. The process is fully automated; you only need to confirm the action.

---
