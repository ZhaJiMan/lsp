# AGENTS.md — LSP Plugin for Vim (yegappan/lsp)

> 纯 Vim9 script 实现的 LSP 客户端插件，要求 Vim ≥ 9.0。

---

## 项目结构总览

```
lsp/
├── plugin/lsp.vim              # 入口：定义命令、自动事件、全局函数
├── autoload/lsp/               # 核心逻辑（Vim9 script 模块）
│   ├── lsp.vim                 # 主调度器：服务器管理、buffer 管理、命令分发
│   ├── lspserver.vim           # LSP 服务器通信层（JSON-RPC、启停、请求发送）
│   ├── options.vim             # 全局选项定义与 LspOptionsSet/Get
│   ├── buffer.vim              # buffer ↔ server 映射关系管理
│   ├── capabilities.vim        # 客户端/服务器 capabilities 协商
│   ├── handlers.vim            # 服务器推送消息的接收与分发（通知/请求/响应）
│   ├── completion.vim          # 自动补全 / omni 补全
│   ├── diag.vim                # 诊断信息（sign、virtual text、popup、location list）
│   ├── hover.vim               # 悬停文档（popup / preview window）
│   ├── signature.vim           # 签名帮助
│   ├── codeaction.vim          # Code Action
│   ├── codelens.vim            # Code Lens
│   ├── textedit.vim            # 文本编辑应用（TextEdit / WorkspaceEdit）
│   ├── symbol.vim              # 符号搜索 / 文档符号 / 工作区符号
│   ├── outline.vim             # 大纲窗口
│   ├── callhierarchy.vim       # Call Hierarchy（incoming/outgoing calls）
│   ├── typehierarchy.vim       # Type Hierarchy（super/sub types）
│   ├── inlayhints.vim          # Inlay Hints
│   ├── semantichighlight.vim   # 语义高亮
│   ├── selection.vim           # Selection Range（expand/shrink）
│   ├── snippet.vim             # 片段补全支持（UltiSnips / vim-vsnip）
│   ├── offset.vim              # UTF-8/16/32 位置编码转换
│   ├── util.vim                # 工具函数（URI、消息、路径查找）
│   ├── markdown.vim            # Markdown 解析入口
│   └── markdown/               # Markdown 渲染器（GFM 子集）
│       ├── block.vim
│       ├── inline.vim
│       ├── constants.vim
│       └── render.vim
├── ftplugin/lspgfm.vim         # LSP 弹窗中 GFM Markdown 的 filetype 插件
├── syntax/lspgfm.vim           # LSP 弹窗中 GFM Markdown 的语法高亮
├── doc/
│   ├── lsp.txt                 # Vim 帮助文档（主文档，126K）
│   └── configs.md              # 各语言服务器注册示例
├── test/                       # 测试
│   ├── run_tests.sh            # Linux CI 入口
│   ├── run_tests.cmd           # Windows CI 入口
│   ├── runner.vim              # Vim 内测试运行器
│   ├── common.vim              # 测试公共工具
│   ├── term_util.vim           # 终端测试工具
│   ├── screendump.vim          # 截图对比测试
│   ├── clangd_tests.vim        # clangd 集成测试（最大）
│   ├── clangd_offsetencoding.vim  # offset 编码测试
│   ├── tsserver_tests.vim      # TypeScript 语言服务器测试
│   ├── gopls_tests.vim         # Go 语言服务器测试
│   ├── rust_tests.vim          # Rust 语言服务器测试
│   ├── markdown_tests.vim      # Markdown 解析测试
│   ├── stub_lspserver_tests.vim   # 模拟服务器单元测试
│   ├── not_lspserver_related_tests.vim  # 不依赖服务器的单元测试
│   └── start_tsserver.vim      # TS 服务器启动脚本
└── .github/workflows/unitests.yml   # CI：Ubuntu 上跑 clangd/tsserver/gopls/rust-analyzer
```

---

## 核心模块详解与文件定位

### 1. 入口与调度
| 功能 | 文件 | 说明 |
|------|------|------|
| 命令定义 (`:LspXxx`) | `plugin/lsp.vim` | 所有 `:Lsp*` 命令在此注册，调用 `autoload/lsp/lsp.vim` |
| 主调度器 | `autoload/lsp/lsp.vim` (1586 行) | `AddServer()`, `AddFile()`, `RemoveFile()`, `BufferInit()`；所有用户命令最终调到此处，再分发到各子模块 |
| 全局选项 | `autoload/lsp/options.vim` (291 行) | `lspOptions` 字典，`OptionsSet()`/`OptionsGet()`，包含所有可配置项 |

