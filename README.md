# LS IMAGE 客户端发布仓库

本仓库用于发布 **LS IMAGE** 跨平台客户端安装包与更新说明（不再在 `chatgpt2api` 仓库发布客户端 Release）。

## 下载

- 最新版本：见 [Releases](../../releases/latest)
- 标签格式：`app-vX.Y.Z`（例如 `app-v1.11.0`）
- Android：`LS-IMAGE-vX.Y.Z.apk`
- iOS：`LS-IMAGE-vX.Y.Z-unsigned.ipa`（未签名，需自行重签）

安装包下载统一走 `https://v4.gh-proxy.com` 加速：

```
https://v4.gh-proxy.com/https://github.com/Mr-losfer/ai-image-app/releases/download/<tag>/<filename>
```

例如：

```
https://v4.gh-proxy.com/https://github.com/Mr-losfer/ai-image-app/releases/download/app-v1.11.0/LS-IMAGE-v1.11.0.apk
```

客户端内更新检测直接读取本仓库最新 `app-v*` Release，并优先使用上述加速地址下载，加速通道异常时自动回退 GitHub 直连。
