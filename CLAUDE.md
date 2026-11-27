# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库结构

一组自包含的浏览器工具。每个工具是单个文件，CSS/JS（或终端工具的嵌入式 HTML 页面）全部内联。没有构建步骤、包管理器、测试套件、lint 配置或 CI。

- `markdown-viewer-editor/mve.html` — 「余白」(Yubai)，一个中文的离线 Markdown 编辑器/查看器（约 3,300 行，CSS/JS 全部内联）。
- `html-terminal/hterminal.py` — 自包含的 Python 启动器：启动 `ttyd`，提供内嵌的多标签包装页面，并打开它。
- `html-terminal/run.sh` — 便捷脚本：`nohup` 后台运行 `hterminal.py`（日志写入 `/tmp/hter.log`）。
- `ai-skills/` — 第三方 (superpowers) 技能集合的本地副本（见下文），**不是应用代码**。

## 运行

无需构建。直接提供仓库（或直接打开文件；`localStorage` 在 `file://` 下也能用）：

```bash
python3 -m http.server 8000
# http://localhost:8000/markdown-viewer-editor/mve.html
```

Web 终端：

```bash
./html-terminal/hterminal.py   # 或：python3 html-terminal/hterminal.py
./html-terminal/run.sh         # 后台运行，日志 /tmp/hter.log
```

启动器会启动 `ttyd -W -i 127.0.0.1 -p 7681 bash`（日志到 `/tmp/ttyd.log`），除非该端口已在监听；随后在随机 localhost 端口提供内嵌包装页并打开它。`Ctrl+C` 停止页面服务器以及启动器自己启动的 ttyd 进程（已在运行的 ttyd 不受影响）。只需要 `hterminal.py` 一个文件；包装页 HTML 存于 `PAGE_HTML`。

没有自动化测试或 lint；改动需在浏览器里手动验证。

## markdown-viewer-editor 架构

一个 IIFE、一个文件，用 `/* ---------- Name ---------- */` 注释分段。核心是 `state` 对象与 `<textarea id="editor">` 作为唯一真相源——没有框架、没有 contenteditable。

**渲染管线：** 编辑器 `input` → `scheduleRender()`（55 ms 防抖）→ `renderNow()` → `renderMarkdown(source)` → `parseBlocks()` → HTML 注入 `#article`。`renderMarkdown()` 同时重建：

- `state.headings` — 大纲用的 `{level, plain, id, line, offset}`。
- `state.lineStarts` — 每行字符偏移，用于在编辑器与预览之间映射标题。

**Markdown 支持为自实现**（无库）：ATX/setext 标题、围栏与缩进代码、块引用（递归 `parseBlocks`）、嵌套有序/无序及任务列表、管道表格（支持对齐）、水平线，以及行内 code/images/links/strong/em/del。新增语法时，需同时更新 `isBlockStart()`（块检测）、`parseBlocks()`（块渲染）以及 `renderInline()`/`formatInline()`（行内）。`renderOutline()` 与 `updateStats()` 依赖标题对象的结构。

**行内安全不变量：** `extractCodeSpans()` 把代码片段替换为 `\x00C<n>\x00` 占位符、把链接/图片替换为 `\x00L<n>\x00` 占位符，从而避免强调语法在其内部被解析；`escapeHtml()` 转义文本；`safeUrl()` 白名单只允许 `http`/`https`/`mailto`/`tel`（图片额外允许 `data:image/*`）。改行内渲染时务必保持这些。

**编辑器 ↔ 预览同步：** 标题导航用一个隐藏的 `.editor-mirror` 元素测量文本高度（`measureEditorCharTop()`）来滚动编辑器；通过 `h1`–`h3` 上的 `data-line` 属性滚动预览。大纲高亮跟随预览滚动（`activeOutlineFromPreview()`）或编辑器光标所在行。

**视图模式：** `body[data-mode="write|split|read"]` 驱动 CSS 网格布局。`state.requestedMode` 持久化；`effectiveMode()` 在移动端（<760 px）强制转为 `write`。分栏模式下低于 1180 px（一般情况低于 760 px）时，大纲栏变为抽屉。

