# MochiAPI 生图 MCP

这是面向 [MochiAPI](https://mochiapi.com) 的 TypeScript MCP server，包装 `gpt-image-2` / `gpt-image-2-pro` 图像模型，提供给 Claude Code、Codex、Cursor 等 MCP 客户端调用。

当前特供版实现：

| Tool | 状态 | 说明 |
|------|------|------|
| `image_generate` | ✅ | 文生图，支持 1K / 2K / 4K size 路由、自动 pro 模型选择、落盘、实际像素检测 |
| `server_info` | ✅ | 返回 baseurl、模型、size 规则、4K 能力、重试和锁策略 |

`image_edit` / `image_batch_edit` / `image_multi_reference` 暂未在 TS 特供版开放。

---

## 安装

```bash
npm install
node install-ts.mjs
```

非交互安装：

```bash
MOCHI_API_KEY=sk-... MOCHI_SAVE_DIR=~/Pictures/mochi-out node install-ts.mjs --yes
```

脚本会写入 `~/.claude.json` 和 `~/.codex/config.toml`。默认 MCP 名为 `mochi-image`。

---

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MOCHI_API_KEY` | 空 | MochiAPI token，建议使用 `vip2_img` 分组 |
| `MOCHI_BASEURL` | `https://api.mochiapi.com` | OpenAI compatible base，代码会请求 `${MOCHI_BASEURL}/v1/images/generations` |
| `MOCHI_MODEL` | `gpt-image-2` | 默认模型；2K/4K 自动切到 `gpt-image-2-pro` |
| `MOCHI_SAVE_DIR_ROOT` | `~/Pictures/mochi-out` | 输出安全根目录 |
| `MOCHI_SAVE_DIR` | = `MOCHI_SAVE_DIR_ROOT` | 默认输出目录 |
| `MOCHI_DEBUG` | `0` | `=1` 时把 HTTP 异常打到 stderr |
| `MOCHI_SKIP_FILE_LOCK` | `0` | `=1` 时跳过跨进程 2K/4K 文件锁，仅调试用 |

兼容旧版 `MICU_*` 环境变量；当同名 `MOCHI_*` 存在时优先使用 `MOCHI_*`。

---

## 4K 生图

`image_generate` 支持真 4K 文生图：

| 档位 | 推荐 size | 模型 |
|------|-----------|------|
| 1K | `1024x1024`, `1280x720`, `1024x1536` | `gpt-image-2` |
| 2K | `2048x2048`, `2048x1152`, `1152x2048` | 自动 `gpt-image-2-pro` |
| 4K | `3840x2160`, `2160x3840` | 自动 `gpt-image-2-pro` |

规则：

- W/H 都必须是 8 的倍数。
- 2K/4K 强制 `n=1`，并通过进程内锁 + 跨进程文件锁串行，避免多个 MCP 进程同时打满 pro 队列。
- `quality` 可传 `low` / `medium` / `high` / `auto`；仅 pro 模型生效。4K 建议先用 `low` 或默认值。
- 返回的 `saved[].actual_size` 会从图片头读取真实像素，可直接验证是否为 4K。

---

## 手动配置示例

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

`src/tools/image_generate.ts` 是主实现；size 路由在 `src/routing.ts`，HTTP / SSE fallback / 2K-4K 锁在 `src/http.ts` 和 `src/lock.ts`。
