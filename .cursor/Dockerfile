# rknn_model_zoo — Cloud Agent 环境镜像（自建 Ubuntu 24.04 方案 / environment.json 引用本文件）
#
# 目标：把开发环境「代码化」，不依赖任何人的个人快照（Personal snapshot）；从使用本配置的 Environment Build 启动的 Cloud Agent（.cursor/AGENTS.md「生效条件」），都能直接用 /opt/rknn-toolkit2/venv/bin/python 运行 RKNN-Toolkit2 1.6.0 转换本仓示例的模型，并交叉编译 RV1106 demo（用法见 AGENTS.md）。
#
# 说明：
# - Cloud Agent 本身就运行在「一个容器」里；本 Dockerfile 只是「声明这个容器长什么样」，并非 docker-in-docker。本仓安装 Tailscale，Agent Run 使用 kernel 模式（luckfox_pico_lvgl_example 仓 docs/superpowers/specs/2026-10-06-lvgl-example-cloudagent-align-luckfox-pico-design.md §3.2；理由见 luckfox-pico 08-30 spec §2.1）；Cursor 官方 userspace 路径只作回退。
# - 本仓是 airockchip/rknn_model_zoo 的 fork，dev = 上游标签 v2.5.0 + 本仓改动：在 RKNN-Toolkit2 1.6.0 与 runtime 1.6.0 上使用 v2.5.0 中支持 RV1106 的示例（Luckfox Pico 固件的 librknnmrt 是 1.6.0，只能加载 1.6.0 及更早的 toolkit 转出的模型）。
#     · toolkit 从 yuangezhizao/rknn-toolkit2 仓的 CI 镜像复制（下方「RKNN-Toolkit2 1.6.0」一节）；除这一节外，本文件的非注释行与该仓的同名文件相同（docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md §3.3）。
#     · RV1106 demo 用 luckfox-pico SDK 的 uClibc 工具链交叉编译（按 AGENTS.md 稀疏检出，不进镜像，spec Q6；CI 的 build-rv1106-demos 同样从 luckfox-pico 仓稀疏检出），本镜像只提供 CMake 与 make。
#     · 本仓不改上游文件，只新增 .cursor/、.github/、docs/superpowers/、tests/ 与 AGENTS.md。
# - 基于 ubuntu:24.04（贴合默认 Cloud Agent 与本机 24.04 LTS）：官方仅就 computer use 声明镜像须为 Debian/Ubuntu 系；本仓不做 computer use、也没有桌面 GUI，选 Ubuntu 基底是为贴合默认环境与 apt 生态，并与 luckfox_pico_rknn_example、luckfox_pico_rkmpi_example、luckfox_pico_lvgl_example 仓同构。
# - 不要 COPY 项目源码：Cursor 会自行 checkout 正确的 commit 到工作区。
# - FROM 同时锁定 tag 与 digest：tag（24.04）便于人读，digest 保证镜像内容字节级不可变。
#     获取/更新 digest：docker buildx imagetools inspect ubuntu:24.04（取 index digest）。当前对应 24.04.4 LTS。
FROM ubuntu:24.04@sha256:4fbb8e6a8395de5a7550b33509421a2bafbc0aab6c06ba2cef9ebffbc7092d90

# DEBIAN_FRONTEND=noninteractive：无人值守安装，避免 tzdata/keyboard 交互卡住构建。仅构建期需要，用 ARG（不持久化到运行期）。
ARG DEBIAN_FRONTEND=noninteractive
# TZ：设运行期时区环境变量，glibc 据此让 date/localtime() 走 CST，影响容器内时间与日志时间戳（注：它并不改镜像的 /etc/localtime，该文件仍是 tzdata 默认的 Etc/UTC；让 tzdata 免交互安装的是上面的 DEBIAN_FRONTEND）。
ENV TZ=Asia/Shanghai

