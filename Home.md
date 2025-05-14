# Architecture and Design ConanOS

## 1. Overview

**ConanOS** is a Linux distribution inspired by the functional and declarative model of **NixOS**, using **Conan** as the core package manager. ConanOS implements a reproducible, rollback-capable environment via:
- lockfile mechanism provided conan.io
- Immutable package storage under `/conan/store`  
- Declarative system configurations via `/etc/conan.conf`  
- Per-user and per-system **profiles** (like NixOS) for managing environments, rollbacks, and upgrades  

**`conan-pkg`** is a wrapper around Conan that handles system state reconciliation, profile management, and user environments.

---

## 2. System Architecture

```
+-----------------------------+
| /etc/conan.conf             |
| Global system package list  |
+-------------+--------------+
              |
              v
+-----------------------------+
| conan-pkg (System Manager) |
| - Parses conf              |
| - Resolves packages        |
| - Manages profiles         |
| - Installs/rolls back envs |
+-------------+--------------+
              |
              v
+-----------------------------+
| Conan Package Manager       |
| - Build/fetch packages      |
| - Store in /conan/store     |
+-------------+--------------+
              |
              v
+-----------------------------+
| /conan/store/<pkg>/<hash>/  |
| - Hardcoded RPATH builds    |
+-----------------------------+
              |
              v
+-----------------------------+
| /profiles/<user|system>/    |
| - Active environments       |
| - Rollback generations      |
| - Symlinked executables     |
+-----------------------------+
```
---

## 3. Filesystem Layout

```
/
├── etc/
│   └── conan.conf               # System-wide declarative config
├── conan/
│   └── store/                   # Read-only package store
│       └── <pkg>/<ver>-<hash>/
├── profiles/
│   ├── system/
│   │   └── generations/        # System-wide environment generations
│   └── users/
│       └── bob/
│           └── generations/    # Per-user environments
├── bin/ (optional shim layer)

```


---

## 4. Profiles and Generations

**Profiles** in ConanOS provide isolated, versioned environments. Each profile maintains:

- Symlinks to specific package versions in `/conan/store`  
- Metadata for rollback (generation history)  
- Executables in PATH (via `bin/` symlinks or wrapper shims)  

### Example
```
/profiles/system/generations/3/
├── bin/
│ └── vim -> /conan/store/vim/9.0.123-abc123/bin/vim
├── lib/
├── etc/
└── profile.json
```
### Supported Operations

- `conan-pkg switch-generation <id>` — Switch to a specific generation  
- `conan-pkg rollback` — Go back one generation  
- `conan-pkg gc` — Garbage collect unreferenced store entries  

---

## 5. `conan-pkg` Wrapper Tool

### Responsibilities

- Parse `/etc/conan.conf`  
- Resolve and install packages using Conan  
- Create environment generations in `/profiles`  
- Manage symlinks for PATH and runtime  
- Enable rollback, diff, upgrade, and per-user environments  


---

## 6. Package Store Design (/conan/store)

- Path format: `/conan/store/<package>/<version>-<hash>/`  
- RPATH embedded to point to `/conan/store/.../lib`  
- Content is **immutable**

### Example
```
/conan/store/vim/9.0.123-abc123/
├── bin/vim
├── lib/libvim.so
```

---

## 7. Configuration File Format

**/etc/conan.conf:**

```ini
[packages]
vim = "9.0.123"
coreutils
gcc = "10.3"

[options]
vim:with_gui = False
```

## 8. Boot and Init
- ConanOS boot loads current system profile (/profiles/system/current)

- Init system sets environment variables based on profile

- Minimal base packages are declared or preinstalled
