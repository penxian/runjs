# runjs · 在线 HTML/JS 编辑器

一个纯前端的在线代码编辑器：左边写 HTML / CSS / JS，右边实时预览运行结果。
基于 `CodeMirror 5 + RequireJS + jQuery`，无需后端、无需构建，打开即用。

## 功能

- **实时预览**：点击「运行」在右侧 iframe 中渲染编辑器内容
- **弹出新窗口预览**：勾选后将结果输出到独立窗口
- **代码高亮**：htmlmixed 模式，支持行号、自动闭合标签/括号、括号匹配、代码折叠
- **多主题**：内置 20+ 编辑器主题（eclipse、monokai 等）
- **文档类型切换**：HTML5 / HTML 4.01 / XHTML 等 DOCTYPE 可选
- **添加库**：一键向代码中插入 jQuery 等库的 `<script>`

## 使用

直接用浏览器打开 `index.html` 即可；或在目录下起一个静态服务器：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000/
```

## 目录结构

```
runjs/
├─ index.html            # 编辑器入口（CodeMirror + 预览 iframe）
├─ code.html             # 编辑器默认示例内容
├─ bower_components/     # 前端依赖（已内置，无需 bower install）
│  ├─ requirejs/         # AMD 加载器
│  ├─ codemirror/        # 编辑器（lib / addon / mode / theme）
│  ├─ jquery/
│  ├─ require-css/       # requirejs 的 CSS 加载插件
│  ├─ text/              # requirejs 的文本加载插件
│  └─ bootstrap/
├─ index.php             # 早期的 PHP 后端（MicroPHP），静态版不再使用
├─ hello/                # PHP MVC 示例代码（同 index.php，非必需）
├─ sql/tb.sql            # PHP 版数据库脚本
└─ bower.json            # 依赖清单（用于重新拉取 vendor）
```

## 关于依赖

历史版本依赖 `bower install` 生成 `bower_components/`，但该目录未被提交，
导致页面打不开。现已将所需依赖**内置到仓库**，因此：

- 克隆即可运行，无需 `bower install`；
- 可直接作为静态站点部署（见下）。

如需按 `bower.json` 重新拉取：

```bash
npx bower install
```

## 发布到 GitHub Pages

仓库内置 [.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml)，
push 到 `main`/`master` 后会自动把 `index.html`、`code.html`、`bower_components/`
发布到 GitHub Pages（无需构建步骤）。请在仓库 `Settings → Pages → Source`
中选择 **GitHub Actions**。

## 说明

- `index.php` 与 `hello/` 是早期的 PHP（MicroPHP 框架）后端，用于演示服务端接口，
  在纯静态部署中不会被执行，仅作存档保留。
- 在编辑器里「添加库」插入的是示例 CDN 地址，预览时需要联网加载。
