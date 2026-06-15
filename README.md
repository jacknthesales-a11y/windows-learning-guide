# Windows 系统学习指南

> 为刚毕业的高中生打造的 Windows 系统快速入门教程

## 📌 项目简介

这是一个专为中国刚毕业的高中生设计的交互式网页学习平台，帮助他们快速熟悉和掌握 Windows 操作系统的基础知识。

### 🎯 主要功能

- **⌨️ 快捷键大全** - 分类整理 Windows 快捷键
  - 系统操作快捷键
  - 文件管理快捷键
  - 文本编辑快捷键
  - 窗口管理快捷键

- **📚 基础知识科普** - 讲解 Windows 系统的核心概念
  - 什么是 Windows
  - 鼠标和键盘基础
  - 文件和文件夹管理
  - 驱动器（磁盘）概念
  - 系统设置和控制面板
  - 任务管理器使用
  - USB 设备和外接硬件
  - 用户账户和权限管理

- **✨ 实操教程** - 手把手教学常见任务
  - 如何安装软件
  - 如何卸载软件
  - 如何查找文件
  - 如何使用命令提示符
  - 如何清理垃圾文件
  - 如何提高电脑运行速度

- **🧪 知识检验** - 练习题帮助巩固学习
  - 选择题测验
  - 即时反馈

## 🚀 快速开始

### 本地使用

1. **克隆或下载项目**
   ```bash
   git clone https://github.com/jacknthesales-a11y/windows-learning-guide.git
   cd windows-learning-guide
   ```

2. **打开网页**
   - 直接在浏览器中打开 `index.html` 文件，或
   - 使用本地服务器（推荐）：
     ```bash
     # 使用 Python 3
     python -m http.server 8000
     
     # 使用 Python 2
     python -m SimpleHTTPServer 8000
     ```
   - 然后访问 `http://localhost:8000`

### 在线访问

> 将在 GitHub Pages 上发布（待配置）

## 📁 项目结构

```
windows-learning-guide/
├── index.html          # 主页面
├── styles.css          # 样式表
├── script.js           # JavaScript 脚本
├── README.md           # 项目说明文档
└── assets/             # 资源文件夹（图片、图标等）
    └── (待添加)
```

## ✨ 功能特性

- ✅ 响应式设计 - 适配电脑、平板、手机
- ✅ 现代化界面 - 美观易用的用户体验
- ✅ 交互式学习 - 标签页、练习题等交互元素
- ✅ 快捷键可复制 - 点击快捷键卡片可复制到剪贴板
- ✅ 本地存储 - 保存学习进度
- ✅ 无需后端 - 纯前端实现，部署简单

## 🎨 设计特点

1. **友好的配色方案**
   - 使用 Windows 蓝色作为主色调
   - 清晰的对比度和层级

2. **清晰的内容组织**
   - 逻辑清晰的分类
   - 易于导航

3. **丰富的交互元素**
   - 标签页切换
   - 卡片悬停效果
   - 平滑滚动

4. **适合学习的排版**
   - 充足的行距
   - 合理的字体大小
   - 清晰的视觉分层

## 🔧 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式和响应式设计
- **JavaScript** - 交互功能和动画

## 📝 内容说明

### 快捷键分类

| 分类 | 包含内容 |
|------|---------|
| 系统操作 | Win、Win+X、Win+I 等系统级快捷键 |
| 文件管理 | Ctrl+N、Ctrl+S、Delete 等文件操作快捷键 |
| 文本编辑 | Ctrl+C、Ctrl+Z、Ctrl+F 等编辑快捷键 |
| 窗口管理 | Win+左箭头、Win+D 等窗口管理快捷键 |

### 知识模块

- 总共 8 个基础知识主题
- 6 个详细的实操教程
- 5 个选择题练习题

## 🌟 学习建议

1. **按顺序学习**
   - 先从基础知识开始
   - 再学习快捷键
   - 最后做实操教程和练习题

2. **实际操作**
   - 边学边练
   - 实际在电脑上操作一遍
   - 记住常用的快捷键

3. **定期复习**
   - 利用练习题检验学习成果
   - 反复使用快捷键加深印象

## 🛠️ 开发指南

### 如何添加新内容

1. **添加新快捷键**
   - 在 `index.html` 中找到对应的分类
   - 添加新的 `shortcut-card` div

2. **添加新知识点**
   - 在知识区域添加新的 `knowledge-card`

3. **添加新教程**
   - 在实操教程部分添加新的 `tutorial-card`

4. **添加新练习题**
   - 在练习题部分添加新的 `quiz-question`

### 自定义样式

编辑 `styles.css` 文件中的 CSS 变量：

```css
:root {
    --primary-color: #0078d4;      /* 主色调 */
    --secondary-color: #50e6ff;    /* 次色调 */
    --success-color: #107c10;      /* 成功颜色 */
    /* ... 更多变量 */
}
```

## 📊 兼容性

- ✅ Chrome 最新版本
- ✅ Firefox 最新版本
- ✅ Safari 最新版本
- ✅ Edge 最新版本
- ✅ 移动浏览器（iOS Safari、Android Chrome）

## 📄 许可证

MIT License - 自由使用和修改

## 🤝 贡献

欢迎提出建议、报告问题或提交改进！

## 📧 联系方式

如有问题或建议，请通过以下方式联系：
- 提交 GitHub Issue
- 发送邮件（如有）
- Pull Request

## 🎓 学习资源链接

- [Microsoft Windows 官方文档](https://docs.microsoft.com/windows/)
- [Windows 键盘快捷方式](https://support.microsoft.com/zh-cn/windows)
- [Windows 文件管理](https://support.microsoft.com/zh-cn/)

---

**最后更新**: 2026 年 6 月 15 日

**版本**: 1.0.0

---

💡 **提示**：在学习 Windows 的同时，多练习这些快捷键和操作，会让你的工作效率大大提升！

祝你学习进步！🚀