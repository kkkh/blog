# 08 功能模块

## 1. 功能矩阵

| 功能 | 开关/配置 | 代码位置 | 运行依赖 |
| --- | --- | --- | --- |
| 写作室 `/editor` | `editor.enabled` | `src/features/editor/` | 浏览器 + 可选 CMS |
| 本地 CMS | `editor.enabled` + `pnpm cms` | `cms/` | Node，本地 4322 端口 |
| 碎碎念 Moments | `moments.enabled` + `KOHARU_SUITE_URL` | `src/features/moments/` | 外部 Koharu Suite + Node standalone |
| 全文搜索 | 默认启用 | `astro-pagefind`、`components/layout/Search*` | 构建期索引 |
| 评论 | `comment.provider` | `components/comment/` | 对应评论服务 |
| Umami 统计 | `analytics.umami` | `components/analytics/`、`lib/umami-stats.ts` | Umami 服务 |
| 全局音乐 | `bgm.enabled` / `bgm.audio` | `components/bgm/`、`lib/meting.ts` | Meting API |
| 公告 | `announcements` | `components/announcement/`、`store/announcement` | 无 |
| 友链 | `friends` | `components/friends/`、`pages/friends.astro` | 无 |
| 追番 | `bangumi` | `components/bangumi/`、`lib/bangumi/` | Bangumi API |
| 圣诞效果 | `christmas.enabled` | `components/christmas/` | 无 |
| 落款 | `colophon.enabled` | `lib/content/colophon*`、`components/post/colophon/` | 无 |
| 文章操作 | `postActions` | `pages/post/[...slug].md.ts`、`PostMarkdownActions` | 无 |
| 文章许可声明 | `articleLicense` | `lib/config/article-license.ts`、`Footer.astro` | 无 |
| 社交二维码预览 | `social.<平台>.qrPreview` | `components/layout/Social.astro` | 无 |
| 加密 | `content.enableEncryptedBlock` / frontmatter `password` | `lib/markdown/rehype-encrypted-*`、`lib/crypto/` | 浏览器 Web Crypto |
| 链接卡片 | `content.enableLinkEmbed` 等 | `lib/markdown/remark-link-embed.ts` | 构建期网络（可缓存） |
| 目录/阅读进度 | 默认启用 | `components/layout/TableOfContents/`、`hooks/useReadingProgress` | 无 |

```mermaid
flowchart LR
    subgraph WRITE["写作"]
        ED["Editor"] --> MD["Markdown 管线"]
        ED <--> CMS["本地 CMS"]
    end
    subgraph READ["阅读"]
        PAGES["页面"] --> CONTENT["内容查询"]
        PAGES --> COMP["组件"]
    end
    subgraph DYNAMIC["动态"]
        MOM["Moments"] --> SUITE["Koharu Suite"]
    end
    CONTENT --> MD
    COMP --> MD
    CMS --> FILES["content/blog"]
```

### 1.1 功能集成架构

```mermaid
flowchart LR
    subgraph SITE["站点内核"]
        PAGES["pages / layouts"]
        COMP["components"]
        CONTENT["lib/content"]
    end

    subgraph FEATURE["可注入功能"]
        ED["写作室"]
        MO["Moments"]
        CM["本地 CMS"]
    end

    subgraph EXTERNAL["外部服务"]
        W["Waline / Twikoo / Giscus / Remark42"]
        U["Umami"]
        B["Bangumi API"]
        M["Meting API"]
        S["Koharu Suite"]
    end

    PAGES --> COMP
    COMP --> CONTENT
    ED --> CONTENT
    CM --> ED
    COMP --> W
    COMP --> U
    COMP --> B
    COMP --> M
    MO --> S
```

## 2. 写作室（Editor）

### 2.1 模块结构

```text
src/features/editor/
├── Editor.tsx                 # 主 React 应用：草稿、面板、预览、CMS 通信
├── PreviewSurface.tsx         # 预览内容渲染与 DOMPurify 清洗
├── browser-worker.ts          # Worker 客户端封装（单运行 + 单待处理任务）
├── preview-enhance.ts         # 预览内链接卡片/加密块/Mermaid 等增强
├── sheet-motion.ts            # 移动端底部面板进入/退出动效
├── source-edit.ts             # CodeMirror 原文增量更新，保留选区与历史
├── components/
│   ├── CodeEditor.tsx         # CodeMirror 封装
│   ├── PreviewFrame.tsx       # 预览 iframe / 容器
│   ├── ArticleProperties.tsx  # 文章属性编辑（YAML）
│   ├── SyntaxPanel.tsx        # 语法手册
│   ├── ViewSwitch.tsx         # 编辑/预览/分屏切换
│   ├── LinkPreviewSettings.tsx
│   ├── EditorIcon.tsx / editor-icons.ts
│   └── SheetHandle.tsx
├── pages/
│   ├── index.astro            # /editor 页面入口
│   └── preview.astro          # /editor/preview 预览帧
├── server/
│   ├── http.ts                # 开发期 OG 元数据中间件
│   ├── og-service.ts          # OG 抓取与缓存
│   └── public-url.ts
├── render.ts                  # Markdown → HTML 预览管线
├── render.worker.ts           # 后台线程渲染
├── document.ts                # frontmatter 解析与无损编辑
├── storage.ts                 # 浏览器草稿存储
├── import-source.ts           # 从本站 .md 导入
├── link-service.ts            # OG 服务地址配置
├── link-request-pool.ts       # 请求并发控制
├── link-metadata.ts           # 链接元数据
├── formatting.ts              # 工具栏格式化
├── editor-history.ts          # 撤销/重做辅助
├── colophon.ts                # 落款编辑模型
├── colophon-dictionary.ts     # 构建期序列化落款字典
├── crypto.ts                  # 编辑器内加密
├── clipboard.ts               # 复制
└── syntax.ts                  # 语法条目
```

另外，仓库根的 `api/editor/og.ts` 是 Vercel Serverless 包装，复用 `handleEditorOGRequest`；`vercel.json` 将其 `maxDuration` 设为 15 秒。