# ┌─ 平台会「自动安装」的包 ───────────────────────────────────────────────────
# │ Cursor 在 Environment Build 阶段按容器内 /usr/local/share/vnc-desktop.Aptfile，
# │ 以 `apt-get install --no-install-recommends` 安装下列包；Agent Run 时 desktop-init.sh 只负责启动桌面。
# │ 2026-11-27 在 luckfox_pico_lvgl_example 仓的 Cloud Agent（同一 FROM 的自建 Ubuntu 24.04 镜像）复核：sha256=819987b7…，58 个包名与下列清单一致。
# │   VNC     : tigervnc-standalone-server tigervnc-common tigervnc-tools
# │   XFCE    : xfce4 xfce4-terminal xfce4-settings thunar
# │   X11     : x11-utils x11-xserver-utils xdg-utils xdotool xclip procps
# │   D-Bus   : dbus-x11 at-spi2-core
# │   应用    : mousepad seahorse sudo ffmpeg
# │   主题    : adwaita-icon-theme gnome-themes-extra gnome-keyring plank sassc libglib2.0-dev-bin libxml2-utils dconf-cli xz-utils
# │   locale  : locales
# │   字体    : xfonts-base xfonts-terminus fonts-noto fonts-wqy-microhei fonts-droid-fallback fonts-noto-color-emoji fonts-liberation fonts-croscore fonts-cantarell fonts-jetbrains-mono
# │   桌面库  : libx11-dev libxkbfile-dev libsecret-1-dev libgbm-dev libnotify4 libnss3 libxss1
# │   Mesa    : libgl1-mesa-dri libglx-mesa0 libgl1（Aptfile 原文单列「Mesa software rendering for WebGL」，分组同原文）
# │ 本仓注释掉了 libsdl2-dev，Mesa 三包与 libgbm-dev 由平台在 Agent Run 前按 Aptfile 安装；本仓没有桌面 GUI。Aptfile 虽含 libgl1，docker build 与 CI 中没有平台这一步，toolkit 需要的 libgl1 仍由下方「toolkit 运行库」组安装。
# │   Python  : python3-minimal python3-numpy
# │   资产依赖: bash ca-certificates coreutils curl findutils gzip tar
# │   浏览器  : google-chrome-stable（单独脚本 install-google-chrome 安装）
# │ 平台 Build 步骤还会配置 git 身份与 SSH 提交签名（含 git-cleanup 子步骤）、把 gh 软链到 /usr/local/bin/gh、创建 /opt/cursor/artifacts；
# │ Agent Run 启动时 artifacts 被替换为指向 /cursor/stores/self/artifacts 的链接。
# │ ⚠️ 本仓没有 GUI，也不用桌面 computer use，但平台仍会装上述包。该清单只作 Cloud Agent 环境记录，不作为本文件 apt 取舍依据。
# └──────────────────────────────────────────────────────────────────────────────

