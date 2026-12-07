# 微博默认按照最新时间排序

![cover](https://github.com/KazooTTT/weibo-default-timeline/assets/31075337/41b23ee4-6fbf-4a59-9a3e-41560351b621)

微博首页现在默认按「推荐」排序。这个油猴脚本会在打开 `weibo.com` 首页时，自动把时间线切回「最新微博」。

演示：

![demo](https://github.com/KazooTTT/weibo-default-timeline/assets/31075337/36c863c5-a055-465c-ad76-b37eec882c49)

## 安装

- 短链：https://short.kazoottt.top/wbtimeline
- Greasy Fork：https://greasyfork.org/zh-CN/scripts/498729

需要先装 Tampermonkey / Violentmonkey。

## 行为

- 只在 `https://weibo.com/` 首页生效，其它页面不动
- 找到 `[title="最新微博"]` 这个 tab 后点一下，元素还没渲染出来就每秒重试
- Tampermonkey 菜单里有一项「默认最新微博: ✅/❌」，关掉后不再自动切换；设置存在 `GM_setValue`，刷新保留

## 开发

```bash
pnpm install
pnpm dev     # 本地调试
pnpm build   # 产出 dist/weibo-default-timeline.user.js
```

本项目基于 [vite-plugin-monkey](https://github.com/lisonge/vite-plugin-monkey) 开发，菜单切换（`useOption`）参考了 antfu 的写法。

## License

[MIT](./LICENSE)
