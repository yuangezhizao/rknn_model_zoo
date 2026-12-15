# RKNN Model Zoo — GitHub Actions CI 实施计划

> **For agentic workers:** 作者同意本仓不必严格遵循 superpowers 的执行流程（根 `AGENTS.md`「优先级」）；按下面的 Task 顺序执行，复选框（`- [ ]`）用于跟踪。spec 的设计问题均已定，Task 2 起按此执行。

**Goal:** 以 toolkit 仓 `dev`（`cd8463e`）为底为本仓新增 GitHub Actions：GHCR 镜像（provenance 签名与复用验证）、10 个 RV1106 示例的模型转换（下载 ONNX 并核对 SHA-256，核对版本、字节数、`align_surf` 条数与 mobilenet 的模拟器结果）、10 个 RV1106 demo 的 uClibc 交叉编译（部署目录带模型，兼容性检查，记录 `librknnmrt` 版本）、ShellCheck、文档检查（脚本入库）、根 `AGENTS.md` 体积检查，以及 `.github/AGENTS.md` 与相关说明；回填 PR #1 的 V6、V7。

**Architecture:** 推送 spec 与 plan、开草稿 PR、grilling（Task 1）；检查脚本入库与 `docs/superpowers/AGENTS.md`「检查」（Task 2）；主 workflow 的 `build-image`、`convert-rv1106-models`、`build-rv1106-demos`（Task 3）；`shellcheck`、`doc-check`（Task 4）；体积检查 workflow（Task 5）；两份 Dockerfile 的注释（Task 6）；三份 `AGENTS.md` 与新增的 `.github/AGENTS.md`（Task 7）；本地 V1–V3（Task 8）；开发期 CI（Task 9）；回填 PR #1 文档、整理提交、V5、精简 plan（Task 10）；合并前审查（Task 11）；作者执行的项（Task 12）。

**Tech Stack:** GitHub Actions（`ubuntu-24.04`）、GHCR、`actions/checkout@v7`（稀疏检出）、`docker/login-action@v4`、`actions/attest@v4`、`actions/upload-artifact@v7`、`actions/download-artifact@v8`、`gh attestation verify`、RKNN-Toolkit2 1.6.0（镜像中的 venv）、CMake、`arm-rockchip830-linux-uclibcgnueabihf`、Python 3 + markdown-it-py、ShellCheck、actionlint、Docker（临时安装）。

**Spec:** [`docs/superpowers/specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md`](../specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md)

---

## 1. Global Constraints

- 分支 `cursor/github-actions-ci-9d91`，起点 `origin/dev` `0c07ec0`；PR 指向 fork `yuangezhizao/rknn_model_zoo` 的 `dev`，开发期为草稿，执行者不合并、不改为 ready（作者确认后再改）。PR 只能以合并提交并入（PR #1 spec §3.2）。
- 参考源取 toolkit 仓 `dev` `cd8463e`（`/tmp/ref-rknn-toolkit2` 的克隆或固定提交的 raw 链接，附录 A.1）。
- 不改上游的任何文件：每个 Task 结束时 `git diff --stat v2.5.0 -- . ':!.cursor' ':!.github' ':!tests' ':!docs/superpowers' ':!AGENTS.md'` 为空；`git add` 只写明确的路径；PR #1 的 spec 与 plan 只在单独的提交中修改。
- 本地验证不得改写工作区：在 `/tmp` 中的副本（本地克隆或 `git archive`）中构建与运行。
- 提交身份 `Cursor Agent <cursoragent@cursor.com>`，SSH 签名；创建或改写提交的 git 命令前加 `env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL`。本次 Run 的两个 co-author 钩子已是 `远哥制造 <yuangezhizao@users.noreply.github.com>`；推送前 `git log --format=%B origin/dev..HEAD | grep -i co-authored-by` 只应出现该地址。
- rebase（含 fixup、reword）与 `--amend` 保留 author time，不用 `--reset-author`、`--ignore-date`、`--date`、`--committer-date-is-author-date`。
- 提交信息按根 `AGENTS.md`「提交约定」：`<type>(<scope>): <emoji> <描述>`，正文为「- 」开头的要点，PR 写完整链接或 `owner/repo#N`；末尾 `Refs: docs/superpowers/specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md §X`；spec 与 plan 放在 PR 的最后一个提交。
- 推送用 Cloud Agent 自带的凭据（`git push -u origin cursor/github-actions-ci-9d91`）；创建、更新 PR 用 PR 管理工具，不用 `gh` 写操作；输出中的令牌先打码。
- 新增或修改的 `.sh` 跑 `shellcheck -x -P SCRIPTDIR`，要求 0 条；workflow 跑 actionlint。
- 提交、推送前运行文档检查：Task 2 之前用临时检出的 toolkit 仓脚本，之后用入库的 `tests/tools/docs/check-headings.py`；不为 0 处时中止。

## 2. Review Focus

