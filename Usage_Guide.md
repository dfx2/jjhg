# WXDenglu WeChat Login Plugin — Usage Guide

> **Version**: 1.0.2 | **UE**: 5.4 | **Platforms**: Android (real-device login) + Windows (server + graceful degradation)

This guide takes you from zero to working WeChat login on a mobile device. Follow the steps in order.

---

## ⚠ Before You Start (Required)

**You MUST complete these BEFORE using this plugin. Without them, nothing will work.**

### Register on WeChat Open Platform

1. Go to **[WeChat Open Platform](https://open.weixin.qq.com)**
2. Register a developer account (requires Chinese ID or business license)
3. Create a **Mobile Application** and submit for review
4. After approval, you will get:
   - **AppID** — starts with `wx`, looks like `wx0123456789abcdef`
   - **AppSecret** — a long hex string, **keep this secret!**
5. Register your Android **package name** and **signing certificate fingerprint** on the platform

> ⚠ **Without AppID and AppSecret, the plugin cannot work. There is no way around this.**

---

## Table of Contents

| # | Section |
|---|---|
| 1 | What You Need |
| 2 | Configuration |
| 3 | Blueprint Wiring |
| 4 | All Blueprint Nodes |
| 5 | Packaging |
| 6 | Testing Checklist |
| 7 | Troubleshooting |
| 8 | Security |

---

## 1. What You Need

| Item | What It Is | Where to Get | Notes |
|---|---|---|---|
| **AppID** | WeChat Open Platform App ID | [WeChat Open Platform](https://open.weixin.qq.com) → App Details | Public info, safe to put in client |
| **AppSecret** | WeChat Open Platform App Secret | Same as above → AppSecret | **NEVER put in APK!** Server only. |
| **PackageName** | Android package name | UE: Project Settings > Android > Package Name | Must match WeChat Open Platform registration exactly |

> ⚠ **Package name consistency is the #1 pitfall.** The package name in WeChat Open Platform, `WXDengluConfig.txt`, and UE Project Settings must all be identical. The APK signing keystore must also match the registered fingerprint.

---

## 2. Configuration

### Step 1: Set Package Name

Edit `Plugins/wxdenglu/WXDengluConfig.txt`. Replace the last line with your package name:

```
# WXDenglu Plugin Configuration
# Fill in your Android package name (must match Project Settings > Android > Package Name)
# Example: com.yourcompany.yourgame
com.yourcompany.yourgame
```

> Lines starting with `#` are comments, ignored by Gradle. Only one line — the real package name — is needed.

---

### Step 2: Configure and Start Python Server

The Python server exchanges the WeChat auth code for user info (OpenID, nickname, avatar). **It must run on a machine accessible by your phone** (same LAN for testing, public IP for production).

#### 2a. Install Python

- Download Python 3.7+ from [python.org](https://www.python.org/downloads/)
- During installation, check **"Add Python to PATH"**
- After installation, open Command Prompt (cmd) and install dependencies:

```cmd
pip install flask requests
```

#### 2b. Configure with Notepad ⭐

The easiest way — no command-line skills needed.

1. **Open `wechat_server.py` in Notepad**
   - Right-click the file → "Open with" → Notepad
   - Or drag the file into a Notepad window

2. **Find the CONFIGURATION section at the top** (around line 42–52):

```python
# ============================================================
#  CONFIGURATION — EDIT THESE VALUES (open in Notepad)
# ============================================================
# ⚠ You MUST register at https://open.weixin.qq.com to get these!

_CONFIG_APP_ID = "wx_your_appid_here"       # Replace with your WeChat AppID
_CONFIG_APP_SECRET = "your_app_secret_here"  # Replace with your WeChat AppSecret
_CONFIG_SERVER_HOST = "0.0.0.0"              # Server host (change to your LAN IP for mobile testing)
_CONFIG_SERVER_PORT = 8888                   # Server port
```

3. **Replace the placeholder values**:

| Variable | Replace With | Example |
|---|---|---|
| `_CONFIG_APP_ID` | Your WeChat AppID | `"wx0123456789abcdef"` |
| `_CONFIG_APP_SECRET` | Your WeChat AppSecret | `"a1b2c3d4e5f6..."` |
| `_CONFIG_SERVER_HOST` | Your computer's LAN IP | `"192.168.1.100"` |

> **Finding your LAN IP**:
> - Windows: Open cmd → type `ipconfig` → look for "IPv4 Address"
> - If testing on the same computer: leave as `"0.0.0.0"`
> - For mobile testing: use your LAN IP (e.g. `"192.168.1.100"`)

4. **Save the file** (Ctrl+S in Notepad)

After editing, it should look like:

```python
_CONFIG_APP_ID = "wx0123456789abcdef"        # Your WeChat AppID
_CONFIG_APP_SECRET = "a1b2c3d4e5f6a7b8c9d0"  # Your WeChat AppSecret
_CONFIG_SERVER_HOST = "192.168.1.100"         # Your LAN IP
_CONFIG_SERVER_PORT = 8888                    # Server port
```

#### 2c. Start the Server

**Method 1 — Double-click (easiest)**:
Just double-click `wechat_server.py`. A console window will open.

**Method 2 — Command line**:
```cmd
cd "C:\YourProject\Plugins\wxdenglu\Content/Python"
python wechat_server.py
```

If successful, you will see:
```
============================================================
  WeChat Login Server for UE5
============================================================
  App ID  : wx0123456789...
  Host    : 192.168.1.100
  Port    : 8888
  URL     : http://192.168.1.100:8888
============================================================
  Endpoints:
    POST /wechat/login          - Exchange code for user info
    GET  /wechat/get_result     - Get cached result
    POST /wechat/update_nickname - Update nickname
    GET  /health                - Health check
============================================================
```

> ⚠ **Keep this window open!** Closing it stops the server.

#### 2d. Verify Server is Reachable

On your phone, open a browser and visit:
```
http://YOUR_COMPUTER_IP:8888/health
```
e.g. `http://192.168.1.100:8888/health`

If you see a JSON response with `"status": "ok"`, the server is working.

> **If the phone cannot reach the server:**
> - Make sure phone and computer are on the **same WiFi/LAN**
> - Check Windows Firewall allows port 8888
> - Try pinging the computer from the phone

#### Server Endpoints (auto-provided, no configuration needed)

| Endpoint | Method | Purpose |
|---|---|---|
| `/wechat/login` | POST | Exchange auth code for user info |
| `/wechat/get_result` | GET | Get last login result |
| `/wechat/update_nickname` | POST | Update nickname |
| `/health` | GET | Health check |

---

### Step 3: Blueprint Configuration

In UE Editor, open your main Blueprint (recommended: GameMode or GameInstance `Event Init`).

#### Node 1: Initialize (must be called first, only once)

```
Event: Event Init
  → InitializeWeChatLogin
      AppID = "wx_your_appid"
      ServerURL = "http://192.168.1.100:8888"   ← Your server URL
```

> `InitializeWeChatLogin` must be called once before any other WXDenglu node. It caches AppID and ServerURL for subsequent nodes.

#### Node 2: Login Button (callback version, recommended)

```
Button OnClicked
  → WeChatLoginWithCallback
      ServerURL = ""   ← Empty = use the URL from InitializeWeChatLogin
      OnComplete → Event Dispatcher (auto-triggered)
         ├─ OpenID (String)
         ├─ Nickname (String)
         ├─ AvatarURL (String)
         ├─ AvatarTexture (Texture2D)
         ├─ Success (Boolean)
         └─ ErrorMessage (String)
```

In the `OnComplete` event:
- `Success = true` → Use `SetBrushFromTexture` for avatar, `SetText` for nickname
- `Success = false` → Show error with `ErrorMessage`

#### Node 3: Load Saved User on Startup

```
Event: Event Construct (or UI init)
  → LoadUserDataWithCallback
      OnComplete → Event Dispatcher
         ├─ OpenID (String)
         ├─ Nickname (String)
         ├─ AvatarTexture (Texture2D)
         └─ HasData (Boolean)
```

- `HasData = true` → Show avatar and nickname (restored from last session)
- `HasData = false` → Show login button

---

## 3. Blueprint Wiring

### GameMode / GameInstance Event Init

```
[Event Init]
    │
    ├──→ [InitializeWeChatLogin]
    │        AppID:    "wx_your_appid"
    │        ServerURL: "http://192.168.1.100:8888"
    │
    └──→ [LoadUserDataWithCallback]
             OnComplete ──→ [Branch HasData?]
                              True  ──→ [SetBrushFromTexture] + [SetText]
                              False ──→ (Show login button)
```

### Login Button

```
[LoginButton OnClicked]
    │
    └──→ [WeChatLoginWithCallback]
             ServerURL: ""   (empty = use init value)
             OnComplete ──→ [Branch Success?]
                              True  ──→ [SetBrushFromTexture] (Image, AvatarTexture)
                                       + [SetText] (TextBlock, Nickname)
                                       + [SaveUserData] (OpenID, Nickname, AvatarURL)
                              False ──→ [PrintString] ErrorMessage
```

### Nickname Change

```
[ChangeNicknameButton OnClicked]
    │
    └──→ [UpdateNicknameToServer]
             ServerURL: ""   (empty = use init value)
             OpenID:    (from saved login result)
             NewNickname: (user input)
             │
             └── Timer 0.5s poll [IsNicknameUpdateReady]
                    True  ──→ [GetNicknameUpdateResult]
                             + [ClearTimer]
                             + [Branch Success?]
                                  True  ──→ Update local display
                                  False ──→ Show error
```

---

## 4. All Blueprint Nodes

### Config (WXDenglu | Config)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `InitializeWeChatLogin` | AppID, ServerURL | — | **Must call first, once.** Caches config. |
| `IsWeChatInitialized` | — | Boolean | Check if initialized |

### Login (WXDenglu | Login)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `LoginWithWeChat` | — | Boolean | Launch WeChat auth only (no server). Returns whether launch succeeded. |
| `IsWeChatInstalled` | — | Boolean | Check if WeChat is installed (Android only) |
| `GetWeChatAuthResult` | — | Code, Success, ErrorMessage | Get auth result (requires polling) |
| `ResetWeChatState` | — | — | Reset WeChat state, clear cache |

### Server (WXDenglu | Server)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `GetUserInfoFromServer` | ServerURL, Code | — | Async request: exchange code for user info |
| `GetLastLoginResult` | — | OpenID, Nickname, AvatarPath, Success, ErrorMessage | Get last server result |
| `IsLoginResultReady` | — | Boolean | Check if server request is done |

### Avatar (WXDenglu | Avatar)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `DownloadAvatarImage` | AvatarURL | — | Async download avatar |
| `IsAvatarDownloadReady` | — | Boolean | Check if download complete |
| `GetDownloadedAvatarTexture` | — | Texture2D | Get downloaded texture |
| `GetAvatarDownloadError` | — | ErrorMessage | Get download error |

### Data (WXDenglu | Data)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `SaveUserData` | OpenID, Nickname, AvatarURL | Boolean | Save to local SaveGame |
| `LoadUserData` | — | OpenID, Nickname, AvatarURL, Boolean | Load local data |
| `HasSavedUserData` | — | Boolean | Check if saved data exists |
| `ClearUserData` | — | Boolean | Clear saved data |

### Nickname (WXDenglu | Nickname)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `UpdateNicknameToServer` | ServerURL, OpenID, NewNickname | — | Async update nickname |
| `IsNicknameUpdateReady` | — | Boolean | Check if update done |
| `GetNicknameUpdateResult` | — | Success, ErrorMessage | Get update result |

### High-Level — Timer Polling (WXDenglu | HighLevel)

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `StartWeChatLoginFlow` | ServerURL | — | Start full login flow (pair with Timer + GetLoginFlowResult) |
| `GetLoginFlowResult` | — | OpenID, Nickname, AvatarTexture, IsComplete, Success, ErrorMessage | Poll flow status |
| `StartLoadUserDataFlow` | — | — | Start load flow |
| `GetLoadedUserData` | — | OpenID, Nickname, AvatarTexture, IsReady, HasData | Poll load status |

### Simple — Event Callback (Recommended) ⭐

| Node | Parameters | Returns | Description |
|---|---|---|---|
| `WeChatLoginWithCallback` | ServerURL, OnComplete delegate | — | **One node does it all.** Auto-triggers callback. |
| `LoadUserDataWithCallback` | OnComplete delegate | — | **One node does it all.** Auto-triggers callback. |

**`WeChatLoginWithCallback` OnComplete delegate signature**:
```
FWeChatLoginCompleteDelegate:
  OpenID        (String)
  Nickname      (String)
  AvatarURL     (String)
  AvatarTexture (Texture2D)
  bSuccess      (Boolean)
  ErrorMessage  (String)
```

**`LoadUserDataWithCallback` OnComplete delegate signature**:
```
FLoadUserDataCompleteDelegate:
  OpenID        (String)
  Nickname      (String)
  AvatarTexture (Texture2D)
  bHasData      (Boolean)
```

---

## 5. Packaging

### 5.1 Android Packaging

1. **Project Settings > Android**:
   - Package Name = same as `WXDengluConfig.txt`
   - Minimum SDK ≥ 21
   - Target SDK ≥ 30 (recommended)

2. **Verify keystore**: The signing keystore MUST match WeChat Open Platform registration, or you get error -6.

3. **File > Package Project > Android > Android (ASTC)**

4. **Gradle auto-configures**:
   - Reads `WXDengluConfig.txt` for package name
   - Generates `WXEntryActivity.java` with correct path
   - Inserts WeChat SDK aar

5. **Install APK on phone and test**

### 5.2 Windows Packaging

If you want to package a Windows build:

1. **File > Package Project > Windows > Windows**
2. WeChat login on Windows is **graceful degradation**:
   - `LoginWithWeChat` returns false (no WeChat SDK on PC)
   - `IsWeChatInstalled` returns false
   - No crash, no freeze
3. HTTP / JSON / SaveGame / Avatar download work cross-platform

> Windows build is useful for: UI testing, SaveGame testing, avatar download testing, server validation. It **cannot** perform real WeChat login.

### 5.3 Production Server Deployment

**Production recommendations**:
- Deploy `wechat_server.py` to a cloud server (Alibaba Cloud / Tencent Cloud)
- Use systemd or supervisor to keep it running
- Configure HTTPS via nginx reverse proxy + Let's Encrypt
- For production, use environment variables instead of editing the file:
  ```bash
  export WX_APP_ID=wx_your_appid
  export WX_APP_SECRET=your_secret
  ```
- Change ServerURL in Blueprint to `https://yourdomain.com`

---

## 6. Testing Checklist

After packaging to phone, test every scenario:

### Basic Function

- [ ] **Scenario 1: Normal Login**
  - Tap login → WeChat launches → Confirm auth → Return to game → Avatar and nickname display correctly
  - Expected: Success = true, AvatarTexture not null, Nickname correct

- [ ] **Scenario 2: Cancel Auth**
  - Tap login → WeChat launches → Press back/cancel → Return to game
  - Expected: Success = false, ErrorMessage = "User cancelled authorization"

- [ ] **Scenario 3: Deny Auth**
  - Tap login → WeChat launches → Deny → Return to game
  - Expected: Success = false, ErrorMessage = "User denied authorization"

- [ ] **Scenario 4: WeChat Not Installed**
  - Tap login on a phone without WeChat
  - Expected: Success = false, ErrorMessage = "Failed to start WeChat login"

### Data Persistence

- [ ] **Scenario 5: Save + Restart**
  - Login → Kill app → Restart → Event Construct calls `LoadUserDataWithCallback`
  - Expected: HasData = true, avatar and nickname restored

- [ ] **Scenario 6: Clear Data**
  - Call `ClearUserData` → Restart → `LoadUserDataWithCallback` → HasData = false

### Special Characters

- [ ] **Scenario 7: Nickname with Emoji**
  - Set WeChat nickname to include `"` `\` emoji `😀` Chinese → Login → Check display
  - Expected: No garbled text, no crash

- [ ] **Scenario 8: Update Nickname**
  - After login, call `UpdateNicknameToServer` with emoji nickname → Server returns success = true

### Stability

- [ ] **Scenario 9: Rapid Taps**
  - Tap login button 3 times quickly
  - Expected: Old flow cancelled, last flow completes normally, no crash

- [ ] **Scenario 10: Login Timeout**
  - Launch WeChat → Wait 60 seconds without action
  - Expected: ErrorMessage = "Login timed out", no Timer leak

- [ ] **Scenario 11: Network Loss**
  - Get auth code → Disconnect WiFi before server call → Error message, no crash

- [ ] **Scenario 12: Server Not Running**
  - Login without starting Python server
  - Expected: ErrorMessage = "Network request failed - server unreachable"

### Signature (Optional)

- [ ] **Scenario 13: Signature Mismatch**
  - Package with wrong keystore → Login → ErrorMessage = "App signature mismatch"

---

## 7. Troubleshooting

### Q1: Login returns immediately with "App signature mismatch"

**Cause**: Package name or signing certificate does not match WeChat Open Platform registration.

**Check**:
1. Is `WXDengluConfig.txt` package name correct?
2. UE Project Settings > Android > Package Name matches?
3. APK keystore matches registered fingerprint?
4. WeChat Open Platform backend has correct package name?

### Q2: WeChat launches, spins forever, then times out

**Cause**: Phone cannot reach Python server.

**Check**:
1. Phone and computer on same LAN?
2. Firewall allowing port 8888?
3. ServerURL uses LAN IP (not 127.0.0.1)?
4. Can phone browser open `http://YOUR_IP:8888/health`?

### Q3: Avatar download fails but login succeeds

**Cause**: Phone cannot reach WeChat avatar CDN.

**Check**:
1. Can phone access `https://thirdwx.qlogo.cn`?
2. Android Manifest has INTERNET permission? (UPL auto-adds it)
3. Avatar URL might be empty (some WeChat accounts have no avatar)

### Q4: Server says "APP_ID not configured"

**Cause**: You didn't edit `wechat_server.py`.

**Fix**:
1. Open `wechat_server.py` in Notepad
2. Find the CONFIGURATION section at the top
3. Replace `wx_your_appid_here` with your real AppID
4. Replace `your_app_secret_here` with your real AppSecret
5. Save and restart the server

### Q5: "Please call InitializeWeChatLogin first"

**Cause**: `InitializeWeChatLogin` was not called.

**Fix**: In GameMode or GameInstance `Event Init`, call `InitializeWeChatLogin(AppID, ServerURL)` first.

### Q6: Python not found / pip not recognized

**Cause**: Python not installed or not added to PATH.

**Fix**:
1. Download Python from [python.org](https://www.python.org/downloads/)
2. During install, check **"Add Python to PATH"**
3. Restart cmd and try again

### Q7: APK size is too large

**Check**: Are you building for both ARM64 and ARMv7? Keep only ARM64 to halve size.

---

## 8. Security

### Credential Safety

| Credential | Client | Server | Risk |
|---|---|---|---|
| AppID | ✅ Blueprint | ✅ Config file | Public info, not sensitive |
| AppSecret | ❌ **NEVER in APK** | ✅ Config file | **Highly sensitive** — leak = anyone can impersonate your app |
| PackageName | ✅ `WXDengluConfig.txt` | ❌ | Public info |

**You MUST**:
1. **NEVER** write AppSecret in Blueprint, Config, C++ code, or any file that enters the APK
2. In `wechat_server.py`, AppSecret stays in the file — this file should NEVER be distributed with your game
3. For production: use environment variables OR deploy behind HTTPS

### Server Security

- Development: LAN HTTP is acceptable
- Production: **HTTPS required** (nginx + SSL)
- Consider IP whitelist or token auth
- Do NOT run Python server as root

### User Data

- OpenID is a safe unique identifier — it's not the WeChat account number
- Nickname and avatar are public info, safe to cache
- Local SaveGame data is **not encrypted** — add AES in Blueprint if needed

---

## Plugin File Structure

```
Plugins/wxdenglu/
├── WXDenglu.uplugin              # Plugin descriptor
├── WXDengluConfig.txt             # ★ Edit this: your package name
├── Tutorial_CN.md                 # Chinese tutorial
├── Usage_Guide.md                 # This file
├── Source/WXDenglu/               # C++ source
├── Source/ThirdParty/Android/     # Android WeChat SDK integration
├── Content/Python/
│   └── wechat_server.py           # ★ Edit this in Notepad: AppID + AppSecret + IP
├── Config/                        # Plugin configuration
└── Resources/                     # Plugin resources
```

---

## Support

If you encounter issues not covered above:
1. Check [Troubleshooting](#7-troubleshooting) first
2. Check UE Output Log (Window > Developer Tools > Output Log), filter `WXDenglu`
3. Check Python server console output
4. Check Android logcat: `adb logcat -s WX_DEBUG WXDenglu`
5. Provide: UE version, Android version, WeChat version, phone model, full error message

---

**Good luck with your Fab listing!**
