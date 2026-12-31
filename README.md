# Starlight Themes (Gemini & 宵宫) for Antigravity

<p align="center">
  <img src="assets/logo.svg" alt="Starlight Themes Logo" width="84" />
</p>

<p align="center">
  <a href="#-中文说明">中文说明</a> · <a href="#-english">English</a>
</p>

> 一套专为 **Google Antigravity** 打造的深色模式高清壁纸主题插件，内置 **3 套深色高定主题**（2 套 Gemini 拟人星夜主题 + 1 套《原神》宵宫雨夜主题）。  
> 全套壁纸采用 **2.5K 原生高品 WebP（`q=98`–`q=100`）**，搭配 **64% 羽化阅读玻璃幕** 与轻盈动态 SVG 阅读栏边饰（支持 `prefers-reduced-motion`），在保持壁纸通透清晰的同时确保正文与代码高对比度易读。

---

## 中文说明

### 主题一览

| 主题名称 | Theme ID | 主色调 | 壁纸与阅读优化 |
| :--- | :--- | :--- | :--- |
| **Gemini · 星辉双剑** | `gemini-starblade` | 深星海蓝 `#080c1a` / 星辉蓝 `#7cb0ff` | 16:9 原生 2.5K 双剑立绘（对话页 `0.85` 清晰度）+ 64% 羽化深色阅读玻璃幕 & 四芒星动态边饰 |
| **Gemini · 紫夜满月** | `gemini-moonlit` | 暮紫星空 `#0d0a1b` / 丁香紫 `#be9fff` | 16:9 原生 2.5K 满月立绘（对话页 `0.85` 清晰度）+ 64% 羽化深色阅读玻璃幕 & 新月星光动态边饰 |
| **宵宫 · 琉焰华舞** | `yoimiya-dark` | 烟熏雾蓝 `#111621` / 暖焰橘 `#f0805c` | 雾蓝逆光首页 + 银蓝雨夜透明伞对话页（左侧柔暗渐晕，`0.54`）+ 银蓝雨丝星尘动态边饰 |

### 预览图

#### 1. Gemini · 星辉双剑 (`gemini-starblade`)
![Gemini Starblade Preview](assets/starblade-uhd.webp)

#### 2. Gemini · 紫夜满月 (`gemini-moonlit`)
![Gemini Moonlit Preview](assets/moonlit-uhd.webp)

#### 3. 宵宫 · 琉焰华舞 (`yoimiya-dark`)
| 首页壁纸 (Home) | 对话页壁纸 (Chat) |
| :---: | :---: |
| ![Yoimiya Home](assets/yoimiya-home-dark.webp) | ![Yoimiya Chat](assets/yoimiya-chat-dark.webp) |

### 安装方法

#### 方式一：命令行一键安装（已安装 `agy` CLI）

```bash
agy plugin install https://github.com/jiuse1/antigravity-starlight-themes
```

#### 方式二：手动下载安装（推荐，无需命令行）

1. 在本仓库右侧 **Releases** 页面下载 `antigravity-starlight-themes-v3.0.0.zip`（或点击页面绿色按钮 **Code → Download ZIP**）。
2. 解压后，将包含 `plugin.json` 的文件夹重命名为 `antigravity-starlight-themes`，放到 Antigravity 全局插件目录中：
   - **Windows**：`C:\Users\<你的用户名>\.gemini\config\plugins\antigravity-starlight-themes\`
   - **macOS / Linux**：`~/.gemini/config/plugins/antigravity-starlight-themes/`
   - *确认路径正确：文件夹内第一层就能直接看到 `plugin.json`、`themes/` 和 `assets/`（不要多套一层目录）。*
3. 打开或重启 Antigravity，在左侧 **插件（Plugins）** 中找到 **Starlight Themes (Gemini & 宵宫)**，点击任意主题卡片右侧的 **应用（Apply）** 即可切换；也可随时在 **设置 → 外观 → 预设（Settings > Appearance > Preset）** 中自由切换或还原为 `Default`。

### 常见问题（Windows 用户必看）

- **只生效了配色，壁纸没有显示？**  
  如果你曾经把 `C:\Users\<用户名>\.gemini` 做成了指向 D 盘等其他盘符的目录联接（Junction / Symlink），Antigravity 的壁纸路径安全校验会因为真实路径跨目录而静默拦截壁纸。保持 `C:\Users\<用户名>\.gemini\config` 为 `C:` 盘真实文件夹（仅约几 MB），即可 100% 正常显示高清壁纸。

### 版权与免责声明

- 本插件中的配色方案、`plugin.json` 清单及动态 SVG 阅读栏边饰采用 MIT 协议开源。
- 角色壁纸素材属于**粉丝同人二创作品**（其中“宵宫 / Yoimiya”角色版权归属米哈游 HoYoverse《原神》所有；Gemini 拟人形象为同人二次创作），**仅供个人学习、交流与桌面端界面美化，严禁用于任何商业用途或二次售卖**。如涉及侵权请联系作者删除。

---

## English

A curated **Dark Mode** UI theme pack for **Google Antigravity**, bundling 3 crisp high-resolution themes (`2.5K` `q=98–100` WebP wallpapers + feathered 64% dark reading-glass `chatColumn` SVG overlays with `prefers-reduced-motion` support):

1. **Gemini · Starblade (`gemini-starblade`)** — Deep stellar navy `#080c1a`, 16:9 2.5K wallpaper (`0.85` chat opacity) with feathered reading glass and animated four-point star accents.
2. **Gemini · Moonlit (`gemini-moonlit`)** — Twilight indigo `#0d0a1b`, 16:9 2.5K full-moon wallpaper (`0.85` chat opacity) with feathered reading glass and crescent starlight accents.
3. **Yoimiya · Lantern Flame (`yoimiya-dark`)** — Misty slate-indigo `#111621` & warm ember `#f0805c`, backlit lantern home wallpaper + moonlit rain chat wallpaper (`0.54` opacity) with animated silver-rain accents.

### Installation

**Option A — Antigravity CLI:**

```bash
agy plugin install https://github.com/jiuse1/antigravity-starlight-themes
```

**Option B — Manual Install (No CLI Required):**

1. Download `antigravity-starlight-themes-v3.0.0.zip` from **Releases** (or **Code → Download ZIP**).
2. Extract so that `plugin.json`, `themes/`, and `assets/` sit directly inside:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\antigravity-starlight-themes\`
   - **macOS / Linux:** `~/.gemini/config/plugins/antigravity-starlight-themes/`
3. Restart or refresh Antigravity, open **Plugins → Starlight Themes (Gemini & 宵宫)**, and click **Apply** on any of the 3 themes (or switch anytime under **Settings → Appearance → Preset**).

> **Windows Note:** If `%USERPROFILE%\.gemini` is an NTFS junction/symlink pointing to another drive, Antigravity's wallpaper realpath containment check will drop local wallpaper images. Keep `%USERPROFILE%\.gemini\config` as a real directory to ensure wallpapers load properly.

### License & Fan-Art Disclaimer

- The theme manifests, color/syntax palettes, and custom SVG UI overlays are released under the **MIT License** (see [LICENSE](LICENSE)).
- Character wallpaper illustrations are **non-commercial fan-derivative works** (Yoimiya is the intellectual property of HoYoverse / *Genshin Impact*; Gemini avatar illustrations are fan art). They are shared strictly for personal, non-commercial UI customization.
