# .ci —— 构建期资源

这个目录里的东西**不参与上游代码**，只服务于本 fork 的自建产物流水线。

## `unsigned-macos.patch`

免签名 + 自更新 + Windows 构建修复的合并补丁（**5 个文件 / 8 个 hunk**）。
名字里的 `macos` 只反映最初动机，现在三个平台都会应用。

| 文件 | 改什么 |
|---|---|
| `apps/desktop/scripts/electron-builder-config.mjs` | 未签名也写出 `app-update.yml`（上游是 `unsigned ? undefined : …`，去掉会让内置更新器 `enabled()` 判空、OTA 整体停用）；mac 的 feed 覆盖为 `https://gitea.fibona.cn/hunterxing/deepseek-harness/releases/download/ci-<target>/`（`origin` / `keyPrefix` 保留上游解析值）；**linux 保持 `update=undefined`**（不写 `app-update.yml`，手工下载升级）；`forceCodeSigning` / `notarize` / `dmg.sign` 随 unsigned；跳过 afterSign 验签与 dmg 公证；`artifactName` 加 `-unsigned` 后缀 |
| `apps/desktop/scripts/prepare-package-set.ts` | `tar -xOzf` 改用 `cwd` + basename 读取清单：GNU tar 把 Windows 绝对路径的冒号当远程主机分隔符，在 `D:\...` 上以 exit 2 失败 |
| `apps/desktop/src/main.ts` | 安装走自研替换，不再交给 Squirrel.Mac；HTTP 传输禁用 HTTP/2 与 QUIC（Chromium 栈经代理传大文件会 `ERR_HTTP2_PROTOCOL_ERROR`） |
| `apps/desktop/src/update-coordinator.ts` | 接入自研替换 |
| `apps/desktop/src/update-replace.ts`（新增） | detached shell 替换 bundle：等旧进程退出 → `ditto` 解包 → 合并写回 → 重开，逐步追加日志 |

**为什么存成文件而不是直接改源码**：这 5 个文件属于上游流水线的一部分。
一旦把改动提交进 fork，每次同步上游就是 5 个冲突，fork 会烂掉。
存成补丁、由 workflow 在构建期 `git apply`，源码树就永远与上游逐字节一致，
`sync-upstream.yml` 的 rebase 才永远无冲突。

**feed 地址怎么来的（2026-11-13 变更）**：上游提交 `3e6916a2d3`（「isolate publisher
workspace for lightweight rollout」）把 `desktop-auto-update-environment.mjs` 整文件
`R100` 搬到 `apps/desktop-publisher/src/`，补丁原来在那个文件里插 `feedUrlOverride`
分支的做法因此失效（`git apply` 直接 `No such file or directory`）。

现在改成在 `electron-builder-config.mjs` 里**不调** `resolveDesktopAutoUpdateConfig()`，
只用上游的 `resolveDesktopAutoUpdateTarget()` 拿到 target，再自造 `{target, channel,
publicUrl}` 对象。中间试过「调上游解析函数再覆盖 publicUrl」，CI 上失败：上游该函数
无论是否需要 publicUrl，都会先强制要 `DOWNLOAD_TEST_ORIGIN` / `DOWNLOAD_TEST_RELEASE_ID`
（`requiredEnvironmentValue`），而 runner 的 `env` 里没有（这些只在 `.env.macos`
里、由 `loadDesktopPackageEnvironment` 读进另一个 env 对象）。所以 feed 必须自造，
别去动上游的校验。

## `make-blockmap.mjs`

为 `--dir` + `ditto` 打出来的 macOS zip 补一个 `.blockmap`。
electron-builder 自己没产 zip，也就不会附带它，而 electron-updater 的 `MacUpdater`
没有 blockmap 就只会整包重下。脚本直接调用 `app-builder-lib` 内部同一个
`buildBlockMap`，不自实现分块算法，保证格式与 electron-builder 一致。

