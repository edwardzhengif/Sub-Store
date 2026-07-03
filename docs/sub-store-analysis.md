# Sub-Store 项目全面分析文档

## 一、项目概述

**Sub-Store** 是一个高级代理订阅管理工具，由 Peng-YM 开发，支持 QX（Quantumult X）、Loon、Surge、Stash、Egern、Shadowrocket 等主流代理客户端。当前版本 **v2.31.5**，基于 **GPL-3.0** 协议开源。

### 核心能力

| 能力 | 说明 |
|------|------|
| 订阅转换 | 在 SS/SSR/VMess/VLESS/Trojan/Hysteria 等多种协议格式之间互转 |
| 订阅格式化 | 通过过滤、排序、重命名、脚本等操作器对代理节点进行加工 |
| 多订阅聚合 | 将多个订阅源合并为一个 URL，统一管理 |
| 文件托管 | 托管和修改订阅文件/规则文件 |
| 远程同步 | 将处理后的产物同步到 GitHub Gist 或 GitHub 仓库 |
| Token 分享 | 通过加密 Token 安全分享订阅给他人 |
| 定时任务 | 定时自动同步产物、备份/恢复数据 |

### 多平台适配

项目设计了一套抽象层（`OpenAPI`），使同一份代码可以运行在：

```mermaid
graph TD
    A[Sub-Store 核心代码] --> B[Node.js 服务器]
    A --> C[Quantumult X]
    A --> D[Loon]
    A --> E[Surge]
    A --> F[Stash]
    A --> G[Shadowrocket]
    A --> H[Egern]
    A --> I[GUI.for.Cores]
    A --> J[LanceX]
```

---

## 二、项目结构总览

```
Sub-Store/
├── backend/                    # 后端核心代码（项目主体）
│   ├── src/                    # 源代码
│   │   ├── main.js             # 程序入口
│   │   ├── constants.js        # 常量定义
│   │   ├── core/               # 核心模块
│   │   │   ├── app.js          # 全局应用实例
│   │   │   ├── proxy-utils/    # 代理解析/转换引擎
│   │   │   └── rule-utils/     # 规则解析/转换引擎
│   │   ├── restful/            # REST API 路由层（17 个模块）
│   │   ├── utils/              # 工具函数层（26 个模块）
│   │   ├── products/           # 平台产品适配层
│   │   ├── vendor/             # 第三方适配/封装
│   │   └── test/               # 测试文件
│   ├── patches/                # npm 包补丁
│   ├── dist/                   # 构建产物输出
│   ├── package.json            # 依赖配置
│   ├── bundle-esbuild.js       # 生产构建脚本
│   ├── esbuild-dev.js          # 开发构建脚本（带 watch）
│   └── dev-esbuild.js          # 开发热重载
├── config/                     # 各平台的配置文件/插件
├── scripts/                    # 示例脚本
├── docs/                       # 文档
└── .github/workflows/          # CI/CD 工作流
```

---

## 三、每个文件/模块的详细分析

### 3.1 入口与核心

#### [main.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/main.js)
> 程序入口文件

- 打印版本信息横幅
- 调用 `migrate()` 进行数据格式迁移
- 调用 `serve()` 启动 HTTP 服务

#### [core/app.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/core/app.js)
> 全局应用实例

- 创建 `OpenAPI` 实例 `$`
- 这个 `$` 对象是整个应用的核心，提供：
  - `$.read(key)` / `$.write(data, key)` — 数据读写
  - `$.http` — HTTP 客户端
  - `$.env` — 环境检测
  - `$.cache` — 内存缓存
  - `$.persistCache()` — 持久化缓存到磁盘
  - `$.notify()` — 跨平台通知

#### [constants.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/constants.js)
> 全局常量定义

定义了所有存储 key、缓存 key 和默认 TTL：

| 常量 | 值 | 用途 |
|------|-----|------|
| `SUBS_KEY` | `subs` | 订阅列表存储键 |
| `COLLECTIONS_KEY` | `collections` | 集合列表存储键 |
| `FILES_KEY` | `files` | 文件列表存储键 |
| `ARTIFACTS_KEY` | `artifacts` | 产物列表存储键 |
| `TOKENS_KEY` | `tokens` | Token 列表存储键 |
| `SETTINGS_KEY` | `settings` | 设置存储键 |
| `DEFAULT_CACHE_TTL` | `3600000` | 资源缓存 1 小时 |
| `DEFAULT_SCRIPT_CACHE_TTL` | `172800000` | 脚本缓存 48 小时 |