**持久化：** 仅用 `localStorage`，键都以 `yubai.*` 开头（`.doc.v1`、`.theme.v1`、`.mode.v1`、`.rail.v1`）。单文档，输入 320 ms 后自动保存，`visibilitychange`/`beforeunload` 时落盘；`storage` 吞掉配额/安全错误，`setSaveState()` 在顶栏显示保存中/出错状态。导入/导出均为客户端（5 MB 上限，`.md`/`.markdown`/`.txt`）。示例文本在 `<script type="text/plain" id="welcomeSource">`，仅在无已保存文档时显示。

**主题/设计：** `:root` 与 `html[data-theme="dark"]` 上的 CSS 自定义属性；打印样式在 `@media print`。所有用户可见文案都是中文——新增字符串保持中文。键盘处理分三处：全局快捷键在 `handleGlobalKeydown()`，编辑器专属的列表续行/Tab 缩进在 `handleEditorKeydown()`，显示的快捷键标签由 `populateShortcuts()` 生成（macOS 用 `⌘`，其他用 `Ctrl`）。

## html-terminal 架构

- `hterminal.py` 自包含：`PAGE_HTML` 存放包装页；`start_ttyd()` 复用 `127.0.0.1:7681` 上已有的监听，或在独立会话中启动 `ttyd -W -i 127.0.0.1 -p 7681 bash`；`start_page_server()` 在随机 `127.0.0.1` 端口提供 `/` 的 `PAGE_HTML` 以及 `/ttyd/` 的 ttyd 客户端页（启动时从 ttyd 拉取），并把 `/ttyd/token` 与 `/ttyd/` 下的 WebSocket 升级转发到 ttyd，使 iframe 与包装页同源。`Ctrl+C`/SIGTERM 关闭页面服务器并终止启动器自己启动的 ttyd 进程（`start_new_session` + `killpg`）；已存在的 ttyd 则保持运行。
- 包装页为每个终端渲染一个标签：每个标签创建自己的 iframe 指向同一个 ttyd 源，ttyd 为每个 WebSocket 客户端生成独立进程/PTY。非活动窗格保持加载并以 `visibility: hidden` 存在，因此切换标签页时会话不中断；关闭标签页会移除对应 iframe（杀死该会话），最后一个标签页不可关闭。双击标签名内联重命名（`Enter`/失焦提交，`Esc` 取消，空名忽略）；`applyName()` 保持标签文本、关闭按钮的 title/aria-label 与 iframe title 同步。标签可拖拽排序（对标签元素做原生 HTML5 拖拽，按悬停中点实时插入，边缘自动滚动）；只有标签元素在移动——窗格保持不动，因为它们绝对定位并由 `aria-controls` 关联。因为 iframe 通过 `/ttyd/` 同源，每个 iframe 在 `load` 时得到捕获阶段 `keydown` 监听：`Shift+ArrowLeft/Right` 切换标签（在 xterm 看到按键前拦下），普通方向键仍传给 shell；当标签栏自身有焦点时，普通方向键也在标签间移动（ARIA tabs 模式，两端回环）。激活标签页会聚焦其终端。当标签栏右侧留有足够空白时，`showTip()` 每 6 秒在那里轮换一条低对比度使用提示（`Shift + 方向键切换标签页`、重命名、拖拽排序），每条滑入；`renderTips()` 测量最宽提示，空白过小时隐藏绝对定位的覆盖层。ttyd 与浏览器必须运行在同一台机器上。
- `-W` 允许输入（写权限），`-i 127.0.0.1` 仅绑定 localhost。ttyd 与启动器的 `/ttyd/` 代理都没有认证；未经额外认证不要把这些端口暴露到公网。

## ai-skills（第三方技能）

`ai-skills/` 是 superpowers 技能集合的本地副本（由提交「添加 superpowers skills」引入）。这些技能已经通过 Skill 工具暴露给 Claude（academy-guide、brainstorming、systematic-debugging 等）。它们是第三方内容，**不是应用代码**，通常无需修改；新增/调整工具功能时不要改动这里。

## 注意事项

- `html-terminal/__pycache__/hterminal.cpython-312.pyc` 被误提交进 git，可考虑添加 `.gitignore` 忽略 `__pycache__/` 与 `*.pyc`，再 `git rm --cached` 该文件。