```sh
node .ci/make-blockmap.mjs <artifact.zip>           # 生成并校验
node .ci/make-blockmap.mjs --verify <artifact.zip>  # 只校验已有 blockmap
```

差分下载能生效的**前提**是产物文件名里含版本号：electron-updater 的
`Provider.getBlockMapFiles` 是把 URL 里的新版本号替换成旧版本号来定位上一版
blockmap 的，名字里没有版本号就找不到，差分必然退化成全量下载。

## Release 资产只保留最新版本

`ci-mac-x64` / `ci-mac-arm64` 两个 Release 的资产**只增不减**：
`softprops/action-gh-release` 的 `overwrite_files: true` 只覆盖**同名**文件，
而每次构建的产物文件名都带新版本号，历史 zip 就全留着了。
实测一度累积到 31 / 30 个资产、约 **11GB** 历史包。

OTA 的更新源是固定 tag（`ci-mac-x64`），根本不需要历史 zip。
所以 `build-desktop.yml` 的 `publish-release` job 在发布之后加了一步
「清理旧版本资产」，每次发布自动删掉历史包。

### 保留什么、删什么

| 资产 | 处理 | 理由 |
|---|---|---|
| `nightly-mac.yml` / `latest-mac.yml` / `nightly.yml` | **保留** | electron-updater 的更新入口 |
| 当前版本的 `.zip` + `.zip.blockmap` | **保留** | 本次发布的产物 |
| **上一版本的 `.zip.blockmap`** | **保留** | 差分下载要用（见下） |
| 历史版本的 `.zip` | 删除 | 大头（每个 370–390MB） |
| 历史版本的 `.zip.blockmap`（非上一版） | 删除 | 只有上一版会被差分引用 |
| 无版本号的遗留包（如 `dsh-mac-x64-<sha>.zip`） | 删除 | 既非当前版本，又让差分定位失效 |

### 为什么不能把历史 blockmap 全删光

electron-updater 的差分下载靠「把 URL 里的新版本号替换成旧版本号」
去定位**客户端已安装版本**的 blockmap：

```js
// electron-updater 6.8.9  package/out/providers/Provider.js:24
getBlockMapFiles(baseUrl, oldVersion, newVersion, oldBlockMapFileBaseUrl = null) {
    const oldBlockMapUrl = newUrlFromBase(
      `${baseUrl.pathname.replace(new RegExp(escapeRegExp(newVersion), "g"), oldVersion)}.blockmap`, ...);
    return [oldBlockMapUrl, newBlockMapUrl];
}
```
调用处 `package/out/AppUpdater.js:649` 传的 `oldVersion` 是 `this.app.version`
—— 客户端**当前装着的**版本。

旧 blockmap 删光 → 差分**静默退化成整包下载**（几百 MB），用户完全无感但体验崩。
上一版的 blockmap 只有几百 KB，保留它不影响瘦身效果。

### 改这个清理逻辑时注意

- 清理步骤**放在发布之后**且**不阻断**（`set -uo pipefail`，不用 `-e`）：
  发布成功是主目标，清理失败只发 `::warning::`，不该让整条流水线变红。
- 「上一版本」是**除当前版本外版本号最大**的那个。版本号形如
  `0.2.2-alpha.3.20261103.42`，日期段 + run 号在后，字典序 == 时间序。
- 改 workflow 后**本地验三道**再推（推上去才知道对不对，本地验更便宜）：
  `yaml.safe_load` 能解析 → 抽出的 shell 过 `bash -n` → **actionlint**。
  判别逻辑还要用真实资产数据真跑一遍（劫持 `gh` 命令做 dry-run）。

## 补丁失效了怎么办

上游一旦改动这 5 个文件，`git apply --check` 会失败，**构建会响亮中止** —— 这是刻意的：
宁可构建失败，也不要产出一个悄悄跑偏的包。workflow 里这一步带 `set -euo pipefail`，
并且断言改动的文件数是 5；少了它，`git apply` 失败后步骤仍会"成功"，
构建会带着未打补丁的源码跑完。