# apt 取舍只看当前 FROM digest 的 dpkg：不在 FROM 则显式安装，已在 FROM 则不写。2026-11-27 对该 digest 执行 docker run --rm --entrypoint dpkg-query ubuntu:24.04@sha256:4fbb8e6a8395de5a7550b33509421a2bafbc0aab6c06ba2cef9ebffbc7092d90 -W（amd64，92 个包），下列包均不在 FROM。
# 下方 apt 包分组与 yuangezhizao/rknn-toolkit2 仓的同名文件相同，后者与 luckfox_pico_rknn_example、luckfox_pico_rkmpi_example、luckfox_pico_lvgl_example 仓逐组对齐（docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md §3.3；CI 用本镜像的情况见 docs/superpowers/specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md §3.9）：先构建依赖（基础工具、平台引导、构建系统，本仓暂不安装、以注释保留的 ARM 交叉工具链、native 验证、32 位运行、preview 工具四组，以及文档检查），再 toolkit 运行库，最后 A / B / C 类；每组前一行组名注释，组内按字母序。被注释的包行由引入相应用途的 PR 取消注释。
# - 基础工具    : git（构建期即需——本文件末尾的 git config 依赖它）、sudo（容器内提权）、ca-certificates（运行期 https：git clone / curl / gh；注意 Ubuntu 官方 apt 源走 http，本行 apt 自身并不需要它）。
# - 平台引导    : curl（Cursor 安装 exec-daemon 时用它从 S3 拉取 tar.gz；该步早于平台按 Aptfile 补装 curl，故必须镜像内自带——ubuntu:24.04 基础镜像默认不含 curl）；curl 还被下一层拉 Tailscale 密钥使用。
# - ARM 交叉工具链: 本仓暂不安装 gcc-arm-linux-gnueabihf、g++-arm-linux-gnueabihf。build-linux.sh -t rv1106 只支持 uClibc，3rdparty/ 也只有 armhf-uclibc 的 librknnmrt，要用 luckfox-pico SDK 的 uClibc 工具链；这两个 glibc 工具链编不出能在作者板子上运行的程序。为 RK356x 等 glibc 平台或 Luckfox 的 Ubuntu 固件编译的 PR 再取消注释（docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md Q4、Q6）。
# - 构建系统    : cmake；build-essential 提供 make（cmake 生成 Makefile）与 native x86 gcc/g++。
# - native 验证 : 本仓暂不安装。lvgl 仓用于 native 渲染验证（libcjson-dev、libdrm-dev、libsdl2-dev、pkg-config）；本仓没有 native 构建。
# - 32 位运行 : 本仓暂不安装 qemu-user。RV1106 demo 要打开板上 NPU，qemu 至多做加载冒烟；x86 上的推理用 toolkit 的模拟器即可。由引入该冒烟的 PR 评估并取消注释。
# - preview 工具: 本仓暂不安装 imagemagick、xdotool、xvfb。lvgl 仓用于 GUI 截图、取色与点击；本仓没有桌面 GUI。xdotool 在 Cloud Agent 中仍由平台 Aptfile 安装。
# - 文档检查  : python3-markdown-it（tests/tools/docs/check-headings.py 依赖 markdown-it-py，CI 的 doc-check 在本镜像中运行它）。不在 FROM，FROM 也没有 python3，由本包的依赖装上 3.12，即系统 python3，与 toolkit 的 3.11 互不影响；noble 中为 3.0.0。
# - toolkit 运行库: libgl1、libglib2.0-0t64。toolkit 依赖的 opencv-python 要加载 libGL.so.1 与 libgthread-2.0.so.0，FROM 都没有；缺少时转换报 ImportError（yuangezhizao/rknn-toolkit2 仓环境 spec §2.4）。运行库由下游自己安装，是 rknn-toolkit2 仓「对下游的约定」的一项。
# - A 类 iproute2 / jq：`ss` 与 JSON 摘要供 .cursor/start.sh 使用；FROM 没有。procps 已在 FROM，不重复。
# - B 类 tcpdump / htop / neofetch：抓包与排查 CLI。neofetch 在 universe；本 RUN 带 --no-install-recommends，避免拉上 neofetch 推荐的 chafa、w3m-img 等包。
# - B 类 tree / iftop / iotop / screen / ncdu / traceroute / nmap / ngrep / conntrack / psmisc / fping / dmidecode：诊断 CLI。apt 写 conntrack（AlmaLinux 包名 conntrack-tools）；不写 conntrack-tools / conntrackd / iotop-c。nmap/ngrep/ncdu 等在 universe，与 neofetch 相同前提。
# - C 类 通用 CLI：vim / file / rsync / unzip / wget / xz-utils / openssh-client / openssl / locales：与 luckfox-pico 仓库对齐的通用 CLI。
# - 绝不写 which：which 无独立实体包（命令由 essential 包 debianutils 内置、FROM 已有）；ubuntu:24.04（universe 默认开启）上写它会解析到虚包 gnu-which 并安装成功（退出 0）、徒增冗余包，官方镜像 Ubuntu 22.04 上则报 "E: Unable to locate package which" 致退出码 100。
# - 公开 Dockerfile 层不安装 openssh-server：FROM 也没有；server 由 .cursor/install.sh 写入私有 Build 快照，避免 host key 进入公开层。
RUN apt-get update && apt-get install -y --no-install-recommends \
      # 基础工具
      ca-certificates git sudo \
      # 平台引导
      curl \
      # ARM 交叉工具链（本仓暂不安装，原因见上方说明）
      # g++-arm-linux-gnueabihf gcc-arm-linux-gnueabihf \
      # 构建系统
      build-essential cmake \
      # native 验证（本仓暂不安装，原因见上方说明）
      # libcjson-dev libdrm-dev libsdl2-dev pkg-config \
      # 32 位运行（本仓暂不安装，原因见上方说明）
      # qemu-user \
      # preview 工具（本仓暂不安装，原因见上方说明）
      # imagemagick xdotool xvfb \
      # 文档检查
      python3-markdown-it \
      # toolkit 运行库
      libgl1 libglib2.0-0t64 \
      # A 类：start.sh 依赖
      iproute2 jq \
      # B 类：诊断 CLI
      conntrack dmidecode fping htop iftop iotop ncdu neofetch ngrep \
      nmap psmisc screen tcpdump traceroute tree \
      # C 类：通用 CLI
      file locales openssh-client openssl rsync unzip vim wget xz-utils \
    && rm -rf /var/lib/apt/lists/*

# ┌─ RKNN-Toolkit2 1.6.0：从 rknn-toolkit2 仓的 CI 镜像复制（spec docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md §3.4、Q5）──────────────────────────
# │ 为什么不在本仓安装：toolkit 只在 yuangezhizao/rknn-toolkit2 安装一处，复制进来的 toolkit 文件与该仓镜像逐字节相同，升级依赖时本仓只换下面的 tag 与 digest。
# │   该仓的 CI 镜像公开；下列路径、属主与依赖清单是它对下游的约定（该仓 .cursor/AGENTS.md「对下游的约定」，spec §2.9）。
# │   安装方式、依赖约束、Python 版本与 uv 的取舍见该仓 .cursor/Dockerfile「RKNN-Toolkit2 1.6.0」一节。
# │ 镜像引用同时写 tag 与 digest：
# │   tag（37594ac1…）是该仓 .cursor/Dockerfile 内容的 SHA-256 前 32 位，便于找到构建它的 CI run；该仓每月无缓存重建并以同一 tag 推送，tag 会移动。
# │   digest（sha256:ae88d2aa…）是镜像 manifest 的哈希，内容不变它就不变；两者同时写时 Docker 按 digest 拉取，这才是锁定。
# │   必须锁定：本层以 root 复制，之后镜像会拿到 Tailscale 与 SSH 的 Secrets。
# │ 更新（与该仓 CI 复用镜像前的核对相同）：
# │   digest 取自该仓 dev 上 RKNN-Toolkit2 CI run 摘要页的「镜像」一行（IMAGE_REF@DIGEST），只取同一 run 中示例 job 通过的；
# │   tag 取自同一 run 中 build-image 日志的「镜像标签（Dockerfile 内容 hash）= …」，或对该提交的 .cursor/Dockerfile 执行 sha256sum | cut -c1-32；
# │   签名：gh attestation verify oci://ghcr.io/yuangezhizao/rknn-toolkit2-ci@<digest> --repo yuangezhizao/rknn-toolkit2 --source-ref refs/heads/dev \
# │     --signer-workflow yuangezhizao/rknn-toolkit2/.github/workflows/rknn-toolkit2-ci.yml@refs/heads/dev --bundle-from-oci --format json，失败就不升级；
# │     只写 --repo 是该仓 CI 所说的「宽松复验」，不能证明镜像由 dev 上的该 workflow 签名。
# │   三处引用与两份 Dockerfile 一并改，并 diff 新旧 requirements.freeze.txt。
# │ 路径（与该仓相同；venv 中写着绝对路径，必须原样复制到同一路径）：
# │   /usr/local/bin/uv、uvx                       uv。
# │   /opt/uv/python/                               uv 管理的 CPython 3.11。
# │   /opt/rknn-toolkit2/venv/                      toolkit 与全部依赖，入口 bin/python；不进 PATH，系统 python3 不变。
# │   /opt/rknn-toolkit2/requirements.freeze.txt    venv 的 uv pip freeze，供对比依赖变化。
# │   /usr/local/bin/python3.11                     不复制，下方 ln -s 重建：COPY --from 会把作为源路径的符号链接解引用成普通文件，
# │                                                 它能输出版本号，却因找不到标准库而无法初始化（spec §2.13.2）。
# │ 冒烟：
# │   python3.11 -c 'import ssl'：--version 不初始化解释器，发现不了上一条的问题；import ssl 会初始化解释器、从标准库目录导入 ssl.py，
# │     并确认内建的 OpenSSL 可用（该发行版的 _ssl 是内建模块，不经 lib-dynload/，spec §3.4）。
# │   uv pip check 与 from rknn.api import RKNN（会导入 cv2）：FROM 不兼容（缺运行库、glibc 太旧）时构建在这一层失败；运行库在上方 apt 层的「toolkit 运行库」组。
# │ 复制的内容只取决于 digest，改动 apt 层不会让它重新下载。属主 root、对 ubuntu 只读；加调试用的包用 sudo -n /usr/local/bin/uv pip install --python /opt/rknn-toolkit2/venv …。
# └──────────────────────────────────────────────────────────────────────────────
COPY --from=ghcr.io/yuangezhizao/rknn-toolkit2-ci:37594ac1d1b373dce07ce995801d4728@sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871 /usr/local/bin/uv /usr/local/bin/uvx /usr/local/bin/
COPY --from=ghcr.io/yuangezhizao/rknn-toolkit2-ci:37594ac1d1b373dce07ce995801d4728@sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871 /opt/uv/ /opt/uv/
COPY --from=ghcr.io/yuangezhizao/rknn-toolkit2-ci:37594ac1d1b373dce07ce995801d4728@sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871 /opt/rknn-toolkit2/ /opt/rknn-toolkit2/
RUN set -eu \
    && ln -s /opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin/python3.11 /usr/local/bin/python3.11 \
    && python3.11 -c 'import ssl' \
    && UV_NO_CACHE=1 /usr/local/bin/uv pip check --python /opt/rknn-toolkit2/venv \
    && /opt/rknn-toolkit2/venv/bin/python -c 'from rknn.api import RKNN'

# Tailscale 使用官方 Ubuntu 24.04 Noble stable apt 仓库，不锁定版本；节点认证只在 Agent Run 的 start 阶段进行。本层与上方 apt RUN 一样带 --no-install-recommends。
RUN install -d -m 0755 /usr/share/keyrings \
    && curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg \
       -o /usr/share/keyrings/tailscale-archive-keyring.gpg \
    && curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list \
       -o /etc/apt/sources.list.d/tailscale.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends tailscale \
    && rm -rf /var/lib/apt/lists/*

# Cursor 平台在运行时提供 ubuntu 用户；为 OpenSSH 登录后的提权固化免密 sudo，不在此镜像层安装 openssh-server。
RUN printf '%s\n' 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ubuntu \
    && chmod 0440 /etc/sudoers.d/ubuntu \
    && visudo -cf /etc/sudoers.d/ubuntu

# 允许对检出的工作区执行 git（避免 "detected dubious ownership" 报错）。
RUN git config --system --add safe.directory '*'

# Cloud Agent 默认运行用户。须写在 docker build 的全部 RUN 之后：USER 会改变后续 RUN 的身份，构建期没有 sudo -n -E；JSON 的 sudo -n -E 只用于镜像建成后的 install/start。
USER ubuntu
