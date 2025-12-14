# Claude Code Hooks System

**Version:** 1.0.0
**Author:** José Alvarado Mazzei
**Platform:** Windows (PowerShell 5.1+)
**License:** Private
**Last Updated:** 2025-12-13

---

## 📋 Overview

Local-only automation system for Claude Code that tracks sessions, file changes, and integrates with Knowledge Base.

**Inspired by:** [laravel-autodocs](https://github.com/c0hete/laravel-autodocs)

---

## ✨ Features

- 🎯 **Session Tracking** - Automatic logging of Claude Code sessions
- 📝 **File Change Registry** - Track all files modified during sessions
- 🔄 **Knowledge Base Sync** - Detect when KB docs need updates
- 🤖 **Hub Integration** - Optional event reporting to Hub Personal API
- 🛡️ **Environment Detection** - Only runs in local environment
- 🚫 **Process Safety** - Prevents duplicate shells and race conditions

---

## 🏗️ Architecture

```
Claude Code Session
    ↓ (trigger)
SessionStart Hook → orchestrator.ps1
    ↓
Session Registry Entry
    ├─→ Track file changes
    ├─→ Detect KB updates
    ├─→ Generate events (optional)
    └─→ Process safety checks
    ↓
SessionEnd Hook → consolidate & report
```

---

## 🔒 Security

- ✅ **Local-only execution** (environment validation)
- ✅ **No destructive operations** (read-only default)
- ✅ **Input validation** (path safety checks)
- ✅ **Rate limiting** (prevents hook spam)
- ✅ **Private configuration** (gitignored)

---

## 📂 Structure

```
.claude-hooks-system/
├── README.md              ← This file (public)
├── .gitignore             ← Protects private files
├── core/                  ← Core scripts (private)
│   ├── orchestrator.ps1
│   ├── utils.ps1
│   └── environment-detector.ps1
├── templates/             ← Project templates (private)
│   ├── project-hooks/
│   └── gitignore-additions.txt
├── installers/            ← Installation scripts (private)
│   ├── install-to-project.ps1
│   └── verify-installation.ps1
├── docs/                  ← Documentation (private, gitignored)
└── config/                ← Configuration (private, gitignored)
```

**Note:** Only README.md and .gitignore are tracked in Git. All implementation details are private and local-only.

---

## 🚀 Quick Start

See private documentation in `docs/INSTALLATION.md` (not in repo).

---

## 🔗 Integration

Projects integrated with this system:
- Hub Personal
- Knowledge Base
- EnergyApp
- Portfolio
- Supervisor

(Full list maintained in private `config/projects.json`)

---

## 📊 Status

- ✅ **Core System:** Complete
- ✅ **Templates:** Ready
- ✅ **Installers:** Functional
- 🔄 **Knowledge Base Integration:** In Progress
- ⏳ **Hub Reporting:** Planned

---

## 🤝 Related Projects

- [laravel-autodocs](https://github.com/c0hete/laravel-autodocs) - Documentation automation (inspiration)
- [knowledge-base](https://github.com/c0hete/knowledge-base) - Ecosystem documentation
- [hub-personal](https://github.com/c0hete/hub-personal) - Control plane API

---

## 📝 Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-12-13 | Initial system creation based on AutoDocs architecture |

---

**Environment:** Local development only
**Repository:** Private (no public distribution)
**Contact:** José Alvarado Mazzei

---

**End of public documentation.**
**Implementation details are private and gitignored.**
