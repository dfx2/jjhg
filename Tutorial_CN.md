# WXDenglu 微信登录插件 - 买家使用教程

> **版本**: 1.0.2 | **UE 版本**: 5.4.0（源码版与安装版均支持）| **平台**: Android（真机登录）+ Windows（服务器 + 优雅降级）

本教程从零开始，手把手带你把插件跑起来。按顺序做完 3 步配置，即可在手机上点击按钮拉起微信登录。

---

## 目录

1. [你需要准备的 3 样东西](#1-你需要准备的-3-样东西)
2. [3 步配置](#2-3-步配置)
3. [蓝图连线完整示例](#3-蓝图连线完整示例)
4. [全部蓝图节点参考](#4-全部蓝图节点参考)
5. [打包发布](#5-打包发布)
6. [手机测试清单](#6-手机测试清单)
7. [常见问题排查](#7-常见问题排查)
8. [安全注意事项](#8-安全注意事项)
9. [技术特性](#9-技术特性)

---

## 1. 你需要准备的 3 样东西

| 配置项 | 是什么 | 在哪里获取 | 注意事项 |
|--------|--------|-----------|----------|
| **AppID** | 微信开放平台应用 ID | [微信开放平台](https://open.weixin.qq.com) → 管理中心 → 应用详情 | 公开信息，可放客户端 |
| **AppSecret** | 微信开放平台应用密钥 | 同上 → 应用详情 → AppSecret | **绝不能进客户端 APK**，只能放服务器环境变量 |
| **PackageName** | Android 包名 | Project Settings > Plugins > Android > Package Name | 必须与微信开放平台注册的包名**完全一致**，否则报签名错误 -6 |

> ⚠️ **包名一致性是最常踩的坑**。微信开放平台注册的包名、`WXDengluConfig.txt` 里的包名、UE Project Settings 里的包名，三者必须完全相同。打包用的 keystore 也必须与开放平台注册的签名一致。

---

## 2. 3 步配置

### 第 1 步：填写包名

编辑 `Plugins/wxdenglu/WXDengluConfig.txt`，把最后一行改成你的包名：

```
# WXDenglu Plugin Configuration
# Fill in your Android package name (must match Project Settings > Android > Package Name)
# Example: com.yourcompany.yourgame
com.yourcompany.yourgame
```

> `#` 开头的行是注释，会被 Gradle 自动忽略。只填一行真实包名即可。

### 第 2 步：部署 Python 服务器

这台服务器用来用 AppSecret 换取用户信息（OpenID、昵称、头像）。**必须放在能被手机访问的机器上**（本机测试用 127.0.0.1，局域网测试用电脑局域网 IP）。

**Windows 命令行**：
```cmd
set WX_APP_ID=wx你的appid
set WX_APP_SECRET=你的secret
cd "你的项目路径\Plugins\wxdenglu\Content/Python"
python wechat_server.py
```

**Linux/Mac**：
```bash
export WX_APP_ID=wx你的appid
export WX_APP_SECRET=你的secret
cd "你的项目路径/Plugins/wxdenglu/Content/Python"
python wechat_server.py
```

启动成功会显示：
```
============================================================
WeChat Login Server for UE5.5
============================================================
App ID: wx你的appid
Listening on: http://0.0.0.0:8888
============================================================
```

记下这台机器的局域网 IP（例如 `192.168.5.11`），下一步要用。

**服务器要求**：
- Python 3.7+
- 安装依赖：`pip install flask requests`
- 手机和服务器在同一局域网，或服务器有公网 IP
- 防火墙放行 8888 端口

**服务器端点**（自动提供，无需配置）：
| 端点 | 方法 | 作用 |
|---|---|---|
| `/wechat/login` | POST | 用 code 换取用户信息 |
| `/wechat/get_result` | GET | 获取上次登录结果 |
| `/wechat/update_nickname` | POST | 更新昵称 |
| `/health` | GET | 健康检查 |

### 第 3 步：蓝图配置

在 UE 编辑器中，打开你的主蓝图（推荐 GameMode 或 GameInstance 的 `Event Init`）。

#### 节点 1：初始化（必须最先调用，仅调一次）

```
事件：Event Init
  → InitializeWeChatLogin
      AppID = "wx你的appid"
      ServerURL = "http://192.168.5.11:8888"   ← 改成你服务器的 IP
```

> **说明**：`InitializeWeChatLogin` 必须在其他 WXDenglu 节点之前调用一次。它把 AppID 和 ServerURL 缓存起来，后续节点会自动用。
>
> **ServerURL**：填运行 Python 服务器的电脑 IP+端口。本机测试用 `http://127.0.0.1:8888`；手机测试用电脑局域网 IP，如 `http://192.168.5.11:8888`。

#### 节点 2：登录按钮（回调版，推荐）

```
按钮点击事件 OnClicked
  → WeChatLoginWithCallback
      ServerURL = ""   ← 留空 = 用 InitializeWeChatLogin 设的 URL
      OnComplete → 事件分发器（自动触发）
         ├─ OpenID (String)
         ├─ Nickname (String)
         ├─ AvatarURL (String)
         ├─ AvatarTexture (Texture2D)
         ├─ Success (Boolean)
         └─ ErrorMessage (String)
```

在 `OnComplete` 事件里：
- `Success = true` → 用 `SetBrushFromTexture` 显示头像，用 `SetText` 显示昵称
- `Success = false` → 用 `ErrorMessage` 显示错误提示

#### 节点 3：启动时加载已保存用户

```
事件：Event Construct（或 UI 初始化）
  → LoadUserDataWithCallback
      OnComplete → 事件分发器
         ├─ OpenID (String)
         ├─ Nickname (String)
         ├─ AvatarTexture (Texture2D)
         └─ HasData (Boolean)
```

- `HasData = true` → 显示头像和昵称（从上次登录恢复）
- `HasData = false` → 显示登录按钮

---

## 3. 蓝图连线完整示例

### GameMode/GameInstance 的 Event Init

```
[Event Init]
    │
    ├──→ [InitializeWeChatLogin]
    │        AppID:    "wx你的appid"
    │        ServerURL: "http://192.168.5.11:8888"
    │
    └──→ [LoadUserDataWithCallback]
             OnComplete ──→ [Branch HasData?]
                              True  ──→ [SetBrushFromTexture] + [SetText]
                              False ──→ (显示登录按钮)
```

### 登录 UI 的按钮点击

```
[LoginButton OnClicked]
    │
    └──→ [WeChatLoginWithCallback]
             ServerURL: ""   (空 = 用初始化值)
             OnComplete ──→ [Branch Success?]
                              True  ──→ [SetBrushFromTexture] (Image, AvatarTexture)
                                       + [SetText] (TextBlock, Nickname)
                                       + [SaveUserData] (OpenID, Nickname, AvatarURL)
                              False ──→ [PrintString] ErrorMessage
```

### 昵称修改 UI

```
[ChangeNicknameButton OnClicked]
    │
    └──→ [UpdateNicknameToServer]
             ServerURL: ""   (空 = 用初始化值)
             OpenID:    (从登录结果保存的 OpenID)
             NewNickname: (玩家输入的新昵称)
             │
             └── Timer 0.5s 轮询 [IsNicknameUpdateReady]
                    True  ──→ [GetNicknameUpdateResult]
                             + [ClearTimer]
                             + [Branch Success?]
                                  True  ──→ 更新本地显示
                                  False ──→ 显示错误
```

---

## 4. 全部蓝图节点参考

### 配置类（WXDenglu | Config）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `InitializeWeChatLogin` | AppID, ServerURL | — | **必须最先调用一次**。缓存配置供后续节点使用 |
| `IsWeChatInitialized` | — | Boolean | 检查是否已初始化 |

### 登录类（WXDenglu | Login）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `LoginWithWeChat` | — | Boolean | 仅拉起微信授权（不含服务器交互）。返回是否成功拉起 |
| `IsWeChatInstalled` | — | Boolean | 检查手机是否安装微信（仅 Android 有效） |
| `GetWeChatAuthResult` | — | Code, Success, ErrorMessage | 获取授权结果（需轮询） |
| `ResetWeChatState` | — | — | 重置微信状态，清除缓存文件 |

### 服务器类（WXDenglu | Server）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `GetUserInfoFromServer` | ServerURL, Code | — | 异步请求服务器用 code 换用户信息 |
| `GetLastLoginResult` | — | OpenID, Nickname, AvatarPath, Success, ErrorMessage | 获取上次服务器返回结果 |
| `IsLoginResultReady` | — | Boolean | 检查服务器请求是否完成 |

### 头像类（WXDenglu | Avatar）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `DownloadAvatarImage` | AvatarURL | — | 异步下载头像 |
| `IsAvatarDownloadReady` | — | Boolean | 检查下载是否完成 |
| `GetDownloadedAvatarTexture` | — | Texture2D | 获取下载的头像纹理 |
| `GetAvatarDownloadError` | — | ErrorMessage | 获取下载错误信息 |

### 数据存储类（WXDenglu | Data）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `SaveUserData` | OpenID, Nickname, AvatarURL | Boolean | 保存到本地 SaveGame |
| `LoadUserData` | — | OpenID, Nickname, AvatarURL, Boolean | 加载本地数据 |
| `HasSavedUserData` | — | Boolean | 检查是否有保存的数据 |
| `ClearUserData` | — | Boolean | 清除保存的数据 |

### 昵称修改类（WXDenglu | Nickname）

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `UpdateNicknameToServer` | ServerURL, OpenID, NewNickname | — | 异步更新昵称到服务器 |
| `IsNicknameUpdateReady` | — | Boolean | 检查更新是否完成 |
| `GetNicknameUpdateResult` | — | Success, ErrorMessage | 获取更新结果 |

### 高级封装类（WXDenglu | HighLevel）— Timer 轮询版

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `StartWeChatLoginFlow` | ServerURL | — | 启动完整登录流程（需配合 Timer 轮询 GetLoginFlowResult） |
| `GetLoginFlowResult` | — | OpenID, Nickname, AvatarTexture, IsComplete, Success, ErrorMessage | 轮询获取流程状态 |
| `StartLoadUserDataFlow` | — | — | 启动加载用户数据流程 |
| `GetLoadedUserData` | — | OpenID, Nickname, AvatarTexture, IsReady, HasData | 轮询获取加载状态 |

### 超级简化类（WXDenglu | Simple）— 事件回调版，推荐

| 节点 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `WeChatLoginWithCallback` | ServerURL, OnComplete 委托 | — | **推荐**。一键完成登录全流程，回调自动触发 |
| `LoadUserDataWithCallback` | OnComplete 委托 | — | **推荐**。一键完成加载，回调自动触发 |

**`WeChatLoginWithCallback` 的 OnComplete 委托签名**：
```
FWeChatLoginCompleteDelegate:
  OpenID       (String)
  Nickname     (String)
  AvatarURL    (String)
  AvatarTexture (Texture2D)
  bSuccess     (Boolean)
  ErrorMessage (String)
```

**`LoadUserDataWithCallback` 的 OnComplete 委托签名**：
```
FLoadUserDataCompleteDelegate:
  OpenID        (String)
  Nickname      (String)
  AvatarTexture (Texture2D)
  bHasData      (Boolean)
```

---

## 5. 打包发布

### 5.1 Android 打包

1. **Project Settings > Plugins > Android**：
   - Package Name = `com.yourcompany.yourgame`（与 `WXDengluConfig.txt` 一致）
   - Minimum SDK ≥ 21
   - Target SDK ≥ 30（推荐）

2. **确认 keystore**：打包用的签名 keystore 必须与微信开放平台注册的一致。否则登录会报 -6 签名错误。

3. **File > Package Project > Android > Android (ASTC)**

4. **Gradle 自动完成**：
   - 读取 `WXDengluConfig.txt` 获取包名
   - 生成正确包路径的 `WXEntryActivity.java`
   - 设置 Manifest 中的 Activity name
   - 引入 WeChat SDK aar

5. **安装到手机测试**：用 adb 或直接安装 APK。

### 5.2 Windows Server 打包

如果你想把游戏打成 Windows 版（PC 端）：

1. **File > Package Project > Windows > Windows**
2. 微信登录功能在 Windows 上为**优雅降级**：
   - `LoginWithWeChat` 返回 false（PC 没有微信 SDK）
   - `IsWeChatInstalled` 返回 false
   - 不会闪退，不会崩溃
3. HTTP / JSON / SaveGame / 头像下载功能跨平台正常可用

> **注意**：Windows 版**不能**真登录微信。Windows 打包主要用于：
> - 测试 UI 布局和蓝图逻辑
> - 测试 SaveGame 加载/保存
> - 测试头像下载（给定 URL）
> - 服务器功能验证

### 5.3 Python 服务器部署（生产环境）

**生产环境推荐**：
- 把 `Content/Python/wechat_server.py` 部署到一台公网服务器（阿里云/腾讯云）
- 用 systemd / supervisor 守护进程
- 配置 HTTPS（用 nginx 反代 + Let's Encrypt）
- 设置环境变量 `WX_APP_ID` 和 `WX_APP_SECRET`（不要写进代码）
- 把 ServerURL 改成 `https://你的域名`

**开发环境**：直接本机跑 `python wechat_server.py`，手机和电脑同局域网即可。

---

## 6. 手机测试清单

打包到手机后，按此清单逐项测试：

### 基础功能测试

- [ ] **场景 1：正常登录**
  - 点击登录按钮 → 微信被拉起 → 点击确认授权 → 返回游戏 → 头像和昵称正确显示
  - 预期：Success = true，AvatarTexture 不为空，Nickname 正确

- [ ] **场景 2：取消授权**
  - 点击登录按钮 → 微信被拉起 → 点击返回/取消 → 返回游戏
  - 预期：Success = false，ErrorMessage = "User cancelled authorization"

- [ ] **场景 3：拒绝授权**
  - 点击登录按钮 → 微信被拉起 → 点击拒绝 → 返回游戏
  - 预期：Success = false，ErrorMessage = "User denied authorization"

- [ ] **场景 4：未安装微信**
  - 在未安装微信的手机上点击登录
  - 预期：Success = false，ErrorMessage = "Failed to start WeChat login. Check if WeChat is installed."

### 数据持久化测试

- [ ] **场景 5：保存 + 重启加载**
  - 登录成功 → 杀掉游戏进程 → 重新启动游戏 → Event Construct 调用 `LoadUserDataWithCallback`
  - 预期：HasData = true，头像和昵称从上次保存的数据恢复

- [ ] **场景 6：清除数据**
  - 调用 `ClearUserData` → 重启游戏 → `LoadUserDataWithCallback`
  - 预期：HasData = false

### 特殊字符测试

- [ ] **场景 7：昵称含特殊字符**
  - 把微信昵称改成含 `"` `\` emoji `😀` 中文 → 登录 → 检查显示
  - 预期：昵称正确显示，无乱码，无崩溃

- [ ] **场景 8：更新昵称**
  - 登录后调用 `UpdateNicknameToServer` 传一个含 emoji 的新昵称
  - 预期：服务器返回 success = true

### 稳定性测试

- [ ] **场景 9：重复点击登录**
  - 快速连续点击登录按钮 3 次
  - 预期：旧的登录流程被取消（回调 "Cancelled by new login request"），最后一次的流程正常完成，无崩溃

- [ ] **场景 10：登录超时**
  - 拉起微信后 60 秒不操作
  - 预期：ErrorMessage = "Login timed out - WeChat did not respond"，无 Timer 泄漏

- [ ] **场景 11：网络断开**
  - 登录授权成功后，授权完成返回游戏前断开 WiFi
  - 预期：ErrorMessage 提示网络错误，无崩溃

- [ ] **场景 12：服务器未启动**
  - 不启动 Python 服务器直接登录
  - 预期：30 秒后 ErrorMessage = "Network request failed - server unreachable or timeout"

### 签名错误测试（可选）

- [ ] **场景 13：签名不匹配**
  - 用与微信开放平台注册不一致的 keystore 打包 → 登录
  - 预期：ErrorMessage = "App signature mismatch — check keystore / App ID"（明确的 -6 错误提示）

---

## 7. 常见问题排查

### Q1: 登录拉起后立即返回，显示 "App signature mismatch"

**原因**：包名或签名证书与微信开放平台注册的不一致。

**排查清单**：
1. `Plugins/wxdenglu/WXDengluConfig.txt` 中的包名是否正确？
2. UE Project Settings > Android > Package Name 是否一致？
3. 打包用的 keystore 是否与开放平台注册的签名一致？
4. 微信开放平台后台的包名是否填对？

### Q2: 登录拉起微信后一直转圈，最后超时

**原因**：手机无法访问 Python 服务器。

**排查**：
1. 手机和电脑是否在同一局域网？
2. 电脑防火墙是否放行 8888 端口？
3. `InitializeWeChatLogin` 的 ServerURL 是否填的电脑局域网 IP（不是 127.0.0.1）？
4. 手机浏览器访问 `http://你的电脑IP:8888/health` 是否能打开？

### Q3: 头像下载失败，但登录成功

**原因**：手机网络无法访问微信头像 CDN。

**排查**：
1. 手机浏览器访问 `https://thirdwx.qlogo.cn` 是否能打开？
2. 检查 Android Manifest 是否有 `INTERNET` 权限（UPL 已自动添加）
3. 头像 URL 是否为空（部分微信账号可能没有头像）

### Q4: Python 服务器启动报错 "WX_APP_ID not set"

**原因**：环境变量未设置。

**解决**：
```cmd
set WX_APP_ID=wx你的appid
set WX_APP_SECRET=你的secret
python wechat_server.py
```
必须**先 set 再启动**，不能分两个命令窗口。

### Q5: 蓝图调用返回 "Please call InitializeWeChatLogin first"

**原因**：未先调用 `InitializeWeChatLogin`。

**解决**：在 GameMode 或 GameInstance 的 `Event Init` 中最先调用 `InitializeWeChatLogin(AppID, ServerURL)`。

### Q6: VS 编译报错 "unresolved external symbol EscapeJsonString"

**原因**：插件源码不完整或 Intermediate 缓存过期。

**解决**：
1. 删除 `Plugins/wxdenglu/Intermediate/` 目录
2. 删除项目 `Binaries/Win64/` 下的 WXDenglu 相关文件
3. 右键 .uproject > Generate Visual Studio project files
4. 重新打开 VS 解决方案编译

### Q7: Android 打包报错 "WXDenglu: Set your package name in ..."

**原因**：`WXDengluConfig.txt` 为空或只有注释。

**解决**：确保文件最后一行是真实包名（非 `#` 开头）：
```
com.yourcompany.yourgame
```

### Q8: UE5.5 编译警告 "CreateTransient deprecated"

**原因**：UE5.5 的 `UTexture2D::CreateTransient` API 有版本变化。

**现状**：插件已适配 UE5.5 的 5 参数版本 `CreateTransient(Width, Height, Format, Name, RawData)`。如仍报警告，确认你用的是 UE 5.5.0+，并删除 Intermediate 缓存重新编译。

### Q9: 微信昵称显示乱码

**原因**：早期版本未处理 JSON 字符串转义。

**现状**：v1.0.0 已新增 `EscapeJsonString` 纯函数，正确处理 `"` `\` 控制字符 emoji。确保你用的是最新版插件。

### Q10: 打包后 APK 体积很大

**原因**：可能包含了 PDB 调试符号。

**现状**：v1.0.0 已从发布包中剔除 PDB/EXP 文件。如仍体积大，检查是否启用了 Android ARM64 + ARMv7 双架构打包（可只保留 ARM64 减半体积）。

---

## 8. 安全注意事项

### 8.1 凭据安全

| 凭据 | 客户端？ | 服务端？ | 安全等级 |
|---|---|---|---|
| AppID | ✅ 蓝图传入 | ✅ 环境变量 | 公开信息，不敏感 |
| AppSecret | ❌ **绝不进客户端** | ✅ 环境变量 | **高敏感**，泄露后他人可冒充你的应用 |
| PackageName | ✅ WXDengluConfig.txt | ❌ | 公开信息 |

**你必须做的**：
1. **绝不**把 AppSecret 写进蓝图、Config、C++ 代码或任何会进 APK 的文件
2. AppSecret 只通过服务器环境变量传入：`set WX_APP_SECRET=xxx`
3. 生产环境用 HTTPS 反代 Python 服务器，避免明文传输
4. 定期在微信开放平台轮换 AppSecret

### 8.2 服务器安全

- 开发环境：局域网内明文 HTTP 可接受
- 生产环境：**必须 HTTPS**（用 nginx 反代 + SSL 证书）
- 建议加 IP 白名单或简单 token 鉴权，防止陌生人调用你的服务器
- Python 服务器不要以 root 运行

### 8.3 用户数据安全

- OpenID 是用户唯一标识，可安全存储和传输
- 昵称/头像是用户公开信息，可本地缓存
- 本地 SaveGame 数据未加密，如需加密请自行在蓝图层加 AES
- 不要把 OpenID 打印到屏幕日志（生产环境）

---

## 9. 技术特性

### 9.1 稳定性保障

- **GC 安全**：所有 `UTexture2D*` 用 `TStrongObjectPtr` 持有，防止垃圾回收导致闪退
- **超时保护**：60 秒登录超时，防止 Timer 永久泄漏
- **并发保护**：重复调用登录时自动取消旧流程，回调 "Cancelled"
- **原子文件写入**：Java 端 temp + rename 防止半写数据被读到
- **优雅降级**：Windows 平台登录功能返回 false 不闪退，其他功能正常

### 9.2 性能优化

- **文件读取优化**：每次轮询 1 次文件读（旧版 9 次）
- **预扫描快路径**：`EscapeJsonString` 对纯 ASCII 无特殊字符的字符串零拷贝返回
- **单次内存预分配**：HTTP 响应处理避免多次 FString 重分配
- **异步头像下载**：不阻塞游戏线程

### 9.3 兼容性

- **UE5.5 源码版**：Build.cs 无版本锁定，`CreateTransient` 用 5 参数版本
- **Android**：Minimum SDK 21+，支持 ARM64 + ARMv7
- **Windows**：Server 优雅降级，HTTP/JSON/SaveGame/头像下载跨平台可用
- **iOS**：当前版本暂不支持 iOS 登录（有占位代码预留）

### 9.4 自动化测试

插件内置 7 个自动化测试（UE Session Frontend > Automation 可运行）：

| 测试名 | 验证内容 |
|---|---|
| `WXDenglu.Timeout.IsLoginTimedOut` | 超时边界（30/59.9/60/61 秒） |
| `WXDenglu.Error.ClassifyAuthError` | 错误分类（cancelled/denied/signature/unknown） |
| `WXDenglu.Error.AuthErrorToMessage` | 错误消息映射 |
| `WXDenglu.World.FindActiveGameWorld` | World 查找不崩溃 |
| `WXDenglu.Config.InitializeWeChatLogin` | 初始化标记 |
| `WXDenglu.Json.EscapeJsonString` | JSON 转义 14 用例（含中文/emoji/控制字符） |
| `WXDenglu.Template.Integrity` | Android 模板完整性（防 -6 分支被误删） |

**运行方式**：UE 编辑器 > Window > Developer Tools > Session Frontend > Automation > 勾选 WXDenglu 分类 > Start Tests

---

## 文件结构

```
Plugins/wxdenglu/
├── WXDenglu.uplugin              # 插件描述
├── WXDengluConfig.txt             # ★ 你填包名的地方
├── Tutorial_CN.md                 # 本文件
├── Usage_Guide.md                 # 英文使用指南
├── Source/WXDenglu/
│   ├── WXDenglu.Build.cs          # 构建配置
│   ├── WXDenglu_UPL.xml           # Android UPL（Gradle 自动生成 Java）
│   ├── Public/
│   │   ├── WXDenglu.h
│   │   ├── WXDengluBPLibrary.h    # 蓝图 API 声明
│   │   ├── WXDengluHelpers.h      # 辅助函数（含 EscapeJsonString）
│   │   └── WXUserDataSave.h
│   └── Private/
│       ├── WXDenglu.cpp
│       ├── WXDengluBPLibrary.cpp  # 主实现
│       ├── WXDengluHelpers.cpp    # 辅助函数实现
│       ├── WXUserDataSave.cpp
│       └── WXDengluTests.cpp      # 自动化测试（7 个）
├── Source/ThirdParty/Android/
│   ├── wechat-sdk-android-6.8.34.aar   # 微信 SDK
│   └── WXEntryActivity.java            # ★ Gradle 模板（含 __PACKAGE_NAME__ 占位符）
├── Content/Python/
│   └── wechat_server.py                # Python 服务器
├── Config/
│   └── FilterPlugin.ini                 # 插件分发过滤
└── Resources/
    └── Icon128.png                      # 插件图标
```

---

## 技术支持

如遇到本教程未覆盖的问题：
1. 先看 [常见问题排查](#7-常见问题排查)
2. 检查 UE Output Log（Window > Developer Tools > Output Log），过滤 `WXDenglu` 关键字
3. 检查 Python 服务器控制台输出
4. 检查 Android logcat：`adb logcat -s WX_DEBUG WXDenglu`
5. 提供 UE 版本、Android 版本、微信版本、手机型号、完整错误信息

---

**祝你上架顺利！**
