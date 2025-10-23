# 个人主页部署指南

## 🎉 恭喜！您的个人主页已经配置完成

我已经为您完成了以下配置：

### ✅ 已完成的配置

1. **更新了配置文件** (`_config.yml`)
   - 启用了社交媒体配置模板
   - 更新了兴趣标签为：JavaScript、Python、Web Development
   - 保持了原有的布局和样式设置

2. **创建了第一篇博客文章**
   - 文件：`_posts/2024-01-01-welcome-to-my-blog.md`
   - 包含欢迎信息和联系方式模板

3. **保留了示例文章**
   - `_posts/2019-01-29-hello-world.md` 设置为不发布状态

## 🚀 部署到 GitHub Pages

### 方法一：直接推送到 GitHub（推荐）

1. **提交更改**
   ```bash
   git add .
   git commit -m "初始化个人主页配置"
   git push origin master
   ```

2. **启用 GitHub Pages**
   - 访问您的 GitHub 仓库
   - 点击 "Settings" 标签
   - 滚动到 "Pages" 部分
   - 在 "Source" 下选择 "Deploy from a branch"
   - 选择 "master" 分支
   - 点击 "Save"

3. **访问您的网站**
   - 几分钟后，您的网站将在 `https://您的用户名.github.io` 上线

### 方法二：本地预览（可选）

如果您想本地预览网站，需要安装 Ruby 和 Jekyll：

1. **安装 Ruby**
   - Windows: 下载 RubyInstaller
   - macOS: `brew install ruby`
   - Linux: `sudo apt-get install ruby-full`

2. **安装 Jekyll**
   ```bash
   gem install jekyll bundler
   bundle install
   bundle exec jekyll serve
   ```

3. **访问本地网站**
   - 打开浏览器访问 `http://localhost:4000`

## 📝 下一步：个性化配置

### 1. 更新个人信息

编辑 `_config.yml` 文件，取消注释并填写您的社交媒体信息：

```yaml
social_media:
  linkedin: your_linkedin_username
  twitter: your_twitter_username
  github: your_github_username
  email: your_email@example.com
```

### 2. 更新兴趣标签

根据您的专业领域修改 `topics` 部分：

```yaml
topics:
  - name: 您的专业领域1
    web_url: https://github.com/topics/your-topic
    image_url: https://raw.githubusercontent.com/github/explore/.../your-topic.png
```

### 3. 添加更多博客文章

在 `_posts/` 目录下创建新的 Markdown 文件：

```markdown
---
title: "您的文章标题"
published: true
---

您的文章内容...
```

### 4. 自定义样式

编辑 `assets/styles.scss` 文件来修改网站外观。

## 🔧 常见问题

### Q: 网站没有显示我的 GitHub 信息？
A: 确保您的仓库名称是 `您的用户名.github.io`，并且 GitHub Pages 已启用。

### Q: 如何更改网站布局？
A: 在 `_config.yml` 中修改 `layout` 设置：
- `sidebar`: 侧边栏布局
- `stacked`: 堆叠布局

### Q: 如何更改主题颜色？
A: 在 `_config.yml` 中修改 `style` 设置：
- `light`: 亮色主题
- `dark`: 暗色主题

## 📞 需要帮助？

如果您在部署过程中遇到任何问题，请检查：
1. GitHub Pages 是否已启用
2. 仓库名称是否正确
3. 文件是否已正确提交到 master 分支

祝您使用愉快！🎉