### 2.2 数据流

```mermaid
flowchart TD
    A["/editor 页面"] --> B["Editor client:load"]
    B --> C["localStorage 草稿"]
    C --> D["CodeMirror 源码"]
    D --> E["render.ts / Worker"]
    E --> F["PreviewSurface（DOMPurify）"]
    D --> G["document.ts 属性编辑"]
    B --> H["消息通信 CMS"]
    H --> I["CMS API 写回 .md"]
```

关键函数：

| 函数 | 文件 | 作用 |
| --- | --- | --- |
| `listDrafts` / `readDraft` / `writeDraft` / `activeDraft` / `removeDraft` | `storage.ts` | 草稿索引与单篇草稿 CRUD |
| `parseEditorDocument` / `updateEditorProperty` / `updateEditorList` | `document.ts` | frontmatter 与正文解析、无损编辑 |
| `documentTitle` / `markdownFilename` / `createEditorSource` | `document.ts` | 标题、文件名与新文章模板 |
| `renderEditorMarkdown` | `render.ts` | Markdown → 预览 HTML |
| `fetchMarkdownSource` / `parseImportSource` / `findImportedDraft` | `import-source.ts` | 从本站 `.md` 导入 |
| `normalizeOGEndpoint` / `readOGEndpoint` / `saveOGEndpoint` | `link-service.ts` | 链接预览服务地址 |
| `editorIntegration` | `integration.ts` | 注入写作室路由与 OG 中间件 |
| `handleEditorOGRequest` | `server/http.ts` | 开发期 OG 元数据端点 |

### 2.3 草稿存储

`src/features/editor/storage.ts`：

| Key | 内容 |
| --- | --- |
| `koharu-editor:drafts:v1` | 草稿摘要数组（`id`、`title`、`updated`、`filename`、`importedFrom`） |
| `koharu-editor:active:v1` | 当前激活草稿 id |
| `koharu-editor:draft:<id>` | 单个草稿完整源码 |

行为：

- 输入后 600ms 防抖保存。
- 页面隐藏（`visibilitychange`）与 `pagehide` 时立即落盘。
- 存储不可用或已满时提示用户复制/下载，不静默丢失内容。
- 草稿时间戳非法时显示“时间未知”，避免 `Intl` 抛错导致编辑器卸载。

#### 2.3.1 草稿自动保存与恢复时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant E as Editor.tsx
    participant S as storage.ts
    participant LS as localStorage
    participant B as 浏览器生命周期

    Note over E,LS: 初始化：恢复上次草稿
    E->>S: listDrafts(localStorage)
    S->>LS: 读取 koharu-editor:drafts:v1
    LS-->>S: DraftSummary[]
    S-->>E: 草稿列表
    E->>S: activeDraft(localStorage)
    S->>LS: 读取 active:v1 + draft:{id}
    LS-->>S: EditorDraft / null
    S-->>E: 恢复或新建草稿

    Note over U,LS: 编辑：600ms 防抖自动保存
    U->>E: 输入正文 / 修改属性
    E->>E: 清理旧计时器并 setTimeout(persist, 600)
    U->>B: 切换标签页或关闭页面
    B-->>E: visibilitychange(hidden) / pagehide
    E->>E: flush / persist 立即执行
    E->>S: writeDraft(localStorage, draft)
    S->>LS: 写入 draft:{id}、drafts 索引、active
    alt 存储已满或不可用
        LS-->>S: 抛出异常
        S-->>E: 异常
        E-->>U: 提示复制或下载，避免内容丢失
    else 保存成功
        E-->>U: 状态「草稿已保存在此浏览器」
    end
```

#### 2.3.2 草稿生命周期状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Restored: activeDraft 存在
    [*] --> NewDraft: 无草稿或主动新建
    Restored --> Editing
    NewDraft --> Editing
    Editing --> Saving: 输入后 600ms
    Editing --> Saving: visibilitychange / pagehide
    Saving --> Saved: writeDraft 成功
    Saving --> StorageError: localStorage 不可用或已满
    StorageError --> Editing: 提示复制或下载后继续
    Saved --> Editing: 继续输入
    Editing --> ImportConflict: 导入来源已有草稿
    ImportConflict --> Restored: 恢复已有草稿
    ImportConflict --> Editing: 作为新草稿导入
```

### 2.4 Frontmatter 无损编辑

`document.ts` 使用 `yaml` 的 `Document` API：

- 解析 frontmatter 与正文，保留原始 YAML 注释与样式。
- `updateEditorProperty(source, key, value)` 修改单个属性；空值删除该键。
- `updateEditorList(source, key, {remove, insert})` 按索引编辑列表，未改动项保持原格式。
- `documentTitle()`、`markdownFilename()`、`createEditorSource()` 提供标题、文件名与新文章模板。

### 2.5 预览

- `render.ts` 使用 unified + remark/rehype + Shiki，复用主站插件。
- 输出 HAST 经过允许标签/URL 协议白名单 `sanitizeTree()`，再由 `hast-util-to-html` 序列化。
- `PreviewSurface` 再用 DOMPurify 防护，预览在隔离容器中运行。
- `render.worker.ts` 可把渲染放到 Worker，避免长文输入卡顿。
- 预览还会处理链接卡片、代码高亮、Shoka 容器、加密块等。

### 2.6 导入与导出

- `/editor?from=/post/foo.md` 可导入本站文章原文。
- `import-source.ts` 只接受同源路径，限制文件大小（`MAX_MARKDOWN_BYTES`），并去除导入参数。
- 若同一来源已导入过，会提示恢复已有草稿（按 `importedFrom` 去重）。
- 支持复制全文、下载 `.md`、查看源码。

### 2.7 CMS 协同

写作室嵌入 CMS 时通过 `window.postMessage` 通信，双方限定 localhost:4322：

