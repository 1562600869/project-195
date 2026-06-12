# 导航栏 CSS 使用文档

> 本文档说明带有搜索框的导航栏中 `.logo`、`.nav-links`、`.search-box` 三个模块的 Flex 布局方式以及响应式折叠断点。

---

## 1. 整体结构

导航栏使用 `<nav class="navbar">` 作为外层 Flex 容器，内部包含三个子模块和一个移动端汉堡菜单按钮：

```html
<nav class="navbar">
  <div class="logo">…</div>
  <ul class="nav-links">…</ul>
  <div class="search-box">…</div>
  <button class="hamburger">…</button>
</nav>
```

---

## 2. `.navbar` — 外层 Flex 容器

| 属性 | 值 | 说明 |
|------|-----|------|
| `display` | `flex` | 启用 Flexbox 布局 |
| `align-items` | `center` | 所有子元素在交叉轴（垂直方向）上居中 |
| `justify-content` | `space-between` | 首尾元素贴边，中间元素等分间距 |

`.navbar` 本身是一个水平方向的 Flex 行，高度固定为 `60px`，左右内边距 `24px`。

---

## 3. `.logo` — 品牌标识

```css
.logo {
  flex: 0 0 auto;   /* flex-grow: 0, flex-shrink: 0, flex-basis: auto */
  margin-right: 24px;
}
```

### 布局说明

- **`flex: 0 0 auto`**：Logo 不参与伸缩，始终占据其内容（文字或图片）的固有宽度。
- **`margin-right: 24px`**：与右侧导航链接保持固定间距。
- Logo 内部的 `<a>` 标签设置了 `white-space: nowrap`，防止文字折行。

---

## 4. `.nav-links` — 导航链接列表

```css
.nav-links {
  display: flex;
  align-items: center;
  gap: 8px;
  list-style: none;
  flex: 1 1 auto;   /* flex-grow: 1, flex-shrink: 1, flex-basis: auto */
}
```

### 布局说明

- **自身也是 Flex 容器**：`display: flex` 使链接列表项水平排列。
- **`gap: 8px`**：各链接项之间保持 8px 的间距。
- **`flex: 1 1 auto`**：导航链接占据 `.logo` 和 `.search-box` 之外的所有剩余空间，并可随窗口宽度伸缩。
- 每个链接项 `<a>` 使用 `display: block`、`padding` 和 `border-radius` 实现可点击的块状区域，并带有 `hover` 背景色变化。

---

## 5. `.search-box` — 搜索框

```css
.search-box {
  display: flex;
  align-items: center;
  flex: 0 0 auto;
  margin-left: 16px;
}
```

### 布局说明

- **自身也是 Flex 容器**：`display: flex` 使输入框和按钮在同一行内水平排列。
- **`flex: 0 0 auto`**：搜索框不参与伸缩，占据内容固有宽度。
- **`margin-left: 16px`**：与左侧导航链接保持间距。
- 输入框 `<input>` 的 `border-radius` 仅在左侧设置圆角（`4px 0 0 4px`），按钮 `<button>` 仅在右侧设置圆角（`0 4px 4px 0`），两者拼接形成完整的圆角搜索栏。
- 输入框聚焦时通过 `transition` 平滑加宽（`180px → 220px`），提升交互体验。

---

## 6. 响应式折叠断点

导航栏定义了三个关键断点：

### 6.1 `max-width: 768px` — 平板 / 小屏折叠

```css
@media (max-width: 768px) {
  .nav-links   { display: none; }
  .search-box  { display: none; }
  .hamburger   { display: flex; }
}
```

- 当视口宽度 **≤ 768px** 时，隐藏 `.nav-links` 和 `.search-box`，仅保留 `.logo` 和 `.hamburger` 汉堡菜单按钮。
- `.hamburger` 默认 `display: none`，在此断点下变为 `display: flex`，呈现三条横线图标。

### 6.2 `max-width: 480px` — 手机屏幕

```css
@media (max-width: 480px) {
  .logo a     { font-size: 1.1rem; }
  .navbar     { padding: 0 12px; }
}
```

- 当视口宽度 **≤ 480px** 时，缩小 Logo 字号和导航栏内边距以节约空间。

### 6.3 `min-width: 1200px` — 宽屏优化

```css
@media (min-width: 1200px) {
  .navbar            { padding: 0 48px; }
  .nav-links         { gap: 16px; }
  .search-box input  { width: 240px; }
}
```

- 当视口宽度 **≥ 1200px** 时，增大导航栏内边距、链接间距和搜索框宽度，充分利用宽屏空间。

---

## 7. 断点速查表

| 断点范围 | `.logo` | `.nav-links` | `.search-box` | `.hamburger` |
|-----------|---------|--------------|---------------|--------------|
| ≥ 1200px | 正常显示，大间距 | 显示，gap 16px | 显示，输入框 240px | 隐藏 |
| 769–1199px | 正常显示 | 显示，gap 8px | 显示，输入框 180px | 隐藏 |
| 481–768px | 正常显示 | **隐藏** | **隐藏** | 显示 |
| ≤ 480px | 字号缩小 | **隐藏** | **隐藏** | 显示 |

---

## 8. 文件结构

```
src/
├── index.html      ← 演示页面
├── styles.css      ← 导航栏样式
└── documentation.md ← 本文档
```

直接在浏览器中打开 `index.html` 即可查看效果，缩放窗口可观察各断点下的折叠表现。
