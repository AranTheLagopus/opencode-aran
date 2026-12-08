## 两个端口分别是什么

| 端口 | 谁起的 | 干什么 |
|------|--------|--------|
| **4097** | `bun dev serve --port 4097` | **后端 +（可选）网页**。API 在这里；若已 `build` 过前端，打开这个地址也能用完整 Web。 |
| **3000** | `bun run dev:web`（Vite） | **仅前端热更新开发服务器**。自己不带 API，浏览器里还要再「连接」到 4097。 |

- 线上 / 运维那套只有 **一个端口**（4096），等价于这里的 4097 一体模式。
- **3000 不是部署需要的**，只是改 UI 时图省事用的热更新。

## 本地怎么测（你就记这一种）

配置用运维目录（不要 `~/.config/opencode`），并带上 mihomo-cmit 代理：

```bash
/mnt/data/06-应用与工具/mihomo/start-cmit.sh   # 若未起

cd /mnt/data/03-开发项目/forks/opencode-aran

bun run --cwd packages/app build    # 改过前端再跑

OPENCODE_CONFIG_DIR=/mnt/data/04-运维部署/opencode-cli/config \
HTTP_PROXY=http://127.0.0.1:17890 \
HTTPS_PROXY=http://127.0.0.1:17890 \
  bun dev serve --port 4097
```

浏览器打开：`http://127.0.0.1:4097`  
用终端打印的 password 连接。完事。

改了前端 → 再 `build` → Ctrl+C 重启 serve。

## （可选）热更新：才同时要 3000 + 4097

```bash
# 终端1
bun dev serve --port 4097

# 终端2
bun run dev:web          # → http://localhost:3000
```

这时：
- 浏览器打开的是 **3000**（前端页面）
- 连接服务器填 **http://127.0.0.1:4097**（API）

一般开发用上面「只开 4097」就行。

## 打带 Web 的 CLI 二进制（部署用）

```bash
bun run --cwd packages/cli build --single
# 产物大致在 packages/cli/dist/opencode-linux-x64/bin/opencode
# 拷到 /mnt/data/04-运维部署/opencode-cli/bin/opencode 后：
# sudo systemctl restart opencode
```

## 沙箱域名代理（mihomo-cmit）

`*.4a.cmit.cloud` 必须经 `127.0.0.1:1808`，但 1808 **不能**当全局代理（外网会挂）。

独立实例：只把该类域名转 1808，其它直连。

```bash
/mnt/data/06-应用与工具/mihomo/start-cmit.sh   # 127.0.0.1:17890
/mnt/data/06-应用与工具/mihomo/stop-cmit.sh
```

4097 启动见上文：`OPENCODE_CONFIG_DIR` + `HTTP_PROXY=17890`。

实测：`*.4a.cmit.cloud` → CMIT→1808；百度 / example / totokens → DIRECT。

Provider：`qwen3-coder`（`opencode.jsonc` 里，apiKey 目前为占位 `aaa`，按需改）。