| 消息 | 方向 | 作用 |
| --- | --- | --- |
| `koharu-cms-open` | CMS → 编辑器 | 打开指定文章源码（含 `postId`、`source`、可选 `restoreDraftId`） |
| `koharu-cms-opened` | 编辑器 → CMS | 确认已打开（返回 `draftId`） |
| `koharu-cms-save` | 编辑器 → CMS | 请求保存当前源文件（含 `postId`、`requestId`、`source`） |
| `koharu-cms-result` | CMS → 编辑器 | 保存结果（`requestId`、成功/错误） |
| `koharu-cms-detach` | 编辑器 → CMS | 解除绑定（草稿与文章不匹配/用户切换） |
| `koharu-editor-ready` | 编辑器 → 父窗口 | 非敏感的就绪广播 |

编辑器本身**不直接写文件**；所有落盘都经由 CMS API。

#### 2.7.1 草稿保存与 CMS 落盘时序

```mermaid
sequenceDiagram
    participant U as 作者
    participant E as Editor
    participant LS as localStorage
    participant W as render.worker
    participant CMS as CMS 4322
    participant API as /api/cms/source
    participant F as content/blog/*.md

    U->>CMS: 选择文章并打开写作室
    CMS->>E: postMessage koharu-cms-open
    E-->>CMS: koharu-cms-opened + draftId
    U->>E: 输入 Markdown
    E->>E: 600ms 防抖
    E->>LS: 写入 draft + index
    E->>W: 请求预览渲染
    W-->>E: sanitized HTML
    U->>E: 触发保存
    E->>CMS: 保存请求 + requestId + source
    CMS->>API: POST postId / source / expectedSource
    API->>API: 乐观锁校验
    alt 版本一致
        API->>F: 临时文件 + rename
        API-->>CMS: success
    else 版本冲突
        API-->>CMS: 409 conflict
    end
    CMS-->>E: koharu-cms-result
    E->>U: 显示保存结果
```

### 2.8 路由注入与服务端

`editorIntegration()`：

- `astro:config:setup` 注入 `/editor`、`/editor/preview`，`prerender: true`。
- `astro:server:setup` 挂载 `/api/editor/og` 中间件，用于开发期抓取链接 OG 元数据。
- 仓库根 `api/editor/og.ts` 提供 Vercel Serverless 版本，复用 `handleEditorOGRequest`，由 `vercel.json` 限制执行时长。
- 页面可用 `PUBLIC_EDITOR_OG_ENDPOINT` 覆盖端点。

### 2.9 写作室模块依赖图

```mermaid
flowchart LR
    subgraph EDITOR_UI["写作室前端"]
        EDITOR["Editor.tsx"]
        CODE["components/CodeEditor"]
        PREVIEW["PreviewFrame + PreviewSurface"]
        PROPS["ArticleProperties"]
        STORAGE["storage.ts"]
        DOC["document.ts"]
    end
    subgraph RENDER["渲染与增强"]
        WORKER["browser-worker.ts"]
        WORKER_THREAD["render.worker.ts"]
        RENDER_TS["render.ts"]
        SANITIZE["sanitizeTree + DOMPurify"]
        ENHANCE["preview-enhance.ts"]
    end
    subgraph SHARED["共享代码"]
        MARKDOWN["lib/markdown/*"]
        CONTENT_CFG["lib/config/content"]
        CRYPTO["editor/crypto.ts"]
    end
    subgraph HOST["宿主与入口"]
        PAGE["pages/index.astro"]
        OG["server/http.ts + og-service.ts"]
        CMS["cms :4322"]
        VERCEL["api/editor/og.ts"]
    end

    PAGE --> EDITOR
    EDITOR --> CODE
    EDITOR --> PREVIEW
    EDITOR --> PROPS
    EDITOR --> STORAGE
    EDITOR --> DOC
    EDITOR --> WORKER
    WORKER --> WORKER_THREAD
    WORKER_THREAD --> RENDER_TS
    RENDER_TS --> MARKDOWN
    RENDER_TS --> CONTENT_CFG
    RENDER_TS --> CRYPTO
    PREVIEW --> SANITIZE
    PREVIEW --> ENHANCE
    ENHANCE -.->|"OG 元数据请求"| OG
    OG --> MARKDOWN
    VERCEL --> OG
    CMS -->|"iframe 加载"| EDITOR
    EDITOR -->|"koharu-cms-save"| CMS
```

## 3. 本地 CMS

### 3.1 架构

`cms/` 是一个独立的 Vite + React 应用，由 Hono 提供服务：

```text
cms/
├── server.ts              # Hono + Vite middleware
├── src/api/               # list/read/write/source/create/toggle/og
├── src/components/        # SourcePostEditor、CreatePostDialog 等
├── src/lib/               # 路径、校验、frontmatter、分类
└── src/api/source.ts      # 源码读写（带并发/安全校验）
```

启动：

```bash
pnpm cms:install   # 首次
pnpm cms           # http://localhost:4322
```

### 3.2 API 路由

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| GET | `/api/cms/list` | 列出文章 |
| GET | `/api/cms/read` | 读取文章 |
| POST | `/api/cms/write` | 写入 frontmatter + 正文 |
| GET | `/api/cms/source` | 读取完整 Markdown 源文件 |
| POST | `/api/cms/source` | 保存完整源文件（乐观锁） |
| POST | `/api/cms/create` | 创建文章 |
| POST | `/api/cms/toggle-draft` | 切换草稿 |
| POST | `/api/cms/toggle-sticky` | 切换置顶 |
| GET | `/api/cms/og-data` | 获取 OG 数据 |
| GET | `/api/cms/og-cache` | 读取 OG 缓存 |
| GET | `/api/cms/config` | 返回项目路径、内容目录、分类映射 |

### 3.3 安全模型

