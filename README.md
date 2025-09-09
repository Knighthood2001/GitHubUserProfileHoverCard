# GitHub User Profile Hover Card

一个强大的浏览器扩展，当您在 GitHub 网站上悬停在用户链接上时，自动显示美观的用户信息浮动卡片。

## ✨ 功能特点

- 🎯 **智能检测** - 自动识别 GitHub 页面上的用户链接
- ⚡ **快速加载** - 智能缓存机制，提升响应速度
- 🎨 **美观设计** - 现代化 UI，支持亮色/暗色主题
- 🛠️ **高度自定义** - 丰富的设置选项，满足个人偏好
- 🔒 **隐私安全** - 本地缓存，保护用户隐私
- ♿ **无障碍支持** - 符合 WCAG 标准，支持屏幕阅读器

## 🚀 安装指南

### 开发者模式安装

1. 下载或克隆此项目到本地
2. 打开 Chrome 浏览器，访问 `chrome://extensions/`
3. 开启右上角的"开发者模式"
4. 点击"加载已解压的扩展程序"
5. 选择项目文件夹
6. 扩展安装完成！

### 从商店安装

*即将上架 Chrome Web Store...*

## 📖 使用方法

1. 安装扩展后，访问任意 GitHub 页面
2. 将鼠标悬停在用户名、头像或用户链接上
3. 等待 500 毫秒（可自定义），用户卡片将自动显示
4. 卡片包含用户的关键信息：头像、姓名、公司、位置、关注者等
5. 点击"查看完整资料"可跳转到用户主页

## ⚙️ 自定义设置

访问扩展的选项页面（右键点击扩展图标 → 选项），您可以自定义：

### 基本设置
- **悬停延迟时间** - 控制显示卡片前的等待时间（0-2000ms）
- **缓存时间** - 设置用户数据的本地缓存时长（1-1440分钟）
- **主题设置** - 选择跟随系统、亮色或暗色主题

### 显示内容
- 头像显示
- 个人简介
- 公司/组织信息
- 地理位置
- 博客链接
- 统计数据（关注者、仓库等）
- 加入时间

### 高级设置
- 隐私模式支持
- 动画效果开关
- 调试模式

## 🏗️ 技术架构

### 核心组件

- **Manifest V3** - 使用最新的扩展规范
- **Content Script** - 注入到 GitHub 页面，处理悬停检测
- **Service Worker** - 后台处理 API 调用和数据缓存
- **Shadow DOM** - 隔离样式，避免与 GitHub 页面冲突
- **GitHub API** - 获取用户的公开信息

### 文件结构

```
GitHubUserProfileHoverCard/
├── manifest.json           # 扩展配置文件
├── background.js           # 服务工作线程
├── content.js             # 内容脚本
├── options.html           # 选项页面
├── options.js             # 选项页面逻辑
├── popup.html             # 弹出窗口
├── popup.js               # 弹出窗口逻辑
├── styles.css             # 基础样式
├── card-styles.css        # 卡片样式
├── card-template.html     # 卡片模板
├── icons/                 # 扩展图标
└── README.md              # 项目说明
```

## 🔧 开发指南

### 本地开发

1. 克隆项目：
```bash
git clone https://github.com/your-username/GitHubUserProfileHoverCard.git
cd GitHubUserProfileHoverCard
```

2. 在 Chrome 中加载扩展（开发者模式）

3. 修改代码后，点击扩展页面的"重新加载"按钮

### 调试技巧

- 开启"调试模式"查看控制台日志
- 使用 Chrome DevTools 调试内容脚本
- 检查 `chrome://extensions/` 页面的错误信息

### API 速率限制

- GitHub API 对未认证请求限制为每小时 60 次
- 扩展内置智能缓存机制，减少 API 调用
- 建议设置适当的缓存时间（默认 60 分钟）

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 贡献流程

1. Fork 这个项目
2. 创建您的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

### 开发规范

- 使用 ES6+ 语法
- 遵循 JSDoc 注释规范
- 确保代码通过 ESLint 检查
- 添加必要的单元测试

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- GitHub API 提供数据支持
- Chrome Extensions 平台
- 所有贡献者和用户的反馈

## 📞 联系方式

- 项目主页：https://github.com/your-username/GitHubUserProfileHoverCard
- 问题反馈：https://github.com/your-username/GitHubUserProfileHoverCard/issues
- 邮箱：your-email@example.com

---

如果这个扩展对您有帮助，请考虑给项目一个 ⭐️ Star！