### 2. LSP 服务器通信
| 功能 | 文件 | 说明 |
|------|------|------|
| 服务器生命周期 | `autoload/lsp/lspserver.vim` (2492 行) | **最大的文件**。启动 `StartServer()`、初始化 `InitServer()`、关闭 `ShutdownServer()`/`ExitServer()`/`StopServer()` |
| JSON-RPC 收发 | `autoload/lsp/lspserver.vim` | `SendMessage()`, `SendNotification()`, `Rpc()`（同步）, `AsyncRpc()`（异步带回调） |
| 文档同步 | `autoload/lsp/lspserver.vim` | `TextdocDidOpen/Change/Close/Save`，增量/全量同步 |
| Capabilities | `autoload/lsp/capabilities.vim` (661 行) | `ProcessServerCaps()` 解析服务器能力；`GetClientCaps()` 构造客户端能力 |
| 消息接收与分发 | `autoload/lsp/handlers.vim` (686 行) | `ProcessMessage()` → `ProcessNotif()` / `ProcessRequest()`；处理 publishDiagnostics、window/showMessage、workspace/applyEdit 等 |

### 3. LSP 功能模块
| 功能 | 文件 | 关键函数 |
|------|------|----------|
| 自动补全 | `completion.vim` (1262 行) | `CompletionReply()`, `CompletionResolveReply()`, omni 补全 `LspOmniFunc()` |
| 诊断 | `diag.vim` (939 行) | `ProcessNewDiags()`, `DiagNotification()`, `ShowAllDiags()`, `ShowCurrentDiag()`, signs/virtual text/popup |
| 悬停文档 | `hover.vim` (383 行) | `ShowHoverInfo()`，支持 popup 和 preview window |
| 签名帮助 | `signature.vim` (1029 行) | `ShowSignature()`，自动/手动触发 |
| Code Action | `codeaction.vim` (186 行) | `HandleCodeAction()`, `DoCommand()` |
| Code Lens | `codelens.vim` (32 行) | `ProcessCodeLens()` |
| 符号搜索 | `symbol.vim` (1061 行) | 文档符号、工作区符号搜索，符号弹出菜单 |
| 大纲 | `outline.vim` (446 行) | `:LspOutline` 大纲窗口 |
| Call Hierarchy | `callhierarchy.vim` (194 行) | incoming/outgoing calls 树形展示 |
| Type Hierarchy | `typehierarchy.vim` (174 行) | super/sub type 层次展示 |
| Inlay Hints | `inlayhints.vim` (251 行) | `InlayHintsShow()` |
| 语义高亮 | `semantichighlight.vim` (333 行) | 基于 LSP semanticTokens 的高亮 |
| 文本编辑 | `textedit.vim` (349 行) | `ApplyTextEdits()`, `ApplyWorkspaceEdit()` |
| Selection Range | `selection.vim` (107 行) | expand/shrink 选区 |
| 重命名 | → `lspserver.vim` | `RenameSymbol()` |
| 格式化 | → `lspserver.vim` | `TextDocFormat()` |
| 折叠 | → `lspserver.vim` | `FoldRange()` |
| 跳转(Goto/Peek) | → `lspserver.vim` | `GotoDefinition/Declaration/Implementation/TypeDef`, `ShowReferences` |

### 4. 辅助模块
| 功能 | 文件 | 说明 |
|------|------|------|
| Buffer 管理 | `buffer.vim` (216 行) | buffer 编号到 LSP server 列表的映射 |
| 位置编码 | `offset.vim` (168 行) | UTF-8/16/32 偏移量互转 |
| URI/路径工具 | `util.vim` (446 行) | `LspUriToFile()`, `LspFileToUri()`, `FindNearestRootDir()`, 消息函数 |
| Markdown 渲染 | `markdown/*.vim` (1817 行) | GFM 子集解析，用于 hover/completion 文档展示 |
| 片段支持 | `snippet.vim` (82 行) | UltiSnips / vim-vsnip 集成 |

---

## "要改 X 功能，找什么文件"

| 需求 | 去哪里 |
|------|--------|
| 添加/修改用户命令 | `plugin/lsp.vim`（命令定义）+ `autoload/lsp/lsp.vim`（export 函数）+ 可能的 `autoload/lsp/lspserver.vim`（底层实现） |
| 修改补全行为 | `autoload/lsp/completion.vim` |
| 修改诊断显示 | `autoload/lsp/diag.vim` |
| 修改悬停文档样式 | `autoload/lsp/hover.vim` + `autoload/lsp/markdown/` |
| 修改签名帮助 | `autoload/lsp/signature.vim` |
| 修改 Code Action | `autoload/lsp/codeaction.vim` |
| 添加新的 LSP 请求/通知处理 | `autoload/lsp/handlers.vim`（接收端）+ `autoload/lsp/lspserver.vim`（发送端） |
| 修改服务器启动/通信协议 | `autoload/lsp/lspserver.vim` |
| 修改 capabilities 协商 | `autoload/lsp/capabilities.vim` |
| 修改全局选项（默认值/新选项） | `autoload/lsp/options.vim` |
| 修改文本编辑应用逻辑 | `autoload/lsp/textedit.vim` |
| 修改字符位置计算（编码问题） | `autoload/lsp/offset.vim` |
| 修改 Markdown 渲染 | `autoload/lsp/markdown/block.vim`（块级）、`inline.vim`（行内）、`render.vim`（渲染） |
| 修改 popup 窗口样式 | `autoload/lsp/options.vim`（`popupBorder*` 系列选项） |
| 添加新的语言服务器配置示例 | `doc/configs.md` |
| 添加/修改 Vim 帮助文档 | `doc/lsp.txt` |
| 修改服务器注册逻辑（`LspAddServer`） | `autoload/lsp/lsp.vim` → `AddServer()` / `AddServerForFiltype()` |
| Buffer 与 server 绑定逻辑 | `autoload/lsp/buffer.vim` + `autoload/lsp/lsp.vim` → `AddFile()` / `BufferInit()` |
| 符号搜索/大纲 | `autoload/lsp/symbol.vim` + `autoload/lsp/outline.vim` |
| Call/Type Hierarchy | `autoload/lsp/callhierarchy.vim` / `autoload/lsp/typehierarchy.vim` |
| Inlay Hints | `autoload/lsp/inlayhints.vim` |
| 语义高亮 | `autoload/lsp/semantichighlight.vim` |
| 测试 | `test/` 目录，按语言服务器分文件 |

