# 校园打卡指南 🏫

一个帮助同学们发现校园美景、分享校园生活的Web应用平台。

## 功能清单

### 📁 页面结构
- **首页** - 打卡点卡片列表展示
- **简历页** - 关于站长个人信息展示
- **详情弹窗** - 打卡点详细信息与互动功能
- **留言板** - 用户留言互动模块

### ✨ 核心功能
| 功能 | 描述 |
|:---:|------|
| 🏷️ 分类筛选 | 6大分类：建筑风景、美食小吃、文化地标、学习空间、运动场所、休闲娱乐 |
| 🔍 搜索功能 | 支持关键词实时搜索打卡点 |
| 💬 留言板 | 留言数据持久化存储(localStorage) |
| ❤️ 点赞功能 | 点赞状态持久化，带动画反馈 |
| ⭐ 收藏功能 | 收藏状态持久化，带动画反馈 |
| 🖼️ Lightbox | 图片大图预览，支持左右切换 |
| 📷 图片懒加载 | Intersection Observer实现，优化首屏加载 |
| 🔗 分享功能 | 复制链接、生成二维码、系统分享API |
| 📊 进度条 | 页面滚动进度实时显示 |
| ⬆️ 返回顶部 | 平滑滚动到页面顶部 |
| 📱 响应式设计 | 完美适配移动端设备 |

### 📊 数据统计
- 打卡点数量：24个
- 分类数量：6个
- 累计打卡次数：5000+

## 技术栈

- **前端框架**: 原生 HTML5 + CSS3 + JavaScript (ES6+)
- **样式**: CSS Variables + Flexbox + Grid Layout
- **存储**: localStorage 本地存储
- **API**: Intersection Observer (懒加载), Clipboard API (复制), Share API (分享)

## 快速开始

### 开发环境

```bash
# 克隆仓库
git clone https://github.com/yaofufude74/campus-checkin-test-123.git

# 进入项目目录
cd campus-checkin-test-123

# 启动本地服务器
python -m http.server 8000
# 或使用其他HTTP服务器
# npx serve .
# php -S localhost:8000
```

### 访问地址

打开浏览器访问: http://localhost:8000/index.html

## 文件结构

```
campus-checkin-test-123/
├── index.html          # 首页（打卡指南主页面）
├── resume.html         # 简历页（关于站长）
├── PRD.md              # 产品需求文档
├── README.md           # 项目说明文档
├── task_plan.md        # 任务计划
├── findings.md         # 研究发现
├── progress.md         # 进度日志
└── server.js           # 服务器脚本（可选）
```

## 浏览器兼容性

| 浏览器 | 版本 | 支持 |
|:---|:---|:---:|
| Chrome | ≥ 80 | ✅ |
| Firefox | ≥ 75 | ✅ |
| Safari | ≥ 13 | ✅ |
| Edge | ≥ 80 | ✅ |
| 移动端浏览器 | 最新版本 | ✅ |

## 作者信息

👤 **张明**
- 全栈开发工程师 / 校园生活爱好者
- 邮箱: zhangming@example.com
- GitHub: github.com/zhangming
- 个人网站: zhangming.dev

## 项目特色

1. **用户体验优先** - 流畅的动画效果和交互反馈
2. **数据持久化** - 留言、点赞、收藏数据本地存储
3. **性能优化** - 图片懒加载、首屏优化
4. **响应式设计** - 完美适配各种屏幕尺寸
5. **模块化设计** - 代码结构清晰，易于维护

## 许可证

© 2024 校园打卡指南 | 发现校园美好时光