# 🐛 Qt & CMake Path Conflict Troubleshooting Note

> **📅 Date**: 2026.07.08
> **🏷 Tags**: `C++` `Qt` `CMake` `Windows` `Debug`
> **🇨🇳 中文版**: [README.md](./README.md)

---

## 1. Symptom & Root Cause

**Symptom**: CMake successfully compiles and generates the `.exe`, but during the final step when `windeployqt` packages DLLs, it throws error `MSB3073`, reporting that `Qt5Chartsd.dll` cannot be found.

**Root Cause**: Two Qt installation directories coexist on the system (e.g., `QT` and `QT2`), causing CMake and `windeployqt` to "schizophrenia" — the packaging tool from the new directory is used, but it looks for dependencies in the old directory. Since the old directory has been uninstalled or corrupted, deployment ultimately fails.

---

## 2. Resolution Steps

### Step 1 — Physically Remove the Old Version

Run `MaintenanceTool.exe` under the old Qt directory to uninstall legacy components, or manually delete the old Qt folder (e.g., `D:\myVScode\QT`). Ensure that **only the currently active Qt version remains** on the system.

### Step 2 — Clean System Environment Variables

Open Windows "Edit System Environment Variables" and check the `Path` variable for any residual paths pointing to the old Qt installation. If found, **delete them completely** to prevent system-level call confusion.

### Step 3 — Purge Stubborn CMake Cache

The VS Code CMake extension memorizes old paths. You must:

1. **Close VS Code**
2. Manually delete the `build/` folder in the project root directory

### Step 4 — Reconfigure & Rebuild

Reopen VS Code, press `Ctrl + Shift + P`, and run `CMake: Clean Reconfigure` (clean and reconfigure), then re-run `CMake: Build`.

---

## 3. Pitfalls & Best Practices

| 💡 Tip | Description |
|--------|-------------|
| **Always Purge Cache on Environment Change** | Whenever you change the Qt installation path or version, always use `CMake: Clean Reconfigure` instead of a regular `Configure`. |
| **Avoid Hardcoded Paths** | When writing `CMakeLists.txt`, avoid hardcoding absolute paths (e.g., `D:/myVScode/QT/5.14.2/...`). Use `get_target_property` to dynamically retrieve the current Qt path, improving cross-platform and cross-version compatibility. |
| **Maintain Environment Uniqueness** | If disk space permits, keep only one active Qt version. If multiple versions are necessary, use VS Code's `CMakePresets.json` or Kit settings to dynamically specify paths, avoiding environment variable pollution. |

---

_Hope this note helps you thoroughly understand environment configuration logic in Qt development!_