| 措施 | 实现 |
| --- | --- |
| 仅本机 | `/api/*` 校验 `Host` 必须是 localhost/127.0.0.1/::1 |
| 可选鉴权 | 设置 `CMS_API_KEY` 时校验 `Authorization: Bearer` |
| 来源校验 | 源码接口只接受 `http://localhost:4322` / `http://127.0.0.1:4322` 的 Origin |
| 路径安全 | `postId` 禁止 `..`、反斜杠、空字节；`realpath` 后必须仍在内容目录内 |
| 符号链接 | 打开文件使用 `O_NOFOLLOW`，写入使用临时文件 + `rename` |
| 大小限制 | 源文件 5 MiB；请求体按 JSON 转义上限计算 |
| 编码 | 只接受 UTF-8；拒绝孤立代理项，避免字符损坏 |
| 并发 | `expectedSource` 乐观锁 + 每文件 Promise 串行锁；保存前再次校验 |
| 原子性 | 写入临时文件、`fsync`、校验、`rename` |

### 3.4 写入流程

`POST /api/cms/write`：

1. Zod 校验 `postId`、`frontmatter`、`content`。
2. 校验路径与 `.md`/`.mdx` 扩展名。
3. 把 `date`/`updated` 从 `yyyy-MM-dd HH:mm:ss` 或 ISO 解析为 `Date`。
4. `serializeFrontmatter()` 规范化字段顺序与格式。
5. `gray-matter` 生成文件，YAML 使用 `flowLevel: 2`、单引号、不换行。
6. 新增分类映射时同步更新 `categoryMap`。

`POST /api/cms/source` 则保留完整原文（包括 frontmatter 注释），只做“原文快照比对 + 原子替换”。

### 3.5 CMS 保存状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Connecting: 打开文章
    Connecting --> Ready: koharu-cms-opened + draftId
    Connecting --> ConnectError: 读取失败或 8 秒超时
    ConnectError --> Connecting: 重新打开
    Ready --> Saving: koharu-cms-save
    Saving --> Ready: 保存成功，更新 baseline
    Saving --> Saving: 并发保存被拒绝
    Saving --> Conflict: 409 原文已被修改
    Conflict --> Ready: 复制或下载后重新打开并合并
    Saving --> SaveError: 其他写入错误
    SaveError --> Ready: 提示复制或下载
    Ready --> Detached: koharu-cms-detach / postId 不匹配
    Detached --> Connecting: 重新打开
```

## 4. 碎碎念（Moments）

### 4.1 架构

Moments 是唯一需要动态运行时的功能：

```text
src/features/moments/
├── integration/momentsRoutes.ts  # 注入路由 + 冲突检查
├── pages/                        # index / channel / message / search / RSS / redirect
├── lib/
│   ├── data.ts                   # 频道、消息、搜索、上下文
│   ├── runtime.ts                # Suite 客户端、超时、错误映射
│   ├── view-models.ts            # 页面 ViewModel
│   ├── urls.ts                   # 路径生成
│   ├── labels.ts                 # 文案
│   ├── metadata.ts               # OG 元数据
│   ├── message-groups.ts         # 消息分组
│   └── rss.ts                    # RSS 输出
└── 组件位于 src/components/moments/
```

### 4.2 运行条件

| 条件 | 说明 |
| --- | --- |
| `moments.enabled: true` | 注入路由并使用 Node adapter |
| `KOHARU_SUITE_URL` | 必须是纯 HTTP(S) origin，不能带凭据/查询/fragment |
| `@astrojs/node` | `mode: 'standalone'` |
| `memoryCache({ max: 1000 })` | Astro 缓存提供者 |
| 外部 Suite | 通过 `@coszone/koharu-astro` 客户端访问 |

### 4.3 数据访问

`lib/data.ts`：

| 函数 | 作用 |
| --- | --- |
| `getMomentsChannels()` | `getLiveCollection('koharuChannels')` + 配置解析，返回 `all/visible/primary` |
| `findChannel(channels, slug)` | 按 slug 查找可见频道 |
| `listChannelMessages(channelId, cursor?, limit = 20)` | 频道消息分页 |
| `latestMessages(channelIds, limit = 20)` | 多频道最新消息 |
| `getMessageContext(messageId)` | 单条消息上下文 |
| `searchMessages({channelIds, cursor, query, sort})` | 消息搜索 |

`lib/runtime.ts`：

- `readKoharuSuiteUrl()`：读取并校验 `KOHARU_SUITE_URL`。
- `getKoharuClient()`：缓存客户端实例，超时 8 秒。
- `requestKoharu(operation, fn)`：记录慢请求（>2 秒）与失败详情。
- `toMomentsHttpError()`：把错误映射为 `404 not-found` / `429 rate-limited` / `503 unavailable`。
- `isKoharuNotFound()`：判断 404。

### 4.4 页面与缓存

- `/moments` 首页：`Astro.cache.set({ maxAge: 300, swr: 30 })`，失败时取消缓存并设置状态码/`Retry-After`。
- `?cursor=` 页面设置 `robots: 'noindex,follow'`，避免分页被索引。
- `includeLocaleAlternates={false}`，因为 Moments 不按语言生成镜像。
- 频道别名、路径别名由 `momentsRoutes()` 注入重定向。

### 4.5 路由

```text
/moments
/moments/search
/moments/rss.xml
/moments/[channel]
/moments/[channel]/rss.xml
/moments/[channel]/[message]
```

以及 `pathAliases` 和频道 `aliases` 对应的重定向路径。所有注入路由均为 `prerender: false`。

### 4.6 Moments 模块依赖图

```mermaid
flowchart TB
    subgraph INJECT["路由注入"]
        ENTRY["astro.config.mjs"]
        ROUTES["momentsRoutes.ts"]
        PAGES["pages/index / channel / message / search"]
        RSS["global-rss / channel-rss"]
        REDIRECT["redirect.ts"]
    end
    subgraph DATA["数据与视图"]
        DATA_TS["lib/data.ts"]
        RUNTIME["lib/runtime.ts"]
        VIEW["lib/view-models.ts"]
        GROUPS["lib/message-groups.ts"]
        URLS["lib/urls.ts"]
    end
    subgraph CFG["配置与常量"]
        MOMENTS_CFG["lib/config/moments"]
        SITE_CFG["constants/site-config"]
        RESERVED["constants/router"]
    end
    subgraph EXT["外部依赖"]
        CLIENT["@coszone/koharu-astro"]
        SUITE["Koharu Suite"]
        CACHE["Astro.cache"]
    end

    ENTRY -->|"momentsRoutes()"| ROUTES
    ROUTES --> PAGES
    ROUTES --> RSS
    ROUTES --> REDIRECT
    PAGES --> DATA_TS
    PAGES --> VIEW
    RSS --> GROUPS
    RSS --> URLS
    DATA_TS --> MOMENTS_CFG
    DATA_TS --> SITE_CFG
    DATA_TS --> RESERVED
    DATA_TS --> RUNTIME
    RUNTIME --> CLIENT
    CLIENT --> SUITE
    PAGES --> CACHE
