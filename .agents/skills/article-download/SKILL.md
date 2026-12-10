---
name: article-download
description: 文章下载技能——从远程将文章完整下载为单个自包含HTML文件，保留原文排版结构，剥离网站外壳。适用于用户发送文章URL要求下载保存、离线阅读、归档文章的场景。不适用于要做摘要或内容提炼的场景——那需要article-summary技能。
---

# 文章下载

> **核心哲学：保留原文 HTML 结构，剥离网站外壳，输出可独立打开的干净 HTML 文件。**

---

## 一、核心原则

1. **保留 HTML 原貌**：不转 Markdown，保留原文的 HTML 标签、类名、结构和排版，确保文章渲染效果与原文一致。
2. **剥离网站外壳**：删除导航栏、侧边栏、页脚、评论区、推荐列表等与文章正文无关的 DOM 节点。
3. **自包含可打开**：输出的 HTML 文件包含必要的内联样式，双击即可在浏览器中正常阅读，不依赖外部资源（图片除外）。
4. **图片保留原链**：图片不下载到本地，`<img>` 标签保留原文图片 URL。
5. **元数据嵌入**：标题、作者、来源 URL、发表时间写入 HTML 文件头部。
6. **单文件输出**：最终产物只有一个 `.html` 文件，以文章标题命名。

---

## 二、执行流程

用户发送文章 URL 后，严格按以下顺序执行：

### 步骤 1：内容获取

抓取文章页面完整 HTML（按 4.1 降级策略）。

### 步骤 2：元数据提取

从页面 HTML 中提取：
- 标题（`<title>` 或 `<h1>`）
- 作者（无法获取则标注"未知"）
- 发表时间（无法获取则标注"未知"）
- 来源 URL（即用户提供的 URL）

### 步骤 3：文章正文区域定位

在完整 HTML 中找到文章正文所在的 DOM 节点。各类平台常见标记如下：

| 平台 | 典型标记 |
|------|----------|
| 掘金 | `[itemprop="articleBody"]`、`.markdown-body` |
| 知乎 | `.Post-RichTextContainer`、`.RichText` |
| 微信公众号 | `#js_content`、`.rich_media_content` — 见 [微信公众号踩坑参考](references/wechat-pitfalls.md) |
| CSDN | `#content_views`、`.article_content` |
| 简书 | `.show-content-free`、`article` |
| 博客园 | `#cnblogs_post_body`、`.postBody` |
| SegmentFault | `.article__content` |
| 思否 | `.article-content` |
| 今日头条 | `.syl-article-base`、`.tt-article-content`、`<article>` |
| 通用 | `<article>`、`[itemprop="articleBody"]`、`.post-content`、`.entry-content` |

通用降级：如均未命中，使用正文密度算法——逐层遍历 DOM 树，找文本密度最高的节点。

### 步骤 4：剥离非正文内容

围绕步骤 3 定位到的正文节点，从其父级容器中**删除**以下节点/子树：

**必须删除的 DOM 节点**：
- `<header>` 及其子节点（网站级导航，非文章标题）
- `<nav>` 及其子节点
- `<footer>` 及其子节点
- `<aside>` 及其子节点
- 评论区块（`.comments`、`#comments`、`.comment-list` 等）
- 侧边栏（`.sidebar`、`.aside`、`.right-area` 等）
- 推荐/相关阅读（`.recommend`、`.related-posts`、`.suggested` 等）
- 广告位（`[id*="ad"]`、`[class*="ad-"]`、`iframe` 等）
- 社交按钮区（`.share`、`.social`、`.like-bar` 等）
- 作者名片卡片（`.author-card`、`.author-info-block` 等，保留作者名但删除完整模块）
- "阅读更多"/"展开全文" 按钮
- `<script>` 标签
- `<meta>` 标签（仅限非标准的自定义 meta）
- `<link>` 标签（外部样式表引用）

**保留原则**：
- 正文中出现的所有 `<h1>`~`<h6>`、`<p>`、`<pre>`、`<code>`、`<table>`、`<ul>`/`<ol>`、`<blockquote>`、`<img>`、`<a>`、`<strong>`/`<b>`、`<em>`/`<i>`、`<hr>`、`<figure>`、`<figcaption>`、`<video>` 等标签
- 正文区域内的所有 `<style>` 块
- 与正文渲染相关的 `class` 和 `data-*` 属性

### 步骤 5：图片修正

针对正文内的所有 `<img>` 标签：