---

### 3.2 REST API 层（`restful/`）

#### [restful/index.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/index.js)
> API 服务入口与路由注册

- 创建 Express 应用，注册全部 17 个路由模块
- 处理前后端合并模式（`SUB_STORE_BACKEND_MERGE`）
- 配置 5 种定时任务（同步、产出、备份、恢复、MMDB 更新）
- 支持启动时从 URL 恢复数据

#### [restful/subscriptions.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/subscriptions.js)
> 订阅 CRUD 管理

| API | 方法 | 功能 |
|-----|------|------|
| `/api/subs` | GET | 获取全部订阅列表 |
| `/api/sub/:name` | GET | 获取指定订阅 |
| `/api/sub` | POST | 创建新订阅 |
| `/api/sub` | PATCH | 更新订阅 |
| `/api/sub/:name` | DELETE | 删除订阅（含关联产物清理） |

- 订阅来源分为 `remote`（远程 URL）和 `local`（本地内容）
- 支持 `$secret.xxx` 秘密变量替换

#### [restful/collections.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/collections.js)
> 订阅集合管理，将多个订阅组合在一起

API 结构与订阅模块类似，路由前缀为 `/api/collection(s)`

#### [restful/artifacts.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/artifacts.js)
> 产物管理（处理后的最终输出配置）

- 每个产物关联到一个订阅/集合 + 目标平台
- 支持 CRON 定时同步配置
- 支持同步策略（`syncPolicy`）

#### [restful/download.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/download.js)
> 订阅下载与格式转换核心

| API | 功能 |
|-----|------|
| `/download/:name` | 下载单个订阅的转换输出 |
| `/download/collection/:name` | 下载集合的转换输出 |

**核心处理流程：**
```mermaid
graph LR
    A[获取订阅配置] --> B[下载远程内容]
    B --> C[解析为标准代理数组]
    C --> D[应用处理链]
    D --> E[产出目标格式]
    E --> F[返回响应]
```

通过 `target` 查询参数指定目标平台（Surge/QX/Loon/ClashMeta/sing-box 等）

#### [restful/sync.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/sync.js)
> GitHub Gist / Repository 同步

- `syncArtifacts()` — 批量同步所有产物
- `syncArtifactItem()` — 单个产物同步
- `produceArtifact()` — 产物生成（可由定时任务调用）
- 支持两种同步目标：GitHub Gist 和 GitHub Repository

#### [restful/settings.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/settings.js)
> 全局设置管理

| API | 功能 |
|-----|------|
| `/api/settings` GET | 获取设置 |
| `/api/settings` PATCH | 更新设置 |
| `/api/env` GET | 获取环境信息 |

设置项包括：Gist Token、代理、UA、外观、分享、缓存、并发、秘密变量、DNS 等

#### [restful/token.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/token.js)
> Token 与分享管理

- Token CRUD 接口（`/api/token(s)`）
- 分享下载接口（`/share/sub/:name`、`/share/collection/:name`）
- 支持过期时间、使用次数限制、权限范围、AGE 加密

#### [restful/file.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/file.js)
> 文件托管管理

- 文件 CRUD（`/api/file(s)`）
- 文件下载（`/download/file/:name`）
- 文件分享（`/share/file/:name`）
- 支持远程 URL 源和本地内容

#### [restful/preview.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/preview.js)
> 实时预览（无需保存即可查看处理结果）

| API | 功能 |
|-----|------|
| `/api/preview/sub` POST | 预览订阅处理结果 |
| `/api/preview/collection` POST | 预览集合处理结果 |
| `/api/preview/file` POST | 预览文件 |

#### [restful/miscs.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/miscs.js)
> 杂项工具 API

- IP 地理信息查询（`/api/utils/IP_API/:server`）
- 环境信息（`/api/utils/env`）
- Gist 备份/恢复（`/api/utils/backup`、`/api/utils/restore`）
- 手动触发同步（`/api/cron/sync-artifacts`）

#### 其他 restful 模块

