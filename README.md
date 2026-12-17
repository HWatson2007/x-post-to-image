# X Post to Image

X 的手机 app 在 Share 里有 Screenshot，网页端没有。这个扩展把它补到 x.com 上。

## 安装

打开 `chrome://extensions` → 开启 Developer mode → Load unpacked → 选这个目录。
改过文件后点扩展卡片上的刷新按钮，再刷新 X 页面。

## 使用

帖子的分享按钮 → **Screenshot** → `Save image` 或 `Copy to clipboard`。

时间线和单帖页都可以用。单帖页的图会带浏览量（时间线的页面里没有这个数字）。

## 做了什么

- `content.js`：往 Share 菜单里加一项，并显示预览弹窗。
- `render.js`：从页面上取帖子的头像、名字、正文、附件和计数，重排成一张卡片，
  连同计算后的样式、图片和字体一起塞进 SVG `<foreignObject>`，画到 canvas 导出 PNG（3 倍分辨率）。

没有申请任何权限，也没有后台脚本；图片在本地生成，只向 X 自己的图片和字体地址取资源。

## 限制

- 只支持 2026-12 的新版 X Web。
- 图片按页面上当前显示的样子生成：被 “Show more” 折叠的长文不会展开，
  横向滑动的多图只有露出来的部分，翻译过的帖子截到的是译文。
- 视频只取封面图。

## 失效时怎么查

依赖的页面标记：`[data-share-menu]`、`[data-engagement-action]`、`[data-post-avatar]`、
`[data-slot='embedded-tweet-frame']`、时间线帖子的 `data-href` 和 `id$="-attachments"`。
X 改版后先检查这些。
