# xfmpress-theme-anziyu

照着安知鱼（hexo-theme-anzhiyu）的观感重写的 xfmpress 博客皮肤：玻璃导航、Hero 横幅、封面卡片、右侧挂件、深浅色模式与移动端抽屉菜单。

![xfmpress-theme-anziyu 首页](./screenshot.png)

完整安装、配置、封面、双语、插件、定制与排错说明见 [INSTALL.md](./INSTALL.md)。

## 安装

需要 xfmpress 0.4.25 或更高版本。

```bash
npm i -D xfmpress-theme-anziyu
```

配置里使用短名：

```js
export default {
  theme: 'anziyu',
};
```

也可以写完整包名 `theme: 'xfmpress-theme-anziyu'`。站点 `themes/` 下的本地主题仍优先于 npm 包；要定制时，把包复制到站点 `themes/anziyu` 后再修改。

## 功能

- 首页 Hero、分类快捷入口、封面卡片流与分页
- 文章封面横幅、正文目录、相关文章与前后篇导航
- 侧栏统计、分类、标签云、最近文章
- 浅色 / 深色模式、阅读进度、回到顶部、代码复制、图片放大
- 移动端抽屉菜单，支持 `site.search` 搜索面板
- 中英文界面按 `page.lang` 切换
- 404、归档、分类索引、标签 / 分类 / 系列聚合页面

## 配置建议

```js
export default {
  site: {
    title: 'My Blog',
    description: 'A blog built with xfmpress',
    url: 'https://example.com',
    author: 'Your Name',
    favicon: '/assets/favicon.svg',
    languages: ['zh-CN', 'en'],
    i18n: {
      en: {
        description: 'A blog built with xfmpress',
      },
    },
    nav: [
      { title: '首页', url: '/' },
      { title: '分类', url: '/categories/' },
      { title: '归档', url: '/archives/' },
      { title: '关于', url: '/about/' },
    ],
  },
  theme: 'anziyu',
  defaults: { layout: 'post.html' },
  pagination: { perPage: 10 },
  search: { path: '/search.json' },
};
```

文章封面使用 front-matter：

```yaml
cover: /assets/my-cover.png
```

没有封面时自动使用主题自带的 `cover-default.png`。

## 可选插件

- `xfm-plugin-comments`：主题文章页提供 `#waline` 挂载点，可接入 Waline 等评论服务。
- `xfm-plugin-related`：为文章页提供相关推荐数据。
- `xfm-plugin-search`：生成 `search.json`，启用导航栏搜索按钮。
- `xfm-plugin-rss`：生成 `/feed.xml`，页脚提供订阅入口。

页脚版本号读取可选的 `site.engine.version`；未注入时只显示 xfmpress 名称，不影响使用。

## 目录

```text
xfmpress-theme-anziyu/
├── layouts/
├── partials/
├── assets/
├── package.json
├── README.md
├── INSTALL.md
├── LICENSE
└── screenshot.png
```

主题基于 MIT 许可证发布。
