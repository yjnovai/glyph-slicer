# 版本号规则（日期版本，2026-09-07 起全项目统一）

字域切片 GlyphSlicer 采用 **年份日期版号**，形如主流「年份式」版本：一眼可读出发版日期。

## 规则

- 版本 = `YY.M.D`：**两位年份.月份.日**，月/日**不补零**。
  例：2026-09-07 → `26.9.7`
- 一天内**首次**发布 → `YY.M.D`
- 同一天内**再次**发布 → `YY.M.D.HHMM`：在日期后追加当天 24h 时间（分，补零 4 位）。
  例：当天第二发 → `26.9.7.1610`

自动更新天然兼容该格式：应用内 `compareVersions`（按 `.` 分段逐段比数字）满足
`26.9.8 > 26.9.7.2359 > 26.9.7`，无死循环、无跳版。

## 为什么当天追加段是 HHMM 而非 HHMMSS

两个硬约束，都是实测确认的：

1. **electron-builder 强校验 semver**：读应用 `package.json` 时（`app-builder-lib/out/util/packageMetadata.js` →
   `normalizePackageData`）4 段号 `26.9.7.1610`、`26.9.7.161045` 都会被判非法并抛
   `Invalid version`。所以 **4 段号永远不写进 package.json**；
   当天二发时通过 `config.extraMetadata.version` 注入（该合并发生在 semver 校验**之后**，
   `packager.js` 先 `readPackageJson` 再 `deepAssign(metadata, extraMetadata)`），
   成品应用 / 安装包 / deploy 仍带完整 4 段版本。
2. **Windows 文件版本每段 ≤ 65535**（16 位）：`HHMMSS` 最大 235959 > 65535 会被打包器拒绝；
   `HHMM` 最大 2359 安全。分钟粒度足以区分一天内多次发版。

## 版本追踪

- 脚本把「当天已发布到的最后一个版本号」记录在 `apps/desktop/.release-state.json`（已 gitignore，纯本地），
  据此判断当天是否已首发、要不要追加 HHMM。
- 状态文件随机器；跨机器同一天连续发布时，先确认服务器上当天版本已存在，必要时用
  `RELEASE_VERSION` 手动覆盖。

## 执行发版（CI，推荐）

一次发版 = 推一个 tag，GitHub Actions（`.github/workflows/release.yml`）自动在
windows-latest（exe）+ macos-15 / macos-15-intel（arm64 / x64 dmg）构建，
并把安装包发布为公开官网仓库 `yjnovai/glyph-slicer` 的 GitHub Release，
同时把 `docs/` 官网静态页推到该仓库 main（GitHub Pages）。源码仓保持私有。

```bash
pnpm release:ci                 # 自动按规则算版本 → 提交版本号 → 推 main + tag，触发 CI
RELEASE_VERSION=26.9.7.1610 pnpm release:ci   # 手动指定
```

> CI 需要私有仓库 secret `SITE_TOKEN`（yjnovai 账号 PAT，对公开仓库 `yjnovai/glyph-slicer`
> 有 Contents / Pages 写权限）。官网下载优先读公开仓库最新 Release，失败回退 yjnova.cn。

## 执行发版（Windows 本地，备用）

```bash
pnpm release:win                # 自动按规则算版本：当天首次=YY.M.D；当天已发过则自动 YY.M.D.HHMM
RELEASE_VERSION=26.9.7.1610 pnpm release:win   # 手动指定（跳过日期自动计算）
```

`release:win`（`scripts/release-win.mjs`）做的事：

1. 算版本（`scripts/next-version.mjs` 规则）；
2. 3 段号 → 同步写入 root + `apps/desktop` 的 package.json；4 段号不写盘（见上）；
3. Windows 打包（`scripts/dist-win-safemode.mjs`：build:icon → electron-vite build →
   Python 后端 PyInstaller → electron-builder，360 环境安全模式）；
4. 生成本地 deploy 部署包（`scripts/publish-to-github-release.mjs`）：
   `apps/desktop/release/deploy/{latest.json, v<ver>/{update.json, Windows/}}`；
5. 推官网到公开仓库 + 创建 GitHub Release 上传安装包（`scripts/publish-site-release.mjs`）。

单独看下一个版本号：`pnpm version:next`（`node scripts/next-version.mjs`）。

> macOS（DMG）无法在 Windows 打包，由 CI 的 macos runner 构建；4 段号通过
> `-c.extraMetadata.version=<版本>` 注入，package.json 只写 3 段。

## 部署到服务器（发布者执行，不加 --delete）

```bash
rsync -avz apps/desktop/release/deploy/ user@server:/path/software-update/glyph-slicer/
```
