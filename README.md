# I-Am-Pad

[![Latest Release](https://img.shields.io/github/v/release/xiaohuliming/I-Am-Pad?style=flat-square&logo=github&label=Release)](https://github.com/xiaohuliming/I-Am-Pad/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xiaohuliming/I-Am-Pad/total?style=flat-square&logo=github&label=Downloads)](https://github.com/xiaohuliming/I-Am-Pad/releases)

这是 [Houvven/I-Am-Pad](https://github.com/Houvven/I-Am-Pad) 的 fork。上游这几个月更新和 issue 回复都很少，这里继续修 bug、适配新版本，修复也会提 PR 给上游。

## 和上游的区别

- 微信：修复 hook 用错 ClassLoader、找不到 `TinkerApplication` 的问题；hook 改为在 Tinker 加载热补丁之后再安装，微信在后台打了热补丁也不会掉平板登录（[上游 PR #54](https://github.com/Houvven/I-Am-Pad/pull/54)）。
- 小红书：模块生效前缓存的设备分类是手机时，启动后立即重新获取，修复和手机互相顶号的问题（[上游 PR #55](https://github.com/Houvven/I-Am-Pad/pull/55)）。

## 下载

到 [Releases](https://github.com/xiaohuliming/I-Am-Pad/releases) 下载 APK。

包名和上游一样是 `com.houvven.impad`，但签名不同，不能直接覆盖安装。从上游版本换过来要先卸载旧版，装好后在 LSPosed 或 Vector 里检查模块是否启用、作用域是否勾选。

## 支持应用
- 小红书
- 微信
- QQ
- 钉钉
- 企业微信
  - 国航之翼
  - 粤政易

## 许可

GPL-3.0，见 [LICENSE](LICENSE)。