- **与 toolkit 仓的差异是否只有预期部分**：`check-headings.py`、`compare-tokens.py` 逐字相同；`check-samples.sh` 只差两份文档的路径与开头注释；`build-image` 只差镜像名、signer workflow 与出处注释；`agents-md-size.yml` 只差预算与出处（附录 A.2）。
- **转换不会静默通过**：清单完整性、SHA-256、模型版本、字节数、`align_surf` 条数、mobilenet 的 top-1 都有断言，任一不符即失败（spec §3.4）。
- **交叉编译不会静默跳过**：`GCC_COMPILER` 显式检查；清单漏示例时编译前失败；每个 demo 至少一个可执行文件通过兼容性检查，`model/` 中的模型与转换 job 的产物相同（spec §3.5）。
- **2.5.0 runtime 的告警醒目但不让 CI 失败**（spec Q4）。
- **PR 上不构建、不覆盖正式 tag**：最终形态下 `pull_request` 只复用 dev 签名镜像；开发期的临时提交（spec §2.4）不进最终历史。
- **稀疏检出覆盖每个 job 实际用到的路径**（spec §2.1.2）。

## 3. 提交

提交以 `git log` 为准，拆分的约定见 spec §5。开发期 spec 与 plan 最先推送，修订以 fixup 并入对应提交；V4 用的临时提交只在开发期存在（附录 A.4），整理提交的做法沿用 toolkit 仓 CI plan 附录 A.5。

## 4. Tasks

### Task 1：spec 与 plan，推送并开草稿 PR，grilling ✅

