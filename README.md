# Bugaoshan 内测版 · 自建 F-Droid 仓库

这是一个**自建 F-Droid 仓库**，用于分发「不高山上（内测）」APK（独立包名 + 独立签名，可与官方版共存）。

## 目录结构

```
Bugaoshan-fdroid-repo/
├── repo/                    # ← 需要发布到静态托管的目录（含签名索引 + APK）
│   ├── *.apk
│   ├── index-v1.jar / index-v1.json
│   ├── index-v2.json / entry.jar
│   ├── index.xml / index.html
│   └── icons/ ...
├── metadata/
│   └── io.github.the_brotherhood_of_scu.bugaoshan.trial.yml
├── config.yml               # 仓库配置（repo_url/名称/签名信息）
├── keystore.p12             # 仓库索引签名密钥（务必保密）
└── README.md
```

> **重要**：只把 `repo/` 目录发布到公网。`keystore.p12`、`config.yml` 必须留在本地，**不要**提交到公开仓库；丢失 `keystore.p12` 后已安装用户将无法继续接收更新（签名变更会被 F-Droid 客户端拒绝）。

## 仓库签名指纹（添加到客户端时用于校验）

```
48 F9 D3 FA D9 2B 07 D0 04 93 5F A7 15 90 F2 EE
87 4F 1A 64 1D 3B C9 83 EE B1 29 F0 A9 94 CE 5B
```

## 一、托管 `repo/`（以 GitHub Pages 为例）

1. 新建一个**公开**仓库，例如 `bugaoshan-fdroid`。
2. 把本目录的 `repo/` 整个复制到该仓库的 `fdroid/repo/`（最终 URL 形如
   `https://<用户名>.github.io/bugaoshan-fdroid/fdroid/repo`）。
3. 仓库 Settings → Pages → Source 选择 `main` 分支根目录，保存。
4. 等待 Pages 生效，浏览器打开上面的 URL 应能看到 `index.html` 索引页。

> 也可以用 Gitee Pages、Cloudflare Pages、Netlify、任意静态对象存储（需 HTTPS）。

## 二、修改仓库地址并重建索引

托管地址确定后，编辑 `config.yml`：

```yaml
repo_url: https://<用户名>.github.io/bugaoshan-fdroid/fdroid/repo
```

然后在 WSL 中重建索引（本机已装好 fdroidserver 2.4.6）：

```powershell
wsl -d Ubuntu -u root -- bash -lc "cd /mnt/c/Users/ryuum/Desktop/Bugaoshan-fdroid-repo && /usr/local/bin/fdroid update"
```

把更新后的 `repo/` 重新发布（覆盖托管目录即可）。

## 三、在手机上添加仓库

- **F-Droid**：设置 → 存储库 → 添加存储库 → 填 URL → 确认指纹与本页一致。
- **Neo Store / Droid-ify**：仓库管理 → 添加仓库 → 同上。
- 添加后即可搜索并安装「不高山上（内测）」，之后会随仓库更新自动提示升级。

## 四、发布新版本（更新流程）

1. 在 Bugaoshan 仓库构建新的内测 APK（见 `tools/build-trial.ps1`，会自动完成：
   切换 trial 包名/签名 → 构建 → 还原配置 → 拷贝 APK 到 `repo/` → 重建索引）。
2. 检查 `repo/` 里出现新版本 APK。
3. 把 `repo/` 重新发布到托管（git push / 上传覆盖）。
4. 客户端下拉刷新即可看到更新。

## 注意事项

- **包名与签名隔离**：内测版包名 `io.github.the_brotherhood_of_scu.bugaoshan.trial`、签名独立，与官方 `io.github.the_brotherhood_of_scu.bugaoshan` 完全隔离，可同时安装、数据互不影响。
- **数据不互通**：内测版需要重新登录统一认证、重新绑定邮箱。
- **版本号**：`--split-per-abi` 会为不同 ABI 生成不同 versionCode（arm64→`base*10+2`、armv7→`+1`、x86_64→`+4`），F-Droid 才能正确区分多 ABI。
- **索引更新频率**：每次发版后都要重建索引；`repo/index-v1.json` 的 `timestamp` 会更新。
- **不要**把 `keystore.p12` 上传到任何公开位置；如需多人维护，用私密仓库或密码管理器传递。

## 本机技术备注（已就绪）

- WSL Ubuntu 22.04 已安装 `fdroidserver 2.4.6` + `androguard 4.1.4`（pip 安装到 `/usr/local`）。
- 旧版 androguard 3.4 无法解析 AGP 9 的 `resources.arsc`（`res1 must be zero!`），已升级解决。
- 重建索引命令：`/usr/local/bin/fdroid update`（在仓库工作目录下执行）。