| 文件 | 功能 |
|------|------|
| [archives.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/archives.js) | 订阅归档管理 |
| [module.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/module.js) | 模块管理 |
| [sort.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/sort.js) | 订阅/集合排序 |
| [logs.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/logs.js) | 日志管理 |
| [parser.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/parser.js) | 订阅解析 API |
| [node-info.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/node-info.js) | 节点信息查询 |
| [age.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/restful/age.js) | AGE 加密/解密 |

---

### 3.3 核心引擎（`core/`）

#### [core/proxy-utils/](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/core/proxy-utils)
> 代理节点解析与转换引擎 — 项目最核心的模块

```mermaid
graph TD
    subgraph 解析器 Parsers
        P1[URI 解析]
        P2[Clash YAML 解析]
        P3[QX 解析]
        P4[Loon 解析]
        P5[Surge 解析]
    end

    subgraph 处理器 Processors
        PR1[正则过滤/重命名]
        PR2[地区过滤]
        PR3[类型过滤]
        PR4[旗帜操作]
        PR5[排序操作]
        PR6[脚本操作]
        PR7[DNS 解析]
    end

    subgraph 生产器 Producers
        PD1[Surge 输出]
        PD2[Clash.Meta 输出]
        PD3[Loon 输出]
        PD4[QX 输出]
        PD5[sing-box 输出]
        PD6[Shadowrocket 输出]
        PD7[Egern 输出]
        PD8[V2Ray 输出]
    end

    P1 & P2 & P3 & P4 & P5 --> |标准化代理数组| PR1 & PR2 & PR3 & PR4 & PR5 & PR6 & PR7
    PR1 & PR2 & PR3 & PR4 & PR5 & PR6 & PR7 --> PD1 & PD2 & PD3 & PD4 & PD5 & PD6 & PD7 & PD8
```

**目录结构：**

| 文件/目录 | 大小 | 功能 |
|----------|------|------|
| `parsers/index.js` | 113KB | 全部代理协议解析器（巨型文件） |
| `producers/surge.js` | 46KB | Surge 格式输出 |
| `producers/sing-box.js` | 58KB | sing-box JSON 格式输出 |
| `producers/uri.js` | 60KB | URI 格式输出 |
| `producers/egern.js` | 36KB | Egern 格式输出 |
| `producers/loon.js` | 27KB | Loon 格式输出 |
| `producers/qx.js` | 21KB | QX 格式输出 |
| `processors/index.js` | 48KB | 所有节点操作器/过滤器 |

#### [core/rule-utils/](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/core/rule-utils)
> 规则解析与转换引擎（结构类似 proxy-utils）

---

### 3.4 工具层（`utils/`）

| 文件 | 功能 |
|------|------|
| [index.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/index.js) | 工具模块入口，整合导出 |
| [download.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/download.js) | HTTP 下载封装，代理/UA/重试 |
| [flow.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/flow.js) | 流量信息解析 |
| [geo.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/geo.js) | GeoIP 地理位置查询 |
| [gist.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/gist.js) | GitHub Gist/Repo API 封装 |
| [cors.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/cors.js) | CORS 策略管理 |
| [database.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/database.js) | 数组数据操作工具 |
| [env.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/env.js) | 运行环境检测 |
| [dns.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/dns.js) | DNS-over-HTTPS 解析 |
| [migration.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/migration.js) | V1 → V2 数据迁移 |
| [artifact-cron.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/artifact-cron.js) | 产物定时任务管理 |
| [resource-cache.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/resource-cache.js) | 资源缓存 |
| [debug-logs.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/debug-logs.js) | 调试日志捕获 |
| [age.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/utils/age.js) | AGE 加密工具 |

---

### 3.5 第三方适配层（`vendor/`）

#### [vendor/open-api.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/vendor/open-api.js)
> 跨平台抽象层 — 项目架构的基石

**这是整个项目最重要的文件之一**。它提供了 `OpenAPI` 类和 `HTTP()` 函数，使同一份代码能运行在 Node.js 和各种代理应用中：

- **数据持久化**：Node 用 JSON 文件，QX 用 `$prefs`，Surge/Loon 用 `$persistentStore`
- **HTTP 请求**：Node 用 `undici`，QX 用 `$task.fetch`，Surge/Loon 用 `$httpClient`
- **通知**：各平台各自的通知 API
- **环境检测**：`ENV()` 函数返回当前运行环境

#### [vendor/express.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/vendor/express.js)
> Express 兼容层

