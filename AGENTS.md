# AGENTS

## 交互约定

- 与本仓库交互时，请始终使用中文回复（代码、路径、命令除外）。

## 优先级

- 作者在对话中的当次指令优先于本文件，本文件优先于技能中的流程要求。superpowers 等技能的流程在本仓库只作可选参考，作者已明确同意不必为满足技能流程而停下或补做步骤；spec 与 plan 仍按 [`docs/superpowers/AGENTS.md`](docs/superpowers/AGENTS.md) 的写法与格式写。
- 因本文件或技能而停下、请求确认或偏离任务时，说明是哪个文件的哪一句。

## 项目

- 本仓是 `airockchip/rknn_model_zoo` 的 fork：在 RKNN-Toolkit2 **1.6.0** 与 runtime **1.6.0** 上使用上游 `v2.5.0` 中支持 RV1106 的示例，目标板是 Luckfox Pico Max / Ultra W（RV1106，Buildroot，uClibc）。RV1103 与 glibc（Ubuntu 固件）未验证。
- 分支：`main` 只同步上游、不提交；默认分支 `dev` = 上游标签 `v2.5.0` + 本仓改动。同步上游合并标签（在 `pi/sync-v<版本>` 上 `git merge v<版本>` 后经 PR 并入），标签之间的上游修复需要时同样经 PR 单独合并 `upstream/main`；不 rebase `dev`，PR 一律用合并提交，不用 squash 或 rebase。
- 只能用 toolkit 1.6.0：Luckfox 固件的 `librknnmrt` 是 1.6.0，内核 `rknpu` 驱动 0.9.2，2.x 转出的模型与 2.x 的 runtime 都不能用。PyPI 只有 2.x，**不要 `pip install rknn-toolkit2`**。
- ⚠️ **`dev` 的 `3rdparty/rknpu2/` 仍是 2.5.0**（固定为 1.6.0 的 PR 合入前）：`build-linux.sh -t rv1106` 编出的 demo 自带 2.5.0 的 `librknnmrt`，在作者板子上不能运行。
- 带 RV1106 实现的 10 个示例中，1.6.0 上实测可用的是 mobilenet、yolov5（需改回旧的输出查询与后处理）、yolov6、yolov7、yolov8、yolox；LPRNet、yolov10、yolo11、yolo26 暂不可用（见去向表中的 spec）。

## 转换与构建

- **toolkit**：镜像中 `/opt/rknn-toolkit2/venv/bin/python`，不在 PATH 中；`python3` 是系统 Python，`python3.11` 不带 toolkit。它复制自 `yuangezhizao/rknn-toolkit2` 的 CI 镜像（[`.cursor/AGENTS.md`](.cursor/AGENTS.md)），venv 属主 root，加包用 `sudo -n /usr/local/bin/uv pip install --python /opt/rknn-toolkit2/venv …`。
- **转换**：在 `examples/<模型>/python/` 中运行 `/opt/rknn-toolkit2/venv/bin/python convert.py <onnx> rv1106 i8 [输出]`（mobilenet 为 `mobilenet.py --model … --target rv1106 --dtype i8`）；RV1106 只支持 `i8`。ONNX 用 `(cd ../model && sh download_model.sh)` 下载。
- **交叉编译**：uClibc 工具链不在镜像中，从 luckfox-pico SDK 稀疏检出：`git clone --depth 1 --filter=blob:none --sparse -b dev https://github.com/yuangezhizao/luckfox-pico.git /tmp/luckfox-pico && git -C /tmp/luckfox-pico sparse-checkout set tools/linux/toolchain`，再 `GCC_COMPILER=/tmp/luckfox-pico/tools/linux/toolchain/arm-rockchip830-linux-uclibcgnueabihf/bin/arm-rockchip830-linux-uclibcgnueabihf bash build-linux.sh -t rv1106 -a armhf -d <示例>`。产物在 `install/rv1106_linux_armhf/rknn_<示例>_demo/`，`build/` 与 `install/` 已被忽略。
- **板上运行**：`LD_LIBRARY_PATH` 设为 demo 下 `lib/` 的绝对路径，先 `RkLunch-stop.sh`；除 mobilenet 外初始化失败也可能返回 0，以输出为准。
- 模拟器结果不代表板上 NPU 的精度与速度，以物理板子为准。

## 测试与检查

- 本仓暂无单元测试。新增或修改 shell 脚本先在本地跑 `shellcheck -x -P SCRIPTDIR <脚本>`，CI 要求 0 条（含 style 级）。
- 改了 spec 或 plan 跑 `python3 tests/tools/docs/check-headings.py`（CI 同样检查）；改了 Dockerfile 按 [`.cursor/AGENTS.md`](.cursor/AGENTS.md) 验证两份镜像。plan 另有要求时以 plan 为准。
- 主 CI 在指向 `dev` 的 PR 每次推送、`dev` 上不只改 `.md` 的推送、每月定时与手动触发时运行，改了根 `AGENTS.md` 时另有体积检查；同一 PR 的新推送会取消正在运行的 CI，只改文档的修订尽量攒到一起推送。修改 `.cursor/Dockerfile` 的 PR 在合并前 `build-image` 必然失败、容器 job 被跳过。
- 提交前用 `git diff --stat <已合入的上游标签> -- . ':!.cursor' ':!.github' ':!tests' ':!docs/superpowers' ':!AGENTS.md'` 列出上游文件的改动，有则在 PR 中写明。

