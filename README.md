# HeidiSQL Lazarus/FreePascal port
[![Build Status](https://github.com/HeidiSQL/HeidiSQL/actions/workflows/lazarus.yaml/badge.svg?branch=lazarus)](https://github.com/HeidiSQL/HeidiSQL/actions)
[![Supports Windows](https://img.shields.io/badge/support-Windows-blue?logo=Windows)](https://github.com/HeidiSQL/HeidiSQL/releases/latest)
[![Supports Linux](https://img.shields.io/badge/support-Linux-yellow?logo=Linux)](https://github.com/HeidiSQL/HeidiSQL/releases/latest)
[![Supports macOS](https://img.shields.io/badge/support-macOS-black?logo=macOS)](https://github.com/HeidiSQL/HeidiSQL/releases/latest)
[![License](https://img.shields.io/github/license/HeidiSQL/HeidiSQL?logo=github)](https://github.com/HeidiSQL/HeidiSQL/blob/main/LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/HeidiSQL/HeidiSQL?label=latest%20release&logo=github)](https://github.com/HeidiSQL/HeidiSQL/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/HeidiSQL/HeidiSQL/total?logo=github)](https://github.com/HeidiSQL/HeidiSQL/releases)


This is the code base for compiling HeidiSQL on Linux and macOS. From v13 onwards, the Windows version
will be compiled from here.

Since February 2025 I am migrating the sources from the master branch, using Lazarus and FreePascal. I
left away some Windows-only stuff which won't ever work on other platforms, such as some Windows message
handlings, and ADO driver usage. Therefore, support for MS SQL is being redeveloped via FreeTDS
(formerly ADO), but is not yet fully mature.  

Ansgar

![HeidiSQL GTK2 running on Ubuntu Linux 22.04](https://www.heidisql.com/images/screenshots/linux_version_datagrid.png)

---

## 本 fork 新增功能

本仓库是 [HeidiSQL/HeidiSQL](https://github.com/HeidiSQL/HeidiSQL) `lazarus` 分支的 fork
（`leejoker/HeidiSQL`），在上游 Lazarus/FPC 移植的基础上补充了以下能力：

### 1. Redis 支持

将 Redis 接入既有的 `TDBConnection` 体系，可像关系型数据库一样浏览、查询和编辑 Redis 数据：

- **RESP 协议客户端**（`source/redisclient.pas`）：自实现 RESP 编解码，复用统一的
  `Query`/`GetResults` 接口；引擎元数据由 `source/dbstructures.redis.pas` 提供。
- **数据网格浏览**：键按命名空间分组展示于数据库树；字符串/Hash/List/Set/ZSet 等
  类型以网格形式呈现，键列不创建编辑器，Redis 键默认打开 Data 标签页。
- **网格内编辑**：`SaveModifications`/`InsertRow`/`DeleteRow` 等 `TDBQuery` 编辑方法
  被虚化并由 Redis 重写，支持增删改 Hash field、List 元素、Set/ZSet 成员等。
- **大值懒加载 + JSON 格式化 + 图片预览**：大 value 按需加载；JSON 使用 fpjson 格式化
  （不依赖外部 jq）；图片类型提供预览与 Images/Raw 切换。
- **键右键菜单**：重命名、设置/取消 TTL、查看 TTL、复制键名、新建键
  （`source/redis_newkey.pas` 新建键对话框）。
- **信息栏**：显示当前键的 `TYPE` / `SIZE` / `TTL` / `MEMORY USAGE`。

设计文档见 `docs/superpowers/specs/2026-09-20-redis-support-design.md` 与
`2026-09-21-redis-editing-design.md`；冒烟测试清单见 `docs/redis-editing-smoke-test.md`；
协议层测试见 `tests/test_redis_proto.lpr`。

### 2. DBeaver 会话导入

一键把 DBeaver 保存的连接配置（`data-sources.json` + 凭据文件）导入 HeidiSQL 会话管理器，
入口在会话管理器 `More >` 弹出菜单与主菜单 `File > Import DBeaver sessions ...`：

- `source/dbeaver_import.pas`：解析 DBeaver 的 connections 数据源，转换为
  `TDBeaverImportEntry`。
- `source/dbeaver_import_dlg.pas`：导入对话框（`TExtForm` 子类），逐条勾选并映射到
  对应的 `TNetType` 引擎。
- 单元测试见 `tests/test_dbeaver_import.lpr`。

设计文档见 `docs/superpowers/specs/2026-09-23-dbeaver-import-gui-design.md`（TUI 版设计已随
`db-tui` 模块迁至其仓库 `docs/specs/` 下）。

### 3. Win64 交叉编译脚本

`scripts/cross-build-win64.sh`：在 Linux 上直接交叉编译出 `out/win64/heidisql.exe`
（绕过 Makefile `build-win64` target 未传 `--ws/--cpu/--os` 参数的问题），
支持 `--debug` 开关。用法：

```bash
./scripts/cross-build-win64.sh [--debug]
```

### 4. 会话管理器最大化

会话管理器标题栏提供最小化/最大化按钮，并持久化最大化状态——最大化后关闭，下次打开
仍为最大化；取消最大化则恢复此前保存的窗口尺寸。

在 Linux/Qt6 + Mutter/Muffin 下，`ShowModal` 会使窗口被标记为
`_NET_WM_WINDOW_TYPE_DIALOG`，Mutter 对对话框窗口隐藏最大化按钮。会话管理器改为非模态
显示并移除 `WM_TRANSIENT_FOR`，保持 `_NET_WM_WINDOW_TYPE_NORMAL` 使最大化按钮可见。

### 5. Windows 安装包构建

`make build-installer`：通过 Wine 调用 Inno Setup 7 的 `ISCC.exe` 构建 Windows 安装包，
需先执行 `make build-win64` 生成 `out/win64/heidisql.exe`。

### 6. Lazarus 5 工具链适配（fixes_5）

本仓库构建工具链通过 `fpcupdeluxe`（`upbuild.sh`）跟踪 Lazarus `fixes_5` 分支（当前
5.0.2）。Lazarus 5 将 SynEdit 高亮属性重构为新的类型层次：
`TSynCustomHighlighter.Attribute[]` 返回基类 `TLazEditTextAttribute`，而
`TSynHighlighterAttributes` 变为 `TLazEditHighlighterAttributes` 的废弃别名。本 fork
已将源码适配到新 API（commit `dc4980c7`）：

- `source/lazaruscompat.pas`：定义 `THeidiSynHighlighterAttributes = TLazEditTextAttribute`
  别名，`TSynHighlighterAttributesHelper` 指向该别名，并重新导出被同名垫片遮蔽的
  `IntegerStyle`。
- `preferences` / `main` / `generic_types` / `customize_highlighter` 中的高亮属性变量
  均改用该别名声明。

注意：

- 本分支源码需 **Lazarus 5（fixes_5）** 编译；上游 CI 仍基于 Lazarus 4.8（旧类型层次），
  本分支在其下无法编译，待上游迁移到 Lazarus 5 后自然对齐。
- 工具链升级后务必全量重建（`make clean` 或删除 `bin/lib/` 后 `lazbuild -B`），
  否则旧 `.ppu` 可能因增量编译侥幸通过而掩盖 API 变化。
- FPC 的 `uses` 子句内 `$IF` 无法引用单元常量（如 `laz_fullversion`），故未采用
  按版本条件引用 `LazEditTextAttributes` 的写法，而是直接依赖 Lazarus 5。

---

### Building
Install Lazarus 4.8 and FreePascal. Then load the `.lpi` file in the root directory in the Lazarus IDE.
Alternatively, use `/usr/bin/lazbuild heidisql.lpi` on the command line.

> **本 fork 注意**：`lazarus` 分支源码已适配 Lazarus 5（fixes_5，见上文第 6 节），
> 本地构建请安装 Lazarus 5 而非 4.8。构建命令：
>
> ```bash
> export PATH=/data/fpc_tools/fpc/bin/x86_64-linux:/data/fpc_tools/lazarus:$PATH
> /data/fpc_tools/lazarus/lazbuild \
>   --primary-config-path=/data/fpc_tools/config_lazarus \
>   -B --bm=Release --ws=qt6 heidisql.lpi
> ```

### Patching Lazarus 4.8
Local fixes for Lazarus 4.8 live in `extra/lazarus-patches/4.8/`. The CI applies all of them to the
Lazarus installation before building, and local builds should do the same:

```bash
for p in extra/lazarus-patches/4.8/*.patch; do
  patch -d /path/to/lazarus -p1 --dry-run < "$p" && patch -d /path/to/lazarus -p1 < "$p"
done
```
On Windows, use `patch --binary -p1` instead: without `--binary`, GNU patch strips the CRs from
the patch and rewrites the entire target file with LF line endings.

Patches are stored with LF line endings in the repository, so they match the LF line endings of
the Linux Lazarus installation applied by the CI. With `core.autocrlf=true` the Windows checkout
has CRLF line endings, matching the CRLF Lazarus installation for local application.

Generate new patches as commits in a git baseline of the local Lazarus installation and export them
with `git diff`, then convert to CRLF with `unix2dos` before applying locally with `patch --binary`.

The Cocoa patches fix undersized fonts and icons in all VirtualTree controls on retina displays,
caused by the blit scaling changes in Lazarus 4.6+ (upstream issues #41313/#41299).

### Icons8 copyright
Icons added in January 2019 are copyright by [Icons8](https://icons8.com). Used with a special permission
from Icons8 given to Ansgar for this project only. Do not copy them for anything else other than building
HeidiSQL.

### Iconify icon pack
The "Iconify" icon pack is generated by `extra/iconify/generate.py` from these open source icon sets,
loaded via [Iconify](https://iconify.design):
- [with icons Suite](https://github.com/withevergrow/withicons) by Evergrow, MIT license
- [SVG Logos](https://github.com/gilbarbara/logos) by Gil Barbara, CC0
- [VSCode Icons](https://github.com/vscode-icons/vscode-icons) by Roberto Huertas, MIT license
- [Devicon](https://github.com/devicons/devicon) by konpa, MIT license
- [Simple Icons](https://github.com/simple-icons/simple-icons), CC0

A few server logos without an open source counterpart are taken over from the Icons8 pack.
The MIT license notices are included in `license.txt`, which the installer ships.

[![Lazarus logo.](https://www.heidisql.com/images/powered-by-lazarus.png)](https://www.lazarus-ide.org/)

