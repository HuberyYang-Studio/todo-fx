<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="todo-fx · HuberyYang Studio">
</picture>
</h1>

<p align="center">给文字加特效，保留原文的选择和朗读能力。</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong>　　<strong><a href="src/index.ts">内核</a></strong> · <a href="src/vue/">Vue 适配</a> · <a href="#检查项目">测试</a></p>

<p align="center"><a href="./package.json"><img alt="Stage · dev" src="https://img.shields.io/badge/Stage-dev-485366?style=flat"></a> <a href="src/vue/"><img alt="Vue · adapter" src="https://img.shields.io/badge/Vue-adapter-485366?style=flat"></a> <a href="https://github.com/HuberyYang-Studio/todo-fx/actions/workflows/ci.yml"><img alt="CI · —" src="https://github.com/HuberyYang-Studio/todo-fx/actions/workflows/ci.yml/badge.svg"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## 在本地试试文字特效

> 项目仍在开发中。下面直接从源码启动，暂不提供 npm 安装命令。

选中一行带特效的文字，复制到纯文本编辑器里，检查原始文字是否完整。分别在宿主页和 Vue 示例页试一次。

使用 Node.js 24，或 22.x 中的 22.22.1 及以上版本，配合 pnpm 12.5.1。第二条命令会下载测试用的浏览器内核。

```sh
pnpm install
pnpm exec playwright install chromium firefox webkit
pnpm play
```

## 文字在哪里

[内核](src/index.ts)把原文保留在 DOM 中。特效播放时，原文可以变透明，仍然占据原来的空间，也可以被选中和朗读。浏览器不支持特效时，页面仍可显示原文。

从[特效实现](src/effects/)查看绘制过程，再看 [Vue 适配层](src/vue/)如何接入组件。

## 检查项目

| 命令 | 范围 |
| --- | --- |
| `pnpm typecheck` | TypeScript 和 Vue 文件 |
| `pnpm lint` | ESLint 和依赖方向 |
| `pnpm build` | 构建 `dist` 并运行 publint 和 attw |
| `pnpm test` | 单元测试、三个浏览器内核及构建产物测试 |

修改渲染后，除了观察动效，还要检查选区、换行和原文回退。

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
