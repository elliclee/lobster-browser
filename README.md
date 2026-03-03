# 🦞 Lobster Browser

一个基于 Playwright 的零配置浏览器自动化工具，支持反检测、AI 视觉分析和持久化登录状态。

**作为 OpenClaw Skill 使用 | 独立 CLI 工具 | 零配置开箱即用**

---

## 📦 快速安装

### OpenClaw 用户

```bash
git clone https://github.com/yourusername/lobster-browser.git ~/.openclaw/skills/lobster-browser
cd ~/.openclaw/skills/lobster-browser
npm install
```

### 独立使用

```bash
git clone https://github.com/yourusername/lobster-browser.git
cd lobster-browser
npm install
npx playwright install chromium
```

---

## 🚀 快速开始

```bash
# 1. 复制环境变量配置
cp .env.example .env
# 编辑 .env 添加你的 GEMINI_API_KEY (可选，用于AI分析)

# 2. 启动浏览器
node browser-control.js start

# 3. 访问网页
node browser-control.js navigate https://example.com

# 4. 截图
node browser-control.js screenshot

# 5. AI 分析 (需要 GEMINI_API_KEY)
node browser-control.js analyze "这个页面主要内容是什么？"

# 6. 关闭浏览器
node browser-control.js stop
```

---

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🥷 **反检测模式** | 内置 Stealth 补丁，规避常见爬虫检测 |
| 🤖 **AI 视觉分析** | 集成 Google Gemini，智能分析页面内容 |
| 🍪 **持久化登录** | Cookie 自动保存，保持登录状态 |
| 🔒 **完全本地** | 无需外部服务，数据隐私安全 |
| ⚡ **零配置** | 开箱即用，自动安装浏览器 |

---

## 📖 使用文档

### 基础命令

```bash
# 启动浏览器
node browser-control.js start

# 访问网页
node browser-control.js navigate https://google.com

# 截图（默认保存到 /tmp/screenshot.png）
node browser-control.js screenshot
node browser-control.js screenshot ./my-screenshot.png

# 获取页面结构（JSON格式）
node browser-control.js snapshot

# 查看状态
node browser-control.js status

# 关闭浏览器
node browser-control.js stop
```

### 交互操作

```bash
# 等待元素可见
node browser-control.js wait "#submit-button"

# 点击元素
node browser-control.js click "#submit-button"

# 输入文本
node browser-control.js type "#username" "myname"
node browser-control.js type "#password" "mypass"

# 执行 JavaScript
node browser-control.js eval "document.title"
```

### AI 视觉分析

```bash
# 需要设置 GEMINI_API_KEY
export GEMINI_API_KEY="your-api-key"

# 分析页面内容
node browser-control.js analyze "总结这个页面的主要内容"

# 提取特定信息
node browser-control.js analyze "这个产品的价格是多少？有什么特点？"
```

---

## ⚙️ 配置

创建 `.env` 文件（复制 `.env.example`）：

```bash
# 浏览器路径（可选）
CHROMIUM_PATH=/usr/bin/chromium-browser

# 是否使用无头模式（默认: true）
HEADLESS=true

# Google Gemini API Key（可选，用于AI分析）
# 获取地址: https://aistudio.google.com/app/apikey
GEMINI_API_KEY=your_gemini_api_key_here

# 代理配置（可选）
PROXY_SERVER=http://your-proxy-server:port
PROXY_USERNAME=your_username
PROXY_PASSWORD=your_password

# 自定义数据目录（用于持久化登录状态）
LOBSTER_PROFILE=/path/to/custom/profile
```

---

## 💡 使用场景

### 场景 1: 竞品价格监控

```bash
#!/bin/bash
# price-monitor.sh

node browser-control.js start
node browser-control.js navigate "https://competitor.com/product"
node browser-control.js wait ".price"
node browser-control.js screenshot "/tmp/competitor-price-$(date +%Y%m%d).png"
node browser-control.js stop
```

### 场景 2: 自动化登录

```bash
# 第一次手动登录，之后自动保持登录状态
export LOBSTER_PROFILE=~/.lobster-profile

node browser-control.js start
node browser-control.js navigate "https://site-requiring-login.com"
# ... 手动完成登录 ...
node browser-control.js stop

# 下次访问时已经是登录状态
node browser-control.js start
node browser-control.js navigate "https://site-requiring-login.com/dashboard"
# 已经是登录状态！
```

### 场景 3: 网页内容提取

```bash
node browser-control.js start
node browser-control.js navigate "https://news.ycombinator.com"
node browser-control.js snapshot > hn-content.json
node browser-control.js stop

# 解析 JSON 获取链接和内容
cat hn-content.json | jq '.links'
```

---

## 🔧 故障排除

### 浏览器无法启动

```bash
# 安装 Playwright 浏览器
npm run setup
# 或
npx playwright install chromium
```

### AI 分析失败

- 检查 `GEMINI_API_KEY` 是否正确设置
- 确保 `.env` 文件存在且格式正确

### 截图/操作失败

- 确保页面已完全加载
- 使用 `wait` 命令等待元素出现后再操作

---

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE)

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

---

## 🙏 致谢

- [Playwright](https://playwright.dev/) - 浏览器自动化框架
- [Google Generative AI](https://ai.google.dev/) - Gemini AI 能力

---

**Made with 🦞 by OpenClaw Community**