- **Node 环境**：直接使用真正的 `express` 框架
- **代理应用环境**：实现了一个精简的 Express-like 路由器，模拟 `app.get/post/put/delete/route` 等 API

#### [vendor/md5.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/vendor/md5.js)
> MD5 哈希实现

---

### 3.6 产品适配层（`products/`）

| 文件 | 功能 |
|------|------|
| [sub-store-0.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/products/sub-store-0.js) | QX/Surge/Loon 定时同步脚本 |
| [sub-store-1.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/products/sub-store-1.js) | QX/Surge/Loon 定时备份下载脚本 |
| [cron-sync-artifacts.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/products/cron-sync-artifacts.js) | 完整定时同步脚本（支持同步策略） |
| [resource-parser.loon.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/products/resource-parser.loon.js) | Loon 资源解析器脚本 |
| [proxy-utils.esm.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/src/products/proxy-utils.esm.js) | 代理工具 ESM 模块导出 |

---

### 3.7 配置文件（`config/`）

各代理客户端的安装配置：

| 文件 | 用途 |
|------|------|
| `Surge.sgmodule` | Surge 模块配置 |
| `Surge-Beta.sgmodule` | Surge Beta 模块 |
| `Loon.plugin` | Loon 插件 |
| `Loon-parser.plugin` | Loon 解析器插件 |
| `QX.snippet` | Quantumult X 片段 |
| `QX-Task.json` | QX 定时任务 |
| `Stash.stoverride` | Stash 覆写配置 |
| `Egern.yaml` | Egern 配置 |

---

### 3.8 构建系统

#### [bundle-esbuild.js](file:///Users/Edward.zheng/Documents/Daily/00_日常/07_helloworld/Sub-Store/backend/bundle-esbuild.js)
> 生产构建脚本

构建产物：

| 产物 | 格式 | 用途 |
|------|------|------|
| `sub-store.min.js` | IIFE | 代理应用内运行的主脚本 |
| `dist/sub-store.bundle.js` | CJS | Node.js 服务器运行（**这个是 Vercel 需要的**） |
| `dist/sub-store.no-bundle.js` | — | 未打包的中间产物 |
| `dist/sub-store-0.min.js` | IIFE | 代理应用定时同步脚本 |
| `dist/sub-store-1.min.js` | IIFE | 代理应用定时备份脚本 |
| `dist/cron-sync-artifacts.min.js` | IIFE | 定时同步脚本 |
| `dist/sub-store-parser.loon.min.js` | IIFE | Loon 解析器 |
| `dist/proxy-utils.esm.mjs` | ESM | ESM 模块导出 |

关键技术：通过 `eval('require("xxx")')` 模式在浏览器构建时绕过 esbuild 对 Node 模块的打包，后续再替换为真正的 `require`。

---

## 四、数据持久化机制

> [!CAUTION]
> 这是部署到 Vercel 时**最关键的问题**。

### Node.js 环境下的存储方式

项目在 Node.js 环境下使用 **JSON 文件** 进行数据持久化：

```
{SUB_STORE_DATA_BASE_PATH}/
├── root.json           # 全局 root 存储（以 # 开头的 key）
└── sub-store.json      # 主数据文件（所有订阅、集合、设置等）
```

- 所有数据读写都通过 `$.read(key)` / `$.write(data, key)` 完成
- 写入时调用 `$.persistCache()` 同步刷盘
- 解析失败时自动创建带时间戳的备份文件

---

## 五、环境变量完整列表