```

### 4.7 Moments 请求状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Request
    Request --> Cached: Astro.cache 命中
    Request --> Fetching: 缓存未命中
    Fetching --> Ready: Suite 返回数据
    Fetching --> NotFound: Suite 404
    Fetching --> RateLimited: Suite 429
    Fetching --> Unavailable: Suite 503 / 超时
    Ready --> Cached: 写入 maxAge 300 / swr 30
    Cached --> Revalidating: SWR 窗口内过期
    Revalidating --> Ready: 后台刷新成功
    Revalidating --> Unavailable: 刷新失败
    NotFound --> [*]: 404 + noindex
    RateLimited --> [*]: 429 + Retry-After
    Unavailable --> [*]: 503 + Retry-After

    note right of Cached
        search 页使用 maxAge 60 / swr 15
        失败时 Astro.cache.set(false)
    end note
```

## 5. 全文搜索

| 项 | 说明 |
| --- | --- |
| 索引 | `astro-pagefind` 在构建期扫描带 `data-pagefind-body` 的页面 |
| 排除 | 加密内容带 `data-pagefind-ignore` |
| UI | `SearchTrigger`、`SearchDialog`、`SearchDialogContent`、`SearchPortal` |
| 样式 | `src/styles/components/pagefind.css` |
| 快捷键 | `useKeyboardShortcut` |
| 测试 | `tests/search/portal.browser.mjs`、`css.browser.mjs` |

搜索完全静态，不需要后端；构建后索引位于 `dist/pagefind/`。

### 5.1 搜索加载时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant T as SearchTrigger
    participant D as SearchDialog
    participant C as SearchDialogContent
    participant P as SearchPortal
    participant PF as Pagefind

    U->>T: 点击或按 Cmd/Ctrl+K
    T->>D: openModal('search')
    D->>C: 动态 import
    C->>P: 将 #search-component-portal 移入对话框
    P->>PF: 加载 pagefind-component-ui.css 与 bundle
    U->>PF: 输入关键词
    PF-->>U: 结果列表
    U->>PF: 点击结果
    PF-->>U: 跳转到文章
    Note over D,P: 关闭对话框时恢复 portal 并清理样式
```

### 5.2 搜索会话状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Closed
    Closed --> DialogLoading: Cmd/Ctrl+K 或点击搜索
    DialogLoading --> Opening: SearchDialogContent 加载成功
    DialogLoading --> Closed: 动态 import 失败并 toast
    Opening --> UiLoading: 移动占位符并聚焦
    UiLoading --> Ready: Pagefind CSS / bundle 就绪
    UiLoading --> UiError: 样式或 bundle 加载失败
    UiError --> UiLoading: 再次打开重试
    Ready --> Results: 输入关键词
    Results --> Ready: 清空关键词
    Ready --> Closing: Esc / 背景点击 / 导航
    Results --> Closing: Esc / 背景点击 / 导航
    Closing --> Closed: 移回 portal 并清理焦点
```

## 6. 评论

`components/comment/Comment.astro` 根据 `comment.provider` 选择实现：

| Provider | 配置 | 组件 |
| --- | --- | --- |
| `waline` | `comment.waline.serverURL` 等 | `Waline.tsx` / `WalineClient.astro` |
| `twikoo` | `comment.twikoo.envId`、`region`、`path` | `Twikoo.tsx` / `TwikooClient.astro` |
| `giscus` | `repo`、`repoId`、`category`、`categoryId`、`mapping` 等 | `Giscus.tsx` / `GiscusClient.astro` |
| `remark42` | `host`、`siteId` | `Remark42.astro` |
| `none` | — | 不渲染评论区 |

`DeferredComment.tsx` 延迟到评论区进入视口附近再加载第三方脚本，避免阻塞首屏。

### 6.1 评论按需加载时序

```mermaid
sequenceDiagram
    participant P as 文章页
    participant C as Comment.astro
    participant D as DeferredComment
    participant V as Provider
    participant X as 评论服务

    P->>C: 渲染评论区
    C->>C: 读取 comment.provider
    C->>V: 动态 import 对应 provider
    V->>D: 挂载延迟容器
    D->>D: IntersectionObserver 观察
    D->>V: 进入视口后加载客户端脚本
    V->>X: 初始化 Waline / Twikoo / Giscus / Remark42
    X-->>V: 评论数据
    V-->>P: 渲染评论区
```

## 7. 访问统计（Umami）

| 能力 | 实现 |
| --- | --- |
| 页面统计脚本 | `UmamiAnalytics.astro`，读取 `analytics.umami.id/endpoint` |
| 文章 PV | `createArticleStatsConfig(href)` + `UmamiPVSpan.tsx` |
| 页脚全站统计 | `umamiSiteStatsConfig` + `src/lib/umami-stats.ts` |
| 分享 token | `statistics_display.token`，只读、可暴露到客户端 |

未配置 token 或对应开关关闭时，统计配置返回 `null`，组件不渲染。

### 7.1 PV 数据加载时序