1. 对每个图片，按优先级读取 `data-src` → `data-lazy-src` → `data-original` → `data-actualsrc` → `src`，取第一个非占位符值作为真实 URL。
2. 将真实 URL 写回 `src` 属性，删除所有 `data-src`、`data-lazy-src`、`data-original` 等懒加载属性。
3. 若图片 URL 是协议相对路径（`//cdn.example.com/...`），补全为 `https://cdn.example.com/...`。
4. 删除 `loading="lazy"` 属性（离线打开时无意义）。
5. 统计有效图片数量。

### 步骤 6：链接清理

遍历正文内所有 `<a>` 标签：

1. 平台跳转链接还原：`link.juejin.cn?target=XXX` → 解码后的 `XXX`；`link.zhihu.com/?target=XXX` → `XXX`；`link.toutiao.com?target=XXX` → `XXX`；`afdian.net/link?target=XXX` → `XXX`
2. 原文页面内锚点链接（如 `#heading-0`）保留不变。
3. 所有非正文自身锚点的链接，删除 `ref`、`nofollow` 属性，删除 `target` 中非本页引用的值。
4. 所有链接确保 `href` 不缺失。

### 步骤 7：构建最终 HTML

按 3.2 格式，生成完整的自包含 HTML 文件：

1. 声明 `<!DOCTYPE html>`
2. `<head>` 中包含：`<meta charset="utf-8">`、`<meta name="viewport">`、`<title>`
3. 注入基础可读性 CSS（见 3.3）
4. 保留并包含正文区域内的所有 `<style>` 块
5. `<body>` 中放入文章头部元数据块 + 清洁后的正文 HTML

### 步骤 8：输出前 Checklist（必须在回复中显式输出）

```
📥 下载前 Checklist：
☑/☐ 完整 HTML 已获取
☑/☐ 元数据已提取：标题/作者/时间/来源
☑/☐ 正文区域已定位
☑/☐ 非正文 DOM 已删除（导航/评论区/推荐等）
☑/☐ 图片 src 已修正（懒加载属性已注入）：共 N 张有效
☑/☐ 跳转链接已还原为真实地址
☑/☐ 基础 CSS 已注入
→ 全部通过 / 未通过（说明原因并补充执行缺失步骤）
```

### 步骤 9：写入文件并交付

- 文件名：`{文章标题}.html`（非法字符替换为 `_`，同名按 3.4 处理）
- 存放路径：`{工作空间}/article-downloads/`
- 向用户交付文件路径

---

## 三、输出规范

### 3.1 文件存储

```
{工作空间}/article-downloads/
└── {文章标题}.html          # 自包含 HTML，双击浏览器打开即可阅读
```

### 3.2 HTML 文件结构

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{文章标题}</title>
  <style>
    /* 基础可读性 CSS（见 3.3） */
  </style>
  <!-- 保留原文正文区域的 <style> 块 -->
</head>
<body>
<article>
  <header class="article-meta">
    <h1>{文章标题}</h1>
    <div class="meta-info">
      <span>作者：{作者}</span>
      <span>发表：{时间}</span>
      <span>来源：<a href="{原始URL}" target="_blank">{原始URL}</a></span>
      <span>下载：{当前时间}</span>
    </div>
  </header>
  <hr>
  <div class="article-body">
    <!-- 清洁后的正文 HTML，保留原文 class 和结构 -->
  </div>