| 环境变量 | 作用 | 默认值 |
|---------|------|--------|
| `SUB_STORE_BACKEND_API_PORT` | API 监听端口 | `3000` |
| `SUB_STORE_BACKEND_API_HOST` | 监听地址 | `::` |
| `SUB_STORE_DATA_BASE_PATH` | 数据文件存储路径 | `.` |
| `SUB_STORE_CORS_ALLOWED_ORIGINS` | CORS 允许的来源 | `*` |
| `SUB_STORE_BACKEND_MERGE` | 前后端合并模式 | — |
| `SUB_STORE_BACKEND_PREFIX` | 后端路径前缀 | — |
| `SUB_STORE_FRONTEND_PATH` | 前端静态文件路径 | — |
| `SUB_STORE_FRONTEND_PORT` | 前端端口 | `3001` |
| `SUB_STORE_FRONTEND_BACKEND_PATH` | 前端访问后端的路径 | — |
| `SUB_STORE_BACKEND_SYNC_CRON` | 定时同步表达式 | — |
| `SUB_STORE_PRODUCE_CRON` | 定时产出表达式 | — |
| `SUB_STORE_BACKEND_DOWNLOAD_CRON` | 定时下载备份 | — |
| `SUB_STORE_BACKEND_UPLOAD_CRON` | 定时上传备份 | — |
| `SUB_STORE_MMDB_CRON` | 定时更新 GeoIP 数据库 | — |
| `SUB_STORE_MMDB_COUNTRY_PATH` | Country MMDB 路径 | — |
| `SUB_STORE_MMDB_COUNTRY_URL` | Country MMDB 下载 URL | — |
| `SUB_STORE_MMDB_ASN_PATH` | ASN MMDB 路径 | — |
| `SUB_STORE_MMDB_ASN_URL` | ASN MMDB 下载 URL | — |
| `SUB_STORE_DATA_URL` | 启动时数据恢复 URL | — |
| `SUB_STORE_DATA_URL_POST` | 数据恢复后执行的脚本 | — |
| `SUB_STORE_PUSH_SERVICE` | 推送通知服务 | — |
| `SUB_STORE_REQUEST_CONCURRENCY` | 请求并发数 | — |
| `SUB_STORE_MAX_HEADER_SIZE` | 最大响应头大小 | `32KB` |
| `SUB_STORE_BODY_JSON_LIMIT` | 请求体大小限制 | `1mb` |
| `SUB_STORE_X_POWERED_BY` | 自定义 X-Powered-By 头 | `Sub-Store` |

---

## 六、Vercel 部署方案

> [!IMPORTANT]
> Sub-Store 是一个**长运行的 Express 服务器**，设计用于 Docker/VPS 运行。项目中**没有任何 Vercel 相关配置**。部署到 Vercel 需要做重大调整。

### 6.1 核心挑战

| 挑战 | 详情 | 严重程度 |
|------|------|----------|
| **无状态文件系统** | Vercel Serverless Functions 是无状态的，`/tmp` 是临时的，每次请求可能在不同容器中运行。JSON 文件持久化**完全失效** | 🔴 严重 |
| **长运行 vs 无服务器** | Express 服务器是长运行的，Vercel 函数有执行时间限制（免费版 10s，Pro 60s） | 🔴 严重 |
| **定时任务** | Vercel 不支持 `cron` 库的进程内定时任务 | 🟡 中等 |
| **GeoIP 数据库** | MaxMind MMDB 文件无法持久存储在 Vercel | 🟡 中等 |
| **前端合并模式** | `SUB_STORE_BACKEND_MERGE` 模式的复杂路由代理不适用 | 🟢 可绕过 |

### 6.2 推荐方案：Vercel Serverless Functions + 外部存储

#### 步骤 1：创建 Vercel 适配入口

在项目根目录创建 `api/index.js`，将 Express 应用导出为 Serverless Function：

```javascript
// api/index.js
const app = require('./app');
module.exports = app;
```

或者使用 `@vercel/node` 适配器。

#### 步骤 2：创建 `vercel.json`

```json
{
  "version": 2,
  "builds": [
    {
      "src": "api/index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "api/index.js"
    }
  ]
}
```

#### 步骤 3：解决数据持久化

> [!WARNING]
> 这是最核心的改造。必须将 JSON 文件存储替换为外部存储。