```mermaid
sequenceDiagram
    participant U as 访客
    participant C as UmamiPVSpan / Footer
    participant L as lib/umami-stats
    participant S as Umami Share API
    participant A as Umami Stats API

    U->>C: 打开页面
    C->>L: getPageviews(config)
    alt 5 分钟缓存命中
        L-->>C: 缓存值
    else 已有同 key 请求
        L-->>C: 复用 inflight Promise
    else 缓存未命中
        L->>S: GET /api/share/{slug}
        S-->>L: { token, websiteId }
        Note over L: share 元数据缓存 30 分钟
        L->>A: GET /api/websites/{id}/stats?path=...
        A-->>L: { pageviews }
        L->>L: 写入 5 分钟缓存
        L-->>C: number
    end
    alt 请求失败
        L-->>C: null
        C-->>U: 显示 N/A
    else 成功
        C-->>U: 显示格式化 PV
    end
```

## 8. 音乐（BGM / Meting）

| 项 | 说明 |
| --- | --- |
| 配置 | `bgm.enabled`、`bgm.metingApi`、`bgm.audio[]` |
| 自动启用 | 未写 `enabled` 时，`audio.length > 0` 即启用 |
| 全局播放器 | `GlobalBGMPlayer`（`client:panel="bgm"`，`transition:persist`） |
| 数据适配 | `src/lib/meting.ts` 兼容 `name/artist` 与 `title/author` 字段 |
| 封面 | `src/lib/music-cover.ts` |
| 页面歌单 | `/music` 的 `{% media audio %}` 独立配置，不受 `site.yaml.bgm` 影响 |

Meting API 返回字段不标准时，适配层会做兼容映射；歌单为空时优先检查 API 返回与歌单本身。

### 8.1 歌单加载时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as GlobalBGMPlayer
    participant M as lib/meting
    participant LS as localStorage
    participant API as Meting API

    U->>P: 首次打开 BGM 面板
    P->>M: resolvePlaylist(audioGroups, metingApi)
    loop 每个歌单分组
        M->>LS: 读取 meting 缓存
        alt 缓存命中
            LS-->>M: MetingSong[]
        else 缓存未命中
            M->>API: fetch(server / type / id)
            API-->>M: 原始歌曲数据
            M->>M: 字段兼容映射 + URL 归一化
            M->>LS: 写入 24h 缓存
        end
    end
    M-->>P: 合并后的播放列表
    P->>U: 渲染播放器 / 封面 / 歌词
```

### 8.2 BGM 播放器状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Idle
    Idle --> PlaylistLoading: 首次打开面板
    PlaylistLoading --> Ready: resolvePlaylist 全部成功
    PlaylistLoading --> PlaylistError: 任一歌单失败
    PlaylistError --> PlaylistLoading: 重试
    Ready --> TrackLoading: 选择歌曲 / 播放
    TrackLoading --> Playing: playing 事件
    Playing --> Paused: 暂停
    Paused --> Playing: 继续播放
    Playing --> TrackLoading: 上一首 / 下一首 / 切歌
    Playing --> Ended: ended
    Ended --> TrackLoading: 按 loop / random / 顺序继续
    TrackLoading --> PlayError: audio error
    PlayError --> TrackLoading: 重试或切歌

    note right of Playing
        面板关闭不会暂停音乐
        Audio 元素位于组件顶层
    end note
```

## 9. 公告

| 项 | 说明 |
| --- | --- |
| 配置 | `announcements[]`：`id`、`title`、`content`、`type`、`priority`、`color`、`publishDate`、`startDate`、`endDate`、`link` |
| 入口 | 页脚 `FooterAnnouncementEntry` |
| 弹窗 | `AnnouncementListPopup`、`AnnouncementToaster` |
| 已读 | `store/announcement.ts`，localStorage `announcement-read-ids:v1` |
| 优先级 | 按 `priority` 排序，时间窗过滤 |

更新公告内容但保留旧 `id` 时，已看过旧公告的访客不会再次看到新内容；需要更换新 `id`。

### 9.1 公告生命周期时序

```mermaid
sequenceDiagram
    participant C as config/site.yaml
    participant P as AnnouncementProvider
    participant S as store/announcement
    participant LS as localStorage
    participant T as AnnouncementToaster
    participant L as AnnouncementListPopup

    C->>P: 构建期注入公告数据
    P->>S: initAnnouncementState()
    S->>LS: 读取 announcement-read-ids:v1
    S->>S: 时间窗过滤 + 优先级排序
    S-->>T: unreadAnnouncements
    T->>T: 展示未读公告
    S-->>L: announcementListOpen
    L-->>S: markAsRead(id) / markAllAsRead()
    S->>LS: 写回已读 id
```

### 9.2 公告状态机

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Scheduled: startDate 未到
    Scheduled --> ActiveUnread: 进入时间窗且未读
    Scheduled --> ActiveRead: 进入时间窗但已读
    ActiveUnread --> Toasting: 初始化后展示未读 toast
    Toasting --> ActiveRead: 悬停 1 秒 / 关闭 / 点击查看
    ActiveUnread --> ActiveRead: 打开列表并 markAllAsRead
    ActiveRead --> ActiveUnread: 配置更换新 id
    ActiveUnread --> Expired: 超过 endDate
    ActiveRead --> Expired: 超过 endDate
    Expired --> [*]

    note right of ActiveUnread
        按 priority 降序排序
        只展示时间窗内公告
    end note
    note right of ActiveRead
        已读 id 持久化到
        announcement-read-ids:v1
    end note
