# GX workstool MCP

三菱 GX Works2 / GX Works3 MCP 交付包。包版本 **v2.0**，实际服务版本 **1.9.9**；71 个 MCP 工具。

## 安装

1. 从本仓库 Releases 下载 `gx-workstool-v2.0.zip` 并核对 `SHA256SUMS.txt`。
2. 完整解压到不含中文和空格的目录，保留 `.runtime` 和 `_internal`。
3. Codex CLI 注册示例：

```powershell
codex mcp add gx-workstool -- 'D:\Tools\gx-workstool-v2.0\gx-workstool.exe'
```

其他客户端的 stdio 配置：

```json
{"mcpServers":{"GX workstool":{"command":"D:\\Tools\\gx-workstool-v2.0\\gx-workstool.exe","args":[]}}}
```

4. 重新加载客户端后调用 `gx_mcp_guide`，确认 `serverVersion` 为 `1.9.9`。
5. 调用 `runtime_status` 检查本机依赖；工程操作按需要安装 GX Works2 或 GX Works3。

## 本次部署验证

- 压缩包 CRC 完整性检查通过。
- stdio initialize 握手成功，服务版本 1.9.9。
- tools/list 返回 71 个工具。
- gx_mcp_guide、runtime_status 调用成功。
- 本机检测到 GX Works2、GX Works3、内置 32 位 Python 和依赖包。
- 未执行实际 PLC 下载、设备写入、工程修改或仿真验证。

## 交付范围

Releases 保留原始交付压缩包，未重新编译二进制。具体功能与限制以包内文档和运行结果为准。本仓库不包含用户工程、客户端配置备份或本机运行日志，也未额外授予原交付物及第三方组件的许可。
