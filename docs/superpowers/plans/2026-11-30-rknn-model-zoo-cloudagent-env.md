# rknn_model_zoo — Cloud Agent 环境实施计划

> **For agentic workers:** 作者同意本仓不必严格遵循 superpowers 的执行流程（根 `AGENTS.md`「优先级」）；按下面的 Task 顺序执行，复选框（`- [ ]`）用于跟踪。

**Goal:** 把 toolkit 仓 `dev` `cd8463e` 的 Cloud Agent 环境移植到本仓；toolkit 1.6.0 不在本仓安装，从 toolkit 仓公开的 CI 镜像按 tag 与 digest 复制；在当前 VM 用临时安装的 Docker 完成 V1–V5。

**Architecture:** 推送 spec 与 plan、开草稿 PR，并在 toolkit 仓 PR #2 留言说明本仓需要的产物（Task 1）；核对该镜像（Task 2）；两份 Dockerfile（Task 3）；JSON 与脚本（Task 4）；三份 `AGENTS.md`（Task 5）；V1 静态检查（Task 6）；V2–V5（Task 7）；整理提交、精简 plan、PR 正文（Task 8）；作者在 Cursor 中做 V6、V7（Task 9）。

**Tech Stack:** Dockerfile、bash、GHCR、uv、RKNN-Toolkit2 1.6.0、luckfox-pico SDK 的 uClibc 工具链、ShellCheck、Docker（临时安装）、`gh`。

**Spec:** [`docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md`](../specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md)

---

## 1. Global Constraints

- 分支 `pi/cloudagent-env`，起点 `dev` `837db8e`（= 上游标签 `v2.5.0`）；PR 指向 fork `yuangezhizao/rknn_model_zoo` 的 `dev`，执行者不合并。PR 只能以合并提交并入（spec §3.2）。
- 参考源取 toolkit 仓 `dev` `cd8463e`（PR #2 合并）；toolkit 镜像为 `ghcr.io/yuangezhizao/rknn-toolkit2-ci:37594ac1d1b373dce07ce995801d4728@sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871`（spec §2.13）。
- 不改上游的任何文件：`git diff --stat dev --diff-filter=MDR` 应为空，`git add` 只写明确的路径。
- 提交作者与提交者均为 `Cursor Agent <cursoragent@cursor.com>`，SSH 签名；创建或改写提交的 git 命令前加 `env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL`；rebase 与 `--amend` 保留 author time。
- 提交信息按根 `AGENTS.md`「提交约定」。
- 推送与 `gh` 写操作用作者账户（附录 A.1）；输出中的令牌先打码。
- spec 与 plan 按 `docs/superpowers/AGENTS.md` 写，提交、推送前按其「检查」一条检查，不为 0 处时中止。
- Docker 只为验证临时安装，不写入仓库；镜像名用 `rknn-mz-env:active`、`rknn-mz-env:alt`。

## 2. Review Focus

- **与 toolkit 仓的差异是否只有预期部分**：`environment.json`、`install.sh` 逐字相同；`start.sh` 只差 `repo_slug`；Dockerfile 去掉注释后只有 toolkit 层不同，两份的该段逐字相同。
- **toolkit 层**：镜像引用同时锁定 tag 与 digest，且是 toolkit 仓 `dev` 上签名的那个；复制的路径与 toolkit 仓的约定一致；`python3.11` 链接重建；冒烟 `RUN` 能在 FROM 不兼容时让构建失败；匿名可拉取。
- **注释与 `AGENTS.md` 是否都改成了本仓**：不再出现 toolkit 仓的 whl、`rknpu2/` 等说法；分支规则、目标平台、`dev` 上 runtime 仍为 2.5.0 的警告与 spec §3.5 一致；根文件 ≤ 8,192 字节。

## 3. 提交

按改动对象拆分为 5 个（spec §5）：Dockerfile、JSON 与脚本、根与 `.cursor/` 的 `AGENTS.md`、spec 与 plan 的写法规则、spec 与 plan，以 `git log` 为准。spec 与 plan 开发期最先推送，Task 8 用 rebase 移到末尾（附录 A.4）。

## 4. Tasks

### Task 1：spec 与 plan，推送并开草稿 PR，向 toolkit 仓 PR #2 提需求 ✅