修复流程：

```sh
# 1. 在本地同步到最新上游
cd ~/workspace/deepseek-harness
git fetch origin && git merge --ff-only origin/master

# 2. 从干净树出发重新施加本地改动，然后整份重生成补丁
#    （本 fork 的本地工作树就是"已打补丁"的状态，可直接 diff）
git add -N apps/desktop/src/update-replace.ts
git diff HEAD -- apps/desktop/scripts apps/desktop/src > /tmp/newpatch.diff
git apply --check -R -p1 /tmp/newpatch.diff   # 反向能应用 == 补丁与工作树一致

# 3. 重点核对这几处：
#      electron-builder-config.mjs  unsigned builds require Windows 的抛错
#                                    mac 段的 forceCodeSigning / notarize / dmg.sign
#                                    afterSign 与 artifactBuildCompleted 的前置 return
#                                    app-update.yml 的写出条件
#      package-target.ts             --unsigned requires win-x64 的抛错
#                                    withMacOSSigningKeychain 包装
#                                    prepare:dsh / smoke 的 --unsigned 透传
#      prepare-dsh.ts                process.platform === 'darwin' 的签名调用
#      prepare-package-set.ts        tar -xOzf 的路径参数
#      smoke-packaged-runtime.ts     unsigned artifacts require Windows 的抛错
#      update-coordinator.ts / main.ts / update-replace.ts  自研替换链路
```

若上游**新增**了签名相关文件或阶段（`git diff --stat <旧>..<新> -- apps/desktop/scripts/`），
补丁需要跟着扩展，不只是改行号。

## 切回官方签名

拿到 Apple Developer Program（$99/年）后：

1. 删掉 `build-desktop.yml` 里的「免签名补丁」步骤，并把补丁里
   `electron-builder-config.mjs` / `package-target.ts` 的 unsigned 分支收回上游形态
2. 配成 repository secrets：`CSC_LINK`（p12 的 base64）、`CSC_KEY_PASSWORD`、
   `APPLE_API_KEY`、`APPLE_API_KEY_ID`、`APPLE_ISSUER`
3. 把打包命令的 `--unsigned --dir` 去掉

公证可以在 CI 侧完成，Apple 不要求构建机是 Mac。

## Linux 目标：上游自 0.3.0 起原生支持，`linux.patch` 已退役

2026-12-19：上游 0.3.0 把 Linux 目标做进了桌面打包链，fork 侧的 `.ci/linux.patch`（17 文件 / +90−50）整体失效并已删除——
它不是"上游改了行号"，而是它加的东西上游全都有了：

- `package-target.ts` 有 `linux-x64` 目标（要求 Linux x64 宿主机），`--unsigned` 走 `localUnsignedPackageEnvironment()`；
- `desktop-build-paths.mjs` / `desktop-auto-update-environment.mjs` / `desktop-publish-targets.ts` / `desktop-release-store.ts` / `desktop-upload-plan.ts` / `desktop-toolchain-preflight.ts` 都带 linux；
- `electron-builder-config.mjs` 自带 `linux` 段（`executableName: deepseek-harness`、AppImage、appimage toolset 1.0.3），unsigned 时 `policy` 为 `undefined`；
- `prepare-runtime.ts` / `prepare-dsh.ts` 用 `preparedElectronExecutable()` / `desktopTargetPlatform()` 认 Linux 解包后的顶层 `electron`；`prepare-cli.ts` 非 Windows 都 chmod 0755；
- `smoke-packaged-runtime.ts` 走 `unpackedDesktopPaths(artifacts, target)`（`linux-unpacked`）；`@deepseek-ai/libreoffice-kit-linux-x64-glibc` 已随锁文件发布，smoke 里的 Office 转换校验在 Linux 也能跑（旧的「Linux 跳过 Office」hunk 不再需要）；
- 上游还有 `.github/workflows/linux-package.yml`（签名 / COS 发布链），我们不使用它，仍走 `.gitea/workflows/build-linux.yml`。

