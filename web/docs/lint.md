# Lint 指南

项目使用 ESLint 与 TypeScript 保持代码质量与风格一致。

## ESLint

### 常用参数

**指定路径**：在命令后追加文件或目录。

```sh
pnpm eslint [options] file.js [file.js] [dir]
```

**`--cache`**：缓存 Lint 结果，加快后续运行。默认开启；仅在结果异常时关闭。

**`--concurrency`**：多线程 Lint。可用 `--concurrency=auto` 或指定线程数。

**`--fix`**：自动修复可修复项。提交前请检查 diff，避免误改。

**`--quiet`**：只显示 error，隐藏 warning。

**`--suppress-all`**：临时压制 error 并记录，便于 CI 通过。应择机修复。

**`--prune-suppressions`**：修复底层问题后清理过时压制项。

### 自动修复与压制策略

建议在编辑器中配置「保存时自动修复 ESLint」。提交钩子会运行 `vp staged`，对暂存文件做可自动修复的 ESLint 修改。合并、rebase、cherry-pick 时会跳过钩子以免打断流程。

历史遗留问题记录在 `eslint-suppressions.json`；无需手动 prune（钩子已带 `--pass-on-unpruned-suppressions`），PR 的 CI 会协助清理。

### 类型感知 Lint

部分规则需要类型信息（如 [no-leaked-conditional-rendering]）。[typescript-eslint 类型 Lint](typed linting via typescript-eslint) 较慢，因此使用 [TSSLint]：

```sh
pnpm lint:tss
```

提交或推送前可用于全量校验。

### 新增插件或规则

若新规则导致大量报错或 `--fix` 产生巨大 diff，先引入规则再用 `--suppress-all` 压制，后续逐步修复。

浮层 import 策略见 [Overlay 指南](./overlay.md)。

## 类型检查

编辑器中应对打开文件提供 TypeScript 提示。也可命令行全量检查：

```sh
pnpm type-check
```

由 [`tsgo`](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0-beta)（TypeScript 7 原生编译器）驱动，比 `tsc` 更快。

[ESLint bulk suppressions blog post]: https://eslint.org/blog/2025/04/introducing-bulk-suppressions
[ESLint multi-thread linting blog post]: https://eslint.org/blog/2025/08/multithread-linting
[TSSLint]: https://github.com/johnsoncodehk/tsslint
[no-leaked-conditional-rendering]: https://www.eslint-react.xyz/docs/rules/no-leaked-conditional-rendering
[typed linting via typescript-eslint]: https://typescript-eslint.io/getting-started/typed-linting
