【膜结构车棚 & 电动推拉棚 AI 短视频制作技能（canopy-ai-video）安装说明】

1. 解压后，将整个 `canopy-ai-video` 文件夹放到 Antigravity 全局技能目录：
   - Windows：C:\Users\<你的用户名>\.gemini\config\skills\canopy-ai-video\
   - macOS / Linux：~/.gemini/config/skills/canopy-ai-video/

2. 确保目录里能直接看到：
   .../skills/canopy-ai-video/SKILL.md
   .../skills/canopy-ai-video/references/prompt-templates.md

3. 使用方式（重启或新开一个 Antigravity 对话即可自动生效）：
   - 直接把工地成品图或实拍视频发给 AI，说一句：
     “按 canopy-ai-video 技能帮我做一个 9:16 竖屏施工讲解视频（用 2-2-3-3 节奏 / 或 14 秒完整版）”
   - AI 会自动帮你生成像素对齐关键帧 → 登录豆包生成 → 抽帧质检 → 用 ffmpeg 去水印导出 1080P 可发布成片。
   - 提示：电脑上需提前安装 ffmpeg（Windows 可用 `winget install Gyan.FFmpeg` 一键安装）。