---

## 常用配置速查

### 注册语言服务器 (`LspAddServer`)
```vim
call LspAddServer([#{
    \   name: 'server-name',        " 唯一标识
    \   filetype: ['c', 'cpp'],     " 支持的文件类型，字符串或列表
    \   path: '/usr/local/bin/xx',  " 服务器可执行文件路径
    \   args: ['--stdio'],          " 命令行参数列表
    \   syncInit: v:true,           " 同步初始化（等待 initialize 完成）
    \   debug: v:false,             " 调试日志
    \   initializationOptions: #{}, " 初始化选项
    \   workspaceConfig: #{},       " 工作区配置
    \   rootSearch: [],             " 根目录搜索标记
    \   runIfSearchFiles: [],       " 仅当找到这些文件时运行
    \   runUnlessSearchFiles: [],   " 当找到这些文件时不运行
    \   features: #{},              " 按功能开关（多服务器时有用）
    \   customNotificationHandlers: #{},  " 自定义通知处理器
    \   customRequestHandlers: #{},       " 自定义请求处理器
    \ }])
```

### 全局选项 (`LspOptionsSet`) — 常用项
```vim
call LspOptionsSet(#{
    \   autoComplete: v:true,           " 插入模式自动补全
    \   autoHighlightDiags: v:true,     " 自动高亮诊断
    \   showInlayHints: v:false,        " 显示 inlay hints
    \   semanticHighlight: v:false,     " 语义高亮
    \   snippetSupport: v:false,        " 片段补全支持
    \   popupBorder: v:true,            " 弹窗边框
    \   hoverInPreview: v:false,        " hover 用 preview window
    \   showDiagWithVirtualText: v:false, " 诊断用 virtual text
    \   showDiagWithSign: v:true,       " 诊断用 sign
    \   showSignature: v:true,          " 自动显示签名
    \   completionMatcher: 'case',      " 'case'/'icase'/'fuzzy'
    \   usePopupInCodeAction: v:false,  " code action 用弹窗
    \   incrementalSync: v:false,       " 增量文档同步
    \   documentationFormat: ['markdown', 'plaintext'],  " 文档格式偏好
    \ })
```

### 常用命令
- `:LspServer restart` — 重启当前 buffer 的语言服务器
- `:LspServer show` — 显示当前服务器信息
- `:LspShowAllServers` — 显示所有已注册服务器
- `:LspHover` — 悬停文档
- `:LspGotoDefinition` / `:LspGotoDeclaration` / `:LspGotoImpl`
- `:LspDiag show` / `:LspDiag next` / `:LspDiag prev`
- `:LspRename` — 重命名符号
- `:LspCodeAction` — 执行 code action
- `:LspFormat` — 格式化代码
- `:LspOutline` — 打开大纲窗口

---

## 测试运行

```bash
cd test
./run_tests.sh                    # 运行所有测试
VIMPRG=/path/to/vim ./run_tests.sh  # 指定 Vim 可执行文件
```

CI 环境测试的服务器：clangd-15, typescript-language-server, gopls, rust-analyzer。

---

## 架构要点

1. **通信模型**：Vim channel + job，通过 JSON-RPC 2.0 与语言服务器通信。`lspserver.vim` 负责 `SendMessage`/`SendNotification`/`Rpc`(同步)/`AsyncRpc`(异步)。
2. **回调链**：`handlers.vim` → `ProcessMessage()` 解析消息类型，分发到具体处理函数。
3. **Buffer 绑定**：`buffer.vim` 维护 `bufnrToServers` 字典（一个 buffer 可绑定多个服务器）。
4. **选项系统**：`options.vim` 中的 `lspOptions` 是全局唯一的选项字典，通过 `LspOptionsSet()` 扩展覆盖。
5. **文件类型 → 服务器映射**：`lsp.vim` 中 `ftypeServerMap` 维护，支持同 filetype 多服务器。
6. **延迟加载**：autoload 机制，Vim9 script 模块按需加载。

---

## 代码风格
- 纯 Vim9 script（`vim9script` 声明）
- 使用 `import` 导入模块
- 类型注解：`def Func(arg: type): retval`
- 字典字面量：`#{key: value}`
- 行继续符：`\`
- tabstop=8, shiftwidth=2
