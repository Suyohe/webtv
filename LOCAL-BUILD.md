# webtv 本地构建说明（Suyohe fork）

> 这份文档是自包含的。任何人在任何一台电脑上，按顺序做完就能构建出可安装的 APK。
> 不需要知道这个 fork 的历史，也不需要阅读其它文档。
>
> **构建范围：只打手机全量包和电视全量包，均用 `universal` 同时兼容 v7 / v8，其余变体不构建。**
> **打包前必须先预检原作者更新与 local 本地改动的冲突；有冲突或影响功能就不打包。**

---

## 1. 这是什么

这是 [`motao123/webtv`](https://github.com/motao123/webtv) 的个人 fork，只加了 3 处改动：

| # | 文件 | 改动 | 目的 |
|---|------|------|------|
| 1 | `app/src/main/java/com/fongmi/android/tv/api/loader/JarLoader.java` | `startsWith("https")` → `startsWith("http")` | 放行 `http://` 的 CSP 远程依赖。原版会静默丢弃，表现为首页空白、搜索无结果 |
| 2 | `app/src/main/java/com/fongmi/android/tv/api/SiteApi.java` | 新增 `playerContent` 结果缓存（LRU 200 条 / TTL 10 分钟） | 切下一集时跳过 csp + go 代理的重复解析，把 3~4 秒转圈压到接近 0 |
| 3 | `chaquo/build.gradle` | 增加 `buildPython "<本机 python3.10 路径>"` | Chaquopy 构建需要 Python 3.10，本机默认没有 |

改动 1 只放行协议，**没有跳过** md5/sha256 校验，也没有跳过「远程依赖确认」弹窗。
改动 2 包在原方法外层，原方法改名为 `playerContentInternal`，方法体未改。

---

## 2. 分支模型

```
origin    = https://github.com/Suyohe/webtv      （个人 fork）
upstream  = https://github.com/motao123/webtv    （作者原仓库，只读）

main   → 纯净跟随 upstream/main，不做任何改动
local  → 只包含上面 3 处改动，构建用这个分支
```

**构建前必须处于 `local` 分支。**

---

## 3. 环境要求

| 组件 | 版本 | 是否必须 | 说明 |
|------|------|----------|------|
| JDK | **17** | 必须 | AGP 9.2.1 不支持 JDK 8/11；JDK 25 未验证 |
| Gradle | **9.6.1** | 必须 | 低于 9.4.1 会报 `Minimum supported Gradle version is 9.4.1` |
| Android SDK | platform **37** + 任意 build-tools | 必须 | `compileSdk = 37`、`targetSdk = 37`、`minSdk = 24` |
| Python | **3.10.x** | 必须 | Chaquopy 只认 3.10，3.11/3.12 会直接报错 |
| NDK | AGP 默认版本 | 按需 | 只有构建 native 模块时才需要；报错再装 |

---

## 4. 首次配置（一台新电脑）

下面所有路径都是示例，**按本机实际情况替换**。统一用 Git Bash 执行。

### 4.1 克隆并切分支

```bash
mkdir -p /d/Development/Android
cd /d/Development/Android
git clone https://github.com/Suyohe/webtv.git
cd webtv
git checkout local
```

确认分支正确：

```bash
git branch --show-current     # 必须输出 local
git log -1 --oneline          # 应看到 "feat: 允许 HTTP 依赖 + playerContent 结果缓存"
```

### 4.2 JDK 17

确认版本：

```bash
java -version     # 需要 17.x
```

如果没有，装一个 Temurin 17，然后记住它的安装路径，后面构建命令要用：

```bash
# 示例
export JAVA_HOME="D:/Development/Java/jdk-17.0.21.1+2"
```

### 4.3 Android SDK

确认 SDK 根目录（下面用 `<SDK>` 代指，例如 `D:/Application/Android/Sdk`），并确认已装 platform 37：

```bash
ls "<SDK>/platforms" | grep 37
```

没有就装：

```bash
"<SDK>/cmdline-tools/latest/bin/sdkmanager.bat" "platforms;android-37" "platform-tools"
```

### 4.4 Gradle 9.6.1

不要用项目自带的 `gradlew`（它会去官方源下载，国内经常卡住）。直接下腾讯镜像：

```bash
mkdir -p /d/Development/Tools/gradle
cd /d/Development/Tools/gradle
curl -fL -o gradle-9.6.1-bin.zip \
  https://mirrors.cloud.tencent.com/gradle/gradle-9.6.1-bin.zip
unzip -q -o gradle-9.6.1-bin.zip
```

验证：

```bash
/d/Development/Tools/gradle/gradle-9.6.1/bin/gradle.bat --version
```

### 4.5 Python 3.10

任选一种。

**方式 A（推荐，最快）**：用 uv

```bash
uv python install 3.10
which python3.10        # 记录这个路径
python3.10 --version    # 必须是 3.10.x
python3.10 -m pip --version
```

uv 装出来的路径通常类似：

```
C:/Users/<用户名>/.local/bin/python3.10.exe
```

**方式 B**：从 python.org 下载 3.10.x Windows 安装包，安装时勾选 `Add to PATH`，然后 `where python3.10` 记录路径。

### 4.6 创建 `local.properties`

这个文件**不在仓库里**（`.gitignore` 已忽略），必须手动创建在项目根目录：

```properties
sdk.dir=<SDK 路径，用正斜杠>
storeFile=<keystore 的绝对路径，用正斜杠>
keyAlias=fastswitch
storePassword=<你的签名密码>
```

示例：

```properties
sdk.dir=D:/Application/Android/Sdk
storeFile=D:/Development/Android/keystore/fastswitch.jks
keyAlias=fastswitch
storePassword=********
```

> **注意**：三行缺任意一行，release 构建会直接抛
> `Release signing is required for release builds`。

### 4.7 恢复签名文件（keystore）

**优先**：从旧电脑或备份里把 `fastswitch.jks` 复制到 `D:/Development/Android/keystore/`。

`fastswitch.jks` 是 PKCS12 格式、2048 位 RSA、有效期 10000 天。

**如果找不到原文件**，只能重新生成一个（代价：签名变了，手机上必须先卸载旧版才能装新版）：

```bash
keytool -genkeypair -v \
  -keystore "D:/Development/Android/keystore/fastswitch.jks" \
  -storetype PKCS12 \
  -storepass <自己定一个密码> \
  -keypass <同上> \
  -alias fastswitch \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=FastSwitch, OU=Local, O=Local, L=Local, ST=Local, C=CN"
```

### 4.8 改 `buildPython` 路径

打开 `chaquo/build.gradle`，找到这一行：

```groovy
buildPython "C:/Users/suyohe/.local/bin/python3.10.exe"
```

改成**本机 4.5 步记录到的实际路径**。这是换电脑唯一必须改的代码行。

---

## 5. 构建

**只打包两个包：手机全量包和电视全量包，均使用 `universal` ABI（同时支持 `armeabi-v7a` 和 `arm64-v8a`）。** 其它 flavor（lite / arm64_v8a / armeabi_v7a）不需要构建。

### 打包前必做：先检查作者更新与本地改动的冲突

**每次打包前都要先同步并预检：确认上游原作者的新改动和我们 `local` 上的 3 处改动没有冲突、没有影响功能。有冲突或拿不准就不打包，先解决冲突并验证功能后再打。**

```bash
cd <项目根目录>

git fetch upstream --prune
git log --oneline local..upstream/main        # 看作者有没有新提交

git stash push -- LOCAL-BUILD.md              # 文档有未提交改动时先暂存
git checkout main
git merge --ff-only upstream/main
git checkout local
git rebase main                               # 有冲突会停在这里
git stash pop                                 # 恢复文档改动
```

判断标准：

- `git rebase main` 报冲突 → **立即停止打包**，按第 6 节的原则解决冲突，确认 `JarLoader` 放行 `http`、缓存逻辑包在 `playerContent` 最外层、`buildPython` 路径仍正确，再继续
- 没报冲突，但上游改动了上述 3 个文件的功能语义 → 先人工核对是否影响功能，**没确认前不打包**
- 只有 CHANGELOG / README / 无关代码更新 → 可以继续打包

确认无冲突、功能不受影响后，再执行下面的构建命令。

```bash
cd <项目根目录>

export JAVA_HOME="<JDK17 路径>"

"<Gradle 9.6.1 路径>/bin/gradle.bat" \
  :app:assembleMobileFullUniversalRelease \
  :app:assembleLeanbackFullUniversalRelease \
  --console=plain
```

完整示例：

```bash
cd /d/Development/Android/webtv
export JAVA_HOME="D:/Development/Java/jdk-17.0.21.1+2"
"D:/Development/Tools/gradle/gradle-9.6.1/bin/gradle.bat" \
  :app:assembleMobileFullUniversalRelease \
  :app:assembleLeanbackFullUniversalRelease --console=plain
```

- **首次构建约 8~12 分钟**（含依赖下载 + Chaquopy pip + R8 混淆）
- 增量构建通常 1~2 分钟
- 成功标志：`BUILD SUCCESSFUL`

### 产物

| 包 | 构建任务 | APK 路径 |
|----|----------|----------|
| 手机全量包 | `:app:assembleMobileFullUniversalRelease` | `app/build/outputs/apk/mobileFullUniversal/release/mobile-universal.apk` |
| 电视全量包 | `:app:assembleLeanbackFullUniversalRelease` | `app/build/outputs/apk/leanbackFullUniversal/release/leanback-universal.apk` |

复制出来并改名：

```bash
D=webtv-$(date +%Y%m%d)
cp app/build/outputs/apk/mobileFullUniversal/release/mobile-universal.apk \
   "D:/Development/Android/${D}-mobile-universal.apk"
cp app/build/outputs/apk/leanbackFullUniversal/release/leanback-universal.apk \
   "D:/Development/Android/${D}-tv-universal.apk"
```

### 为什么是 `full` + `universal`

- `mobile` = 手机端，`leanback` = 电视端，两者 UI 和投屏方向不同，所以各打一个
- `full`：必须。`lite` 版用空桩替代了 Python 运行时，`csp_*` 源会直接返回空，导致首页空白
- `universal`：同时包含 `armeabi-v7a` 和 `arm64-v8a`。只打 `arm64_v8a` 的包在老电视上会直接装不上/打不开，家里电视是 v7 架构时必须用 universal
- **取舍**：项目 `app/build.gradle` 只给 `full + arm64_v8a` 注入 MPV 原生库，universal 不带 MPV 内核；EXO / IJK 内核仍可用。体积比单 ABI 大约多 30MB

---

## 6. 同步作者更新

作者更新后，把 `local` 变基到最新代码上：

```bash
cd /d/Development/Android/webtv

git fetch upstream

git checkout main
git merge --ff-only upstream/main

git checkout local
git rebase main

# 如果有自己的 fork 远端
git push origin local --force-with-lease
```

**冲突处理原则**：冲突只可能出现在三个文件上。

- `JarLoader.java`：保留 `startsWith("http")`
- `SiteApi.java`：以作者的新逻辑为准，**把缓存包在最外层**，不要覆盖他的实现
- `chaquo/build.gradle`：保留 `buildPython` 那一行，路径用本机的

---

## 7. 故障排查

### `Minimum supported Gradle version is 9.4.1`

用的 Gradle 太旧。按 4.4 装 9.6.1，用绝对路径调用，别用 `gradlew`。

### `Couldn't find Python 3.10`

两种原因：

1. 本机没装 3.10 → 按 4.5 装
2. 装了但 `chaquo/build.gradle` 里的 `buildPython` 路径不对 → 按 4.8 改

注意：把 Python 加进 PATH **不一定有用**，Chaquopy 读的是 `buildPython` 指定的绝对路径。

### `Release signing is required for release builds`

`local.properties` 缺 `storeFile` / `keyAlias` / `storePassword` 任意一项。按 4.6 补齐。

### `Keystore was tampered with, or password was incorrect`

`storePassword` 和 keystore 实际密码不一致。

### `Failed to find target with hash string 'android-37'`

SDK 没装 platform 37。按 4.3 安装。

### 依赖下载卡住 / 超时

Gradle 依赖走 Maven 仓库。国内网络可以给 Gradle 加代理，在项目根目录 `gradle.properties` 里追加：

```properties
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=7897
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=7897
```

端口按本机代理软件实际端口改。**这一项不要提交到仓库**。

### `Unsupported class file major version`

JDK 版本不对。确认 `JAVA_HOME` 指向 17，而不是 8 或 25。可以在构建命令前 `echo $JAVA_HOME` 确认。

### 构建成功但装不上（`INSTALL_FAILED_UPDATE_INCOMPATIBLE`）

签名和手机上已装版本不一致。两种处理：

1. 找回原来的 `fastswitch.jks`（推荐，可以覆盖安装）
2. 卸载旧版再装（会丢应用内配置）

---

## 8. 验收清单

装到手机上后，重点验证三件事：

1. **首页有内容**：说明 HTTP 依赖已放行、CSP 已加载
2. **能播放**：随便点一部，确认能起播
3. **切集变快**：连续切 2~3 集，观察转圈时长

看日志确认缓存是否命中（需要设备已连 adb）：

```bash
adb logcat -s SpiderDebug | grep "cache hit"
```

出现 `player: cache hit key=...,flag=...,id=...` 说明缓存生效。

### 如果切集还是慢

先确认预载开关是开的（`Setting → Player setting → Preload`），并且：

- 内核必须是 **EXO**（预载只对 EXO 生效）
- `Preload time` 建议拉到 **120 秒**（短剧一集 60~90 秒，默认 20 秒盖不住）

### 如果播放报 URL 过期

说明源返回的是短时效直链，缓存的 10 分钟 TTL 太长。把 `SiteApi.java` 里的

```java
PLAYER_CACHE_TTL_MS = 10 * 60 * 1000L;
```

改成 `2 * 60 * 1000L`，重新构建。

---

## 9. 安全注意事项

**绝对不要提交这两个文件：**

- `local.properties` —— 含明文签名密码
- `*.jks` —— 签名私钥

提交前检查：

```bash
git status --short          # 不应该出现上面两个
git ls-files | grep -E "local.properties|\.jks$"   # 应该没有输出
```

`keystore/fastswitch.jks` 请单独备份（网盘 / 私密仓库 / U 盘）。丢了就只能重新生成，代价是必须卸载重装。

---

## 10. 快速对照表

| 场景 | 命令 |
|------|------|
| 打包前冲突预检 | `git fetch upstream --prune && git stash push -- LOCAL-BUILD.md && git checkout main && git merge --ff-only upstream/main && git checkout local && git rebase main && git stash pop`（有冲突就不打包） |
| 构建（只打手机 + 电视全量包，v7+v8） | `gradle.bat :app:assembleMobileFullUniversalRelease :app:assembleLeanbackFullUniversalRelease` |
| 手机产物 | `app/build/outputs/apk/mobileFullUniversal/release/mobile-universal.apk` |
| 电视产物 | `app/build/outputs/apk/leanbackFullUniversal/release/leanback-universal.apk` |
| 同步作者 | `git fetch upstream && git checkout main && git merge --ff-only upstream/main && git checkout local && git rebase main` |
| 看缓存命中 | `adb logcat -s SpiderDebug \| grep "cache hit"` |
| 检查密码泄露 | `git ls-files \| grep -E "local.properties\|\.jks$"` |