落地：`dev` 由 `v2.5.0` 创建并设为默认分支（spec Q2）；草稿 PR [yuangezhizao/rknn_model_zoo#1](https://github.com/yuangezhizao/rknn_model_zoo/pull/1)；toolkit 仓 PR #2 下的[需求评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/2#issuecomment-7269610927)（spec Q8）；作者审阅 spec 与 plan 后同意实施（2026-12-05）。

### Task 2：等待并核对 toolkit 仓的镜像 ✅

落地：toolkit 仓 PR #2 于 2026-12-03 合并（`cd8463e`）；匿名拉取、签名、对下游的约定、依赖清单与本仓冒烟全部通过，结果见 spec §2.13。

### Task 3：两份 Dockerfile ✅

落地：`.cursor/Dockerfile`、`.cursor/Dockerfile.luckfox_pico`。以 toolkit 仓 `cd8463e` 的两份为底，toolkit 层换成三条 `COPY --from`（引用见 §1）加冒烟 `RUN`（`ln -s` 重建 `python3.11`、`import ssl`、`uv pip check`、导入 `rknn.api`），两份的该段含注释逐字相同；注释改写为本仓（spec §3.4）。`docker build --check` 无告警。

### Task 4：`environment.json`、`install.sh`、`start.sh` ✅

落地：前两者与 toolkit 仓逐字相同，`start.sh` 只改 `repo_slug="rknn-model-zoo"`；ShellCheck 0 条。

### Task 5：三份 `AGENTS.md` ✅

落地：根 `AGENTS.md`（8,168 字节）、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md`（spec §3.5）；相对链接均存在；根文件中的转换与交叉编译命令在 Task 7 中逐字运行。

### Task 6：V1 静态检查 ✅

- [x] 结果见 §5.1。

### Task 7：V2–V5 ✅

- [x] 结果见 §5.2–§5.5。

### Task 8：整理提交、精简 plan、PR 正文 ✅

落地：验证证据见 §5，合并前审查见 §5.6；spec 与 plan 的提交在末尾，5 个提交都带签名、没有 `Co-authored-by`（附录 A.4）；PR 已 ready，未合并。

### Task 9：作者在 Cursor 中执行 V6、V7（合并后）

合并前不要在 Cursor 中为本 fork 启动 Cloud Agent（spec §6）。结果见 GitHub Actions CI spec [`2026-12-15-rknn-model-zoo-github-actions-ci-design.md`](../specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md) §2.5。

- [x] 合并后为本 fork 首次启动 Cloud Agent，saved environment 的 **environment.json location** 指向本仓 `.cursor/environment.json`。
- [x] V6：首个 Build `SUCCEEDED`，`install.sh` exit 0；记录耗时（含拉取 toolkit 仓镜像）。
- [x] V7：`whoami` 为 `ubuntu`；`tailscale status --json` 的 `.Self.HostName` 为 `cursor-agent-for-rknn-model-zoo-<bcId 去掉 bc- 后的第一段>`（这是 Tailscale 节点名，不是系统主机名）；tailnet SSH 成功、`root` 被拒；在 Agent 本机（不经 Docker）照根 `AGENTS.md`「转换与构建」运行转换与交叉编译，结果与 §5.3、§5.4 一致。tailnet SSH 作者已在其他仓验证过，不在本仓重复测试；其余各项已核对。
- [x] 结果记入下一个 PR 的 spec 或 plan。

## 5. 验证证据

2026-12-05 在当前 VM（pi）执行；Docker 28.5.2 为此前按 toolkit 仓的做法临时安装，当前用户不在 `docker` 组，命令都用 `sudo -n docker`。

### 5.1 V1 静态检查

- `environment.json`、`install.sh` 与 toolkit 仓 `cd8463e` 逐字相同；`start.sh` 只差第 3 行 `repo_slug`；`environment.json` 是合法 JSON。
- 两份 Dockerfile 去掉注释行后，与 toolkit 仓相比只差 toolkit 层：uv 的一条 `COPY --from` 与安装 toolkit 的 `RUN` 换成三条 `COPY --from` 与冒烟 `RUN`（附录 A.2）。
- 两份的 toolkit 层（从注释框到冒烟 `RUN`）含注释逐字相同。
- `.cursor/` 6 个文件模式均为 `100644`；ShellCheck 0.9.0 对 `install.sh`、`start.sh` 0 条；文档检查 0 处；根 `AGENTS.md` 8,168 字节。
- `git diff --stat dev --diff-filter=MDR` 为空；`git diff --stat dev` 为 10 个新增文件。

### 5.2 V2 镜像

构建前 `docker logout ghcr.io`、删除本地的 toolkit 仓镜像并清空构建缓存，再以空目录为上下文构建。

| 项 | `rknn-mz-env:active` | `rknn-mz-env:alt` |
|---|---|---|
| `docker build --check` | 无告警 | 无告警 |
| 构建耗时 | 93 秒（含匿名拉取 toolkit 仓镜像） | 82 秒 |
| 体积 | 3.96 GB | 4.05 GB |
| toolkit 各层 | `/opt/rknn-toolkit2/` 2.86 GB、`/opt/uv/` 82.9 MB、uv 43.8 MB | 同左 |
| 默认用户 | `ubuntu` uid 1000，`HOME=/home/ubuntu`，`sudo -n` 可用 | 同左（`useradd` 创建） |
| 属主与权限 | `/opt/uv`、`/opt/rknn-toolkit2`、venv、`uv` 为 `root:root`；`ubuntu` 写 venv 报 Permission denied | 同左 |
| `python3.11` | 链接到 `/opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin/python3.11`；3.11.18，`ssl` 为 OpenSSL 3.5.9 | 同左 |
| 系统 `python3` | 3.12.3，`markdown_it` 3.0.0 | 3.10.12，`markdown_it` 1.1.0 |
| 包 | `libgl1`、`tailscale` 在；`gcc-arm-linux-gnueabihf`、`qemu-user`、`libsdl2-dev`、`imagemagick` 不在 | 同左 |
| 其他 | 无 `UV_*` 环境变量；venv 不在 PATH；CMake 3.28.3 | 同左；CMake 3.22.1 |

### 5.3 V3 toolkit

两份镜像结果相同，以 `ubuntu` 身份、仓库只读挂载（附录 A.3），每份约 40 秒：

- toolkit `1.6.0+81f21f4d`；venv 的 `uv pip freeze` 与 `requirements.freeze.txt` 逐行相同。
- yolov5（yolov5s_relu）与 yolo11（yolo11n）`convert.py … rv1106 i8` 成功，7,589,747 与 3,795,398 字节，头部 `1.6.0+81f21f4d`，与 spec §2.4、§2.13.2 相同。
- mobilenet 模拟器推理 bell.jpg 得 `chime, bell, gong` 0.99。
- 前后 `git status --short` 都为空。

### 5.4 V4 交叉编译

在 `rknn-mz-env:active` 中，对本仓的临时克隆逐字运行根 `AGENTS.md` 的两条命令（稀疏检出 luckfox-pico 工具链；`GCC_COMPILER=… bash build-linux.sh -t rv1106 -a armhf -d yolov5`），共 11 秒：

- 产物 `install/rv1106_linux_armhf/rknn_yolov5_demo/` 含可执行文件、`lib/librga.so`、`lib/librknnmrt.so`、`model/`。
- 可执行文件为 32 位 ARM（EABI5），`NEEDED` 含 `librknnmrt.so`、`libc.so.0`、`ld-uClibc.so.1`，`RPATH` 为 `$ORIGIN/lib`。
- 部署目录中的 `librknnmrt` 为 `2.5.0 (74ea630ce8@2026-09-30)`，与根 `AGENTS.md` 的警告一致。
- 克隆的 `git status --short` 为空，`build/`、`install/` 显示为被忽略。

### 5.5 V5 `install.sh`

两份镜像均为：预建 `~/.cursor` 后以 `sudo -n -E` 连续运行两次，退出码 0 / 0；ED25519 host key 指纹不变；`~/.cursor/skills`、`grilling/` 为 `ubuntu:ubuntu 750`，`SKILL.md` 为 `ubuntu:ubuntu 644`，SHA-256 `10ff989e…`（与 toolkit 仓相同）；`openssh-server` 活动版 `1:9.6p1-3ubuntu13.20`、备选版 `1:8.9p1-3ubuntu0.18`。

### 5.6 合并前审查

做了三次全量审查（第 7 轮是作者在合并前要求的），每次之后用增量审查确认修复，直到某一轮没有 Critical 与 Important（结论见表格最后一行）；Codex 的 Code Review 与 Security Review 对 `9e20bc1`、`629b0cd`、`30bb901`、`39b8dec` 都没有意见。方法沿用 toolkit 仓 PR #1 plan 附录 A.6：每位审查者一个无头 `pi -p --no-session --no-skills --no-extensions` 进程、一份普通克隆与一份提示词，结果互不传递；只读靠提示词约束，不是沙箱。全量审查的分工：A 代码、构建与安全，B 事实与复现（唯一复跑命令的审查者），C 规范与表述。

| 轮次 | head | 审查者与模型 | Critical | Important | Minor |
|---|---|---|---|---|---|
| 1 全量 | `9e20bc1` | A、C：`openai-codex/gpt-6.2-astra:high`；B：`github-copilot/gemini-4-neon:high` | 0 | 13 | 7 |
| 2 增量 | `edd91e2` | `github-copilot/gemini-4-neon:high` | 0 | 1 | 5 |
| 3 增量 | `bdcd11a` | `openai-codex/gpt-6.2-astra:high` | 0 | 1 | 3 |
| 4 增量 | `a3f3831` | `github-copilot/gemini-4-neon:high` | 0 | 0 | 1 |
| 5 全量 | `629b0cd` | 同第 1 轮 | 0 | 10 | 9 |
| 6 增量 | `7b61059` | `github-copilot/gemini-4-neon:high` | 0 | 0 | 2 |
| 7 全量 | `30bb901` | 同第 1 轮 | 0 | 7 | 4 |
| 8 增量 | `526b6c5` | `github-copilot/gemini-4-neon:high` | 0 | 0 | 5 |

- 表中是执行者去重、核实后的条数；第 6、8 轮的 Minor 是措辞与细节，修正后没有再审，第 8 轮这一行也是在该轮之后补上的。三次全量中 B 复跑的附录 A.2、A.3、A.5（含 toolkit 2.5.0）、A.6 与 V2–V5 都通过；B 还用交叉工具链编译查出 spec §2.3 中 `rknn_init_extend` 大小的错误。
- 主要问题：附录命令的缺陷、升级 digest 时签名核对太宽（改为与各仓 CI 相同的严格写法）、`import ssl` 的理由不对（`_ssl` 是内建模块）、2.5.0 的结论说过头、多处计数与口径不一致；第 7 轮只剩 spec 与 `AGENTS.md` 中比证据说得更绝对的说法（demo 的退出码、`convert.py` 的参数校验、LPRNet 改写版的板上结论、节点名的取法等）；都已在对应提交中修复。
- 不计入上表、作者决定本 PR 不改：环境沿用另外五个仓的既有设计（第 1 轮 3 条、第 5 轮 3 条，A 报为 4 条 Critical、2 条 Important），记在 spec §6。
- 被否决或保留：调试加包的 `sudo -n uv pip install` 加 `--no-build`（第 7 轮 A 报为 Critical；toolkit 仓只在构建镜像的安装中加它，调试加包的写法不带，本仓与它对齐，且 `ubuntu` 已有免密 sudo，记在 spec §6）；Task 3 落地说明的详略；翻译 plan 的英文模板标签；🐳 提交改用 `docker` 类型（沿用各仓的 `chore(cloud-env): 🐳`，在根 `AGENTS.md` 写明例外）。
- 收敛标准（作者认可）：每次全量审查都会抽到新的问题，附录又只是执行记录，追求完美会改不完。只有入库文件与 spec 中的事实错误、会误导读者或按文档得出错误结论的说法算 Important；附录命令的健壮性不算（见附录 A 开头）。全量审查后做一轮增量确认即结束。第 7 轮起把「已知且接受」的项写进审查提示词。

## 6. 中途遇到的问题与偏离

1. **`COPY --from` 解引用符号链接**（实施前在试验镜像中发现）：`/usr/local/bin/python3.11` 被复制成普通文件，`--version` 正常却无法初始化；改为 `ln -s` 重建，并以 `import ssl` 做冒烟（spec §2.13.2、§3.4）。
2. **toolkit 1.6.0 的产物每次 SHA-256 都不同**：文件头写入了进程的内存地址，比较产物时大小只作初筛，等长后差异只能落在已确认的偏移（spec §2.13.2）。
3. **toolkit 仓在 PR #2 中更新了写法规则与检查脚本**：spec 与 plan 按其 `cd8463e` 的 `docs/superpowers/AGENTS.md` 改写，`docs/superpowers/AGENTS.md` 也照它写；检查脚本改用该仓 `tests/tools/docs/`（`docs/superpowers/AGENTS.md`「检查」），不再借 rknn 例程仓的。
4. **根 `AGENTS.md` 接近 8 KiB 上限**：现为 8,168 字节，几次修正都靠精简措辞才压在上限内；以后新增内容放进子目录的 `AGENTS.md`。
5. **V4 的 `git status` 在容器中报 `bad object HEAD`**：临时克隆用了 `git clone --shared`，它借用宿主机的对象目录，容器中没有挂载；改在宿主机上对同一克隆执行 `git status`。以后在容器中检查克隆时用普通 `git clone` 或同时挂载源仓库（附录 A.3）。
6. **推送账户被环境刷新**：Task 1 后期一次推送报 `could not read Password`，`gh` 只剩 `cursor` 账户；作者重新 `gh auth login` 后推送（附录 A.1）。
7. **上板验证脚本的文件名错误**：LPRNet 的可执行文件是小写的 `rknn_lprnet_demo`，按目录名拼接导致第 2、3 轮没有运行它（第 1 轮的包里没有 LPRNet）；补测后结论见 spec §2.12.4。这属于为后续 PR 做的调研，不影响本 PR 的交付物；改正后的脚本见附录 A.6。

## 附录 A

只留以后还会用到、容易踩坑、不易自己写出的命令，都在本仓根目录运行。已入库的内容不在此重复：交叉编译命令见根 `AGENTS.md`「转换与构建」，文档检查见 `docs/superpowers/AGENTS.md`「检查」，digest 的升级方法见 `.cursor/AGENTS.md`。

这些是开发中实际执行过的命令记录，供以后复用时参考，不是维护中的脚本：没有完整的错误处理，使用时要看输出判断成败，健壮性问题不作为审查的阻塞项（§5.6）。

### A.1 推送

`~/.gitconfig` 的 `url.*.insteadOf` 会把 GitHub 地址改写为环境注入的令牌；在 URL 中带用户名，凭据取 `gh` 中作者的账户。环境刷新 `~/.config/gh/hosts.yml` 后 `gh` 可能只剩 `cursor` 账户，推送报 `could not read Password` 或 `denied to cursor[bot]`，先 `gh auth status` 确认，必要时请作者重新 `gh auth login`。

```bash
U=https://yuangezhizao@github.com/yuangezhizao/rknn_model_zoo.git
mask() { sed -E 's#(https?://)[^/@[:space:]]+@#\1***@#g; s/(gh[opsu]_|github_pat_)[A-Za-z0-9_]+/\1***/g'; }
G() { GIT_TERMINAL_PROMPT=0 git -c credential.helper= -c 'credential.helper=!gh auth git-credential' "$@" 2>&1 | mask; return "${PIPESTATUS[0]}"; }
old=$(git rev-parse refs/remotes/origin/pi/cloudagent-env)   # 预期被替换的远端 SHA：上次推送后的值，不在推送前现查
G push --force-with-lease=pi/cloudagent-env:"$old" "$U" pi/cloudagent-env \
  && G fetch -q "$U" +refs/heads/pi/cloudagent-env:refs/remotes/origin/pi/cloudagent-env
```

- `G` 返回 git 自己的退出码（`PIPESTATUS`），推送失败时不会去刷新跟踪引用；成功后从远端取回跟踪引用，而不是用本地分支冒充。
- 打码覆盖 URL 中的任何 `用户:口令@` 与 `gh?_`、`github_pat_` 前缀的令牌。

### A.2 与 toolkit 仓逐字比对（同步该仓的环境改动时复用）

Dockerfile 只比非注释行；升级 toolkit 仓的提交时同时改 `TK`。

```bash
TK=cd8463e
ref() { curl -fsSL "https://raw.githubusercontent.com/yuangezhizao/rknn-toolkit2/$TK/$1"; }
for f in environment.json install.sh start.sh; do diff <(ref ".cursor/$f") ".cursor/$f" && echo "$f same"; done   # start.sh 只差 repo_slug
for f in Dockerfile Dockerfile.luckfox_pico; do diff <(ref ".cursor/$f" | grep -v '^\s*#') <(grep -v '^\s*#' ".cursor/$f"); done   # 只差 toolkit 层
tk() { sed -n '/^# ┌─ RKNN-Toolkit2 1.6.0/,/^# Tailscale/{/^# Tailscale/!p}' "$1"; }   # 注释框起、到下一节 Tailscale 注释前止
[ "$(tk .cursor/Dockerfile | grep -c '^COPY --from=ghcr.io/yuangezhizao/rknn-toolkit2-ci:')" = 3 ] && \
  diff <(tk .cursor/Dockerfile) <(tk .cursor/Dockerfile.luckfox_pico) && echo "toolkit 层（含 3 条 COPY 与冒烟 RUN）逐字相同"
```

结束条件不能用 `from rknn.api import RKNN`：注释框里也有这几个字，范围会在注释处提前结束，三条 `COPY` 与冒烟 `RUN` 都不在比较之内。

### A.3 构建镜像与冒烟（改 Dockerfile 或升级 digest 后复用）

- 当前用户不在 `docker` 组，Docker 命令都加 `sudo -n`。
- 构建上下文用空目录：Dockerfile 不 `COPY` 仓库内容，本仓也没有 `.dockerignore`。验证匿名拉取时先 `docker logout ghcr.io` 并删除本地的 toolkit 仓镜像。
- ONNX 取自各示例 `model/download_model.sh` 中的地址，下载到 `/tmp/mz-onnx` 后只读挂载。
- 交叉编译要写 `build/`、`install/`，在仓库的普通克隆上做；`git clone --shared` 的克隆借用宿主机的对象目录，挂进容器后 `git status` 报 `bad object HEAD`（§6 第 5 条）。
- toolkit 1.6.0 的产物每次 SHA-256 都不同（文件头含进程的内存地址，spec §2.13.2）：先比大小，等长后用最后的循环列出差异所在的 8 字节字，只有偏移 24、48、56（LPRNet 另有 519464、519472）时视为相同。产物写到挂载的 `/tmp/mz-out-<tag>/`，容器退出后仍在。

```bash
mkdir -p /tmp/emptyctx /tmp/mz-onnx
B=https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples
for p in yolov5/yolov5s_relu.onnx yolo11/yolo11n.onnx mobilenet/mobilenetv2-12.onnx; do
  [ -s /tmp/mz-onnx/${p#*/} ] || curl -fsSL -o /tmp/mz-onnx/${p#*/} $B/$p; done
for f in Dockerfile Dockerfile.luckfox_pico; do sudo -n docker build --check -f .cursor/$f /tmp/emptyctx || exit 1; done
sudo -n docker build -t rknn-mz-env:active -f .cursor/Dockerfile /tmp/emptyctx
sudo -n docker build -t rknn-mz-env:alt -f .cursor/Dockerfile.luckfox_pico /tmp/emptyctx
for tag in active alt; do
  rm -rf /tmp/mz-out-$tag && mkdir -p /tmp/mz-out-$tag && chmod 777 /tmp/mz-out-$tag
  sudo -n docker run --rm -v "$PWD:/src:ro" -v /tmp/mz-onnx:/onnx:ro -v /tmp/mz-out-$tag:/out "rknn-mz-env:$tag" bash -euo pipefail -c '
    PY=/opt/rknn-toolkit2/venv/bin/python
    $PY -c "import importlib.metadata as m; print(m.version(\"rknn-toolkit2\"))"
    diff <(/usr/local/bin/uv pip freeze --python $PY 2>/dev/null) /opt/rknn-toolkit2/requirements.freeze.txt; echo "freeze 一致"
    cp -r /src/examples /src/datasets /tmp/ && cd /tmp/examples
    for m in yolov5:yolov5s_relu yolo11:yolo11n; do
      d=${m%%:*}; o=${m#*:}
      (cd $d/python && $PY convert.py /onnx/$o.onnx rv1106 i8 /out/$d.rknn > /out/$d.log 2>&1) || { tail -20 /out/$d.log; exit 1; }
      echo "$d $(stat -c %s /out/$d.rknn) $(strings /out/$d.rknn | grep -m1 -o "\"version\":\"[^\"]*\"")"
    done
    cp /onnx/mobilenetv2-12.onnx mobilenet/model/   # mobilenet.py 的下载检查只看 ../model/，预置以免联网；转换仍用 --model
    cd mobilenet/python && $PY mobilenet.py --model /onnx/mobilenetv2-12.onnx --target rv1106 --dtype i8 --output_path /out/mobilenet.rknn 2>&1 | grep -m1 "score="'
done
for m in yolov5 yolo11 mobilenet; do a=/tmp/mz-out-active/$m.rknn; b=/tmp/mz-out-alt/$m.rknn   # 比较两份镜像的产物
  [ -s $a ] && [ -s $b ] && [ "$(stat -c %s $a)" = "$(stat -c %s $b)" ] && echo "$m 差异所在的 8 字节字：$(cmp -l $a $b | awk '{print int(($1-1)/8)*8}' | sort -nu | tr '\n' ' ')" || echo "❌ $m 缺失或大小不同"; done
```

`install.sh` 的幂等验证：容器内先 `mkdir -p ~/.cursor`（平台会预建，原因见 `install.sh` 中 `--create-dirs` 一行的注释），再以 `sudo -n -E bash .cursor/install.sh` 连续运行两次，比较 `/etc/ssh/ssh_host_ed25519_key.pub` 的指纹。

### A.4 整理提交与核对

- 把 spec 与 plan 的提交（及其 fixup）移到末尾：`GIT_SEQUENCE_EDITOR` 用下面的脚本，`SPEC_SUBJECT` 为该提交标题中的一段。
- 不要用 `git log --format=%G?` 判断签名：本机没有配置 `gpg.ssh.allowedSignersFile`，签名存在也显示 `N`；直接看提交对象中有没有签名块。

```bash
cat > /tmp/seq.py <<'EOF'
import os, sys
p = sys.argv[1]; key = os.environ["SPEC_SUBJECT"]
todo = [l for l in open(p).read().splitlines() if l and not l.startswith("#")]
spec = [l for l in todo if key in l]
open(p, "w").write("\n".join([l for l in todo if key not in l] + spec) + "\n")
EOF
E="env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL"
T=$(git rev-parse HEAD^{tree}); git log --format='%ad %s' --date=iso dev..HEAD | grep -v 'fixup!' > /tmp/before.txt
SPEC_SUBJECT='新增 Cloud Agent 环境 spec 与 plan' GIT_SEQUENCE_EDITOR='python3 /tmp/seq.py' $E git rebase -i --autosquash dev
[ "$(git rev-parse HEAD^{tree})" = "$T" ] && echo "文件树相同"
diff <(sort /tmp/before.txt) <(git log --format='%ad %s' --date=iso dev..HEAD | sort) && echo "author time 与标题不变"
for c in $(git rev-list dev..HEAD); do echo "${c:0:7} sig=$(git cat-file -p $c | grep -c 'BEGIN SSH SIGNATURE')"; done
```

### A.5 看算子落在 NPU 还是 CPU（研究需要改写 ONNX 的模型时复用）

- runtime 1.6.0 在 RV1106 上只有 5 个 CPU 算子（spec §2.12.5），转换成功不代表板上能初始化；要看 toolkit 把每个算子分到哪里。
- 方法：把示例的 `convert.py` 复制一份、改为 `RKNN(verbose=True)`，转换日志中每个算子一行，第 4 列是 `CPU` 或 `NPU`；同时数 `align_surf overflow!`，它是板上失败的前兆（spec §2.12.3）。
- 1.6.0 用镜像中的 venv；2.5.0 另建一个临时 venv 对比（只用于对比，2.5.0 的产物在作者的板子上不能用；PyPI 上的 `rknn-toolkit2==2.5.0` 与 toolkit 仓 `master` 中的 whl 相同）。

```bash
# 2.5.0 的临时 venv（约 1.4 GB）；torch 先从 CPU 索引单独装，避免带上 nvidia-* 包
uv venv -q -p 3.11 /tmp/tk25 && \
uv pip install -q --python /tmp/tk25 --no-deps --index-url https://download.pytorch.org/whl/cpu 'torch==2.4.0+cpu' && \
uv pip install -q --python /tmp/tk25 'rknn-toolkit2==2.5.0' 'numpy<=1.26.4' 'setuptools<82' 'torch==2.4.0'

PY=/opt/rknn-toolkit2/venv/bin/python   # 或 /tmp/tk25/bin/python
d=yolo11; onnx=/tmp/mz-onnx/yolo11n.onnx
rm -rf /tmp/mzt && mkdir /tmp/mzt && git archive HEAD examples datasets | tar -x -C /tmp/mzt
(cd /tmp/mzt/examples/$d/python && sed 's/RKNN(verbose=False)/RKNN(verbose=True)/' convert.py > convert_v.py && \
 $PY convert_v.py $onnx rv1106 i8 /tmp/$d.rknn > /tmp/$d.verbose.log 2>&1)
grep -c 'emitCHW_C1HWC2_regtasks: align_surf overflow' /tmp/$d.verbose.log   # verbose 时另有一条 W 级的「MatMul: B align_surf overflow!」，不计
grep -E '^D RKNN: \[[^]]*\] +[0-9]+ +[A-Za-z0-9_]+ +[A-Z0-9]+ +(CPU|NPU) ' /tmp/$d.verbose.log \
  | sed -E 's/^D RKNN: \[[^]]*\] //' | awk '$4!="NPU"{print $4, $2, $NF}'   # 留在 CPU 的算子
```

在仓库副本中运行：`verbose=True` 会把 `check0_base_optimize.onnx` 等中间文件写进当前目录（被 `.gitignore` 的 `check*.onnx` 忽略，`git status` 看不到）；脚本中量化数据集的路径是相对的（如 `../../../datasets/COCO/coco_subset_20.txt`），要从示例的 `python/` 目录运行。

### A.6 上板验证包（固定 runtime 或验收模型时复用）

- 做法：在本仓的临时副本中把 `3rdparty/rknpu2/` 换成 `v1.6.0` 的，再把 `librknnmrt.{so,a}` 换成固件中的 ②（spec §2.10），按根 `AGENTS.md` 交叉编译，把转出的 `.rknn` 放进各 demo 的 `model/`，连同下面的 `run_all.sh` 打包。
- yolov5 要先在副本中改回旧的输出查询与后处理（spec §2.12.2 的「修正」一条：`rknpu2/yolov5_rv1106_1103.cc` 第 82 行与 `postprocess.cc` 的 RV1106 分支），否则得到的是首次上板失败的版本。
- 发给作者：`sudo -n tailscale file cp <包> <作者的设备>:`（Taildrop；不加 `sudo` 报 `Access denied`，经中继时 18 MB 约 9 分钟）；作者在设备上用 `tailscale file get` 取出，再推到板上。
- `run_all.sh` 的坑都来自前几轮（spec §2.12.1）：
  - 可执行文件名不一定等于目录名（LPRNet 的是 `rknn_lprnet_demo`），要按实际文件找。
  - 不要经 `grep`、`tee` 等管道运行：stdout 被缓冲，进程异常终止时输出丢失；直接在终端运行。
  - 除 mobilenet 外，初始化失败时 demo 也可能以退出码 0 返回（spec §2.12.1），要看输出判断。
  - 先 `RkLunch-stop.sh` 释放内存与 NPU；`RKNN_LOG_LEVEL=4` 打印实际加载的 `librknnmrt` 版本。

```bash
W=/tmp/mz-board && rm -rf $W && mkdir -p $W && git archive HEAD | tar -x -C $W
rm -rf $W/3rdparty/rknpu2 && git archive v1.6.0 3rdparty/rknpu2 | tar -x -C $W
[ -d /tmp/luckfox-iva ] || { git clone -q --depth 1 --filter=blob:none --sparse -b dev https://github.com/yuangezhizao/luckfox-pico.git /tmp/luckfox-iva && \
  git -C /tmp/luckfox-iva sparse-checkout set media/iva/iva/librockiva/rockiva-rv1106-Linux/lib; }
cp /tmp/luckfox-iva/media/iva/iva/librockiva/rockiva-rv1106-Linux/lib/librknnmrt.{so,a} $W/3rdparty/rknpu2/Linux/armhf-uclibc/
strings $W/3rdparty/rknpu2/Linux/armhf-uclibc/librknnmrt.so | grep -m1 'librknnmrt version'   # 应为 1.6.0 (2de554906@2024-01-17…)
# 在 $W 中按根 AGENTS.md 交叉编译各 demo，产物在 $W/install/rv1106_linux_armhf/；再把 .rknn 放进各 demo 的 model/
cat > $W/install/rv1106_linux_armhf/run_all.sh <<'EOF'
#!/bin/sh
# 板上：cd 到本目录后直接运行 sh run_all.sh（不要接管道）
here=$(cd "$(dirname "$0")" && pwd)
command -v RkLunch-stop.sh >/dev/null 2>&1 && RkLunch-stop.sh >/dev/null 2>&1
for d in "$here"/rknn_*_demo; do
  cd "$d" || continue
  bin=$(find . -maxdepth 1 -type f -name 'rknn_*_demo' | head -n 1)
  for m in model/*.rknn; do
    img=$(find model -maxdepth 1 -name '*.jpg' | head -n 1)
    echo "======== $bin $m $img"
    LD_LIBRARY_PATH="$d/lib" RKNN_LOG_LEVEL=4 "$bin" "$m" "$img"; echo "exit=$?"
  done
done
EOF
```
