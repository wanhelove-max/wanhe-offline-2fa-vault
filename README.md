# WANHE Offline 2FA Vault · 纯本地离线 2FA (TOTP) 与卡密拆解工具

[![Live Demo](https://img.shields.io/badge/GitHub%20Pages-在线离线版-10b981.svg)](https://wanhelove-max.github.io/wanhe-offline-2fa-vault/)
[![RFC 6238](https://img.shields.io/badge/Algorithm-RFC%206238%20HMAC--SHA1-111111.svg)](#privacy--security)
[![Zero Deps](https://img.shields.io/badge/Dependencies-Zero-0284c7.svg)](#quick-start)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

单文件、零依赖、**100% 浏览器纯本地计算**的 RFC 6238 TOTP 动态验证码生成器与多字段账号卡密一键拆解器。断网打开 `index.html` 同样可用，彻底避免把 2FA 密钥提交给陌生第三方网站导致盗号。

> **立即使用（GitHub Pages 纯静态托管）**：[https://wanhelove-max.github.io/wanhe-offline-2fa-vault/](https://wanhelove-max.github.io/wanhe-offline-2fa-vault/)

## 核心特性

- **100% 本地零上传**：内置纯 JavaScript 实现的 RFC 3174 SHA-1 / HMAC-SHA1 / RFC 6238 TOTP 算法，**不依赖 `crypto.subtle`**，在 `https://`、`http://` 乃至双击本地 `file://` 离线环境下均可直接运行，Network 面板 0 网络请求。
- **卡密一键智能拆解**：支持 `----`、`---`、`|`、Tab 等常见分隔格式，自动识别登录账号、登录密码、辅助邮箱与 Base32 2FA 密钥，提供独立一键复制按钮，杜绝多复制空格导致输错锁号。
- **自动联动实时出码**：粘贴整段凭证时自动提取 Base32 2FA 密钥，实时显示 6 位动态码与 30 秒倒计时进度条。
- **Fork 即用**：零构建依赖，单文件 HTML，随时保存本地或部署到你自己的 GitHub Pages。

## Quick Start

```bash
git clone https://github.com/wanhelove-max/wanhe-offline-2fa-vault.git
cd wanhe-offline-2fa-vault
# 直接用任意现代浏览器打开 index.html 即可完全离线运行
```

## Privacy & Security

所有 Base32 解码与 HMAC-SHA1 动态验证码计算均在当前浏览器页面内存中完成：
- 不发起任何外部 API 请求或埋点上报；
- 不写入 `localStorage`、`sessionStorage` 或 Cookie；
- 关闭标签页即从内存彻底销毁。

## Related Resources

- [WANHE AI 官网门户](https://ai.wanhe.info/)
- [2FA 六位验证码提示无效排查指南](https://ai.wanhe.info/troubleshoot/totp-2fa-code-invalid/)
- [2026 国内 AI 会员订阅与防风控完全指南（GitHub）](https://github.com/wanhelove-max/wanhe-ai-subscription-guide)