```

## 10. 友链

| 项 | 说明 |
| --- | --- |
| 配置 | `friends.intro`、`friends.groups[]`、`friends.data[]` |
| 分组 | `normalizeFriendGroups()` 校验 id 唯一，禁止 `all` / `ungrouped` |
| 未分组 | 缺失或未知 `group` 的友链进入“未分组”，不会丢失 |
| 组件 | `FriendsContent.astro`、`FriendsGrid.astro`、`FriendCard.astro` |
| 申请 | `FriendRequestForm.tsx` + `friends-interactions.ts`，展示 YAML 申请格式 |

## 11. 追番（Bangumi）

| 项 | 说明 |
| --- | --- |
| 配置 | `bangumi.userId`、`label`、`icon`；整段注释即关闭 |
| 页面 | `/bangumi`；配置缺失时 `Astro.redirect('/404')` |
| 导航 | `routers` 自动追加，无需手写 |
| 数据 | 客户端 `BangumiCollection`（`client:load`）调用 Bangumi API |
| API 客户端 | `src/lib/bangumi/` |
| Hook | `useBangumiData` |

`userId` 直接拼入 API 路径，建议使用稳定的数字 ID。

### 11.1 Bangumi 数据加载时序

```mermaid
sequenceDiagram
    participant U as 访客
    participant P as BangumiCollection
    participant H as useBangumiData
    participant A as lib/bangumi/api
    participant B as Bangumi API

    U->>P: 打开 /bangumi
    P->>H: useBangumiData(userId)
    H->>H: 初始化 isLoading = true
    loop 5 种收藏类型（anime / book / music / game / real）
        H->>A: fetchAllCollections(userId, subjectType)
        A->>B: GET /users/{id}/collections?subject_type=...&limit=...&offset=0
        B-->>A: 第一页 + total
        alt total 超过第一页
            A->>B: 并行请求剩余页（最多 MAX_API_PAGES）
            B-->>A: 剩余数据
        end
        A-->>H: 该类型全部收藏
    end
    H-->>P: data
    P-->>U: 渲染分类卡片
    alt 请求失败
        H-->>P: error
        P-->>U: 错误提示 + 重试按钮
        U->>H: retry()
        H->>H: trigger + 1，重新加载
    end
```

## 12. 圣诞效果

| 能力 | 配置 | 实现 |
| --- | --- | --- |
| 总开关 | `christmas.enabled` | `ChristmasEffects.astro` |
| 飘雪 | `features.snowfall` | `SnowfallCanvas.tsx` / `SnowParticles.tsx` |
| 圣诞配色 | `features.christmasColorScheme` | `src/styles/christmas/christmas-theme.css` |
| 封面装饰 | `features.christmasCoverDecoration` | `ChristmasLights.astro` |
| 头像帽子 | `features.christmasHat` | `ChristmasHat.astro` |
| 阅读时间雪花 | `features.readingTimeSnow` | 阅读时长组件 |
| 雪花参数 | `snowfall.*` | 速度、密度、层数、迭代次数 |

即使功能关闭，`conditionalSnowfall()` Vite 插件也会把 `SnowfallCanvas` 替换为空组件，从而不打包 Three.js（约节省 879KB）。

## 13. 落款（Colophon）

| 展示面 | 组件/逻辑 |
| --- | --- |
| 封面信息行 | `ColophonMeta.astro` |
| 正文前提示条 | `ColophonBanner.astro` |
| 文末落款 | `ColophonSeal.astro` |
| 文章卡片图标 | `PostItemCard` 读取 `colophonMarkIds` |
| 归档筛选 | `archives.astro` + `colophonFilterChips()` |
| 写作室编辑 | `colophon-dictionary.ts` 序列化字典，`ArticleProperties` 编辑 |

## 14. 文章操作与源码端点

| 操作 | 条件 | 实现 |
| --- | --- | --- |
| 复制 Markdown | `postActions.copyMarkdown` | `PostMarkdownActions.tsx` 请求 `<post>.md` |
| 下载 Markdown | `postActions.downloadMarkdown` | 同上，生成下载文件名 |
| 在写作室打开 | `postActions.openInEditor` + `editor.enabled` | `off` / `dev` / `everyone` |
| 本地编辑器打开 | `dev.editors` + 开发环境 | `getLocalEditorHref()` |

加密文章、含 `:::encrypted` 块的文章、生产环境草稿不会生成 `.md` 端点，也不会显示这些按钮。

### 14.1 Markdown 操作与源码端点时序

```mermaid
sequenceDiagram
    participant B as Astro Build
    participant R as postSourceRoute
    participant G as isPostSourcePublic
    participant F as 源 Markdown 文件
    participant D as dist/post/foo.md
    participant U as 读者
    participant A as PostMarkdownActions

    B->>R: getStaticPaths
    R->>G: 检查 password / :::encrypted / 生产草稿
    alt 不可公开
        G-->>R: false（不生成 .md 路由）
    else 可公开
        G-->>R: true
        R->>F: getPostSource() readFile(filePath)
        F-->>R: Markdown 原文
        R->>D: 输出 text/markdown
    end

    U->>A: 点击复制 / 下载 / 在写作室打开
    alt 复制
        A->>D: fetch(sourcePath)
        D-->>A: Markdown 原文
        A->>A: ClipboardItem 写入，失败则降级下载
    else 下载
        A->>D: download 链接直接请求
        D-->>A: Markdown 文件
    else 在写作室打开
        A->>A: 跳转 /editor?from={sourcePath}
    end
    A-->>U: 显示 copied / downloaded / failed 状态