**fork 侧仍要补的唯一一处**：`electron-builder-config.mjs` 的 feed 覆盖要排除 linux
（`resolvedPlatform === 'linux' ? undefined : {...}`）——否则 Linux 包会被写上指向不存在的
`ci-linux-x64` feed 的 `app-update.yml`。Linux 包保持「无 app-update.yml、手工下载升级」，
与 Gitea `ci-linux` 固定 tag 的发布方式一致。

`.gitea/workflows/build-linux.yml` 的「应用构建期补丁」步骤里对 `linux-x64` 的三条断言
（`package-target.ts` / `desktop-build-paths.mjs` / `electron-builder-config.mjs`）用来在上游
哪天撤掉 Linux 支持时响亮失败，而不是静默产出没有 linux 的包。

## Gitea 线：`.gitea/workflows/build-linux.yml`

Linux 包的独立发布线，跑在自有 Gitea（`gitea.xingheng.work`）的 runner 上，产物发到本仓库 Release
（tag `ci-linux`、文件名固定 `dsh-linux-x64.AppImage`），下载地址因此永久稳定。

**触发**：fork 的 commit message 带 `[skip ci]`（防止 GitHub 上游那堆 workflow 在每次同步后烧配额），
Gitea 同样认这个关键字 → push 事件不会起这条线。同步脚本 `dsh-gitea-sync.sh` 推完 master 后
调 `POST /api/v1/repos/<repo>/actions/workflows/build-linux.yml/dispatches`（`{"ref":"master"}`）显式触发。
`on: push` 保留着作为不带 `[skip ci]` 的推送的兜底。

与 GitHub 线的关系：**代码同源**（同一分支、同一套补丁），**产物分工** —— GitHub 出 macOS，Gitea 出 Linux。

三条约束写在 workflow 头部注释里，动之前先读：不能出现 `uses:`（runner 拉不到 github.com 上的 action）、
代理必须显式导出（含 `NODE_USE_ENV_PROXY=1`，否则 Python 轮子那批 fetch 直接超时）、二进制与 npm 走国内镜像。

**这台机器上的部署清单**（换机或重建时按这个来）：

| 组件 | 值 |
|---|---|
| runner 容器 | `dsh-gitea-runner`，label `dsh-linux` → 镜像 `dsh-linux-builder:1`，容量 1 |
| 构建镜像 | `builder/Dockerfile`（`x-md-runner:rust` + Electron 运行时库），`docker build --network host -t dsh-linux-builder:1 builder/` |
| repo secret | `REPO_TOKEN`（仓库读写，clone 与发 Release 都用它）、`DSH_API_BASE`（内网 API 基址；公网域名推大文件会被重置，且这个地址不该进公开文件） |
| 同步任务 | `~/.hermes/scripts/dsh-gitea-sync.sh`（Hermes cron `dsh-gitea-sync`，每 2 小时，静默同步） |

## Linux 包怎么装（跑起来只要两步）

```sh
# 内网（快，25MB/s 级）
curl -fL -o dsh-linux-x64.AppImage \
  http://192.168.31.26:3080/hunterxing/deepseek-harness/releases/download/ci-linux/dsh-linux-x64.AppImage
# 公网（受 CVM 上行限制，实测约 200KB/s）
curl -fL -o dsh-linux-x64.AppImage \
  https://gitea.xingheng.work/hunterxing/deepseek-harness/releases/download/ci-linux/dsh-linux-x64.AppImage

chmod +x dsh-linux-x64.AppImage     # 必须：curl 下载不带可执行位
./dsh-linux-x64.AppImage            # Debian 中枢实测直接能起，不需要 --no-sandbox
```

校验：同目录 `SHA256SUMS.txt` + `VERSION.txt`；`sha256sum -c SHA256SUMS.txt` 应输出「成功」。
