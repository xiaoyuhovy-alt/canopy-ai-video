# canopy-ai-video

**膜结构车棚、路口遮阳棚、厂房过道半空悬架电动推拉棚** 9:16 抖音竖屏 AI 施工与讲解短视频全流程制作技能（Antigravity Skill）。

## 核心内容
- [`SKILL.md`](./SKILL.md)：完整工程铁律、防穿帮清单、2-2-3-3 抖音黄金节奏、6 步 SOP 及 `ffmpeg` 去水印/拼接导出命令
- [`references/prompt-templates.md`](./references/prompt-templates.md)：4 套实测防变形提示词模板（2-2-3-3 爆款版、14 秒完整版、悬挑车棚、厂房半空电动推拉棚）
- [`安装与使用说明.txt`](./安装与使用说明.txt)：同事 1 分钟上手指南

---

## 安装与多设备同步（推荐 Git 方式）

### 1. 首次安装（克隆到 Antigravity 全局技能目录）
**Windows (PowerShell)：**
```powershell
git clone https://github.com/xiaoyuhovy-alt/canopy-ai-video.git "$env:USERPROFILE\.gemini\config\skills\canopy-ai-video"
```

**macOS / Linux：**
```bash
git clone https://github.com/xiaoyuhovy-alt/canopy-ai-video.git ~/.gemini/config/skills/canopy-ai-video
```

### 2. 后续升级一键同步（1 秒更新到最新版）
每次仓库更新规则或新提示词后，在技能目录执行：
```powershell
cd "$env:USERPROFILE\.gemini\config\skills\canopy-ai-video"
git pull
```

### 3. 前置工具
- 本地去水印与拼接导出需安装 `ffmpeg`（Windows 可直接运行 `winget install Gyan.FFmpeg`）。