落地：草稿 PR [yuangezhizao/rknn_model_zoo#2](https://github.com/yuangezhizao/rknn_model_zoo/pull/2)；grilling 的问题与答复见 spec §8。

- [x] 现状实测与参考 PR 的元信息（spec §2.1、§2.2）。
- [x] PR #1 的 V6、V7（spec §2.5）。
- [x] `check-headings.py` 0 处；提交 spec 与 plan，推送，开草稿 PR。
- [x] grilling：作者对第一轮问题全部按推荐答复（2026-12-15，spec §8）。
- [x] 作者确认没有待定问题后开始 Task 2。

### Task 2：文档检查脚本入库 ✅

落地：`tests/tools/docs/` 下三个可执行脚本与 `docs/superpowers/AGENTS.md`「改写已有文档」「检查」两节（spec §3.7），与 toolkit 仓的差异见 §5.1。

### Task 3：主 workflow 的 `build-image`、`convert-rv1106-models`、`build-rv1106-demos` ✅

落地：`.github/workflows/rknn-model-zoo-ci.yml` 的头部、workflow 级 `env`（`MODELS`、`BOARD_STATUS`）与前三个 job，按 spec §3.3–§3.5；`build-image` 与 toolkit 仓的差异见 §5.1。`run:` 只用环境变量，可在 CI 镜像中原样执行（附录 A.3）。

### Task 4：`shellcheck`、`doc-check` ✅

落地：同一 workflow 的两个 job，照搬 toolkit 仓；`shellcheck` 的注释改为本仓上游脚本数（38 个），`doc-check` 的检出与命令不变（spec §3.6、§3.7）。

- [x] actionlint 0 条；ShellCheck 0 条。

### Task 5：体积检查 workflow ✅

落地：`.github/workflows/agents-md-size.yml`，照搬 toolkit 仓；`limit` 与出处按 spec Q7。

- [x] actionlint 0 条。

### Task 6：两份 Dockerfile 的注释 ✅

落地：`.cursor/Dockerfile`、`.cursor/Dockerfile.luckfox_pico`，只改 spec §3.9 列出的注释，两份同步。

- [x] 两份去掉注释后与改前相同；toolkit 层（含注释）两份仍逐字相同（附录 A.2）。
- [x] `docker build --check` 两份均无告警（Task 8 中做）。

### Task 7：`.github/AGENTS.md` 与三份 `AGENTS.md` ✅

落地：新增 `.github/AGENTS.md`；更新根 `AGENTS.md`、`.cursor/AGENTS.md`（spec §3.10）。`docs/superpowers/AGENTS.md` 已在 Task 2 修改。

- [x] `.github/AGENTS.md` 按 toolkit 仓的结构写本仓的内容。
- [x] 根 `AGENTS.md` 不超过 spec Q7 定的预算；四份 `AGENTS.md` 的相对链接都存在。

### Task 8：本地 V1–V3 ✅

- [x] 本地准备（附录 A.1）。
- [x] V1 静态检查与参考仓比较（附录 A.2、§5.1）。
- [x] V2、V3 在镜像中运行与门禁反例（附录 A.3、§5.2–§5.3）。

### Task 9：开发期 CI（V4） ✅

- [x] 按附录 A.4 加临时提交，核对全部 job、artifact、ONNX 下载耗时与容器 job 的耗时；再推一个改坏 spec 标题的临时提交，确认只有 `📝 文档检查` 失败；结果见 §5.4。
- [x] 下载超过 3 分钟或失败时按 spec Q6 改用缓存：V4 期间未触发（49–96 秒）。最终审查修复后的复验中出现一次连不上网盘、一次 214 秒（§5.4）；作者决定不改用缓存，5 分钟内下载完成即可（spec Q6）。
- [x] runner 上的字节数、`align_surf` 条数、mobilenet top-1 若与本机不同，按 spec Q3 的代价一条处理：字节数与得分改为容差比较（§6 第 4 条）。

### Task 10：回填 PR #1 文档、整理提交、V5、精简 plan ✅

- [x] 回填 PR #1：plan Task 9 勾选并指向本 spec §2.5；spec 状态行改为 V6、V7 已核对；单独一个提交。
- [x] 整理提交，删去临时提交，spec 与 plan 移到末尾；核对文件树、author time、签名与 `Co-authored-by`（toolkit 仓 CI plan 附录 A.5）。
- [x] V5 见 §5.5；精简本 plan（已入库的内容换成指针），更新 PR 正文。

### Task 11：合并前审查 ✅

- [x] 首轮：三个只读审查者并行审查全部改动（代码与构建、事实与复现、规范与表述），修复后在开发期 CI 中复验（§5.6）。
- [x] 最终审查：四个只读审查者并行审查全量 PR，修复全部 Important 与 Minor，再对改动部分增量复审（§5.6）。
- [x] GitHub 上的自动审查意见：Codex 的 2 条安全审查意见按作者决定不修改，在线程中回复取舍（§5.6）。

### Task 12：作者执行的项

- [x] tailnet SSH（PR #1 的 V7）：作者已在其他仓验证过，不在本仓重复测试（spec §2.5）。
- [x] spec Q8：作者答复按推荐保持公开。
- [ ] 合并后（V6）：`push(dev)` 的 `build-image` 走可信首建并 attest；可选在 GHCR 包页面删除临时 tag；下一个 PR 的 CI 走 dest-lock 复用，结果记入下一个 PR。

## 5. 验证证据

Task 1 前的现状实测见 spec §2.1、§2.5。

### 5.1 V1 静态检查

以下在本 VM（8 核）于 2026-12-15 执行。

- actionlint 1.7.12 对两个 workflow 0 条（含其调用的 ShellCheck）；ShellCheck 0.9.0 对 `.cursor/install.sh`、`.cursor/start.sh`、`tests/tools/docs/check-samples.sh` 0 条。
- `check-headings.py` 4 个文件 0 处；`check-samples.sh` 115 个全部符合，从其他目录运行结果相同。
- 与 toolkit 仓比较（附录 A.2）：
  - `check-headings.py`、`compare-tokens.py` 逐字相同，三个脚本均为 `100755`；`check-samples.sh` 只差开头注释与两份文档的变量名、路径。
  - `build-image` 及其以上只差 workflow 名、schedule 注释、检出注释、出处注释、run 摘要的下游一句，以及新增的 workflow 级 `env`；镜像名、signer workflow 经名称替换后相同。
  - `shellcheck`、`doc-check` 只差两处注释；`agents-md-size.yml` 只差文件名、预算与出处。
  - `docs/superpowers/AGENTS.md` 与 toolkit 仓只差「改写已有文档」的范例与「检查」中 PR 的链接。
- 两份 Dockerfile 去掉注释后与改前相同；toolkit 层（含注释）两份逐字相同。
- 根 `AGENTS.md` 8,625 字节、66 行；四份 `AGENTS.md` 的相对链接都存在。
- `git diff --stat v2.5.0 -- . ':!.cursor' ':!.github' ':!tests' ':!docs/superpowers' ':!AGENTS.md'` 为空。
- `compare-tokens.py`：以 `HEAD` 与不存在的提交运行，退出码依次为 0、2。

### 5.2 V2 本机镜像

- Docker 28.5.2（`fuse-overlayfs`）；`docker build --check` 两份均无告警。
- `.cursor/Dockerfile`：82 秒，3.97 GB。
- 在活动镜像中以 `--user 0` 原样执行三个容器 job 的全部 `run:`（附录 A.3）：
  - `convert-rv1106-models`：228 秒；清单核对为 10 个；10 个 ONNX 下载并核对共 123 秒；10 个转换共约 105 秒，字节数、`align_surf` 条数与 mobilenet 的 top-1 都与期望相同；`SUMMARY.md` 与写入 run 摘要的内容相同。
  - `build-rv1106-demos`：36 秒；工具链 luckfox-pico `665c7f1`（gcc 8.3.0）；10 个编译成功并通过兼容性检查，每个 1 个可执行文件、2 个 `.so`；10 条 `librknnmrt` 为 2.5.0 的告警，摘要末尾有不能上板的提示；`SHA256SUMS` 59 行，共 73 MB。
  - `doc-check`：Python 3.12.3、markdown-it-py 3.0.0；4 个文件 0 处，样例 115 个全部符合。
- 最终审查的修复之后（§5.6）再次原样执行：三个容器 job 都以 0 退出；转换 153 秒（下载 53 秒），mobilenet 的转换日志中没有另外下载。

### 5.3 V3 门禁的反例

在镜像中运行修改了 `env` 或产物的单个步骤：

| 反例 | 结果 |
|---|---|
| `MODELS` 删去 yolox | 两个 job 的清单核对都退出 1：`yolox 有 RV1106 实现，在 MODELS 中出现 0 次` |
| `MODELS` 多一行 yolov8_obb | 退出 1：`MODELS 中的 yolov8_obb 没有 cpp/rknpu2/*_rv1106_1103.cc` |
| LPRNet 的 SHA-256 改为全 0 | 下载步骤退出 1：`sha256sum` 报 `FAILED` |
| ONNX 文件名改为 `lprnet2.onnx` | 退出 1：`download_model.sh 中以 lprnet2.onnx 结尾的地址有 0 个` |
| 转换步骤的 `MODELS` 依次为 LPRNet（字节数减 100）、yolox（ONNX 不存在）、yolov8（`align_surf` 改为 1）、mobilenet（`EXPECTED_MOBILENET` 的类别改一个字母）、yolov6（不改） | 退出 1：报 4 个示例各自的原因，LPRNet 为 `546791 字节，应为 546691 ± 64`，yolox 为「退出码 1；没有导出 yolox.rknn」；yolov6 照常运行并通过 |
| 不挂载工具链 | 退出 1：`找不到 …-gcc` |
| 删去 yolov5 的可执行文件 | 兼容性检查退出 1：`… 中没有可执行文件` |
| yolov8 的可执行文件换成 x86-64 的 `/bin/true` | 退出 1：不是 ELF32、不是 ARM、interpreter 为 `/lib64/ld-linux-x86-64.so.2`、`NEEDED` 有 `libc.so.6` 且没有 `libc.so.0` |
| 部署目录中的 `yolox.rknn` 末尾加 1 字节 | 退出 1：`与转换 job 的模型不同或缺失` |
| 删去 yolov8 的 `librknnmrt.so` | 兼容性检查退出 1：`yolov8 缺少 librknnmrt.so 或取不到版本` |
| 10 个 `librknnmrt.so` 换成 `v1.6.0` 的 | 退出 0，0 条告警 |
| 转换步骤的 `MODELS` 为 LPRNet（字节数加 4，在容差内）、yolov8（字节数减 100） | 退出 1：LPRNet 通过，只报 `yolov8：4026434 字节，应为 4026334 ± 64` |
| top-1 的比较单独测试（`EXPECTED_MOBILENET` 为 0.99，容差 0.02） | 0.99、0.98、0.97 通过；0.96、`0.99.99`、类别号改为 495、类别名少一段、空行都报错；日志中有 NUL 字节时仍取得到 top-1 |
| 取 ONNX 地址单独测试（同一脚本中有 `…/yolov10n.onnx`、`….onnx.bak`、`….onnx?token=1` 与 `…/yolov10s.onnx`） | 只取到 `…/yolov10n.onnx` 一条；10 个示例的 `download_model.sh` 各取到 1 条 |
| 编译摘要单独测试（一个示例 `librknnmrt` 缺失、一个为 2.5.0） | 缺失的显示 `❌ —`，2.5.0 的显示 `⚠️`；只有缺失时不附「不能上板」的尾注 |
| 前面的步骤都没有结果时生成两个摘要 | 退出 0；转换摘要为一行「未运行」，编译摘要为 10 行「未运行（编译失败，见日志）」 |

### 5.4 V4 开发期 CI（2026-12-15–16，北京时间）

- 首次推送后两个 workflow 即为可运行状态，fork 中不需要另外启用。
- 临时提交（PR 上构建临时 tag）：[run 49546655019](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49546655019)，21:04–21:17。
  - `build-image` 8 分 26 秒，其中推送 133 秒；临时 tag `pr-2-911d6842b4785a5e5efbc7883d47a218`，digest `sha256:7bceae44…`，不 attest。
  - ShellCheck 4 秒、`📝 文档检查` 58 秒，均通过；体积检查 [run 49546655082](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49546655082) 通过。
  - `convert-rv1106-models` 4 分 38 秒，其中初始化容器（拉取镜像）45 秒；runner CPU 为 AMD EPYC 7763、4 核；10 个 ONNX 下载并核对共 96 秒，最慢的 `yolov5s_relu.onnx` 35 秒。
  - 转换全部成功，`align_surf` 条数与 mobilenet 的 top-1 与本机相同；yolov5、yolov6、yolox、yolov10 的字节数与本机差 4 字节，job 失败（§6 第 4 条），`build-rv1106-demos` 被跳过。
- 字节数改为容差比较后：[run 49549654872](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49549654872)，21:20–21:27。
  - `build-image` 3 分 33 秒；runner CPU 为 Intel Xeon 6975P-C、4 核。
  - 10 个模型的字节数都在容差内；mobilenet 的 top-1 得分为 0.98，与期望值不逐字相同，job 失败（§6 第 4 条）。
- 得分改为容差比较后：[run 49551206534](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49551206534)，21:28–21:38，全部 job 通过。
  - `build-image` 4 分 46 秒；`convert-rv1106-models` 3 分 11 秒（拉取镜像 44 秒，下载 ONNX 49 秒，10 个转换共 80 秒）；`build-rv1106-demos` 2 分 11 秒；`📝 文档检查` 1 分 10 秒。
  - runner CPU 为 Intel Xeon 6975P-C；mobilenet 的 top-1 为 0.98，在容差内；yolov5、yolov6、yolov8、yolox、yolo11 的字节数与本机差 4 字节，在容差内。
  - artifact：`rknn_model_zoo_models_rv1106_i8` 解压后 55 MB（zip 44.8 MB），10 个 `.rknn`；`rknn_model_zoo_demos_rv1106_uclibc_on-ubuntu-24.04` 解压后 73 MB（zip 54.6 MB），`sha256sum -c` 59 个文件全部通过，可执行文件与 `.so` 解压后仍为 `-rwxr-xr-x`。
- 临时提交 2（spec 的 `## 4.` 改为 `## 9.`）：[run 49553382140](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49553382140)，只有 `📝 文档检查` 失败，报 2 处章号不连续，退出码 1；其余 job 通过。
- 合并前审查的修复之后（§5.6），重新加入临时提交 1：[run 49558399135](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49558399135)，22:05–22:19，全部 job 通过。
  - runner CPU 为 AMD EPYC 9V74；10 个 ONNX 下载并核对共 77 秒；mobilenet 的 top-1 为 0.99，转换日志中没有另外下载。
  - yolov5、yolov6、yolox、yolov10 的字节数与 Cloud Agent 中的差 4 字节，与 AMD EPYC 7763 上相同，在容差内。
- 最终审查的修复之后（§5.6），再次加入临时提交 1（2026-12-16，北京时间）：
  - [run 49591312689](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49591312689)，00:36–00:44：`📥 下载 ONNX` 第一个文件就连不上网盘，`curl` 报 `(28) Failed to connect to ftrg.zbox.filez.com port 443 after 30002 ms`，按 `--retry 3` 共试 4 次后失败，交叉编译 job 被跳过；其余 job 通过。此时从 Cloud Agent 访问同一地址返回 200。
  - 推同一内容的新提交重跑：[run 49593480130](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49593480130)，00:45–00:57，全部 job 通过。runner CPU 为 Intel Xeon 6975P-C，mobilenet 的 top-1 为 0.98；10 个 ONNX 下载并核对共 214 秒；转换日志中没有另外下载；`rknn_model_zoo_demos_rv1106_uclibc_on-ubuntu-24.04` 的 `sha256sum -c` 全部通过。
- 临时提交都在整理提交时删去，最终历史中没有它们。

### 5.5 V5 最终形态（2026-12-16，北京时间）

- 最终审查的修复整理后：[run 49596239993](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49596239993)，00:58：`build-image` 打印「镜像标签（Dockerfile 内容 hash）= e3b51efa46b1b0f8843f250404e25076」，报「pull_request：只复用 dev 签名镜像」与该 tag 不存在后失败，三个容器 job 被跳过，ShellCheck 通过。
- [run 49596239725](https://github.com/yuangezhizao/rknn_model_zoo/actions/runs/49596239725) 体积检查通过（8,625 / 9,216 字节）。
- 之后只改 spec 与 plan 时，`.cursor/Dockerfile` 不变，tag 与上面的结果相同。
- 整理提交时核对：整理后的文件树与「整理前去掉临时提交」的文件树相同；保留的 7 个提交 author time 不变，都有 SSH 签名，`Co-authored-by` 只有 noreply 地址；逐个提交检出后 actionlint 与 `check-headings.py` 均为 0，上游文件改动为空。

### 5.6 合并前审查（2026-12-15–16，北京时间）

三个只读审查者并行审查 `26f443c` 的全部改动，各在 `/tmp` 的 detached worktree 中工作，不改文件、不做 git 与 `gh` 的写操作。模型都与执行者相同。

| 审查者 | 范围 | 结果 |
|---|---|---|
| A 代码与构建 | workflow 的正确性与安全、与参考仓的差异、Dockerfile、最新 CI | 1 条 Important、4 条 Minor |
| B 事实与复现 | spec 与 plan 中的事实与引用；复跑附录 A.3 与 V1 | 1 条 Critical、3 条 Important、7 条 Minor；复跑三个容器 job 都以 0 退出 |
| C 规范与表述 | 提交说明、PR 正文、spec 与 plan 的写法、`AGENTS.md` | 3 条 Critical、8 条 Important、13 条 Minor |

- 修复的：
  - `mobilenet.py` 不看 `--model`，会从网盘另下一份未核对的 ONNX：先把已核对的文件复制到它写死的路径（A）。本机断网运行该示例通过，日志中没有下载。
  - GHCR 包实际为公开，文档写的是私有：改为事实，是否保持公开列为 spec Q8，作者答复保持公开（B）。
  - 提交说明与 diff 不符（spec 提交仍写待答复、workflow 提交仍写逐字比较），回填提交有裸写的 PR 号与无依据的「首个 Cloud Agent」，两个提交正文罗列实现：整理提交时改写（C）。
  - PR 正文停在只有 spec 与 plan 的阶段：按当前状态重写（C）。
  - spec Q3 在「答」之后追加的条目并回原条目，代价中写明预留的处理（C）。
  - `.cursor/Dockerfile` 开头「只新增 .cursor/、docs/ 与 AGENTS.md」漏了 `.github/`、`tests/`（A、B、C）。
  - `librknnmrt.so` 缺失或取不到版本串只告警：改为错误（A）。本机删去 yolov8 的该文件后兼容性检查退出 1。
  - curl 加 `--retry-all-errors`、`--connect-timeout 30`、`--max-time 300`（A）。
  - spec：定时 Build 补全、toolkit 镜像的拉取耗时、体积按 `du` 统一（55 MB、186 MB）、V7 一行的引用、fork 中 workflow 首次推送即为 `active`、术语首次出现时解释、一句中超过两处的引用、§7 补 RPATH 检查（B、C）。
  - 根 `AGENTS.md`「暂无测试」改为「暂无单元测试」，`.github/AGENTS.md` 的多余空格，workflow 注释的句中换行，plan 的滞后与重复（B、C）。
- 不采纳的：
  - 编译失败后兼容性检查整步跳过、摘要把 10 个都写成未运行（A）：与 toolkit 仓相同；失败时日志中有各示例的编译结果。
  - ShellCheck 与文档检查脚本在同一个提交（C）：沿用 toolkit 仓的拆法，检查脚本与运行它的 job 同一个提交（spec §5）。
  - 回填 PR #1 的提交不在最后、其中指向本 spec 的链接在该提交上不存在（C）：沿用 toolkit 仓的顺序，spec 与 plan 在最后一个提交。
  - 本 spec 的 V6、V7 与 PR #1 的 V6、V7 同名（C）：沿用 toolkit 仓的编号，引用 PR #1 的都写明「PR #1 的」。
  - 表格单元格偏长（C）：只拆 spec §2.5 中最长的一行。
  - spec 的 §3.9、§3.10 写出改动前的说法（C）：说明这次改了什么需要它。
  - `agents-md-size.yml` 第 3–4 行与 workflow 头部注释的句中换行（C）：照搬 toolkit 仓，保持逐字一致便于比较（附录 A.2）。
  - 转换失败时交叉编译 job 不运行（A 的提示）：spec Q5 的取舍。

最终审查（2026-12-16，全量 PR，`f9002ed`）：作者确认后，四个只读审查者并行，模型都是 gemini-4-neon-high，约束同首轮。

| 审查者 | 范围 | 结果 |
|---|---|---|
| A 代码与构建 | workflow 的正确性与安全、与参考仓的差异、Dockerfile、最新 CI | 4 条 Minor |
| B1 事实与复现 | 按原文复跑附录 A.1–A.5、V1 与 V3 抽查 | 1 条 Important、2 条 Minor；复跑全部以 0 退出 |
| B2 事实核对 | 数值、run、SHA、链接与 Q / § 引用的交叉核对 | 3 条 Important、4 条 Minor |
| C 规范与表述 | 提交说明、PR 正文、spec 与 plan 的写法、`AGENTS.md` | 4 条 Important、6 条 Minor |

- 去重核实后为 4 条 Important、12 条 Minor，按作者的决定全部修复。
- 修复的 Important：
  - V5 还是首轮审查前的提交与 tag，按修复后的最终形态重记（§5.5）。
  - spec 写错 mobilenet 的量化数据集，实为 `datasets/imagenet/…/dataset_20.txt`（spec §2.1.1）。
  - Task 11 勾选了没有记录的复审，改为分项并补记本段。
  - 有一组反例写于改为容差比较之前，按当前代码重跑（§5.3）。
- 修复的 Minor：
  - workflow：取 ONNX 地址的正则加结尾锚点；取 top-1 的 `grep` 加 `-a`，得分正则只认一个小数点；`librknnmrt.so` 缺失时摘要显示 ❌、不附 2.5.0 的尾注；两处注释的措辞。单独测试见 §5.3。
  - Dockerfile 注释：备选的那份写明 CI 只用 `.cursor/Dockerfile`；`.cursor/Dockerfile` 开头「只新增」一句中的 `docs/` 改为 `docs/superpowers/`，镜像 tag 随之变为 `e3b51efa46b1b0f8843f250404e25076`。
  - plan：补缺库反例、统一时间口径、补附录 A.3 的挂载说明、拆开引用超过两处的句子。
  - spec 状态行补 V7；PR 正文改掉反例数目；两个提交说明改掉过程措辞与单位。
- 不采纳的：
  - 模型 artifact 修复后 `du` 为 54 MB（B1）：spec 写「约 55 MB」，不影响理解。

增量复审（`0486986` 相对 `f9002ed` 的改动与 PR 正文，三位审查者分工同上，模型同上）：

| 审查者 | 结果 |
|---|---|
| A 代码与构建 | 未发现需要修改的问题；单独测试了地址正则、top-1 比较与摘要的边界情况 |
| B 事实与复现 | 1 条 Important、2 条 Minor；核对了新增的 run、tag 与数据集说法，在镜像中复现了 §5.3 新增与改写的 6 行反例 |
| C 规范与表述 | 1 条 Important、4 条 Minor；提交说明、签名、author time 与 PR 正文符合约定 |

- Important 两条已修复：spec Q6 的运行次数漏了临时提交 2 那次（应为 7 次中 6 次成功）；Task 11 在复审之前打了勾，补记本段后成立。
- Minor 已修复：「重试 4 次」改为「共试 4 次」；Task 8 与本段的条目拆开、引用不超过两处；§5.4、§5.6 标题加上 12-16；「不采纳」一行改为与首轮相同的结构。
- 这些只改 spec 与 plan，修完不再复审。

GitHub 上的 Codex 审查（`0486986`）：

- 代码审查没有发现问题。
- 安全审查提出 2 条 P2：`build-image` 中的 `docker/login-action@v4` 应锁定到完整 SHA；uClibc 工具链应锁定到审核过的提交。两条都已在 spec §6 记为已知风险，跨仓做法列在 spec §7；按作者的决定不修改，在线程中回复取舍、不标记解决。

## 6. 与计划的偏离

1. **备选 Dockerfile 的「文档检查」注释**：spec §3.9 原写两份都改为「CI 的 `doc-check` 在本镜像中运行它」，但 CI 只用 `.cursor/Dockerfile` 构建；备选的那份改为「CI 的 `doc-check` 用 `.cursor/Dockerfile` 的镜像运行它」，spec §3.9 同步改正。备选的那份开头没有交叉编译一句，不改。
2. **spec §2.1.2 补一条事实**：`build-linux.sh` 在工具链为空或不存在时以 0 退出，是交叉编译 job 先断言编译器存在的原因。
3. **本地运行步骤的方法**（附录 A.3）：参考仓的 `extract-steps.py` 只导出 job 与步骤级的 `env`，本仓的 `MODELS`、`BOARD_STATUS` 在 workflow 级，本地版本另外导出它们；清单核对用 `git ls-tree`，工作区改用本地克隆而不是 `git archive`。
4. **字节数与 mobilenet 的得分改为容差比较**（spec Q3 的代价中预留，执行者按其处理）：AMD EPYC 7763 上 4 个模型与本机差 4 字节，差在文件头第一段的长度字段；Intel Xeon 6975P-C 上 mobilenet 的 top-1 得分为 0.98（§5.4）。job 级 `env` 加 `SIZE_TOL`（64 字节）与 `SCORE_TOL`（0.02），`align_surf` 条数与 top-1 的类别仍逐字比较；spec 与 `.github/AGENTS.md` 同步修改（spec Q3）。
5. **`.cursor/AGENTS.md` 加 tailnet SSH 一句**（作者同意，spec Q9）：PR #1 的 V7 中「从本地登录测试 tailnet SSH」不再执行，新仓的环境验证也不再列这一项。

## 附录 A

只记以后还会用到、容易踩坑、不容易自己写出的部分；workflow 中已有的步骤以入库的 workflow 为准。都在本仓根目录运行。

### A.1 本地准备

```bash
git clone -q --filter=blob:none -b dev https://github.com/yuangezhizao/rknn-toolkit2.git /tmp/ref-rknn-toolkit2   # 参考仓，A.2 用
sudo apt-get install -y shellcheck python3-yaml   # 本 VM 与镜像都没有；python3-yaml 供 A.3 的 extract-steps.py
```

- uClibc 工具链按根 `AGENTS.md`「交叉编译」检出到 `/tmp/luckfox-pico`，A.3 挂载它。
- actionlint 从 `rhysd/actionlint` 的 release 下载到 `/tmp`，不装进仓库。
- Docker 按 rknn 例程仓 PR #1 plan 附录 A.2 临时安装（`fuse-overlayfs`、`iptables-legacy`、`--force-confold`），禁止写入 Dockerfile（`.cursor/AGENTS.md`「核对镜像内容」）。

### A.2 与 toolkit 仓的差异

两个 workflow 的文件名、镜像名不同，先把名称替换成占位符再比较，剩下的才是真正的差异：

```bash
K=/tmp/ref-rknn-toolkit2
for f in check-headings.py compare-tokens.py; do diff $K/tests/tools/docs/$f tests/tools/docs/$f && echo "$f same"; done
diff $K/tests/tools/docs/check-samples.sh tests/tools/docs/check-samples.sh
diff $K/.github/workflows/agents-md-size.yml .github/workflows/agents-md-size.yml
diff $K/docs/superpowers/AGENTS.md docs/superpowers/AGENTS.md
diff <(sed -n '/^  build-image:/,/^  build-rknn-toolkit2-examples:/p' $K/.github/workflows/rknn-toolkit2-ci.yml | sed '$d; s/rknn-toolkit2-ci\.yml/WF.yml/g; s/rknn-toolkit2-ci/IMG/g') \
     <(sed -n '/^  build-image:/,/^  convert-rv1106-models:/p' .github/workflows/rknn-model-zoo-ci.yml | sed '$d; s/rknn-model-zoo-ci\.yml/WF.yml/g; s/rknn-model-zoo-ci/IMG/g')
```

### A.3 在 CI 镜像中原样执行 workflow 的步骤

以 toolkit 仓 CI plan 附录 A.3 为底。本仓的 `MODELS`、`BOARD_STATUS` 在 workflow 级 `env`，`extract-steps.py` 要一并导出；清单核对用 `git ls-tree`，工作区用本地克隆。

```bash
cat > /tmp/extract-steps.py <<'EOF2'
import os, sys, yaml
wf, job, out = sys.argv[1:]
w = yaml.safe_load(open(wf, encoding="utf-8"))
j = w["jobs"][job]
os.makedirs(out, exist_ok=True)
for i, s in enumerate(x for x in j["steps"] if "run" in x):
    env = {**w.get("env", {}), **j.get("env", {}), **s.get("env", {})}
    with open(f"{out}/{i:02d}.sh", "w", encoding="utf-8") as fh:
        fh.write(f"# {s['name']}\n")
        fh.writelines(f"export {k}='{v}'\n" for k, v in env.items() if "${{" not in str(v))
        fh.write(s["run"])
EOF2
sudo docker build -q -f .cursor/Dockerfile -t rknn-mz-ci:active "$(mktemp -d)"   # Dockerfile 不 COPY 本仓文件，用空目录作构建上下文
for job in convert-rv1106-models build-rv1106-demos doc-check; do rm -rf /tmp/ci-$job; python3 /tmp/extract-steps.py .github/workflows/rknn-model-zoo-ci.yml $job /tmp/ci-$job; done
ws=/tmp/v2-ws; sudo rm -rf $ws; git clone -q "$PWD" $ws && git -C $ws checkout -q "$(git rev-parse HEAD)"
steps() {  # $1=job $2..=额外 docker 参数
  local job=$1; shift
  sudo docker run --rm --user 0 -v $ws:/ws "$@" -v /tmp/ci-$job:/steps:ro -w /ws -e GITHUB_WORKSPACE=/ws \
    -e GITHUB_STEP_SUMMARY=/ws/summary-$job.md -e IMAGE=rknn-mz-ci:active rknn-mz-ci:active \
    bash -c "git config --global --add safe.directory '*'; for s in /steps/*.sh; do bash \"\$s\" || exit 1; done" > /tmp/v2-$job.log 2>&1; echo "$job rc=$?"
}
steps convert-rv1106-models
sudo cp -r $ws/models-out $ws/models-in   # 代替 actions/download-artifact
steps build-rv1106-demos -v /tmp/luckfox-pico:/ws/luckfox-pico:ro
steps doc-check
```

- `uses:` 步骤不会被提取：交叉编译 job 的「取模型」一步用上面的 `cp` 代替。
- 反例：复制某一步的脚本，改其中导出的 `env` 后单独运行。转换那一步依赖下载的 ONNX，而 `steps` 的容器用完即删；要复用时给 `steps convert-rv1106-models` 加 `-v /tmp/onnx:/tmp/onnx`，单独运行转换那一步时同样挂载。兼容性检查的反例在 `install/`、`models-in/` 的副本上改动后单独运行。

### A.4 在 PR 上验证容器 job（改 `.cursor/Dockerfile` 或容器 job 的 PR 复用）

同 toolkit 仓 CI plan 附录 A.4：临时提交让 `pull_request` 构建并推送临时 tag，`REBUILT` 保持 `false`，不 attest。在 `build-image` 构建步骤的 `env` 加一行，并把 `if [ "${GITHUB_EVENT_NAME}" = "pull_request" ]; then` 到 `elif [ "${FORCE_REBUILD}" = "true" ]; then` 之间换成：

```bash
          if [ "${GITHUB_EVENT_NAME}" = "pull_request" ]; then
            echo "🚧 临时：PR 上构建并推送临时 tag，不 attest（只在开发期存在，合并前删去）"
            docker buildx build --push -f .cursor/Dockerfile -t "${IMAGE_REF}:pr-${PR_NUMBER}-${TAG}" --metadata-file /tmp/bx-meta.json .cursor
            SOURCE="🚧 临时 tag pr-${PR_NUMBER}-${TAG}"
            DIGEST=$(jq -er '."containerimage.digest" // empty' /tmp/bx-meta.json) \
              || { echo "❌ 临时: buildx metadata 缺 containerimage.digest"; exit 1; }
            assert_digest "临时" "${DIGEST}"
# env 中加：PR_NUMBER: ${{ github.event.pull_request.number }}
```

- 提交标题带「🚧 临时」，整理提交时按它删去。
- 同一 PR 的新推送会取消正在运行的 run：下一个临时提交要等上一个 run 结束再推，只改文档的修订也先攒着。
- 临时 tag 推到公开的 GHCR 包中，合并后可在包页面删除。

### A.5 从 run 日志中取结果

```bash
J=$(gh run view <run> -R yuangezhizao/rknn_model_zoo --json jobs --jq '.jobs[]|select(.name|startswith("🧪"))|.databaseId')
gh run view <run> -R yuangezhizao/rknn_model_zoo --log --job "$J" | awk -F'\t' '{print $3}' | grep -v '36;1m' | grep -E '秒，|top-1|runner CPU|下载并核对'
gh run download <run> -R yuangezhizao/rknn_model_zoo -D /tmp/run-art   # 两个 artifact；SUMMARY.md 中有每个模型的字节数
```

- `--log` 每行前有 job 名与步骤名两列，`awk` 只取第三列。
- 日志会先打印整段脚本（带 `36;1m` 颜色码），不过滤的话 `grep` 会匹配到脚本本身。