```

## 15. 设置面板

`components/settings/registry.ts` 定义设置项分组；`SettingsPanel.tsx` 渲染面板，`SettingsPanelContent.tsx` 组合具体控件。

| 能力 | 说明 |
| --- | --- |
| 动效强度 | `lively` / `subtle` / `reduced`；系统 `prefers-reduced-motion` 强制 reduced |
| 主题 | 深/浅切换，持久化到 localStorage |
| 字体 | `LocalFontPicker` 选择本地字体 |
| 数值设置 | `NumberField` |
| 全局面板 | 用 `client:panel` 延迟加载，首次打开才载入 React |

## 16. 主题切换

- `ThemeToggle.tsx` 切换 `<html class="dark">`。
- `BootScripts.astro` 在 `<head>` 中提前读取 localStorage，避免首屏闪烁。
- `theme-transition.css` 控制切换过渡。
- 主题色通过 CSS 变量与 `tailwind.config.mjs` 映射，组件不硬编码颜色。

## 17. 链接卡片

| 层 | 文件 | 作用 |
| --- | --- | --- |
| 网络 | `og-fetcher.ts` | 使用 `metascraper` 抓取标题/描述/图片/logo |
| 缓存 | `og-cache.ts` | `.cache/og-data.json`，TTL 天级 |
| 模板 | `link-card-template.ts` | 输出链接卡 HTML |
| 插件 | `remark-link-embed.ts` | 识别独立链接、Twitter、CodePen |
| 客户端 | `TweetEmbed.tsx`、`CodePenEmbed.astro`、`EmbedHydrator.tsx` | 嵌入水合 |

## 18. 目录与阅读进度

| 能力 | 实现 |
| --- | --- |
| 桌面目录 | `TableOfContents/` + `useTocController` + `TocGlide` |
| 标题树 | `useHeadingTree`、`HeadingTreeItem`、`HeadingList` |
| 当前标题 | `useCurrentHeading`（`useSyncExternalStore`） |
| 阅读进度 | `useReadingProgress` |
| 移动端目录 | `MobilePostHeader/` + `MobileTOCDropdown` + `ProgressCircle` |
| 标题锚点 | `rehypeSlug` + `rehypeAutolinkHeadings` |

### 18.1 目录与阅读进度同步时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant T as TableOfContents
    participant L as heading-scroll-lock
    participant W as window
    participant R as useReadingProgress
    participant O as headingObserverStore
    participant UI as TOC / ProgressCircle / MobilePostHeader

    U->>T: 点击目录项
    T->>L: lockHeadingTo(id)
    T->>W: 平滑滚动到目标标题
    W->>R: scroll 事件（passive）
    R->>R: requestAnimationFrame 合并
    R->>R: locateReading + 章节进度计算
    R->>UI: activeIndex 更新 + frame 流式回调
    W->>L: scrollend 释放锁定
    W->>R: scrollend / resize
    R->>R: 重新测量标题位置（ResizeObserver）

    U->>W: 手动滚动
    W->>O: IntersectionObserver 回调（H2/H3）
    O->>UI: useSyncExternalStore 更新当前标题
```

## 19. 练习题（Quiz）

- 由 `content.enableQuiz` 控制，单篇可用 `quiz: false` 关闭。
- `QuizBlock.tsx` 统一入口，支持 `SingleChoiceQuiz`、`MultiChoiceQuiz`、`TrueFalseQuiz`、`FillBlankQuiz`。
- 样式在 `src/styles/theme/shoka-quiz.css`。

## 20. 页脚与社交展示

### 20.1 文章许可声明（Article License）

`articleLicense` 把“原创博文正文的默认许可”渲染到全站页脚，属于纯展示功能，不生成路由、不产生客户端脚本。

| 项 | 说明 |
| --- | --- |
| 配置 | `articleLicense.enabled/name/url` |
| 归一化 | `normalizeArticleLicenseConfig`（`src/lib/config/article-license.ts`） |
| 渲染 | `Footer.astro` 在版权行下方输出 `<p>` + `<a rel="license noopener noreferrer">` |
| 文案 | `footer.licenseScope`（zh/en/ja/ko） |
| 关闭 | 不写该段或 `enabled: false` |
| 校验 | 非对象、`enabled` 非布尔、空 `name`、非绝对 `http(s)` URL 直接抛错 |

```mermaid
flowchart LR
    Y["articleLicense 配置"] --> N["normalizeArticleLicenseConfig"]
    N -->|undefined| F1["Footer 不渲染"]
    N -->|已启用| F2["Footer 渲染许可声明"]
    N -->|非法| E["构建失败"]
```

```yaml
articleLicense:
  enabled: true
  name: CC BY-NC-ND 4.0
  url: https://creativecommons.org/licenses/by-nc-nd/4.0/
```

许可只覆盖“原创博文正文”；转载内容或第三方图片仍需在文章内单独标注。

### 20.2 社交二维码预览（Social QR Preview）

`social.<platform>.qrPreview: true` 让社交图标在鼠标悬停或键盘聚焦时显示 `url` 指向的二维码图片。

| 项 | 说明 |
| --- | --- |
| 配置 | `social.wechat.url: /img/wechat-qr.png` + `qrPreview: true` |
| 结构 | `Social.astro` 在图标后插入 `.social-qr-preview` |
| 定位 | 社交行 `relative`，预览 `absolute top-full`，避免侧栏裁剪 |
| 触发 | `:hover`（仅 `hover: hover` 设备）与 `:focus-visible` |
| 无障碍 | 图标使用 `social.viewQrCode` 生成 `aria-label`，图片 `alt` 使用 `social.qrCodeAlt` |
| 动效 | 遵循 `prefers-reduced-motion` 与站点 `data-motion` 设置 |

```mermaid
sequenceDiagram
    participant U as 读者
    participant I as 社交图标
    participant P as .social-qr-preview
    U->>I: 悬停 / Tab 聚焦
    I->>P: 相邻选择器命中，切换 visibility/opacity
    P-->>U: 显示二维码图片
    U->>I: 移出 / 失焦
    I->>P: 160ms 延迟后隐藏
```

二维码图片放在 `public/`，构建时原样复制；触摸设备没有 hover，只能通过键盘聚焦触发。

## 21. 功能开发检查表

| 检查项 | 说明 |
| --- | --- |
| 是否有配置开关 | 功能应可通过 `site.yaml` 关闭，且关闭后不产生死链/多余路由 |
| 是否需要语言镜像 | 新页面必须同时提供 `[lang]/` 镜像，或加入 `MIRROR_EXEMPT` |
| 是否需要注入路由 | 可参考 `editorIntegration()` / `momentsRoutes()`，并在构建期检查冲突 |
| 是否影响静态模式 | 需要服务器的功能必须显式切换 adapter，并在文档中注明 |
| 是否产生内容资产 | 生成脚本要注册到 `scripts/koharu/constants/generate.ts` |
| 是否有测试 | 纯逻辑用 `node:test`；浏览器行为用 Playwright 或 `.mjs` 脚本 |