</article>
</body>
</html>
```

### 3.3 基础可读性 CSS

必须注入以下 CSS 到 `<style>` 中，确保文件在浏览器中打开时具备基本可读性（字号、行高、间距、代码高亮底色）：

```css
*, *::before, *::after { box-sizing: border-box; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif;
  font-size: 16px; line-height: 1.8; color: #333; max-width: 800px; margin: 0 auto; padding: 20px;
}
article { margin-bottom: 40px; }
article .article-meta h1 { font-size: 24px; margin-bottom: 8px; }
article .article-meta .meta-info { font-size: 13px; color: #999; }
article .article-meta .meta-info span { margin-right: 16px; }
article .article-meta .meta-info a { color: #666; }
article hr { margin: 20px 0; border: none; border-top: 1px solid #eee; }
article .article-body img { max-width: 100%; height: auto; }
article .article-body pre {
  background: #f5f5f5; border-radius: 4px; padding: 16px; overflow-x: auto;
  font-size: 14px; line-height: 1.6; white-space: pre-wrap; word-wrap: break-word;
}
article .article-body code {
  font-family: "SF Mono", Menlo, Monaco, Consolas, monospace;
  background: #f5f5f5; border-radius: 2px; padding: 2px 4px; font-size: 0.9em;
}
article .article-body pre code { background: transparent; padding: 0; }
article .article-body blockquote {
  margin: 16px 0; padding: 8px 16px; border-left: 3px solid #ccc; background: #fafafa; color: #555;
}
article .article-body table {
  border-collapse: collapse; width: 100%; margin: 16px 0;
}
article .article-body th, article .article-body td {
  border: 1px solid #ddd; padding: 8px 12px; text-align: left;
}
article .article-body th { background: #f0f0f0; font-weight: 600; }
article .article-body ul, article .article-body ol { padding-left: 24px; }
article .article-body a { color: #1a73e8; }
```

> 注：以上 CSS 为基础保底样式。若原文正文区域的 `<style>` 块中有更精确的样式（如掘金 `.markdown-body` 的粉色主题样式），原文样式应优先生效，基础样式仅作回退。

### 3.4 文件名冲突处理

若目标文件名已存在，追加 `_2`、`_3`... 后缀，确保不覆盖已有文件。

### 3.5 文件名非法字符

非法字符（`/` `\` `:` `*` `?` `"` `<` `>` `|`）替换为 `_`，连续多个下划线合并为一个，首尾下划线去除。

---

## 四、异常处理机制

### 4.1 内容获取异常

> 核心原则：降级不放弃，每一步失败都有下一条路，直到最后人工兜底。

文章获取降级策略：

```
Step 1: web_fetch（format=html，轻量 HTTP 请求）
  ├─ 成功（返回完整 HTML → 进入正文提取流程）
  └─ 失败（超时/空内容/反爬页面）↓

Step 2: Chrome Headless 渲染（用于绕过 JS 反爬）
  ├─ 前置检查：系统已安装 Chrome（检查 /Applications/Google Chrome.app/Contents/MacOS/Google Chrome 或 which google-chrome）
  ├─ 命令：chrome --headless --disable-gpu --dump-dom --no-sandbox --virtual-time-budget=10000 "<URL>" > output.html
  ├─ 成功（返回完整渲染后 DOM → 进入正文提取流程）
  └─ 失败（Chrome 不可用/超时/仍为空）↓

Step 3: web_fetch 重试，format=text
  ├─ 成功 → 检查是否返回正文原始 HTML（某些平台 text 模式反而返回完整 HTML）
  └─ 失败 ↓

Step 4: 人工兜底
  └─ 说明失败原因，请求用户提供替代链接或文章原文
```

**判定规则**：
- web_fetch format=html 优先，目标获取完整 HTML 源码
- **反爬页面识别**：返回内容极短（如 `<body></body>`）、包含 `byted_acrawler` / `_$jsvmprt` / `window.location.reload()` 等反爬特征、无 `<title>` 标签等情况，视为反爬拦截，直接跳到 Step 2
- Chrome headless 模式通过执行 JavaScript 绕过反爬验证，输出经渲染后的完整 DOM
- 降级提示：每次降级时用一句话告知用户，例如："web_fetch 获取失败（反爬拦截），正在使用 Chrome headless 渲染..."

### 4.2 正文区域定位失败

若步骤 3 的语义化定位全部失败：

1. 保留 `<body>` 内全部内容，删除 `<script>` 和 `<link>` 标签
2. 在文件头部添加明显的提示横幅：`⚠️ 未能精确定位正文区域，以下为页面全部内容，可能包含导航等非正文信息`
3. 正常注入基础 CSS，确保页面可读

### 4.3 图片提取异常

正文内 `<img>` 处理：

1. 若懒加载属性全为空、且 `src` 是占位图/空值，保留原样不做修改
2. 若图片 URL 是相对路径，尝试拼接页面域名补全为绝对 URL
3. 绝对不允许将 `data:image/svg+xml` 或 1×1 透明 GIF 写入最终的 `src`

---

## 五、完成 Checklist

下载完成后逐项确认：

- [ ] 输出单文件 `{标题}.html`，路径在 `article-downloads/` 下
- [ ] 文件为合法 HTML5（`<!DOCTYPE html>` 开头）
- [ ] 元数据（标题/作者/时间/来源）嵌入 `<article>` 头部
- [ ] 正文 HTML 结构完整，未转 Markdown，保留原文 class
- [ ] 非正文 DOM 节点（导航/评论区/推荐等）已删除
- [ ] 基础可读性 CSS 已注入
- [ ] 图片 `src` 已从懒加载属性修正为真实 URL
- [ ] 平台跳转链接已还原为真实目标地址
- [ ] 文件名不含非法字符
- [ ] 双击文件可在浏览器中正常打开阅读

## 参考文档

- [微信公众号文章下载坑点](references/wechat-pitfalls.md) — data-src 正则陷阱、Chrome 渲染流程、代码块语法高亮注入等实践经验
