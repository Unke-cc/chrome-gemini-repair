# Chrome Gemini Repair

让 Chrome 的 Gemini 入口和侧边栏在 macOS 和 Windows 上重新可用。

这个技能处理两个经常被混为一谈的故障：

| 症状 | 真正的原因 | 修复 |
| --- | --- | --- |
| 工具栏没有「Ask Gemini」/「Open Gemini in Chrome」 | Chrome 本地状态被灰度实验重置 | 修改 `Local State` |
| 按钮在，但面板提示「Gemini 尚未覆盖你所在的地区」 | 服务端按 IP 判定地区 | 关闭 QUIC |

在开着代理的机器上，这两个问题通常同时存在。只修其中一个，看起来就是「还是不好使」。

## 为什么单改 Local State 不够

代理一般只接管 HTTP/HTTPS（TCP）。Chrome 对 Google 域名优先使用 QUIC（UDP 443），这部分流量不经过代理，直接走本地网络出口。Google 于是看到一个国内 IP，判定为不支持地区。

判断方法：打开 Google 搜索，看页脚那行 `xxx - From your IP address`。如果 `curl` 走代理显示国外，而这里显示中国，就是 QUIC 漏了。

## 使用

把 `SKILL.md` 和 `agents/` 放进你的技能目录，例如：

```bash
cp -R chrome-gemini-repair ~/.codex/skills/
```

然后在对话里提到 Chrome Gemini、Gemini 侧边栏、或「Gemini 尚未覆盖你所在的地区」即可触发。

## 手工执行

不想装技能，也可以照 `SKILL.md` 里的命令直接跑。核心两步：

1. 完全退出 Chrome（含 helper 进程），改 `Local State` 里的 `is_glic_eligible` 和四个 country 字段。
2. 在 `Local State` 的 `browser.enabled_labs_experiments` 里加 `enable-quic@2`（即 `chrome://flags` 里的 Experimental QUIC protocol → Disabled）。

两条都做完再启动 Chrome。

Windows 的 `Local State` 在 `%LOCALAPPDATA%\Google\Chrome\User Data\Local State`，命令里已自动判断平台。

## 换地区

脚本默认把地区写成 `us`。想跟你的节点保持一致，设 `COUNTRY=jp`（或 `sg`、`tw`）再跑，只要落在 Gemini 支持的国家里就行。

## 不适用

- 只修好了入口按钮、面板仍报地区：说明第二步没做。
- 账号本身被限制：如果 Google 搜索页脚显示的是支持地区，面板还报地区，才需要怀疑账号；账号关联地区可在 <https://policies.google.com/country-association-form> 查看。

## 已知副作用

关闭 QUIC 后，支持 HTTP/3 的站点会退回 TCP，个别站点可能略慢。Chrome 大版本更新后 `chrome://flags` 里的设置可能被重置，需要复查。

## License

MIT
