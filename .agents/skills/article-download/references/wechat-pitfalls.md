# 微信公众号文章下载踩坑记录

## 1. 必须先 Chrome Headless 渲染

`web_fetch` 拉到的原始 HTML 中，文章正文 CSS 大量由 JS 动态注入（语法高亮、响应式布局等），静态提取会丢失所有动态样式。

```
首选流程：Chrome --headless --dump-dom → 提取 body → 构建离线 HTML
```

Chrome 命令行：
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --dump-dom --no-sandbox \
  --virtual-time-budget=15000 "$URL" > rendered.html
```

## 2. data-src → src 的两个正则陷阱

### 陷阱 A：`(?<!\w)` 拦不住 `-` 字符

```python
# ❌ 错误 — `-` 不是 `\w`，所以 `(?<!\w)` 对 `data-src` 中的 `src` 返回 True
re.search(r'(?<!\w)src\s*=', '<img data-src="...">')  # 会匹配到！

# ✅ 正确 — 用 `(?:^|\s)` 限定前面必须是行首或空白
re.search(r'(?:^|\s)src\s*=', '<img data-src="...">')  # 不匹配
```

### 陷阱 B：Chrome 已渲染的 img 不能跳过 data-src 清理

Chrome headless 可能已经将某些图片的 `data-src` 同时写成了 `src`。此时不能因已有 `src` 就跳过 `data-src` 的清理：

```python
def fix_img(match):
    tag = match.group(0)
    # ...
    # ⚠️ data-src 清理必须无条件执行，不能放在 if/else 分支内
    tag = re.sub(r'\s*data-src\s*=\s*["\'][^"\']*["\']', '', tag)  # 总是执行
    tag = re.sub(r'\s*data-lazy-src\s*=\s*["\'][^"\']*["\']', '', tag)
    # 只有没有真实 src 时才插入
    if not has_real_src and real_src:
        tag = re.sub(r'(<img\s)', f'\\1src="{real_src}" ', tag)
```

## 3. 不要带 WeChat 平台框架 CSS

WeChat 完整页面中有大量 UI 框架样式（WeUI、mp-common-components），这些 CSS 是为导航栏、评论区、弹窗等页面外壳设计的，包含大量 `overflow:hidden` + `text-overflow:ellipsis` + `white-space:nowrap` + `-webkit-line-clamp` 的组合规则。当这些规则意外命中文章正文内的 `<code>`/`<span>` 元素时，会导致代码块内容被截断显示为 `...`。

**结论：离线保存时只用干净的基础 CSS，不要引入 WeChat 页面框架样式。**

## 4. 代码块必须手动注入语法高亮 CSS

微信公众号的代码块使用 `code-snippet__*` 系列类名做语法高亮：

```html
<pre class="code-snippet__js" data-lang="sql">
  <code><span leaf=""><span class="code-snippet__keyword">SELECT</span></span></code>
  <code><span leaf=""><span class="code-snippet__number">1</span></span></code>
</pre>
```

CSS 类名对照：
| 类名 | 作用 |
|------|------|
| `code-snippet__keyword` | 关键字（SELECT、INSERT 等） |
| `code-snippet__string` | 字符串 |
| `code-snippet__number` | 数字 |
| `code-snippet__comment` | 注释 |
| `code-snippet__built_in` | 内置函数（echo、cat 等） |
| `code-snippet__operator` | 运算符 |
| `code-snippet__type` | 类型（DECIMAL、DOUBLE） |
| `code-snippet__variable` | 变量 |
| `code-snippet__literal` | 字面量 |
| `code-snippet__meta` | 元信息（#!/bin/bash） |
| `code-snippet__bullet` | 列表项序号 |
| `code-snippet__selector-attr` | CSS 选择器属性 |
| `code-snippet__emphasis` | 强调 |
| `code-snippet__section` | 段落 |
| `code-snippet__title` | 标题 |
| `code-snippet__subst` | 替换 |
| `code-snippet__line-index` | 行号索引（应隐藏） |
| `code-snippet__js` | 容器块 |
| `code-snippet__fix` | 固定容器 |

这些类的样式由微信 JS 动态注入，Chrome `--dump-dom` 不会捕获，必须手动写入。推荐暗色主题配色：

```css
.code-snippet__js { background: #2b2b2b !important; color: #a9b7c6 !important; }
.code-snippet__keyword { color: #cc7832 !important; font-weight: bold; }
.code-snippet__string { color: #6a8759 !important; }
.code-snippet__number { color: #6897bb !important; }
.code-snippet__comment { color: #808080 !important; font-style: italic; }
.code-snippet__built_in { color: #8888c6 !important; }
.code-snippet__variable { color: #9876aa !important; }
.code-snippet__literal { color: #cc7832 !important; }
.code-snippet__meta { color: #bbb529 !important; }
.code-snippet__title { color: #ffc66d !important; }
.code-snippet__selector-attr { color: #6a8759 !important; }
.code-snippet__line-index { display: none; }
```

同时必须确保 `<pre>` 不被意外样式覆盖：

```css
.rich_media_content pre {
  white-space: pre !important;
  background: #2b2b2b;
}
.rich_media_content pre code {
  display: block;
  white-space: pre !important;
}
```

## 5. 宽度适配

微信公众号桌面版原生渲染宽度为 **677px**（非 375px 移动端，也非 800px 桌面端）。使用 `max-width: 677px; margin: 0 auto` 居中。

## 6. 标题提取

微信公众号 `<title>` 为空，必须从 og 标签提取：
```python
title = re.search(r'<meta\s+property="og:title"\s+content="([^"]*)"', content).group(1)
```
