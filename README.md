# MochiAPI 生图 MCP

面向 [MochiAPI](https://mochiapi.com) 的生图 MCP server。它把 MochiAPI 的 `gpt-image-2` / `gpt-image-2-pro` 图像模型包装成 MCP tools，让 Claude Code、Codex、Cursor 等客户端可以直接文生图并保存到本地。

当前特供版聚焦文生图：

| Tool | 说明 |
|------|------|
| `image_generate` | 文生图，支持 1K / 2K / 4K，自动选择 `gpt-image-2-pro`，返回真实像素尺寸 |
| `server_info` | 查看 baseurl、模型、size 规则、4K 能力、重试和锁策略 |

---

## 快速安装

需要 Node.js 20+。

```bash
npm install
node install-ts.mjs
```

非交互安装：

```bash
MOCHI_API_KEY=sk-... MOCHI_SAVE_DIR=~/Pictures/mochi-out node install-ts.mjs --yes
```

安装脚本会写入：

- `~/.claude.json`
- `~/.codex/config.toml`

默认 MCP server 名：`mochi-image`。

---

## MochiAPI Token

在 [MochiAPI 控制台](https://mochiapi.com/dashboard/tokens) 创建 token。生图建议选择 `vip2_img` 分组。

OpenAI compatible base URL 默认为：

```text
https://api.mochiapi.com
```

代码会请求：

```text
https://api.mochiapi.com/v1/images/generations
```

---

## 4K 生图

`image_generate` 支持 4K 文生图。常用 size：

| 档位 | 推荐 size | 模型 |
|------|-----------|------|
| 1K | `1024x1024`, `1280x720`, `1024x1536` | `gpt-image-2` |
| 2K | `2048x2048`, `2048x1152`, `1152x2048` | 自动切 `gpt-image-2-pro` |
| 4K | `3840x2160`, `2160x3840` | 自动切 `gpt-image-2-pro` |

规则：

- W/H 都必须是 8 的倍数。
- 2K/4K 强制 `n=1`。
- 2K/4K 会通过进程内锁和跨进程文件锁串行，避免多个 MCP 进程同时占满 pro 队列。
- 返回的 `saved[].actual_size` 从图片头读取，可用于确认是否真 4K。

示例：

```json
{
  "prompt": "4K cinematic landscape, sunrise over futuristic city, ultra detailed",
  "size": "3840x2160",
  "quality": "low"
}
```

---

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MOCHI_API_KEY` | 空 | MochiAPI token |
| `MOCHI_BASEURL` | `https://api.mochiapi.com` | MochiAPI base URL |
| `MOCHI_MODEL` | `gpt-image-2` | 默认模型 |
| `MOCHI_SAVE_DIR_ROOT` | `~/Pictures/mochi-out` | 输出安全根目录 |
| `MOCHI_SAVE_DIR` | = `MOCHI_SAVE_DIR_ROOT` | 默认输出目录 |
| `MOCHI_DEBUG` | `0` | `=1` 打印 HTTP 异常 |
| `MOCHI_SKIP_FILE_LOCK` | `0` | `=1` 跳过跨进程 2K/4K 文件锁，仅调试用 |

兼容旧版 `MICU_*` 变量；同名 `MOCHI_*` 存在时优先使用 `MOCHI_*`。

---

## 手动配置

Claude Code:

```json
{
  "mcpServers": {
    "mochi-image": {
      "command": "node",
      "args": [
        "/absolute/path/to/mochi-image-mcp/node_modules/tsx/dist/cli.mjs",
        "/absolute/path/to/mochi-image-mcp/src/index.ts"
      ],
      "env": {
        "MOCHI_API_KEY": "sk-...",
        "MOCHI_SAVE_DIR": "/Users/you/Pictures/mochi-out",
        "MOCHI_SAVE_DIR_ROOT": "/Users/you/Pictures/mochi-out"
      }
    }
  }
}
```

Codex:

```toml
[mcp_servers.mochi-image]
command = "node"
args = ["/absolute/path/to/mochi-image-mcp/node_modules/tsx/dist/cli.mjs", "/absolute/path/to/mochi-image-mcp/src/index.ts"]
env = { MOCHI_API_KEY = "sk-...", MOCHI_SAVE_DIR = "/Users/you/Pictures/mochi-out", MOCHI_SAVE_DIR_ROOT = "/Users/you/Pictures/mochi-out" }
```

---

## 开发

```bash
npm run typecheck
npm run start
```

主要文件：

- `src/tools/image_generate.ts`
- `src/tools/server_info.ts`
- `src/routing.ts`
- `src/http.ts`
- `src/lock.ts`

MochiAPI 特供版使用 TypeScript 入口。
