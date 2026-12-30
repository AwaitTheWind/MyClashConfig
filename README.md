# MyClashConfig

自用的 Clash 覆写配置：替换订阅里的代理组、规则集和规则，节点、DNS 等其他设置仍然来自机场订阅。

需要 **Mihomo（Clash Meta）内核**，原版 Clash 内核不支持其中的 `include-all`、`filter` 等写法。

## 文件说明

| 文件 | 说明 |
|------|------|
| `MyConfig.js` | JavaScript 覆写脚本（推荐） |
| `MyConfig.yaml` | 同样内容的 YAML 版，适合不支持脚本的场景 |
| `MyConfig-OpenClash.conf` | 同样内容的 OpenClash 覆写模块，用于路由器 |

三个文件的代理组、规则集和规则一致，改动时要一起同步。

JS 脚本的 Raw 地址，用于链接导入：

```text
https://raw.githubusercontent.com/AwaitTheWind/MyClashConfig/main/MyConfig.js
```

## 使用方法

同一个客户端里只启用一种覆写方式，不要 JS 和 YAML 同时开。

### FlClash

1. 「工具 → 进阶配置 → 脚本」，点「通过URL导入」，填入上面的 Raw 地址。
2. 「配置」页进入订阅详情，在「扩展脚本」里选中这个脚本。
3. 更新：脚本列表里点「更新」，或在「资源」页打开自动更新，按「自动更新间隔」定时拉取。

### Clash（Apple 原生客户端）

- **iPhone / iPad / Mac**：配置详情的「配置覆写 → 覆写脚本」里添加，选择从链接导入。更新需要在脚本那一行手动点「更新」。
- **Apple TV**：在当前 Profile 的「脚本（Script）」里填 Raw 地址，每次拉取配置时自动更新。
- 不要把脚本地址当成订阅导入，会被拒绝。

### Clash Verge Rev

1. 「订阅」页顶部「全局扩展脚本」右键编辑，把 `MyConfig.js` 的内容整段粘贴进去，替换默认模板。
2. 保存后刷新订阅。更新时需要重新粘贴。

注意：

- 单个订阅自己的扩展覆写、扩展脚本要留空，它们在全局脚本之后执行，会改掉结果。
- 订阅里「编辑规则」「编辑代理组」的修改会被脚本整段替换；「编辑节点」不受影响。
- 不建议用「全局扩展覆写（Merge）」加载 YAML 版：Merge 会把订阅自带的规则集合并保留下来，而不是整段替换。

### OpenClash

需要 OpenClash **0.47.086** 及以上版本、Meta 内核。

1. 「运行状态」页顶部点「覆写模块」，再点「添加新模块」，选「订阅链接」。
2. 模块名称填 `MyConfig`，配置文件选「添加到所有配置文件」或你的订阅，类型选 `http`，订阅地址填：

```text
https://raw.githubusercontent.com/AwaitTheWind/MyClashConfig/main/MyConfig-OpenClash.conf
```

3. 新模块默认是关闭的，打开它的开关，然后重启 OpenClash。
4. 更新：点模块的「刷新」，或设置「更新时间」定时拉取。两种方式都要重启 OpenClash 才生效。

路由器连不上 GitHub 时，可以选「本地模块」，直接上传这个文件。

注意：

- 「覆写设置 → 规则设置」里的自定义规则会被模块整段替换，要加规则请直接改模块文件。
- 「插件设置 → 流量控制 → 实验性：绕过指定区域 IP」设为「绕过中国大陆」时，国内 IP 的流量不经过内核。券商域名已在模块的 `CHINA_IP_ROUTE_PASS` 里排除；在 tiger-rules / fafa-rules 新增其他主域名时，这里也要补上。「本地 DNS 劫持」选「使用防火墙转发」时这项排除不生效，请用「使用 Dnsmasq 转发」。
- 同样因为「绕过中国大陆」，「📺 哔哩哔哩」「🌏 国内媒体」切到港澳台等节点可能不生效，需要切换时请关闭该选项。
- 订阅自带的规则集会保留但不会被使用，不影响分流。

## 代理组说明

| 代理组 | 用途 | 默认 |
|------|------|------|
| 🚀 节点选择 | 总出口，未命中任何规则的流量 | 香港节点 |
| 🤖 AI服务 | ChatGPT、Claude、Gemini 等海外 AI（不含香港节点） | 美国节点 |
| 💹 老虎熊猫 | 老虎证券 + 熊猫证券（自建规则） | 直连 |
| 📹 油管视频 | YouTube | 香港节点 |
| 🎬 奈飞视频 | Netflix | 香港节点 |
| 📺 哔哩哔哩 | B 站；看港澳台番剧时手动切到香港 / 台湾 | 直连 |
| 🌏 国内媒体 | 国内视频、音乐平台 | 直连 |
| 🌍 国外媒体 | 其他海外流媒体 | 香港节点 |
| 📲 电报消息 | Telegram | 香港节点 |
| 🇬 谷歌服务 | Google | 香港节点 |
| 🍎 苹果服务 | Apple | 直连 |
| Ⓜ️ 微软服务 | Microsoft、OneDrive | 直连 |
| 🎮 游戏平台 | 游戏平台 | 直连 |
| 🎯 全球直连 | 国内网站 | 直连 |
| 🛑 广告拦截 | 广告和应用内广告 | 拦截 |
| 地区组 | 香港、美国、台湾、狮城、日本、韩国、其他，按节点名称自动归类（`AUS`、`RUSSIA`、「平台」这类名字不会被误分到美国、台湾） | — |
| 🌐 手动切换 | 订阅里的全部节点 | — |

「剩余流量」「套餐到期」这类机场信息节点不会出现在地区组和手动切换里。

除「🤖 AI服务」外，每个分流代理组都带有 `DIRECT` 选项；AI 不提供直连，避免误选后用国内 IP 访问导致账号风险。

局域网和本机地址（`192.168.x.x`、`10.x.x.x`、`.local` 等）在规则最前面直接走直连，不经过任何代理组。

用 ChatGPT、Claude、Gemini 时，建议把「🇬 谷歌服务」切到和「🤖 AI服务」同一地区。Google 登录、人机验证和 Gemini 的部分页面资源走的是谷歌服务组，地区不一致容易出现「地区不支持」或反复验证。

## 规则来源

| 来源 | 用于 |
|------|------|
| [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | YouTube、Netflix、Bilibili、国内外媒体、Telegram、Google、Apple、Microsoft、OneDrive、游戏 |
| [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules) | 海外 AI（`global.yaml`，不含国内 AI） |
| [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | 国内域名直连（`cn.mrs`，二进制格式，加载快、省内存） |
| [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | 广告拦截 |
| [AwaitTheWind/tiger-rules](https://github.com/AwaitTheWind/tiger-rules) | 老虎证券（自建） |
| [AwaitTheWind/fafa-rules](https://github.com/AwaitTheWind/fafa-rules) | 熊猫证券（自建） |

含 IP 规则的 blackmatrix7 规则集都使用 `_No_Resolve` 版本，避免匹配时提前做 DNS 解析。规则集每 24 小时自动更新，下载经过「🚀 节点选择」。