## 提交约定

- 标题按 [cz-conventional-emoji v1.1.8](https://github.com/gaoac/cz-conventional-emoji/blob/v1.1.8/engine.js#L21) 的格式 `<type>(<scope>): <emoji> <描述>`：先选与改动相符的 gitmoji，type 由 emoji 决定（取该文件的 `GITMOJI_TYPE_MAP`，未列出的取 gitmoji 名称），如 ✨ `feat`、🐛 `fix`、📝 `docs`、✅ `test`、👷 `ci`、🔧 `chore`、🔨 `hammer`、💡 `comments`；scope 必填，取改动所在的模块，常用的见 `git log`；描述用一句动宾短语，不加句号。例外：Dockerfile 提交沿用各仓惯用的 `chore(cloud-env): 🐳`。
- 一个提交只做一件事，一句话说不清就拆开。
- 正文写 diff 看不出的内容：要解决的问题与根因、为什么选这个做法（必要时写被否决的替代）、副作用与合并后须知；不复述改了哪些文件，不写过程；简单改动可以不写正文。
- 正文写成「- 」开头的要点，每条只讲一件事。
- 本仓是 fork，提交、PR 正文与评论中的 PR 或 issue 写完整链接或 `owner/repo#N`，不写裸 `#N`：GitHub 会把它解析到本 fork 或上游。
- 关联的 spec 写成文末脚注 `Refs: docs/superpowers/specs/<文件>.md §X`，它不能代替正文中的原因。
- spec 与 plan 放在 PR 的最后一个提交。

## 去向表

| 要做的事 | 先读 |
|---|---|
| 改 Cloud Agent 环境：`.cursor/` 下的 Dockerfile、`install.sh`、`start.sh`、`environment.json` | [`.cursor/AGENTS.md`](.cursor/AGENTS.md) |
| 改 workflow、排查 CI 失败 | [`.github/AGENTS.md`](.github/AGENTS.md) |
| 写或改 `docs/superpowers/` 下的 spec、plan | [`docs/superpowers/AGENTS.md`](docs/superpowers/AGENTS.md) |
| 判断示例能否用于 RV1106、板上为何失败 | spec [`2026-11-30-rknn-model-zoo-cloudagent-env-design.md`](docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md) §2.3、§2.11、§2.12 |
| 了解 toolkit 1.6.0 的 API 与算子支持 | `yuangezhizao/rknn-toolkit2` 仓 `dev` 的 `doc/` |
| 新增给 agent 的约定 | 本文件只写几乎每个任务都用得到、读代码推不出来的内容，其余写进对应目录的 `AGENTS.md`（[放置原则](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/blob/dev/docs/superpowers/specs/2026-11-01-lvgl-example-agents-md-slim-design.md) §3.1）；本文件不超过 9 KiB |

## Cursor Cloud specific instructions

只适用于 Cursor Cloud Agent 的 VM。

- **身份**：提交身份为仓库配置的 `Cursor Agent <cursoragent@cursor.com>`，带 SSH 签名。环境会注入 `GIT_AUTHOR_*`、`GIT_COMMITTER_*`，提交、rebase 前要加 `env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL`。
- **`Co-authored-by` 尾注**：`.git/config` 的 `core.hooksPath` 指向 `~/.cursor/agent-hooks/<id>/`，其中的 `commit-msg` 与 `prepare-commit-msg` 由 Cursor 在每次 Agent Run 启动时生成，会把发起本次 Run 的 Cursor 账户追加为 `Co-authored-by`（`prepare-commit-msg` 在 `--no-verify` 时也运行）。本仓允许带该尾注，但地址只能是 `远哥制造 <yuangezhizao@users.noreply.github.com>`。
  - 每次 Run 第一次提交前，查看两个 `*.cursor.co-author` 文件中的 `CO_AUTHORS`，不是该地址就改成它；只对本次 Run 有效。
  - 不要用 `--no-verify`（`pre-commit` 做密钥扫描）；推送前用 `git log --format=%B origin/dev..HEAD | grep -i co-authored-by` 确认没有其他地址。
- **保留作者时间**：rebase（含 fixup、reword）和 `--amend` 都要保留 author time，committer time 可以变化。不要用 `--reset-author`、`--ignore-date`、`--date`，也不用 `--committer-date-is-author-date`。
- **PR 与 GitHub 账户**：推送可以使用 Cloud Agent 自带的 `cursor` 账户凭据，创建、更新 PR 用其自带的 PR 管理工具。`gh`（`cursor` 账户）的写操作会返回 HTTP 403 `Resource not accessible by integration`，需要时请作者 `gh auth login` 登录本人账户，登录随时可能被环境刷新覆盖。本仓是 fork，`gh pr create` 要加 `-R yuangezhizao/rknn_model_zoo --base dev`。
- **打码**：`git remote -v`、push 报错可能显示带令牌的地址，输出前要先打码。
