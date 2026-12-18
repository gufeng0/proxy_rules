# Shadowrocket

收集 Shadowrocket 配置与去广告规则。沿用原来的 `module/blockAds.srmodule` 合集形式，去广告规则在同一个模块内按应用分组，不单独拆分应用模块。

## 多服务分流配置

备份现有配置后，在 Shadowrocket 的「配置」页导入并选中 [routing.conf](https://raw.githubusercontent.com/gufeng0/proxy_rules/main/Shadowrocket/config/routing.conf)，将「全局路由」设为「配置」。节点需自行添加。

`富途牛牛` 和 `Bitget` 两个策略组均默认选中 `DIRECT`。可以分别切换到 `PROXY` 跟随当前节点，或选择有可用节点的地区组。

- `富途牛牛` 覆盖富途牛牛和富途证券香港的常用域名，包括 `futunn.com`、`futuhk.com` 和 `futustatic.com`。规则选自 [v2fly/domain-list-community 的富途域名列表](https://github.com/v2fly/domain-list-community/blob/master/data/futu)，未纳入 moomoo 专属域名。
- `Bitget` 由交易所与 Bitget Wallet 共用。钱包规则覆盖 `web3.bitget.com` 以及 `bgwapi.io`、`bkcode.vip`、`bitkeep.com` 和它们的子域名。第三方 DApp 和区块链 RPC 仍按各自域名分流。

切换后重新打开应用，在连接记录中搜索 `futunn.com`、`api.bitget.com`、`ws.bitget.com` 或 `bopenapi.bgwapi.io`，检查实际命中的策略。已静态检查分组与域名规则，实际连接需在设备上确认。直连域名解析失败时，原配置允许回退到代理。

配置基于用户提供的《懒人配置.conf》整理，原作者未注明。公开版省略本机节点规则和内网主机映射。分流依赖 `iab0x00/ProxyRules` 和 `blackmatrix7/ios_rule_script` 的远程规则集。配置保留了 Google 搜索跳转重写，HTTPS 解密范围为 `*.google.cn`。Bitget 分流无需 HTTPS 解密。

## 去广告合集

文件：[blockAds.srmodule](./module/blockAds.srmodule)。当前包含彩云天气规则，后续其他应用的去广告规则也添加到这个合集。

## 已收集条目

| 应用 / 用途 | 文件 | 说明 |
| --- | --- | --- |
| 多服务分流 | [routing.conf](./config/routing.conf) | 完整配置，含富途牛牛、Bitget、TikTok、YouTube 等策略组 |
| 彩云天气安全去广告 | [blockAds.srmodule](./module/blockAds.srmodule) 的彩云天气分组 | 仅拦截明确的广告域名 `ad.cyapi.cn` |

## 去广告模块使用方法

将 `blockAds.srmodule` 导入 Shadowrocket 并启用，启动连接后重新打开对应应用。

远程模块地址：

```text
https://raw.githubusercontent.com/gufeng0/proxy_rules/main/Shadowrocket/module/blockAds.srmodule
```

本地修改需提交并推送后，远程更新才会加载新内容；也可直接导入本地模块文件。不要使用旧项目的模块地址。

当前模块仅包含域名拦截，无需开启 HTTPS 解密或安装证书。

### 当前彩云规则的功能范围

- 只有一条精确域名拦截规则，不拦截整个 `cyapi.cn` 后缀。
- 不拦截 `api.caiyunapp.com` 或 `wrapper.cyapi.cn` 的活动接口，避免影响天气助手、彩云 AI 等入口。
- 不修改天气数据、账户信息、会员状态或认证凭据。
- 彩云分组只有域名拦截，不使用响应重写、脚本或外部响应文件，无需 HTTPS 解密。

本模块不保证去除所有彩云广告。已有其他模块时，请检查是否仍启用了彩云活动接口拦截或账户重写。

### 验证与排查

1. 在请求记录中确认 `ad.cyapi.cn` 被拒绝。
2. 确认天气查询、定位、账户和常用入口仍可正常使用。
3. 如出现异常，禁用本模块后重新打开应用进行对照，检查是否有其他规则同时生效。

应用版本和接口可能变化，实际效果需在设备上验证。

彩云规则来自 [fmz200/wool_scripts](https://github.com/fmz200/wool_scripts) 的 `Shadowrocket/module/blockAds.srmodule`，原作者奶思，只保留广告域名拦截，不包含原独立彩云模块的活动接口规则。

## 目录约定

- `config/`：完整配置，导入前备份原有设置。
- `module/blockAds.srmodule`：统一去广告合集，按应用分组追加规则，不拆分单应用模块。
- `rule/`：独立规则集。

新增条目需注明作者、来源、适用范围、依赖及验证情况，并更新[项目总索引](../README.md)。
