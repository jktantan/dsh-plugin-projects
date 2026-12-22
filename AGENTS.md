# AGENTS.md — 开发规范与纪律

本文件只写本仓库的规范与纪律。功能、用法与设计背景见 `README.md` 与 `docs/DESIGN.md`。

## 动手前

- 先读 `README.md` 和与改动相关的 `docs/DESIGN.md` 段落，再读要改的代码与对应测试；以仓库当前代码和测试为准，不凭记忆或旧文档猜行为。
- 先定位改动属于哪一半，不要跨半边乱改：
  - `host/index.js`：Host 侧（项目数据、`/projects-api` 路由、`projects_*` 工具）。
  - `client/index.js`：Client 侧（看板页面，浏览器直接加载的模块）。
  - `test/host.test.mjs`、`test/client.test.mjs`：与上面两个文件一一对应的测试。
  - `cordis.patch.yml`、`package.json`、`locale/en.json`、`locale/zh.json`、`icon.svg`：插件/包声明、文案与图标。
- 保持零依赖、无构建步骤：`package.json` 没有 `dependencies`/`devDependencies`，`host/index.js` 与 `client/index.js` 就是直接发布的源码。除非任务明确要求，不要引入第三方依赖、打包器、转译步骤或提交生成产物。
- 沿用现有风格：ESM（`"type": "module"`）；2 空格缩进、单引号、行尾不加分号；Node 内置模块用 `node:` 前缀；注释用英文，解释“为什么”而不是复述代码。
- 改动前先看 `git status`：工作区里可能已有别人的未提交改动或本地生成物（如 `.gitignore`、`.codegraph/`），不要覆盖、回退或顺手提交它们。

## 改动纪律

- 只改任务范围内的文件；不要顺手格式化、重排或重构无关代码。
- 行为变更必须带测试：Host 侧加到 `test/host.test.mjs`，Client 侧加到 `test/client.test.mjs`。测试只用 Node 内置模块（`node:test`、`node:assert/strict`），不引入测试框架。
- 测试只允许操作临时目录/临时 `DSH_HOME`（Host 测试用假 Cordis 上下文，Client 测试用假模块加载器加载 `client/index.js`）；不得读写真实的 `$DSH_HOME/projects/` 或真实会话数据。
- 不得删除、跳过或放宽既有断言来换取全绿；不要留下 `test.only` / `test.skip`。为修 bug 而改断言时，先确认旧断言为何不再成立。
- 不得削弱既有的安全与数据约束（如写路由的 CSRF 校验、页面写面限制、路径/长度上限、原子写入与失败回滚）；任务确实要求变更时，同步更新实现、测试和文档。
- 用户可见行为、配置、限制或接口变化时，同步更新 `README.md`、`docs/DESIGN.md` 及 `locale/*.json`（`en.json`/`zh.json` 的 `detail` 分别指向 `docs/DETAIL.md`/`docs/DETAIL.zh.md`），不让文档与实现脱节。
- 描述会话归档与失败后的清理时必须如实写明口径：那是尽力而为（best-effort）的**归档**，不是物理删除——Session 字节仍留在 `$DSH_HOME/sessions/`，归档只是把会话从默认侧栏隐藏并拒绝后续模型步骤；不得写成“删除会话”或宣称释放磁盘空间。
- 描述删除能力必须如实区分，不得混淆或夸大：**删除项目**是永久删除项目自有数据（项目记录、任务、共享记忆、受管 worktree 及其分支），但不删除或修改用户的 workspace 源目录，也不物理删除 DSH 会话日志——仅对项目记录的 worker 会话尽力归档；**归档会话**不是“删除会话”（口径同上一条）。任何文案、文档、工具描述或汇报都不得写成“删除项目会删掉 workspace 或会话日志”，也不得宣称归档或删除项目会释放会话占用的磁盘空间。
- 除非任务明确要求，不要改 `package.json` 的 `name`、`version`、`repository`、`files`、`exports`、`license` 等发布元数据；新增要发布的文件时，确认 `files`/`exports` 是否需要一并更新。

## 完成改动后的检查与验证（必须）

在仓库根目录运行：

```sh
npm run check   # node --check host/index.js && node --check client/index.js
npm test        # node --test test/host.test.mjs test/client.test.mjs
```

- 交付前必须实际运行 `npm run check` 与 `npm test`；只改某半边时可先用 `node --test test/host.test.mjs` 或 `node --test test/client.test.mjs` 单跑，但以 `npm test` 结果为准。
- 仓库没有 lint、格式化、类型检查或构建脚本；不要声称运行过不存在的命令（如 `npm run build`、`npm run lint`），也不要新增这类脚本，除非任务要求。
- 涉及发布内容时，可运行 `npm pack --dry-run` 核对打包清单（`test/` 和本文件不进包；`LICENSE`、`README.md`、`host/`、`client/`、`docs/` 等随包发布）。
- 测试基线（2026-12-22 14:57 实测，Windows，Node v24.23.0）：`npm run check` 通过（exit 0）；`npm test` 全量 237/237 通过（`test/host.test.mjs` 145/145、`test/client.test.mjs` 92/92），0 失败；早先在 Windows 上失败的用例均已修复。不得为凑绿削弱、跳过或删除断言；若基线随仓库演进发生变化，以当次实际运行结果为准，并更新共享记忆中的记录。
- 汇报必须写清：改了哪些文件、实际跑了哪些命令、各自结果（通过/失败及失败用例），以及无法检查的项；不得把失败或未运行说成通过。

## 提交与仓库卫生

- 没有任务的明确要求，不要 `git commit`、`git push`、打标签或发版。
- 需要提交时只提交本任务改动的文件，逐项 `git add <path>`；不要用 `git add -A` / `git commit -a` 把工作区里别人的改动一起带上。
- 提交信息沿用仓库的 Conventional Commits 前缀（如 `feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`chore:`、`ci:`），发布提交写作 `chore: release <version>`。
- 不要提交本地缓存、环境或生成物：`node_modules/`、`.env*`、`*.log`、`.dsh-meow/`、`.codegraph/` 等；`.gitignore` 只覆盖了其中一部分，提交前务必看 `git status`。`.gitignore` 的改动只能来自任务本身。
- 发布由 `.github/workflows/release.yml` 在推送 `v*` 标签时触发，标签必须等于 `v` + `package.json` 的 `version`；CI 会运行 `npm run check`、`npm test`、`npm pack --dry-run`。没有授权不要打标签或手动改版本号。

## 许可证与上游归属（fork）

- 本仓库是上游 `fatwang2/dsh-projects` 的 fork，现以 `@jktantan/dsh-plugin-projects` 自用发布：`package.json` 的 `name`/`repository`/`homepage`/`bugs` 与 git `origin` 均指向自己的 `jktantan/dsh-plugin-projects`；上游仍是 `fatwang2/dsh-projects`。本仓库以 MIT 许可发布（`package.json` 的 `"license": "MIT"`，全文见 `LICENSE`）。
- 必须原样保留 `LICENSE` 中的 MIT 许可全文与版权声明（`Copyright (c) 2026 dsh-projects contributors`）；不得删除、改写或替换成更严格的许可。
- 从上游同步、cherry-pick 或拷贝代码、文档、资源时，保留原有版权与许可声明，不把上游成果改写成自己的归属；新增第三方代码前先确认许可与 MIT 兼容并保留其声明。
- 修改 `LICENSE` 或 `package.json` 的 `license` 字段必须得到任务明确授权。
