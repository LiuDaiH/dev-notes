# 🐛 Qt 与 CMake 路径冲突排查笔记

> **📅 日期**：2026.07.08
> **🏷 标签**：`C++` `Qt` `CMake` `Windows` `Debug`
> **🇬🇧 英文版**：[README.en.md](./README.en.md)

---

## 一、故障现象与根本原因

**故障现象**：CMake 编译生成 `.exe` 成功，但在最后一步执行 `windeployqt` 打包 DLL 时报错 `MSB3073`，提示找不到 `Qt5Chartsd.dll`。

**根本原因**：系统内同时存在两个 Qt 安装目录（如 `QT` 和 `QT2`），导致 CMake 和 `windeployqt` 工具"精神分裂"——使用了新目录的打包工具，却去旧目录寻找依赖库。由于旧目录已被卸载或损坏，最终导致部署失败。

---

## 二、解决步骤

### Step 1 — 物理隔离旧版本

运行旧版 Qt 目录下的 `MaintenanceTool.exe` 卸载旧组件，或直接手动删除旧的 Qt 文件夹（如 `D:\myVScode\QT`），确保系统中**只保留当前正在使用的唯一 Qt 版本**。

### Step 2 — 清理系统环境变量

打开 Windows 的"编辑系统环境变量"，检查 `Path` 变量中是否残留指向旧版 Qt 的路径。如有，将其**彻底删除**，防止系统底层调用错乱。

### Step 3 — 粉碎 CMake 顽固缓存

VS Code 的 CMake 插件会死记硬背旧路径。必须：

1. **关闭 VS Code**
2. 手动删除项目根目录下的 `build/` 文件夹

### Step 4 — 重新配置与构建

重新打开 VS Code，按 `Ctrl + Shift + P` 执行 `CMake: Clean Reconfigure`（清理并重新配置），随后重新执行 `CMake: Build`。

---

## 三、避坑与最佳实践

| 💡 要点 | 说明 |
|---------|------|
| **换环境必清缓存** | 以后只要更换了 Qt 的安装路径或版本号，务必使用 `CMake: Clean Reconfigure`，而不是普通的 `Configure`。 |
| **拒绝路径硬编码** | 在编写 `CMakeLists.txt` 时，尽量不要写死绝对路径（如 `D:/myVScode/QT/5.14.2/...`）。推荐使用 `get_target_property` 动态获取当前 Qt 的路径，提高项目的跨平台与跨版本兼容性。 |
| **保持环境唯一性** | 如果电脑空间允许，尽量只保留一个正在使用的 Qt 版本。若必须保留多版本，建议通过 VS Code 的 `CMakePresets.json` 或工具包（Kit）设置来动态指定路径，避免环境变量污染。 |

---

_希望这份笔记能帮你彻底理清 Qt 开发中的环境配置逻辑！_
