---
lang: zh-CN
translationKey: xfmpress-theme-anziyu
title: 本站主题 xfmpress-theme-anziyu：照着安知鱼写的博客皮肤
date: 2026-11-21 13:20:00
description: 照着安知鱼写的 xfmpress 博客皮肤，现已发布为 npm 主题包：玻璃导航、Hero 横幅、封面卡片流、右侧栏与深浅色模式，安装后一行配置即可启用。
category: 主题模板
tags: [xfmpress, 主题]
cover: /assets/theme-anziyu.png
updated: 2026-12-17 10:05:00
---

你现在看到的这个站点，用的不是官方 `default`，而是 `xfmpress-theme-anziyu`。它最初只是仓库 `themes/` 下的站点私有皮肤，现在已正式发布到 [npm](https://www.npmjs.com/package/xfmpress-theme-anziyu)，当前版本为 **0.4.26**。起因很简单：从 Hexo 迁过来时最舍不得的是 [hexo-theme-anzhiyu](https://github.com/anzhiyu-c/hexo-theme-anzhiyu) 那套观感——固定玻璃导航、顶部横幅、带封面的卡片流、右侧挂件——于是用 xfmpress 的模板语法重写了一遍，顺手把不需要的部分全砍掉。

![xfmpress-theme-anziyu 首页：玻璃导航、Hero 横幅、分类快捷条与封面卡片流](/assets/theme-anziyu.png)

上图就是本站首页的真实截图（1200×630）：左侧是文章流，右侧是站点简介与统计、最近文章、分类等挂件。封面缺失时卡片落回统一的兜底图，所以列表永远是整齐的。

## 安装

需要 **xfmpress 0.4.25 或更高版本**，因为主题包解析是 0.4.25 才加入的能力。

```bash
npm i -D xfmpress-theme-anziyu
```

配置里写短名即可：

```js
export default {
  theme: 'anziyu',
};
```

也可以写完整包名 `theme: 'xfmpress-theme-anziyu'`。主题解析顺序是「站点 `themes/` 下的本地目录 → 已安装的 npm 主题包 → 内核内置副本」；本站为了持续定制，仍使用本地目录。想要独立升级主题，直接升级 npm 包；想要改模板或样式，先把包复制到站点 `themes/anziyu` 再改。

npm 包只包含运行所需的 8 个布局、6 个片段、7 个静态资源，以及 README、INSTALL、LICENSE 和首页截图，不包含本站其他文章的预览图。完整步骤见 [安装与配置完全指南](/2026/12/17/xfmpress-theme-anziyu-install/)。

## 八个布局，六个片段

```
themes/xfmpress-theme-anziyu/
├── layouts/
│   ├── base.html        # 骨架：进度条、导航、main、页脚、回到顶部、图片遮罩
│   ├── index.html       # 首页：Hero 横幅 + 分类快捷条 + 卡片流 + 侧栏
│   ├── post.html        # 文章页：封面横幅、正文卡片、目录、评论、相关
│   ├── page.html        # 独立页（关于）
│   ├── taxonomy.html    # 标签 / 分类 / 系列聚合
│   ├── categories.html  # 分类索引
│   ├── archives.html    # 归档
│   └── 404.html         # 中英双语 404 页
├── partials/            # navbar / footer / post-card / pager / sidebar / toc
├── assets/              # style.css（约 31KB）/ main.js / search.js / 封面与图标
├── package.json         # npm 包元数据
├── README.md            # 安装、配置与可选插件说明
├── LICENSE              # MIT
└── screenshot.png       # npm 包首页预览图
```

没有 `collection.html`——本站不用自定义集合，需要时再补。

## 视觉上的四个标志

**玻璃质感导航**：`backdrop-filter: blur()` + 半透明背景，滚动时降低透明度并加阴影；窄屏收成抽屉式菜单。

**Hero 横幅**：左侧一句「你好，我是」，下面是站名与描述，配两个按钮（全部文章、关于）；右侧是装饰图形加一个 `site.langCounts` 的文章总数——这个数字在 `/en/` 会自己变成英文文章数。

**分类快捷条**：横幅下面一排圆角 chip，遍历 `site.categoriesZh` / `site.categoriesEn`，点一下直达分类页。

**封面卡片流**：每张卡片顶部是 16:9 封面，没写 `cover` 的文章自动落回 `assets/cover-default.png`（1200×630，与 OG 图同款），所以列表永远不会出现空白块。卡片正文用 `post.desc`，摘要长度由引擎控制。

## 文章页：封面当背景

文章页的头部不是白底标题，而是把封面铺满、压一层渐变遮罩，标题浮在遮罩上，顺便带出面包屑（分类 + 发布日期）、阅读时长和话题标签。正文在白色卡片里，右侧是 `toc.html`——`main.js` 用 `IntersectionObserver` 跟随滚动高亮当前小节。

正文下面三块依次是：Waline 评论区（`#waline` 挂载点，只在文章页出现）、相关推荐（来自 `related` 插件）、前后篇文章。

## 侧栏与页脚

侧栏四组挂件：文章统计（总数 + 语言分布）、分类（按语言取）、标签云、最近文章。所有文案都用 `page.lang === 'en'` 三元切换，所以英文页不会混进中文字样。

页脚一行版权、一行「由 xfmpress 强力驱动」。版本号不是手写的：本站的 `plugins/engine-version.js` 每次构建读 `node_modules/xfmpress/package.json`，再注入 `site.engine.version`；主题只在拿到这个字段时显示版本号，所以作为 npm 包安装到其他站点时，没有该插件也能正常显示页脚。

## 交互都写在 4KB 里

`main.js` 约 4KB，做八件事：深浅色切换、顶部阅读进度条、导航滚动阴影、回到顶部按钮、移动端菜单抽屉、目录滚动高亮、代码块复制按钮、图片点击放大（`#img-mask` 遮罩）。没有任何框架，`defer` 加载，首屏不阻塞。

## 想改的话从哪里下手

- **换主色**：`style.css` 顶部的 `--ac`（安知鱼蓝 `#425aef`）与 `--grad`，深浅色各一组，改两行全站生效；
- **加挂件**：在 `partials/sidebar.html` 里加一段 `section.widget`，样式复用现有类；
- **改卡片**：`partials/post-card.html` 是唯一渲染列表项的地方，首页、分类、标签、归档共用；
- **换封面兜底图**：直接替换 `assets/cover-default.png`，尺寸保持 1200×630 即可。

有一个坑值得记下来：`{% include %}` 的片段拿不到父模板 `for` 循环里的变量，也拿不到 `set`。所以 `post-card.html` 里不能指望外面传 `post` 进来，得自己在片段内部重新取列表（`page.data.pagination.posts` 或 `posts`），两套页面都兼容。

## 它的定位

它已经是一个正式发布的 npm 主题，不再只是私有皮肤：你可以直接 `npm i -D xfmpress-theme-anziyu`，也可以把目录拷进自己项目的 `themes/` 继续定制。模板语法和官方主题完全一致；喜欢这套观感但想换配色，从 `style.css` 顶部的 `--ac` 与 `--grad` 下手即可。
