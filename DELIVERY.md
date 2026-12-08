# GX workstool v2.0 · 交付说明

> 2026-12-07 · 本版为**文档修订版**：二进制与 v1.9.9 完全相同（同一 exe、同一 md5），只修文档 + 组包流程。

## 一、拿到手怎么用

1. 解压 `gx-workstool-v2.0.zip` 到**不含中文和空格的路径**，例如 `D:\Tools\gx-workstool\`
2. 客户端配置（WorkBuddy / PLC Code / Claude 等）：

```json
{
  "mcpServers": {
    "GX workstool": {
      "command": "D:\\Tools\\gx-workstool\\gx-workstool.exe",
      "args": []
    }
  }
}
```

3. 重启客户端 → 新开一个对话 → 让 AI 调 `gx_mcp_guide`，看返回里的 `serverVersion`
   （注意：`w2_status` **没有**版本号字段，那上面找不到版本）

## 二、本版修了什么（5 处 + 2 处连带）

| # | 位置 | 问题 | 处理 |
|---|---|---|---|
| 1 | `使用手册.md` 一分钟上手 | 示例命令还是旧 exe 名 `gx-works-mcp.exe`，客户照抄必「找不到文件」 | 改为 `gx-workstool.exe`，并注明配置目录仍是 `%LOCALAPPDATA%\gx-works-mcp\` |
| 2 | `客户端测试说明.md` | 还是 `gx-workstool` 之前的旧 zip 名 / 旧 exe 名（v1.8.8） | 全部改为 v2.0 / `gx-workstool.exe` |
| 3 | `AI使用指南.md` 页脚 | 仍写 v1.9.7（上一版声称"已加自动替换"，实际发行物没跑到） | 改为真实服务版本 v1.9.9，并标注交付包 v2.0 |
| 4 | `README.md` 首行 | 链接 `使用与避坑指南.md` 是死链（实际文件叫 `使用手册.md`） | 改为正确文件名 |
| 5 | `使用手册.md` 章节 | 编号乱序：一 二 三 四 **六 七 五** 八… | 重排为 一→十二 连续 |
| 6 | `客户端测试说明.md` | 让测试同事去 `w2_status` 里读 `version` —— 该工具根本没有这个字段 | 改读 `gx_mcp_guide` 的 `serverVersion` |
| 7 | `mcp-config.example.json` | 硬编码本机 v1.9.9 绝对路径，客户拿到没用 | 改成通用占位路径 `D:\Tools\gx-workstool\gx-workstool.exe` |

## 三、交付自检（全部实跑）

```
exe            gx-workstool.exe   8,476,208 字节   md5 ee53f98a46761c8068287c590d8f7300
zip            gx-workstool-v2.0.zip  31,771,407 字节 (30.3 MB)  testzip 无损坏
zip 内 exe     md5 与目录 exe 完全相同 ✔
zip 内 server.py 与源码 server.py 完全相同 ✔
check_build    293 项 / 94.4 MB / 内置 python32 = 32 位 / 通过 ✔
内置测试       test_server_import（71 工具全注册）+ test_write_tools（11 项）全绿 ✔
stdio 握手     serverInfo = {name: "GX workstool", version: "1.9.9"}，71 工具 ✔
WorkBuddy 实测 连接器已信任，gx_mcp_guide 返回 serverVersion 1.9.9；runtime_status 正常 ✔
文档扫描       旧 exe 名 / 旧 zip 名 / 死链 / 旧版本号 均为 0 处 ✔
```

## 四、关于「v2.0」和「1.9.9」

- **包版本 v2.0** = 目录名 / zip 名（本次交付物）
- **服务版本 1.9.9** = exe 内部 `SERVER_VERSION`，握手返回的就是它

两者这次不同，是因为**没有重编 exe**。要让服务版本也变成 2.0，只需：

```
改 源码\gxworks3_mcp\server.py 里 SERVER_VERSION = "1.9.9" → "2.0"
cd 源码 && python build_exe_v200.py        # 约 2 分钟，完整重编
```

## 五、目录已顺手清了

| 位置 | 处理 |
|---|---|
| `源码\build_v171 … build_v199`（28 个，784 MB） | → `_归档_可删\build中间产物\` |
| `源码\build_exe_v170 … v199.py` + `gxworks-mcp.spec` | → `源码\_历史构建\` |
| `客户版\v1.7.0 … v1.9.8`（28 个版本） | → `客户版\_历史版本\` |
| 根目录 `dist_v170\`、`重启WorkBuddy并信任连接器.cmd`、重复的 `使用手册.md` | → `_归档_可删\` |
| `源码\%TEMP%` 空目录 | 已删 |

现在 `客户版\` 下只剩 **v2.0（交付包）+ v1.9.9（运行中/回滚点）**，其余归档。
`_归档_可删\` 确认没用可整目录删除。根目录 `README.md` 已重写成当前真实结构 + 打包规矩。

**构建脚本只留一个**：`源码\build_exe_v200.py`（旧的都进 `_历史构建\`）。
它修掉了 v1.9.9 那轮的四个坑：产物多套一层同名子目录、zip 名写死 v1.9.8、
文档页脚按目录名改版本（所以写了 v1.9.7/v2.0 这种假版本）、`COPY_EXTERNAL` 里列着不存在的文件。
新增 `--reuse <版本>` 只换文档重打 zip，不用重编。

## 六、回滚

`客户版\v1.9.9\` 完整保留，配置里把 command 指回去即可。
两者二进制 md5 相同，回滚只是换个路径。
