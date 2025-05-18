## 1. Overview

**ConanOS** is a Linux distribution inspired by the functional and declarative model of **NixOS**, using **Conan** as the core package manager. ConanOS implements a reproducible, rollback-capable environment via:
- lockfile mechanism provided conan.io
- Immutable package storage under `/conan/store`  
- Declarative system configurations via `/etc/conan.conf`  
- Per-user and per-system **profiles** (like NixOS) for managing environments, rollbacks, and upgrades  

**`conan-pkg`** is a wrapper around Conan that handles system state reconciliation, profile management, and user environments.

---

## 2. System Architecture

```mermaid
graph TD
    subgraph User Space
        User[User]
    end

    subgraph OS Layer
        conanConf["/etc/conan.conf/"]
        conanPkg[conan-pkg]
        profileStore["/profiles"]
        genManager[Generation Manager]
    end

    subgraph System Services
        conan[Conan Package Manager]
        pkgStore["/conan/store/"]
    end

    subgraph Runtime Environment
        activeEnv[Active Environment Symlinks]
        executables[PATH, LD_LIBRARY_PATH, /etc overrides]
    end

    User --> conanPkg

    conanPkg -->|Parses| conanConf
    conanPkg -->|Manages| profileStore
    conanPkg -->|Invokes| genManager
    conanPkg -->|Resolves/Installs| conan
    genManager -->|Creates| activeEnv
    activeEnv --> executables
    conan -->|Builds/Downloads| pkgStore
    activeEnv -->|Symlinks to| pkgStore
```

---

## 3. Filesystem Layout

```
/
├── etc/
│   └── conan.conf               # System-wide declarative config
|── conan/store/
    ├── <package_hash_1>/
    ├── <package_hash_2>/
    ├── ...
    └── generations/
        ├── 1/    (Old system configuration 1)
        ├── 2/    (Old system configuration 2)
        ├── 3/    (Current active system configuration)
        └── 4/    (Newly built system configuration - not yet active)

```

Each numbered directory (e.g., 1, 2, 3, 4) represents a complete "generation" or "snapshot" of the system's active binaries, libraries, configuration files, and services. These are not copies of the binaries, but rather a vast network of symlinks pointing back to the actual Conan packages within `/conan/store`.

### 3.1 The `current_system` Symlink

There's a special symlink, often at the root of your filesystem or a well-known location like `/system` or `/run/current-system` (as in NixOS). Let's call it `/current_system`.


```
/
├── bin/ -> /current_system/bin
├── etc/ -> /current_system/etc
├── lib/ -> /current_system/lib
├── current_system -> /conan/store/generations/3  (Initially)
└── conan/
    └── store/
        └── generations/
            ├── 1/
            ├── 2/
            ├── 3/
            └── 4/
```

During system boot, the init process resolves paths like `/bin/bash` by following the symlink: `/bin` points to `/current_system/bin`, which then points to `/conan/store/generations/3/bin`, and finally `/conan/store/generations/3/bin/bash` which is a symlink to `/conan/store/<bash_package_hash>/bin/bash`.

### 3.2 The Update Process

The system is currently running on generation 3. A user updates `/etc/conan.conf` and runs `conan-pkg install`.

1. **Dependency Resolution & Building**: `conan-pkg` parses `/etc/conan.conf`. It then Conan to resolve and install all necessary packages into the /conan/store. If new package versions are required, they are downloaded or built. All this happens without touching the currently active system.

2. **New Generation Creation**: `conan-pkg` then creates a new generation directory, `/conan/store/generations/4`.

3. *Populating the New Generation with Symlinks*: Inside `/conan/store/generations/4`, `conan-pkg` creates a complete, consistent set of symlinks, reflecting the desired system state from `/etc/conan.conf`:

`generations/4/bin` -> symlinks to actual binaries in `/conan/store/<package_hash>/bin`
`generations/4/lib` -> symlinks to shared libraries in `/conan/store/<package_hash>/lib`
`generations/4/etc` -> symlinks to configuration files from Conan packages
`generations/4/share`, `generations/4/usr`, `generations/4/sbin`, etc.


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
- ConanOS boot loads current system profile (/current_system)

- Init system sets environment variables based on profile


***
