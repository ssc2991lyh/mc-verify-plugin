# MCVerify

> Bukkit / Spigot / Paper / Purpur 服务端的**独立 QQ 群绑定验证门禁**插件。

## 项目简介

MCVerify 是一个 **「进服验证码 + QQ 群放行」门禁** 的 Bukkit 插件。

工作流程：

1. 未验证玩家进服 → 服务端生成一段验证码并踢出，提示里带上验证码。
2. 玩家去指定 QQ 群发送 `验证 XXXX`。
3. 验证通过后，下次进服直接放行。

它有两种接码通道（见下方「验证通道」），**不依赖任何外部 HTTP 验证服务**。

> 如果你要的是「多账户正版登录兼容（LittleSkin / 自建皮肤站 + 正版同服）」，
> 那是**另一个独立项目** [`mc-multilogin`](https://github.com/ssc2991lyh/mc-multilogin)。
> 两条项目线互不绑定、各装各的，**不存在「联合版」**，也不要把两者塞进同一个包名。

## 项目线

| 仓库 | 内容 | 包名 |
| --- | --- | --- |
| [`mc-multilogin`](https://github.com/ssc2991lyh/mc-multilogin) | 多账户正版登录兼容（不含任何门禁） | `net.wifil.mcmultilogin` |
| `mc-verify-plugin`（本仓库） | **仅**进服验证码门禁，独立 JAR | `net.wifil.mcverify` |

两者可以同时装（登录兼容 + 门禁是两件事，事件互不重叠）；但**代码不共享、不打包到一起**。

## 兼容矩阵（实测）

| 项目 | 结果 |
| --- | --- |
| Purpur 26.4 实机加载 | ✅ 插件启用，门禁加载，OneBot 入站监听 8766 正常 |
| 编译矩阵 26.1.2 / 26.2 / 26.3 / 26.4 | ✅ 四版 paper-api 均编译通过（11 class） |
| Arclight / Leaves | 26.x 无可用构建（Arclight 最新 26.1.2，Leaves 最新 1.21.11） |

复合编译矩阵由 `tools/build-matrix.py` 提供，CI 里的 `compat-matrix` job 会自动跑。


## 验证通道

`verifyconfig.json` 里的 `verifychannel` 决定群消息怎么进来。**两种通道同构**：
本插件都是**服务器方**——自带 HTTP 入站监听（`verify_webhook_port`，默认 8766），
客户端（OneBot 或 AstrBot 插件）把群消息 webhook 直推过来，本插件按码标记后回调：

- `astrbot`（默认）：[`astrbot_plugin_mc_verify`](https://github.com/ssc2991lyh/astrbot_plugin_mc_verify)
  （AstrBot 插件，由你另行安装）收到群内 `验证 XXXX` 后，**直连 POST** 到本插件的 HTTP 入站
  （与 OneBot 同构），本插件按码标记后返回回调 `{"ok":true/false}`，由 AstrBot 插件回群。
  - 需要 `verify_webhook_port`（与 AstrBot 插件配置的 `mc_verify_port` 一致）。
  - `astrbottoken` 为历史字段（旧版经 AstrBotAdapter 转发时代保留），直连模式下不再使用。
- `onebot`：本插件自带 HTTP 入站监听，OneBot 把群消息 webhook 直接推过来，
  标记后直接经 OneBot 回群。原理同 astrbot 模式相同。
  - 需要 `onebot_http_url` / `onebot_token` / `verify_webhook_port`。
- `both`：两种都收。

由于 MC 服务器与 AstrBot 常不在同一台机器，因此验证状态存储在 MC 服务器插件目录下的 `verify.json`
**只存在于 MC 服本地**（插件数据目录），不跨机共享——这正好是 `AstrBot/Onebot` 通道的设计意图。

## 配置

首次运行自动生成 `plugins/MCVerify/verifyconfig.json`，字段如下（文件内也带 `_comment` 说明）：

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | mcverify 总开关。 |
| `kick_unverified` | bool | `true` | 未通过验证的玩家进服时踢出。 |
| `show_code_in_kick` | bool | `true` | 踢出提示里包含验证码，方便玩家拿去群内绑定。 |
| `welcome_back` | bool | `true` | 已验证玩家进服时发送「欢迎回来」。 |
| `join_broadcast` | bool | `true` | 群内播报进服。 |
| `quit_broadcast` | bool | `true` | 群内播报出服。 |
| `group_verify_listen` | bool | `true` | 群内接收「验证 XXXX」绑定码。 |
| `in_game_join_msg` | bool | `true` | 进服游戏内提示。 |
| `in_game_quit_msg` | bool | `false` | 出服游戏内提示。 |
| `code_ttl_seconds` | int | `600` | 验证码有效期（秒），过期需重进服获取新码。 |
| `broadcast_group_id` | string | `""` | 群播报 / 接码所用的 QQ 群号，留空则广播到所有群。 |
| `verifychannel` | string | `"astrbot"` | 验证通道：`onebot` / `astrbot` / `both`。 |
| `astrbottoken` | string | `""` | 历史字段（旧版经 AstrBotAdapter 转发时代保留），直连模式下不再使用。 |
| `onebot_http_url` | string | `http://127.0.0.1:3000` | OneBot HTTP 地址（`onebot`/`both` 通道用）。 |
| `onebot_token` | string | `""` | OneBot token（`onebot`/`both` 通道用）。 |
| `verify_webhook_port` | int | `8766` | 本插件 HTTP 入站端口：OneBot / AstrBot 插件把群消息推到此（两通道共用）。 |

> 文件里所有 `_comment` 开头的键都是说明，加载器会忽略，不影响逻辑。

## 指令

`/mcverify <verify|status|reload>`（权限 `mcverify.admin`，默认 OP）

- `verify <code>`：手动按验证码标记某玩家已验证（调试 / 管理员手动操作；正常流程走 HTTP 直连 webhook 自动处理）。
- `status`：查看门禁状态、验证通道与已配置项。
- `reload`：热重载 `verifyconfig.json`（不影响已在线的验证逻辑）。

## 构建

```bash
# 需要 JDK 25（paper-api 26.1.2 依赖要求；产物目标字节码 Java 8，适配 1.8 ~ 最新 Purpur）
./gradlew build
# 产物：build/libs/mc-verify-bukkit-<version>.jar
```

将 JAR 放入服务端 `plugins/` 重启即可。首次运行自动生成 `verifyconfig.json`
（与 `verify.json` 验证状态文件）于 `plugins/MCVerify/`。

## 开源协议

本项目以 **GNU Affero General Public License v3.0 (AGPL-3.0)** 发布，详见
[LICENSE](./LICENSE)。
