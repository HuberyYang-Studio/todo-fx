<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="todo-fx · HuberyYang Studio">
</picture>
</h1>

<p align="center">Keep text selectable and readable while an effect plays.</p>

<p align="center"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>　　<strong><a href="src/index.ts">Core</a></strong> · <a href="src/vue/">Vue</a> · <a href="#checks">Tests</a></p>

<p align="center"><a href="./package.json"><img alt="Stage · dev" src="https://img.shields.io/badge/Stage-dev-485366?style=flat"></a> <a href="src/vue/"><img alt="Vue · adapter" src="https://img.shields.io/badge/Vue-adapter-485366?style=flat"></a> <a href="https://github.com/HuberyYang-Studio/todo-fx/actions/workflows/ci.yml"><img alt="CI · —" src="https://github.com/HuberyYang-Studio/todo-fx/actions/workflows/ci.yml/badge.svg"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## Try it in the playground

> In development. This guide uses the source tree. There is no published npm installation step here.

Select a line of animated text, copy it and paste it into a plain text editor. The original characters should come through. Compare the host fixture with the Vue fixture.

Use Node.js 24 or Node.js 22.22.1 or later in the 22.x line, with pnpm 12.5.1. The second command downloads the browser engines used by the tests.

```sh
pnpm install
pnpm exec playwright install chromium firefox webkit
pnpm play
```

## Where the text lives

The [core](src/index.ts) keeps real text in the DOM. During the effect the text can be transparent, but it still takes up space and remains available for selection and assistive technology. Unsupported browsers can show the original text.

Start in [effects](src/effects/) to follow a visual effect. The [Vue adapter](src/vue/) connects it to Vue components.

## Checks

| Command | Scope |
| --- | --- |
| `pnpm typecheck` | TypeScript and Vue files |
| `pnpm lint` | ESLint and import boundaries |
| `pnpm build` | Build `dist` and run publint and attw |
| `pnpm test` | Unit tests, Chromium, Firefox, WebKit and the built package |

After a rendering change, check selection, line wrapping and the plain-text fallback as well as the animation.

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