**推荐方案：** 使用 [Vercel KV](https://vercel.com/docs/storage/vercel-kv)（基于 Redis）或者 [Upstash Redis](https://upstash.com/)

需要修改 `vendor/open-api.js` 中的 `initCache()`、`persistCache()`、`read()`、`write()` 方法：

```javascript
// 原来的文件存储
this.node.fs.writeFileSync(`${basePath}/${this.name}.json`, data);

// 需要改为外部存储（示例：Vercel KV）
await kv.set(this.name, data);
```

**替代方案：**
- 纯 GitHub Gist 存储：利用现有的 Gist 备份/恢复功能，每次请求时从 Gist 读取数据
- Vercel Blob 存储
- PlanetScale / Neon（PostgreSQL）
- MongoDB Atlas

#### 步骤 4：处理定时任务

Vercel 支持 [Cron Jobs](https://vercel.com/docs/cron-jobs)，配置方式：

```json
// vercel.json
{
  "crons": [
    {
      "path": "/api/cron/sync-artifacts",
      "schedule": "0 */2 * * *"
    }
  ]
}
```

需要确保对应的 API 端点可以被 Cron 触发。

#### 步骤 5：环境变量配置

在 Vercel 项目设置中添加必要的环境变量：

```
SUB_STORE_CORS_ALLOWED_ORIGINS=*
SUB_STORE_BODY_JSON_LIMIT=1mb
# 如果使用 Gist 作为数据存储
SUB_STORE_DATA_URL=<你的 Gist Raw URL>
```

#### 步骤 6：构建配置

修改构建命令：

```json
// package.json 或 vercel.json
{
  "buildCommand": "cd backend && pnpm i && pnpm bundle:esbuild"
}
```

### 6.3 最简方案（如果只需要订阅转换功能）

如果你只需要**订阅转换**功能（不需要数据持久化），可以采用最简方案：

1. 只暴露 `/download/` 路由作为 Serverless Function
2. 每次请求临时解析订阅，不存储任何状态
3. 这种模式类似一个纯函数：输入订阅 URL → 输出转换后的格式

### 6.4 更推荐的方案：Docker / VPS

> [!TIP]
> 鉴于项目的架构设计，**Docker 或 VPS 部署**是最自然、最简单的方式。

```bash
# Docker 一键部署
docker run -d \
  --name sub-store \
  -p 3000:3000 \
  -v /path/to/data:/data \
  -e SUB_STORE_DATA_BASE_PATH=/data \
  -e SUB_STORE_BACKEND_API_PORT=3000 \
  node:20 \
  node sub-store.bundle.js
```

---

## 七、后续需要关注的事项

### 7.1 安全性

> [!CAUTION]
> 以下安全问题需要重点关注：

1. **`eval()` 大量使用**：项目中大量使用 `eval('require("xxx")')` 和 `eval('process.env.XXX')`。这是为了在 esbuild 浏览器模式下绕过打包，但在 Vercel 环境中可能会产生安全审计警告
2. **CORS 默认全开**：Node 环境下 `SUB_STORE_CORS_ALLOWED_ORIGINS` 默认为 `*`，生产环境应限制
3. **无认证机制**：API 没有内置的认证/鉴权（依赖前端和运行环境的隔离），公网部署需要额外加固
4. **Token 安全**：分享 Token 直接在 URL 中传递，需要 HTTPS

### 7.2 性能

1. **巨型解析器文件**：`parsers/index.js` 高达 113KB，可能影响冷启动性能
2. **同步操作**：数据读写使用 `fs.writeFileSync` 同步文件 IO，高并发下可能成为瓶颈
3. **缓存策略**：资源缓存 TTL 为 1 小时，脚本缓存 48 小时，可根据需要调整

### 7.3 代码质量

1. 项目使用 Babel + ESM 语法，通过 esbuild 构建
2. 有 ESLint 和 Prettier 配置
3. 有 Mocha + Chai 测试框架（但测试覆盖率待确认）

### 7.4 依赖维护

关注以下关键依赖的更新：
- `express` v4 → v5 迁移
- `undici` HTTP 客户端
- `@maxmind/geoip2-node` GeoIP 库
- `esbuild` 构建工具

### 7.5 功能演进

1. **sing-box 格式支持**：生产器已经很完善（58KB），是新兴的目标平台
2. **AGE 加密**：新增的加密功能，用于安全分享
3. **同步策略**：支持 Gist 和 GitHub Repository 双重同步

---

## 八、总结

Sub-Store 是一个功能强大但架构复杂的项目，其核心价值在于**多平台兼容的代理订阅管理**。项目通过 `OpenAPI` 抽象层实现了一套代码多平台运行的能力，但这也增加了代码理解和维护的复杂度。

**部署到 Vercel 的核心难点**在于数据持久化——项目依赖本地 JSON 文件存储，而 Vercel 的无服务器架构不支持持久化文件系统。如果坚持 Vercel 部署，需要将存储层替换为 Vercel KV / Upstash Redis 等外部存储服务，并处理定时任务的适配。

如果对可用性和数据安全性有较高要求，建议优先考虑 **Docker/VPS 部署方案**。
