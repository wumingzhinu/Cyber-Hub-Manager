# Cyber Hub Manager — 0.1.59 development build

> **基于上游项目 / Based on upstream project:** 本项目 **Cyber Hub Manager** 衍生自
> [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager)（作者 AbdurazaaqMohammed），
> 在其文件管理器与 APK/DEX 编辑能力的基础上进行简体中文本地化与二次开发。
> 本项目遵循与上游一致的开源协议（**GNU General Public License v3.0**），详见下方 [协议 / License](#协议--license) 章节。

Android file manager and APK/DEX editor using a local WebView interface and native Java tools. Core tools work offline. Android 8.0 / API 26 or newer is required.

Install `Cyber-Hub-Manager-0.1.59.apk` as an **Update** over the existing app. Package `com.cyberhub.manager`, development signer and local asset origin are unchanged; versionCode is 55. Do not uninstall if you want to keep the private Workspace.

> Current build is **0.1.59** (versionCode 55). The section below documents the 0.1.14 feature set; the in-app About dialog lists every later release. Round 3 changes are documented in the section directly below.

## Round 3 — i18n, offline previews, folder comparison, media probe and signature check

Closes the remaining P1 / P2 gaps found against MT Manager 2.26.11. The app version is unchanged (0.1.59 / versionCode 55).

- **External language packs.** `assets/lang/packs.js` ships `zh-CN` and `en` dictionaries (110 keys). `t(key, fallback)` and `tr()` translate dialog, menu, options and toast labels when 设置 → 其它 → 语言 is set to English; the default Chinese path returns every original string byte-for-byte, so existing screens and tests are unaffected. All new tool pages are bilingual.
- **Markdown / KaTeX preview + outline.** A zero-dependency offline renderer (`vendor/markdown-preview.js`) covers headings, lists, task lists, tables, quotes, fenced code, emphasis, links and `$…$` / `$$…$$` math. KaTeX 0.16.11 (JS + CSS + 20 woff2 fonts, 592 KB) is bundled and loaded on demand. Output is HTML-escaped, URLs are allow-listed, and the preview has a clickable outline sidebar.
- **SVG / font / .9.png previews.** SVG keeps its isolated `<img>` rendering and gains a source-view entry; TTF/OTF/WOFF/WOFF2 files render a multi-size specimen; `.9.png` files show npTc stretch, padding and optical chunk data over a pixel checkerboard. Stretch regions can be edited and exported as a new `_edited.9.png` (all chunk CRCs recomputed), never overwriting the source.
- **Folder comparison.** `ExtraTools.compareFolders` walks two trees by name/size or SHA-256 content. 工具 → 对比文件夹 / 对比两个窗格 show the differences in a tool page. The existing two-file APK/DEX/ARSC/AXML comparison is untouched.
- **Media / MIDI / ffmpeg probe.** `MediaMetadataRetriever` metadata, MIDI header details (format, tracks, division, tempo, events, estimated duration) and local ffmpeg detection (system / Termux paths, `-version` and `-i` output) appear in 工具 → 媒体信息.
- **Signature fingerprint self-check.** apksig `ApkVerifier` verifies a chosen APK (V1/V2/V3 + certificates) and `SigningInfo` / `GET_SIGNATURES` reads the app's own signer; SHA-256 / SHA-1 / MD5 are shown. Entries: 设置 → 其它、关于, and 工具 for an APK.
- **Switchable launcher icons.** Three `activity-alias` components (默认 / 极光蓝 / 矩阵绿) keep exactly one LAUNCHER enabled; 设置 → 外观 → 桌面图标 switches via `PackageManager.setComponentEnabledSetting`. VIEW/EDIT/SEND filters and pinned shortcuts are unchanged; some launchers need the shortcut re-added.
- **CSP.** `font-src 'self' data:` was added for data-URL font specimens. `script-src 'self'` is unchanged — no script relaxation.

New front-end licence: **KaTeX 0.16.11 (MIT, `licenses/KaTeX-MIT.txt`)**. All preview code is self-contained; no MT Manager assets, icons or strings were copied.

## Editor polish (bundled monospace, wider syntax coverage, regex find/replace)

Three editor-level gaps against MT Manager 2.26.11 were closed in this round:

- **Bundled monospace face.** The editor requested `Droid Sans Mono` but shipped no monospace font, so character alignment depended on each ROM's fallback. `fonts/JetBrainsMono-Regular.woff2` (21 KB, JetBrains Mono, SIL OFL 1.1) is now loaded through `@font-face` and drives `--mono`, the code editor, the hex viewer, the terminal and log output. MT ships its own `Mono.ttf` for the same reason.
- **Syntax coverage.** 15 more CodeMirror 5.65.16 modes are bundled — Lua, PHP, Ruby, Swift, Dart, Groovy, TOML, PowerShell, VB, LaTeX, CMake, Sass, TCL, GNU as and Brainfuck — taking the extension map from 51 to **84 entries** and covering most of MT's 62 `.mtsx` definitions. `CMakeLists.txt` is matched by filename. Unregistered modes still fall back to plain text instead of throwing.
- **Regex find / replace.** 搜索 and 查找替换 now share 正则表达式 / 区分大小写 toggles, show a match count, and support `$1`–`$9` / `$&` capture references when replacing with a pattern. Invalid patterns report the error instead of silently doing nothing. MT's remote web manager exposes the same capability.

Front-end licences are bundled offline: CodeMirror (MIT, `app/src/main/assets/vendor/CODEMIRROR-LICENSE.txt`), Public Sans (OFL, `licenses/Public-Sans-OFL.txt`), JetBrains Mono (OFL, `licenses/JetBrains-Mono-OFL.txt`). No runtime network fetch was added. KaTeX (MIT, `licenses/KaTeX-MIT.txt`) is also bundled for math rendering.

## 0.1.14 — Built-in media player, screenshot-driven UX (媒体播放 / 长按菜单 / 快速访问 / 跳转)

- **内置媒体播放器**: tapping a photo/video/audio file opens it in-app. The video player supports **long-press 2×/3× speed boost**, **right-half vertical swipe = volume**, **left-half vertical swipe = brightness** (both remembered), a seek bar and auto-hiding controls. Audio plays in the same layer. Streams are served by a loopback-only HTTP server (`MediaServer`, 127.0.0.1, HTTP Range support); unsupported exotic formats fall back to the system player, then to 打开方式. Format coverage was greatly expanded (ico/tiff/dng/RAW, mkv/ts/m2ts/flv/rmvb/asf/vob…, flac/opus/ape/ac3/dts/amr/mka…).
- **长按菜单**: now matches reference screenshot 2 — a vertical list of 复制, 移动, 删除, 重命名, 工具, 压缩, 属性, 分享, 打开方式, 添加书签 with the hint “带 • 的菜单表示可以长按触发单窗口操作”. The preview/play/“用其他应用打开” rows were removed (tap opens the viewer directly); archives keep 解压到….
- **快速访问**: swipe up on the five bottom shortcut keys opens the 最近 / 书签 panel with 过滤, 添加分组, 调整高度 (30–90% live preview), 手势说明, 开启记录, 清空记录. Bookmarks support groups.
- **跳转**: tapping the path bar opens the 跳转 dialog with an input plus 粘贴 / 取消 / 确定 buttons.

## Open with (长按 → 打开方式)

Long-press a file → **打开方式…** now opens an MT-style chooser dialog matching the reference screenshots:

- Title row “打开方式…” with a search (magnifier) and a help button on the right.
- Tabs: **内置 / 系统建议 / 文本 / 图片 / 视频 / 音频** — media tabs appear only when the file is that kind; remote-storage files only get the built-in tab.
- **内置** is a 3-column grid of colourful rounded tiles: 编辑文本, 浏览压缩包, 查看图片, 十六进制, 播放音乐, 播放视频, XML 功能, DEX 功能, ARSC 功能, APK 信息, APKS 功能, Linux 脚本 (.sh/.bash run in the built-in terminal). Tiles that do not apply to the file type are greyed out.
- **系统建议 / 文本 / 图片 / 视频 / 音频** query the system PackageManager (`ACTION_VIEW`, the file’s real MIME or `text/*`, `image/*`, `video/*`, `audio/*`) and show real app icons (rasterised PNG) and labels; tapping a tile launches that exact activity through the app’s FileProvider with read permission (archive entries are extracted to a temp copy first).
- The magnifier filters the current tab by name; a **关闭** button sits at the bottom right.

A supporting **hex viewer** tool page was added (paged rows with address / hex / ASCII columns — 8 bytes per row on phones, 16 on wide screens — plus first/prev/next/last navigation and `0x`-style offset jumping).

## Long-press file tools

Long-press a file (or multi-select) → **工具** now offers eight tools, matching the reference screenshot. Entries that do not apply to the current selection are greyed out automatically:

- **文件分割** — split one file into fixed-size volumes (`原名.part01`, `.part02`, …). Size is entered in bytes with `10MB` / `512KB` style units. Optionally moves the source to the recycle bin afterwards.
- **文件合并** — select any two or more volumes of one set; every `name.partNN` sibling in the folder is collected in order and merged back into `name`.
- **文件加密 / 文件解密 (GPG)** — standard OpenPGP (RFC 4880) using Bouncy Castle `bcpg` 1.70: AES-256 with SHA-1 MDC integrity protection over ZIP-compressed literal data. Both **passphrase (symmetric)** and **public-key** modes are provided; output is binary `.gpg` or ASCII-armored `.asc`. Files decrypt with desktop GnuPG (`gpg -d 文件.gpg`), and files encrypted by desktop `gpg -c` / `gpg -e` decrypt here (the matching secret-key file plus its passphrase is entered for public-key messages). Decryption writes next to the source with `.gpg`/`.asc` stripped.
- **交换文件名** — swaps the names of exactly two selected files/folders in the same folder, with rollback on failure.
- **创建软链接** — creates a symbolic link (via `android.system.Os.symlink`) in the other pane's folder when it is a normal folder, otherwise in the current folder.
- **创建快捷方式** — pins a launcher shortcut (ShortcutManager) that jumps straight to that file/folder inside this app via the new `open_path` intent extra.
- **导出文件列表** — exports the current folder listing (type, size, modified time, name, totals) to a text file inside that folder.

The previous SHA-256 / copy-path entries remain available through **属性** and the long-press sheet. `bcpg-jdk15on-1.70.jar` was added to `app/libs`, `tools/dependencies.py` and `DEPENDENCIES.json`, with its MIT license in `licenses/`.

## WebDAV fix

Remote-storage WebDAV now uses OkHttp for HTTP requests. Android's `HttpURLConnection` rejects non-standard methods such as `PROPFIND`, `MKCOL` and `MOVE`, which previously broke directory listing, folder creation and rename. Connection, listing, upload, download, rename, delete and cleanup were verified against Koofr WebDAV.

## APKS → APK conversion

Tap a `.apks` file → **Convert to APK**, or long press it and choose **Convert to APK**. Select a variant if the archive contains multiple alternatives, choose the destination/name, then tap **Convert**. The result dialog offers **Open folder** and **Install**. The source APKS is never changed and existing output files are never overwritten.

- SAI-style bundles: validate and merge base, configuration resources, feature manifests, assets, native libraries and DEX files. Base identification uses the manifest, not filenames or a launcher-activity heuristic.
- Bundletool: read `toc.pb` and keep variants separate. Split and standalone outputs are separate choices. A verified standalone APK is copied byte-for-byte with its original signature; unsigned standalone and merged outputs are signed with the bundled development key.
- ARSCLib 1.4.0 merges binary resource tables; split-only manifest flags and delivery metadata are removed after checking required split dependencies/types. APK contents are aligned, signed and verified before publication.
- Native-worker progress shows the actual stage. Duplicate conversion and accidental Back dismissal are blocked while work runs. Keep the app open until it finishes.
- Mixed packages/versions (including versionCodeMajor), missing bases/features, duplicate split IDs/classes, conflicting file paths, unsafe paths and damaged entries fail without publishing an APK. Failed signing leaves the original unchanged.

Limits: 256 MB per embedded APK, 1 GB selected/expanded content, 1,024 APKs, 64 MB resource tables and 128 MB individual DEX files. Complex Play Asset Delivery, OBB, instant/system/APEX/archived apps, SDK-runtime and conditional/device-targeted delivery not safely handled by this converter are rejected. One variant is not necessarily universal across all devices. Apps depending on Play delivery services, original signatures, licensing or server checks may not work after merging/re-signing. Successful structural/signature verification does not prove every third-party app will install or run on every phone. Large bundles still require device memory/disk testing.

Merged APKs cannot update an installed app signed with a different developer key. Conversion does not automatically uninstall or replace an installed app.

## Retained editing and performance improvements

- Pinch previews use a compositor transform. The editor lays out the final font once on release, with the code position as its scroll anchor. Java, Smali, XML and text retain separate 4–32 px sizes.
- Typing uses CodeMirror history generations for dirty tracking. It no longer reads/scans the whole buffer on each keystroke. Method highlighting uses the visible-line tokenizer; highlighting gets a smaller work budget.
- Closing menus/dialogs reuses isolated animation surfaces and moves existing nodes instead of cloning whole subtrees and reparsing styles each time. Offscreen file rows can skip rendering on supporting WebViews.
- APK thumbnails have a separate native executor and shared request cache. They do not hold up foreground operations or flash the progress indicator. Disk capacity is read once per folder listing.
- **Java is editable.** Save compiles valid Java with ECJ, converts emitted bytecode to DEX, validates it, and merges only the edited class family into the selected DEX files. Android API and project signature stubs are compile-only; stub implementations never enter the edited APK.
- Java toolbar has undo, redo, save and line tools. **Find and replace** edits the live buffer and is undoable. Smali register tools are hidden in Java; comments use the correct language syntax.
- Failed Java compilation keeps the buffer open and shows diagnostics with a jump-to-line action. Concurrent saves compile once. Buffer changes during an asynchronous save are not falsely marked clean.
- **Save and sign APK** rewrites, signs and verifies V1/V2/V3 before committing to the source with an exact backup. Failed signing leaves the source unchanged. Exporting a copy no longer clears the unsaved-project flag. Opening another DEX asks how to handle unsaved work.
- Tapping a DEX file opens the DEX tool menu: **Dex 编辑器 Plus**, repair, DEX properties, Smali export, JAR export, translation mode and string replacement. Repair, DEX properties, Smali export, JAR export and string replacement run directly on the tapped `classes*.dex` without opening the DEX editor; only **Dex 编辑器 Plus** (and translation mode, which needs the string tab) opens a project. Direct repair and string replacement write back with a `.bak` backup and re-sign the containing APK; Smali/JAR export leave the source untouched. Repair and string edits preserve the original DEX version/API level.
- Merging `classes*.dex` moved out of the single-file menu: select two or more DEX files, long-press to open the file action sheet, and pick **合并 DEX** next to **分享**. The entry only appears when every selected file is a DEX, and only the selected files are merged.

## APK analysis tools

Ten formerly-placeholder features are now functional. Each is reachable from the APK info screen or the DEX tool menu, produces a new signed APK, and verifies before publishing. If a step fails the output file is removed and the source is left unchanged.

| Tool | What it does | Key options |
| --- | --- | --- |
| **Protection assessment** | Scores the APK on hardening, anti-debug, anti-hook, signature check and string-level indicators. The level (低/中/高/未知) and score appear on the APK info page; tapping it opens a details dialog. | — |
| **XML batch replace** | Finds and replaces text inside every binary AXML entry in the APK. The source and match patterns are regex. | `find`, `replace`, `flags` |
| **XML translate** | Runs every binary AXML entry through the configured machine-translation provider. A mock translator can be used offline for testing. | `provider`, `from`, `to` |
| **Signature scan** | Lists methods that look like signature-check routines: return type Z/I, name matches a sign/check/valid regex, or the method body references `java.security.*` / `Signature` / `PackageManager.getPackageInfo`. | `limit` |
| **Signature bypass** | Patches signature-check methods to `return true` (const/4 v0,1; return v0) in a new signed APK. | `limit`, `apply` |
| **Log probe injection** | Prepend a zero-register `LogProbe.d()` call to selected methods. The probe class is assembled into the first DEX via smali. No register or stack pressure is added to the original methods. | `classPattern`, `methodPattern`, `limit` |
| **File provider** | Injects a `ContentProvider` (`com.cyberhub.inject.CyberFileProvider`) into the manifest and DEX. The provider is `exported=false` with `grantUriPermissions=true`; authority is `<package>.cyberhub.fileprovider`. | — |
| **Resource slim** | Removes unused resource entries (and optionally whole resource types such as `anim`) from `resources.arsc` and the matching binary AXML files. | `types`, `keep` |
| **Resource obfuscate** | Replaces resource entry names with short hex IDs (`<type>_<id hex>`) and rewrites matching binary AXML files. | `force` |
| **Resource deobfuscate** | Inverts the obfuscation step: restores readable names from the hex IDs. | — |
| **Resource dedupe** | Merges SHA-256-identical binary resource files, keeping one canonical entry and updating all references. | — |
| **DEX repartition** | Splits and rebalances classes across `classes*.dex` files. Groups are sized by method/field/type/string reference budgets so no output DEX exceeds the 65 535-reference limit. A single class that exceeds the budget is reported as an error. | `count`, `maxClasses` |

All ten tools write a new signed APK via `DataEngine.publishApk`. The signing key is the bundled development certificate; replace it for production use.

| APKS | Convert base/config/feature split sets; select bundletool variants; preserve signed standalone APKs; sign and verify merged APKs; install output. |
| Binary XML | Decode/edit/encode; preserve existing typed values and resource IDs. New symbolic resources need a separate resource compiler. |
| DEX | MultiDex tree/history/search, string occurrences, member navigation, usages/subclasses/overrides, Smali/Java editing, compile/save/export/sign. |
| Editors | Syntax colors, line tools, search/replace, go to line, wrap, undo/redo, export, text zoom. Smali register analysis/increase. |
| Resources | resources.arsc opens a four-way chooser: ArscEditor, ArscEditor++ (Browse/Recent/Search/Constants workspace), translation mode with per-language comparison and new-language cloning, and a resource query tool for `@`/`?` names, IDs, colors and base conversions. Editors support package/type/config/entry browsing, scalar and complex values, rename/add/delete, per-config import/delete, string-pool replace, and save with APK re-sign support. AXML string-pool viewing remains available separately. The Arsc编辑器++ browse tab is a drill-down tree like the DEX editor — package → type → resource — with the default configuration inlined under its type and other configurations shown as locale rows instead of a "default" folder; a selected resource opens in place instead of jumping to the type list, and the tree cache is dropped after every edit. Tapping a resource opens it in the text editor as XML (`<string name="app_name" id="0x7f030000" package="…" type="string">value</string>`); editing that value and saving writes it back into the resource table. Complex (style/array) values open as XML collection items and save per index. The Arsc编辑器++ browse tab carries a name filter and the same shortcut symbol bar (`→ / + - * = <`) as the code editor, so symbols can be typed without a keyboard. |
| Installed apps | List/filter and extract base APKs. Tapping an app opens extraction mode with **Extract APK / View / Install**; APK signing and other editing functions are hidden. Extraction reads the base APK and lets you choose folder and filename; use an APKS bundle for split conversion. |
| Tools | Local profile/preferences, activity record, file comparisons, an embedded Termux terminal (`terminal-emulator` + `terminal-view`) with a real PTY running `/system/bin/sh`, own-format `.sh` plugins, and an offline searchable Smali/Dalvik instruction reference with formats, descriptions and examples. |
| Network | Saved remote storage entries (WebDAV, FTP, FTPS, SFTP, SMB and S3-compatible object storage) listed in the sidebar; opening one replaces only the active file pane with remote browsing, leaving the other pane local. Supports list/download/upload/mkdir/rename/delete; token-protected read-only local HTTP sharing; local MCP `list_files`/`read_text`. |

### File multi-select gestures

Selecting several files/folders in the two-pane file view supports three continuous gestures, without opening the context menu:

1. **Anchor (Rule 1)** — press and hold a row, then slide left/right. That row becomes the selection anchor `a` and multi-select mode starts (a status banner and a highlighted anchor appear).
2. **Range select (Rule 2)** — while still holding (without lifting the finger), keep sliding vertically over the rows. The continuous range from anchor `a` to the row under the finger (`b`, the active end) is selected live; sliding back shrinks the range, with `a` fixed as the anchor.
3. **Append / range endpoint (Rule 3)** — after the anchor gesture is released (anchor `a` stays highlighted), slide left/right on another row `c`. The continuous range from anchor `a` to `c` is selected (giving `{a..c}`); sliding on more rows moves the endpoint, so multiple files/folders work the same way. Tapping a row while in append mode toggles that single entry in/out of the selection.

A plain long-press without sliding still opens the file action menu as before; a tap with no active selection still opens the file/folder as before.

Remote/network tools run only while the app process lives and respect Android permissions. The embedded Termux terminal is interactive and has no fixed command timeout; the separate `.sh` plugin runner still uses the 20-second batch limit. DEX searches are capped; usage search covers selected DEX instructions/type declarations, not reflection. Register analysis is a usage/count view, not liveness analysis. Root escalation, cloud subscriptions, remote desktop control and proprietary plugins are not provided. ARSC editing handles compiled resource tables; building new resource IDs still requires a resource compiler.

## Validation and limits

See `VALIDATION.txt`, `tests/results/` and `tests/performance-profile.cjs` for the actual checks. Native code runs in JVM tests with real ZIP/DEX/AXML/signatures; UI tests use a mocked bridge and Happy DOM. The profile counts expensive operations on a 15,003-line buffer. It is **not a device FPS measurement**.

No physical Android device/emulator was available. Installation, actual WebView frame pacing, pinch/keyboard rendering, device memory pressure, live WebDAV/FTP/FTPS/SFTP/SMB/S3 endpoints and Android JNI execution still require device testing. The local browser runtime was unavailable and cloud local-preview access was denied; that restriction was respected. This is a development build, not a promise of pixel-perfect or universally lag-free behavior.

The signing certificate is a **public development key** bundled to make local signing work. It cannot update an app signed by a different developer; use your own key for a production identity. APK size includes the offline Java compiler, compile-only Android API library and resource-aware APKS merge engine. The API library is copied to cache only on the first Java compilation.

## 16 KB page size support

Android 16/17 on 16 KB-page devices warns when an APK contains native libraries that are not 16 KB aligned. Both native dependencies are covered:

- `libtermux.so` is rebuilt with `-Wl,-z,max-page-size=16384` (NDK r28c) so every LOAD segment uses `p_align = 0x4000`; the original AAR library is excluded.
- `libzstd-jni-1.5.7-6.so` is already 16 KB ELF-aligned.
- Native libraries are stored uncompressed in the APK and the archive is aligned with `zipalign -P 16 -f 4` (build-tools 35.0.0 or newer).

`tools/build.py` refuses to publish an APK whose native libraries are compressed, whose ZIP data offsets are not 16 KB aligned, or whose ELF LOAD segments fail the 16 KB check. The 16 KB rebuild itself can be regenerated with `tools/build-libtermux.sh`.

## Build

JDK 17, Android SDK 34 and build-tools 35.0.0:

```sh
bash gradlew assembleDebug
```

All runtime JARs, four Zstandard Android ABIs and local UI assets are included. Gradle needs network access for its build plugin on first run. The delivered APK uses the fallback builder:

```sh
python tools/build.py --sdk /absolute/path/to/android-sdk
```

Its default build-tools selection is 35.0.0 (required for `zipalign -P 16`); pass `--tools` for another installed build-tools directory. It stores native libraries uncompressed, aligns them to 16 KB, then verifies every packaged ELF LOAD segment and ZIP data offset before publishing. Output: `dist/Cyber-Hub-Manager-0.1.59.apk`. It compiles with desktop ECJ, converts with D8, aligns, signs, verifies signatures and checks packaged assets before publishing.

`python tools/dependencies.py` recreates pinned runtime JARs. `python tools/compiler-api.py /path/to/platforms/android-34/android.jar` recreates the compile-only classpath asset. Dependency/source/license information is in `THIRD-PARTY-NOTICES.txt`, `DEPENDENCIES.json` and `licenses/`.

## Terminal component

The embedded terminal uses the Termux `terminal-emulator` and `terminal-view` libraries (GPLv3); their Java APIs are vendored for both build paths (`terminal-emulator` in `app/libs`, `terminal-view` in `tools/termux/libs`), while the Gradle build also resolves `terminal-view` from JitPack for its resources; the native PTY library is rebuilt locally. Native PTY support is provided by `libtermux.so`, packaged for arm64-v8a, armeabi-v7a, x86 and x86_64. The Termux AAR ships a 4 KB-aligned library, so the project vendors a rebuild produced from the same v0.118.3 `termux.c` with NDK r28c and 16 KB `max-page-size`; `tools/build-libtermux.sh` reproduces it. The session runs the device's `/system/bin/sh`; no Termux bootstrap or package repository is bundled. The screen is a black full-screen terminal with a two-row key bar (`Esc`/`Tab`/`PgUp`/`Home`/arrows/`End` and `Ctrl`/`Alt`/`PgDn`/arrows/keyboard toggle); the `⋮` menu provides paste, clear and close, and the system Back button also closes the terminal.

## Source and tests

- `app/src/main/assets/`: HTML/CSS/JS interface, CodeMirror and compile-only API asset.
- `MainActivity.java` / `DataEngine.java`: WebView bridge, OS actions, native dispatch and documents.
- `DexEngine.java` / `JavaEditCompiler.java`: decompile, compile, transactional DEX merge, commit/export.
- `ApkSigning.java`: temporary signing, mandatory verification, atomic publication.
- `FileOps.java`, `Axml.java`, `ArchiveTools.java`, `BatchFiles.java`, `CompareTools.java`: file/format engines.
- `LocalService.java`, `FtpTools.java`, `NetworkStorage.java`: explicitly started network tools and saved network storage.

```sh
python tests/run-core.py
# Install Happy DOM 15.11.7 separately and set HAPPY_DOM_PATH to its lib/index.js.
node tests/startup-smoke.cjs
node tests/dom-smoke.cjs
node tests/layout-smoke.cjs
node tests/video-ui-smoke.cjs
node tests/motion-zoom-smoke.cjs
node tests/java-edit-ui-smoke.cjs
node tests/performance-profile.cjs
```

`tests/ui-smoke.cjs` is an optional Playwright visual harness and has not run successfully in this environment. Reference screenshots/videos are not redistributed in this package.

## 协议 / License

本项目 **Cyber Hub Manager** 衍生自上游项目 [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager)
（Copyright © AbdurazaaqMohammed）。为与上游保持一致，本项目整体采用
**GNU General Public License v3.0（GPL-3.0）** 授权，协议全文见仓库根目录的 [LICENSE](LICENSE)。

上游 [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager) 同样以 GNU GPL v3 发布，
本项目的二次开发成果遵循相同的协议与开源义务：你可以自由使用、修改和再分发本软件，
但须保留版权与协议声明，并在分发派生作品时继续以 GPL-3.0 开源。

```
Cyber Hub Manager — Copyright © wumingzhinu
Based on MP Manager — Copyright © AbdurazaaqMohammed

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

第三方依赖（JAR、字体、前端库等）各自保留其原始许可；相关许可文本与来源信息见
`licenses/`、`DEPENDENCIES.json` 及各依赖自带声明。第三方组件使用各自的许可（如 Apache-2.0、MIT、
OFL、BSD、EPL 等），不改变本项目源码整体的 GPL-3.0 授权。
