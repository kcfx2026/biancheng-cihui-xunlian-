# 科创繁星 · 编程词汇训练

面向 K-12 编程/机器人学生的词汇训练网页，纯静态、零依赖、单文件，可直接部署到 GitHub Pages、Netlify 或任意静态服务器。

## 功能

- **84 个编程词汇**：Scratch、Python、算法思维、机器人硬件、数学图形五大分类，含中文释义、音标、例句提示和图标。
- **词汇卡片**：翻卡记忆，按「不会 / 模糊 / 认识」三档记录掌握度；优先级自动把不熟的词排到前面。
- **闯关测验**：10 / 20 / 30 题，支持「看英文选中文」「看中文选英文」「混合」三种出题方向，即时判分与解析。
- **错题本**：答错或标记为「不会」的词自动进入，可重练、可移除。
- **词汇表**：关键词搜索 + 分类筛选，掌握状态一目了然。
- **发音**：调用浏览器 SpeechSynthesis 朗读英文单词，无需下载音频。
- **进度保存**：学习数据存在浏览器 localStorage，含已掌握数、待复习数、连续天数、今日目标、测验次数。
- **响应式**：手机优先，桌面端自动扩展为四列卡片。

## 文件

- `index.html`：完整应用（HTML + CSS + JS 全部内联），36 KB。
- `preview_mobile.png`：手机端首页预览图。

## 本地使用

双击 `index.html` 即可打开，无需安装任何东西。

## 部署到 GitHub Pages

1. 把 `index.html` 推送到 `kcfx2026/biancheng-cihui-xunlian-` 的 `main` 分支。
2. 仓库页面 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 保存后访问 `https://kcfx2026.github.io/biancheng-cihui-xunlian-/`。

## 部署到 Netlify

- **方式 A（拖拽）**：把整个文件夹拖到 Netlify 的 Sites 页面即可，无需构建命令。
- **方式 B（Git）**：连接 GitHub 仓库 `biancheng-cihui-xunlian-`，构建命令留空，发布目录填 `.`。
- 建议**新建站点**，不要覆盖现有 `inquisitive-genie-145b43`（该站当前是「科创繁星数学编程之旅」招生页与课程系统）。

## 数据与隐私

所有学习记录只保存在学员本机浏览器，不上传服务器；清除浏览器数据会重置进度。
