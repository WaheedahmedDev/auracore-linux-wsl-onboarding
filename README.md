# AuraCore Technologies — Linux & WSL Onboarding Guide

A beginner-friendly onboarding package designed for incoming trainees transitioning from a Windows graphical interface (GUI) to a Linux command line interface (CLI) using Windows Subsystem for Linux (WSL).

## Repository Contents

| File | Description |
|---|---|
| [`wsl_onboarding_guide.md`](./wsl_onboarding_guide.md) | Step-by-step onboarding email draft covering WSL installation, file system navigation, hidden files, and built-in command documentation. |
| [`security_best_practices.md`](./security_best_practices.md) | Security guide explaining Linux file/directory permissions (`ls -l`) and directory isolation rules (`/home` vs. `root`). |

## Key Topics Covered

1. **WSL Setup Checklist:** 3-step configuration via PowerShell (`wsl --install`) to launch an Ubuntu Linux environment on Windows.
2. **File System Navigation & Hidden Files:** Understanding the root (`/`) and home (`~`) directories, plus using `pwd`, `cd`, `ls`, and `ls -a` to inspect visible and hidden configuration files.
3. **Built-in Terminal Documentation:** Using `--help` for quick syntax checks and `man` for comprehensive command manuals.
4. **Decoding File Permissions:** Breaking down the 10-character `ls -l` output across file type, Owner, Group, and Others (`r`, `w`, `x`).
5. **Data Security & Isolation:** Storing sensitive datasets and project files strictly inside `/home/your_username` to preserve ownership permissions and protect system directories (`/etc`, `/bin`, `/var`).

---

*Built as part of the **Sprints x Train to Hire — Full-Stack Software Development** track.*
