# RKNN Model Zoo — GitHub Actions CI 设计规格

- **日期**：2026-12-15
- **状态**：已实施，PR 已改为 ready、未合并；Q1–Q9 均已定，V1–V5 已通过（plan §5），V7 已核对（§2.5）；合并前审查的修复与不采纳见 plan §5.6；V6 待合并后核对（plan Task 12）
- **分支**：`cursor/github-actions-ci-9d91`，起点 `origin/dev` `0c07ec0`（PR [#1](https://github.com/yuangezhizao/rknn_model_zoo/pull/1) 合入），PR [#2](https://github.com/yuangezhizao/rknn_model_zoo/pull/2)，开发期为草稿
- **范围来源**：
  - PR #1 spec [`2026-11-30-rknn-model-zoo-cloudagent-env-design.md`](2026-11-30-rknn-model-zoo-cloudagent-env-design.md) §7 路线图中的「CI」。该路线图把 CI 排在固定 runtime 之后，本 PR 提前（代价见 Q4）。
  - PR #1 plan Task 9 的 V6、V7：在本 PR 的 Cloud Agent 中核对（§2.5）。
  - 作者指定的参考：luckfox-pico 仓 PR [#2](https://github.com/yuangezhizao/luckfox-pico/pull/2)、lvgl 仓 PR [#2](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/2)、rkmpi 仓 PR [#2](https://github.com/yuangezhizao/luckfox_pico_rkmpi_example/pull/2)、rknn 例程仓 PR [#2](https://github.com/yuangezhizao/luckfox_pico_rknn_example/pull/2)、toolkit 仓 PR [#2](https://github.com/yuangezhizao/rknn-toolkit2/pull/2)。优先参考最新的 toolkit 仓 PR #2（2026-12-03 合入）。
- **参考实现**：toolkit 仓 [`dev` `cd8463e`](https://github.com/yuangezhizao/rknn-toolkit2/tree/cd8463ed64a8b3046a2af366097d11342cf821e3)（PR #2 合入）的 `.github/` 与 `tests/tools/docs/`。其设计与取舍见该仓 CI spec [`2026-11-30-rknn-toolkit2-github-actions-ci-design.md`](https://github.com/yuangezhizao/rknn-toolkit2/blob/cd8463ed64a8b3046a2af366097d11342cf821e3/docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md)，下称 toolkit CI spec。
- **关联计划**：[`../plans/2026-12-15-rknn-model-zoo-github-actions-ci.md`](../plans/2026-12-15-rknn-model-zoo-github-actions-ci.md)

---

## 1. 概述与目标

PR #1 让 Cloud Agent 能用 toolkit 1.6.0 转换模型、交叉编译 RV1106 demo，但本仓还没有 CI，因此：

- 两份 Dockerfile 从 toolkit 仓的 CI 镜像按 digest 复制 toolkit；该 digest 是否仍能拉取、apt 层能否重建，只有在下一次 Environment Build 时才知道（PR #1 spec §6「跨仓依赖」）。
- 10 个 RV1106 示例的转换与交叉编译只在 PR #1 中手动做过；以后合并上游新标签、固定 runtime、修 demo 时没有回归检查。
- 文档检查脚本要临时克隆 toolkit 仓才能用。
- 根 `AGENTS.md` 的 8 KiB 预算只是文字约定。

目标：

1. **CI 镜像**：以 `.cursor/Dockerfile` 构建 GHCR 镜像，digest 引用、provenance 签名（attest，用 `actions/attest` 生成并上传构建来源证明）与复用验证，照搬 toolkit 仓的 `build-image`（§3.3、Q1）。
2. **转换**：在镜像中下载 10 个 RV1106 示例的 ONNX 并核对 SHA-256，按 `rv1106`、`i8` 转换，核对模型版本、大小与 mobilenet 的模拟器结果，模型作为 artifact 上传（§3.4、Q3）。
3. **交叉编译**：10 个 RV1106 demo 用 uClibc 工具链编译，部署目录带上刚转换的模型，做兼容性检查、记录 `librknnmrt` 版本后上传（§3.5、Q5）。
4. **检查**：ShellCheck、文档检查（脚本入库）、根 `AGENTS.md` 体积检查（§3.6–§3.8）。
5. **说明与 Dockerfile 注释**：新增 `.github/AGENTS.md`，更新三份 `AGENTS.md` 与两份 Dockerfile 的注释（§3.9、§3.10）。
6. **PR #1 的遗留**：记录 V6、V7（§2.5），回填 PR #1 plan Task 9 与 spec 状态行。

**不在本规格范围**：固定 RV1106 的 runtime 与修正 demo（PR #1 spec §7 的下一个 PR）；板上验收；非 RV1106 的示例；检测类模型的模拟器推理（§3.11）；修改上游的任何文件。

## 2. 背景

### 2.1 本仓现状与实测（2026-12-15）

在本 Cloud Agent（`.cursor/Dockerfile` 的镜像，8 核，不经 Docker）中执行；产物都在 `/tmp`。

| 方面 | 现状 |
|---|---|
| `.github/` | 不存在，`gh api repos/yuangezhizao/rknn_model_zoo/actions/workflows` 为 0 个；上游 `v2.5.0` 没有 `.github/`、`tests/`，以后合并新标签不会冲突 |
| 体积 | 文件树 707 MB，其中 `3rdparty/opencv/` 522 MB；`.git` 287 MB |
| shell 脚本 | `git ls-files '*.sh'` 共 40 个，38 个是上游的（各示例的 `download_model.sh`、`build-linux.sh`、`build-android.sh` 等）；本仓自己的只有 `.cursor/install.sh`、`.cursor/start.sh` |
| RV1106 示例 | 有 `cpp/rknpu2/*_rv1106_1103.cc` 的 10 个（PR #1 spec §2.3）；29 个示例中的其余 19 个没有 RV1106 实现 |
| 转换 | 10 个全部成功，串行 105 秒，产物大小与 PR #1 spec §2.13.2 逐字节相同（§2.1.1） |
| 交叉编译 | 10 个全部成功，串行 37 秒；部署目录中的 `librknnmrt` 为 2.5.0（§2.1.2） |
| 模型下载 | 10 个 ONNX 共 186 MB，都在 Rockchip 的网盘 `ftrg.zbox.filez.com`；本 VM 串行下载 71 秒 |
| uClibc 工具链 | 稀疏检出 `yuangezhizao/luckfox-pico` `dev`（`665c7f1`）的 `tools/linux/toolchain`，与 toolkit 仓 CI 所用相同 |
| 文档检查 | toolkit 仓的 `check-headings.py` 检查本仓 2 个文件，0 处；`check-samples.sh` 的 `mk` 样例要替换的原文在 PR #1 的 spec 与 plan 中都存在（`### Task 1：`、`### Task 2：`、`### Task 7：`、`（Task 7）`、`**Q2. `） |
| 根 `AGENTS.md` | 8,168 字节，距 8 KiB 只余 24 字节（Q7） |
| Actions 版本 | `actions/checkout` v7.0.1、`docker/login-action` v4.8.0、`actions/attest` v4.2.2、`actions/upload-artifact` v7.0.2、`actions/download-artifact` v8.0.2、`actions/cache` v6.1.0；toolkit 仓所用的主版本均为最新 |

#### 2.1.1 RV1106 示例的转换

原样运行各示例的转换脚本，ONNX 取自各示例 `model/download_model.sh` 的地址（yolov10 的脚本给出 n、s 两个，用 n），输出写到各示例的 `model/` 下：`convert.py <onnx> rv1106 i8 <输出>`，mobilenet 为 `mobilenet.py --model <onnx> --target rv1106 --dtype i8 --output_path <输出>`。

| 示例 | ONNX（字节） | 耗时（秒） | `.rknn`（字节） | `align_surf overflow!` |
|---|---|---|---|---|
| mobilenet | `mobilenetv2-12.onnx`（13,964,551） | 10 | 3,907,736 | 0 |
| yolov5 | `yolov5s_relu.onnx`（28,935,807） | 8 | 7,589,747 | 0 |
| yolov6 | `yolov6n.onnx`（18,612,712） | 8 | 5,019,979 | 0 |
| yolov7 | `yolov7-tiny.onnx`（24,909,109） | 10 | 6,547,659 | 0 |
| yolov8 | `yolov8n.onnx`（12,650,184） | 9 | 4,026,434 | 0 |
| yolox | `yolox_s.onnx`（35,891,401） | 14 | 10,240,272 | 0 |
| yolov10 | `yolov10n.onnx`（9,258,510） | 11 | 3,383,690 | 1 |
| yolo11 | `yolo11n.onnx`（10,527,859） | 12 | 3,795,398 | 1 |
| yolo26 | `yolo26s.onnx`（38,291,128） | 19 | 11,380,709 | 2 |
| LPRNet | `lprnet.onnx`（1,785,792） | 3 | 546,791 | 0 |

- 全部产物头部为 `"version":"1.6.0+81f21f4d"`，合计约 55 MB。
- 大小与 PR #1 中三处环境（临时 venv、两份镜像）的产物逐字节相同；SHA-256 不能比较，文件头有几个字是写文件时的进程地址（PR #1 spec §2.13.2）。
- 大小随 CPU 型号变化：开发期 CI 的 runner（AMD EPYC 7763）上 yolov5、yolov6、yolox、yolov10 比本机多或少 4 字节，差在文件头第一段的长度字段，即该段的序列化内容不同；其余 6 个与本机相同；AMD EPYC 9V74 上与 AMD EPYC 7763 相同；Intel Xeon 6975P-C 上 yolov5、yolov6、yolov8、yolox、yolo11 差 4 字节（plan §5.4）。toolkit 仓 yolov5 的量化结果同样随 CPU 型号变化（toolkit CI spec Q2）。
- mobilenet 的 top-1 得分同样随 CPU 型号变化：本机与 AMD EPYC 7763 上为 0.99，Intel Xeon 6975P-C 上为 0.98，类别不变（plan §5.4）。
- `align_surf overflow!` 是 yolov10、yolo11、yolo26 在板上失败的前兆，条数与 PR #1 相同（PR #1 spec §2.12.3）。
- `mobilenet.py` 不看 `--model` 给的路径：只要写死的 `../model/mobilenetv2-12.onnx` 不存在，就先从网盘另下一份（转换用的仍是 `--model` 的文件）。CI 先把已核对的 ONNX 放到这个位置（§3.4）。
- 只有 mobilenet 的脚本在导出后用模拟器推理 `bell.jpg`：top-1 为 `[494] score=0.99 class="n03017168 chime, bell, gong"`，其余 4 个得分都是 0.00。其余 9 个 `convert.py` 只导出模型。
- 量化数据集：8 个检测模型用 `datasets/COCO/coco_subset_20.txt`，LPRNet 用其 `model/dataset.txt`，mobilenet 用 `datasets/imagenet/ILSVRC2012_img_val_samples/dataset_20.txt`（`model/` 下的 `bell.jpg` 只用于模拟器推理）；都在仓库中，转换时不联网。

10 个 ONNX 的 SHA-256（2026-12-15 下载；链接即各示例 `download_model.sh` 中的地址，Rockchip 网盘的 HTTPS 直链）：

| 文件 | SHA-256 |
|---|---|
| [`mobilenetv2-12.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/MobileNet/mobilenetv2-12.onnx) | `10c7eccc10d48a50265ed7904e00673690d56d1653a8e1e90a4b2b69e5add47a` |
| [`yolov5s_relu.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov5/yolov5s_relu.onnx) | `4811e423a87dfe3bc7a2c872c0b0af0db8385871954f56510a69dd75ffe2d086` |
| [`yolov6n.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx) | `fe2eed9e6f3e0f66acfd5a9a3eaf257664208e91df093ec6437eb2a94cd7fd95` |
| [`yolov7-tiny.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov7/yolov7-tiny.onnx) | `94cb03ff92b8413cd46b1fedc1732af9b30600edea1840bf6ccb4c9fd7b6c511` |
| [`yolov8n.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov8/yolov8n.onnx) | `0c8716701f471067932b797eeb67c8e5db47c693c2557c881d7679ec12e21bc5` |
| [`yolox_s.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolox/yolox_s.onnx) | `a39c8476d10c242298d6a8654cb29937a9cc3c062358f4d96367689df23d1796` |
| [`yolov10n.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov10/yolov10n.onnx) | `4a925bcb01b261ab97955bfe6c0dd5ad2e638f6db13198d4b6602750870603f6` |
| [`yolo11n.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolo11/yolo11n.onnx) | `62a3751662e06c678debb54b113c211d918f245ea6d3aea0b09fc418b8fc7705` |
| [`yolo26s.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolo26/yolo26s.onnx) | `88dbcad6f8e1e70e3c32dd3f86d37ab41ec52e5a65bc638407d44c6bee73bb6c` |
| [`lprnet.onnx`](https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/LPRNet/lprnet.onnx) | `c78e54070d0e2b8a6f8d548feb52b75321d5f464bcaadb679ec7ee31433cffa4` |

#### 2.1.2 RV1106 demo 的交叉编译

在 §2.1.1 的工作区中（各示例 `model/` 下已有刚转换的 `.rknn`），按根 `AGENTS.md` 的命令运行 `build-linux.sh -t rv1106 -a armhf -d <示例>`，10 个都成功，每个 3–4 秒。

- **部署目录**：`install/rv1106_linux_armhf/rknn_<示例>_demo/`，含可执行文件、`lib/librknnmrt.so`、`lib/librga.so` 与 `model/`。
  - `model/` 中有示例的测试图、标签文件，以及 `model/*.rknn`：`CMakeLists.txt` 用 `file(GLOB … ../model/*.rknn)` 安装，先转换再编译时部署目录就是可以直接拷到板上的完整包。
  - 10 个部署目录合计 73 MB。
  - LPRNet 的目录名是 `rknn_LPRNet_demo`，可执行文件是 `rknn_lprnet_demo`。
- **ABI**：10 个可执行文件都是 ELF32、ARM，interpreter `/lib/ld-uClibc.so.0`，`NEEDED` 为 `librknnmrt.so` `libstdc++.so.6` `libgcc_s.so.1` `libc.so.0` `ld-uClibc.so.1`；`librknnmrt.so` 只 `NEEDED libc.so.0`，`librga.so` 另需 `libstdc++.so.6` 等。
- **runtime 是 2.5.0**：`librknnmrt.so` 为 `2.5.0 (74ea630ce8@2026-09-30…)`，即 PR #1 spec §2.10 的 ⑤。根 `AGENTS.md` 的 ⚠️ 一条写明它在作者的板子上不能运行，CI 的处理见 Q4。
- **RPATH**：yolov5、yolov7、yolox 为 `$ORIGIN/lib`，其余 7 个为 `$ORIGIN/../lib`，是上游的写法问题，板上用 `LD_LIBRARY_PATH` 运行（PR #1 spec §2.11）；兼容性检查不查它。
- **工具链为空时以 0 退出**：`build-linux.sh` 在 `GCC_COMPILER` 为空或 `${GCC_COMPILER}-gcc` 不存在时打印提示后执行不带参数的 `exit`，退出码为 0；CI 不能只看退出码（§3.5）。
- **告警**：每个 demo 8–10 条编译告警，都在上游代码中（如 `-Wpointer-to-int-cast`、`-Wwrite-strings`、`sin` 的隐式声明）；CI 不把告警当失败。
- **另外两个示例不能编**：yolov8_obb、yolov8_pose 的 `CMakeLists.txt` 在 `rv1106` 时引用 `rknpu2/*_rv1106_1103.cc`，但文件不存在，CMake 报 `Cannot find source file`。这是上游遗留，不在本仓范围，也说明「是否有 RV1106 实现」要看源文件而不是 `CMakeLists.txt`。

**编译需要的路径**（在只含这些路径的副本中验证）：

| 路径 | 大小 | 用途 |
|---|---|---|
| `build-linux.sh` | — | 构建入口 |
| `3rdparty/` 的 `rknpu2`、`librga`、`jpeg_turbo`、`stb_image`、`timer`、`allocator` | 约 36 MB | 头文件与预编译库 |
| `3rdparty/libsndfile` | 8.5 MB | `utils/audio_utils.c` 要它的头文件，所有 demo 都会编 `utils/` |
| `3rdparty/opencv/opencv-linux-armhf` | 42 MB | LPRNet 的 `CMakeLists.txt` 要 `find_package(OpenCV REQUIRED)`；产物的 `NEEDED` 中没有 OpenCV |
| `utils/` | 396 KB | 公共的图像、文件工具 |
| `examples/<示例>/` | 每个 0.1–1.2 MB | `cpp/` 与 `model/` |

- 不需要 `3rdparty/opencv/` 中 Android（424 MB）与 aarch64（57 MB）的部分，也不需要 `fftw`、`kaldi_native_fbank` 等音频库。
- 缺 `libsndfile` 时 CMake 配置阶段即失败；缺 OpenCV 时只有 LPRNet 失败，错误都很明确。

### 2.2 参考实现

toolkit 仓 PR #2 在 rknn 例程仓 PR #2 之后合入，已包含各仓的做法（toolkit CI spec §2.2）；之后 4 个参考仓的 `dev` 都没有新提交（luckfox-pico `665c7f1`、lvgl `11497f3`、rkmpi `cf2a0db`、rknn 例程 `2bd2737`）。

- 作者所列 lvgl 仓 PR #2 是两份 Dockerfile 补装 `curl` 的修复，不涉及 CI；该仓的 CI 在 PR #4、#12、#16，已经由 rkmpi、rknn 例程仓沿袭进 toolkit 仓。
- luckfox-pico 仓 PR #2 是固件编译的 workflow，其中用 `actions/cache` 缓存 buildroot 下载（Q6 的备选 B 出自这里）。

本 PR 逐文件的处理：

| toolkit 仓文件 | 本仓处理 |
|---|---|
| `.github/workflows/rknn-toolkit2-ci.yml` | 改名为 `rknn-model-zoo-ci.yml`。`build-image` 只改镜像名、signer workflow 与出处注释；两个示例 job 换成 `convert-rv1106-models` 与 `build-rv1106-demos`（Q2–Q5）；`shellcheck` 只改检出范围；`doc-check` 照搬 |
| `.github/workflows/agents-md-size.yml` | 照搬，预算与出处按 Q7 |
| `.github/AGENTS.md` | 结构照搬，内容按本仓改写（§3.10） |
| `tests/tools/docs/check-headings.py`、`compare-tokens.py` | 逐字复制 |
| `tests/tools/docs/check-samples.sh` | `mk` 样例改取本仓 PR #1 的 spec 与 plan（§3.7） |
| 两份 Dockerfile | 只改注释（§3.9） |

与 toolkit 仓的差异由本仓的性质决定：

- **镜像中的 toolkit 是复制来的**：本仓 Dockerfile 从 toolkit 仓镜像按 digest `COPY --from`（PR #1 spec §3.4），镜像重建时 toolkit 不变，只有 apt 层变化。toolkit 仓需要的「依赖漂移」检查在本仓不存在，CI 的价值在于验证 Dockerfile 能重建、两仓的约定没断（Q1）。
- **没有下游**：本仓的 CI 镜像不被其他仓引用，toolkit 仓「校验对下游的约定」一步不需要。GHCR 包随本仓为公开（§2.3、Q8）。
- **构建对象不同**：toolkit 仓运行其 `examples/` 的 Python 示例并交叉编译 `rknpu2` 的两个示例；本仓转换上游 10 个示例的模型，再把模型打包进 10 个 demo（Q5）。
- **模型要下载**：toolkit 仓的示例只有一个模型要下载（S3）；本仓 10 个都要从 Rockchip 网盘下载（Q6）。
- **仓库小一半**：文件树 707 MB，但交叉编译只需约 94 MB，仍按 toolkit 仓的做法稀疏检出。

### 2.3 体积、runner 与 GHCR

- **runner**：公开仓库的 `ubuntu-24.04` 为 4 核、16 GB 内存、14 GB SSD（[GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)）。
- **镜像**：活动镜像 3.96 GB，其中 toolkit 的三个目录约 2.99 GB（PR #1 plan §5.2）；每个容器 job 都要拉取一次，toolkit 仓同大小的镜像在 runner 上拉取 44–53 秒（toolkit 仓 CI plan §5.4）。
- **构建镜像**：`COPY --from` 要先拉取 toolkit 仓的镜像（首个 Environment Build 中拉取约 25 秒、与 apt 层并行，三条 `COPY` 共约 5 秒，整个镜像构建约 2.5 分钟，§2.5），apt 层与 toolkit 仓相同；推送约 1.5 GB 的压缩层。
- **GHCR**：包 `rknn-model-zoo-ci` 由开发期 CI 首次推送时创建，可见性为公开，与公开的本仓相同（`gh api /users/yuangezhizao/packages/container/rknn-model-zoo-ci`，Q8）；容器 job 仍用 `GITHUB_TOKEN` 拉取。存储与流量目前免费（[GitHub Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)）。月度重建留下未打标签的旧版本，本仓没有下游，以后可以清理（§6）。

### 2.4 首个镜像从哪里来

与 toolkit 仓 PR #2 相同（toolkit CI spec §2.4）：

- 最终形态下 `pull_request` 只复用 `dev` 签名的镜像。本仓 GHCR 中还没有镜像，所以本 PR 的 `build-image` 必然失败，依赖它的容器 job 被跳过。
- 开发期用只在开发期存在的临时提交，把镜像推到 `pr-<PR 号>-<Dockerfile 哈希>` 这类临时 tag，不 attest，在其中运行转换、交叉编译与文档检查。
- 验证后用 rebase 删去临时提交；合并后的 `push(dev)` 走可信首建并 attest。

### 2.5 PR #1 遗留的 V6、V7（2026-12-15）

本 Agent 是 PR #1 合并后为本 fork 启动的 Cloud Agent，按 PR #1 plan Task 9 核对；时间为北京时间。

| 项 | 结果 |
|---|---|
| saved environment | `environment-info` 中 `source` 为 `Repository`、`recordedVia` 为 `REPO_FILE_OBSERVED`、`environmentJsonPath` 为 `.cursor/environment.json`，location 已自动指向该文件 |
| V6 首个 Build | `bld-20261205-8a86ff50-…`，手动，12-06 00:04–00:09，约 5 分钟，`SUCCEEDED` |
| V6 镜像构建 | 约 2.5 分钟；拉取 toolkit 仓镜像约 25 秒（与 apt 层并行），三条 `COPY --from` 共约 5 秒 |
| V6 冒烟与 install | 冒烟 `RUN` 输出「All installed packages are compatible」；`install.sh` 各步 `Exit code: 0`，`ssh-keygen` 生成了 host key |
| V6 第二个 Build | `bld-20261205-d8ede308-…`，手动，12-06 00:10–00:13，`SUCCEEDED`；本 Agent 启动自它 |
| 定时 Build | 平台每小时左右触发一次：12-15 17:55 与 18:58 两次 `FAILED`（`infra_transient`，平台侧的瞬时故障），20:00 与 21:02 两次 `SUCCEEDED` |
| V7 用户与 grilling | `whoami` 为 `ubuntu`（uid 1000），`sudo -n` 可用；`~/.cursor/skills/grilling/SKILL.md` 属主 `ubuntu` |
| V7 Tailscale 与 sshd | `tailscale status --json` 的 `.Self.HostName` 为 `cursor-agent-for-rknn-model-zoo-58189236`；sshd 监听 22，`sshd -T` 为 `permitrootlogin no`、`passwordauthentication no`；`start.sh` 末行 `start: complete` |
| V7 toolkit | `numpy` 1.26.4，`RKNN()` 可导入；`python3.11` 链接到 `/opt/uv/python/…`，`import ssl` 正常 |
| V7 转换与交叉编译 | 在 Agent 本机按根 `AGENTS.md`「转换与构建」运行，10 个示例都通过，大小与 PR #1 spec §2.13.2 一致（§2.1.1） |
| V7 tailnet SSH | 不测：作者已在其他仓验证过同一套 Tailscale 与 sshd 配置，新仓不再从本地登录测试（`.cursor/AGENTS.md`「用户与远程接入」） |

## 3. 设计（以 §8 QA 结论为准）

### 3.1 新增与修改的文件

新增的主体是 `.github/` 下的两个 workflow 与 `.github/AGENTS.md`，另有 PR #1 定下随 CI PR 入库的检查脚本，以及几处说法的更新。新增的 `.github/`、`tests/` 与 `.cursor/` 一样是本 fork 独有的目录。

```mermaid
flowchart TB
  subgraph gh[".github/：新增"]
    W["workflows/rknn-model-zoo-ci.yml<br/>build-image、convert-rv1106-models、build-rv1106-demos<br/>shellcheck、doc-check"]
    S["workflows/agents-md-size.yml"]
    GA["AGENTS.md"]
  end
  subgraph tools["tests/tools/docs/：新增"]
    CH["check-headings.py"]
    CS["check-samples.sh"]
    CT["compare-tokens.py"]
  end
  subgraph mod["修改"]
    D[".cursor/Dockerfile、Dockerfile.luckfox_pico<br/>只改注释"]
    A["AGENTS.md、.cursor/AGENTS.md<br/>docs/superpowers/AGENTS.md"]
    P1["PR #1 的 spec 与 plan<br/>回填 V6、V7"]
  end
  W -->|container 引用镜像| D
  W -->|doc-check 运行| CH
  W -->|doc-check 运行| CS
  S -->|检查| A
```

| 文件 | 新增 / 修改 | 说明 |
|---|---|---|
| `.github/workflows/rknn-model-zoo-ci.yml` | 新增 | 主 workflow（§3.2–§3.7） |
| `.github/workflows/agents-md-size.yml` | 新增 | §3.8 |
| `.github/AGENTS.md` | 新增 | 改 workflow、排查 CI 时易踩的坑（§3.10） |
| `tests/tools/docs/` 下三个脚本 | 新增，可执行位 | §3.7 |
| 两份 Dockerfile | 修改 | 只改注释（§3.9） |
| 三份 `AGENTS.md` | 修改 | §3.10 |
| PR #1 的 spec 与 plan | 修改 | plan Task 9 勾选、spec 状态行改为 V6、V7 已核对，均指向本 spec §2.5；单独一个提交 |
| 本 spec 与 plan | 新增 | PR 的最后一个提交 |

### 3.2 workflow 结构与触发

触发、并发、权限与 toolkit 仓相同：

- **触发**：`workflow_dispatch`（`force_rebuild`）、`schedule` `0 0 1 * *`（每月 1 日北京时间 08:00）、`push`（`dev`，`paths-ignore: '**.md'`）、`pull_request`（`dev`）。合并上游新标签的 `pi/sync-v<版本>` PR 同样触发，正好检查新版示例能否转换与编译。
- **并发**：`concurrency.group` 含 `event_name`，只有 `pull_request` 取消同组旧 run。
- **job 通则**：都 `runs-on: ubuntu-24.04`，按 job 设最小 `permissions`；`actions/checkout` 一律 `persist-credentials: false`，只稀疏检出需要的路径；容器 job 以 `container.credentials` 拉取 digest，`options: --user 0`。

```mermaid
flowchart LR
  subgraph W["rknn-model-zoo-ci.yml"]
    BI["🐳 build-image<br/>只检出 .cursor/"] --> CV["🧪 convert-rv1106-models（容器）<br/>下载 10 个 ONNX · rv1106 i8<br/>版本、大小、mobilenet 结果"]
    CV --> BD["🛠️ build-rv1106-demos（容器）<br/>10 个 demo · uClibc · 带模型<br/>兼容性检查、runtime 版本"]
    BI --> DC["📝 doc-check（容器）"]
    SC["🐚 shellcheck（runner）"]
  end
  subgraph S["agents-md-size.yml"]
    AS["📏 根 AGENTS.md 体积（runner）"]
  end
  CV --> A1["artifact：10 个 .rknn、日志、SUMMARY.md"]
  BD --> A2["artifact：10 个部署目录 + SHA256SUMS"]
```

各事件下的行为同 toolkit 仓；容器 job 指 `convert-rv1106-models`、`build-rv1106-demos`、`doc-check`：

| 事件 | `build-image` | 容器 job | `shellcheck` |
|---|---|---|---|
| `pull_request` | 只复用 dev 签名镜像，不构建 | 复用成功时运行 | 运行 |
| `push(dev)` | 复用；tag 不存在时可信首建并 attest | 运行 | 运行 |
| `schedule` | 无缓存重建并 attest | 用新镜像运行 | 跳过 |
| `workflow_dispatch` | 复用；在 `dev` 上勾选 `force_rebuild` 时无缓存重建 | 运行 | 运行 |

### 3.3 `build-image`（Q1）

以 toolkit 仓的同名 job 为底，逐字保留 `assert_digest`、`dest_lock_or_die`（dest-lock：复用镜像前用 `gh attestation verify` 核对它由 `dev` 上的本 workflow 签名）、`require_dev`、按事件分流、buildx metadata 取 digest、run 摘要与新建时 `actions/attest@v4`。只改：

- **镜像名** `ghcr.io/<小写 owner>/rknn-model-zoo-ci`；`--signer-workflow` 指向本 workflow 文件。
- **出处注释**改为「照搬 toolkit 仓 `dev` `cd8463e` 的同名 job」；「spec D12」「§9」仍指 lvgl 仓 PR #4 spec 的完整链接。
- **检出**同 toolkit 仓，只取 `.cursor/`：tag 取 `.cursor/Dockerfile` 的内容哈希，构建上下文为 `.cursor`，Dockerfile 不 `COPY` 本仓的文件。
- run 摘要中「下游从这里取 digest」的说法删去，本仓镜像没有下游。

镜像重建时 toolkit 不变（digest 锁定），变化的只有 FROM 之后的 apt 层与 Tailscale；月度无缓存重建同时验证 toolkit 仓的那个 digest 仍能拉取（PR #1 spec §6「跨仓依赖」）。

### 3.4 `convert-rv1106-models`（Q2、Q3、Q6）

- **job 设置**：`needs: build-image`；容器 job；`schedule` 也运行；`permissions` 为 `contents: read`、`packages: read`；`timeout-minutes: 30`。
- **检出**：10 个示例目录与 `datasets/`。
- **示例清单**：写在 workflow 级 `env` 的 `MODELS` 中（交叉编译 job 共用），每行「示例 ONNX 文件名 SHA-256 模型字节数 `align_surf` 条数」，10 行（Q2）。
  - 运行前核对：`examples/` 下每个有 `cpp/rknpu2/*_rv1106_1103.cc` 的示例恰好在清单中一次，清单中的示例都存在。合并上游新标签后新增的 RV1106 示例在运行前报错，不会被静默漏掉。
  - 判据用源文件而不是 `CMakeLists.txt`，否则会把 yolov8_obb、yolov8_pose 误算进来（§2.1.2）。
- **下载**（Q6）：
  - 地址取自上游 `model/download_model.sh` 中以该文件名结尾的那一行，不在 workflow 中另写一份；上游改了地址或文件，SHA-256 核对会失败。
  - 每个文件 `curl -fsSL --retry 3 --retry-all-errors --connect-timeout 30 --max-time 300` 下载，核对 SHA-256；任一失败时 job 失败，不静默跳过。
  - 下载写到 `/tmp/onnx/`，不写进检出目录。
- **转换**：对每个示例原样运行上游脚本，验证的就是根 `AGENTS.md` 写的用法：
  - 检测模型与 LPRNet：在 `examples/<示例>/python/` 中 `convert.py /tmp/onnx/<文件> rv1106 i8 ../model/<示例小写>.rknn`。
  - mobilenet：先把已核对的 ONNX 复制到 `../model/mobilenetv2-12.onnx`，再 `mobilenet.py --model ../model/mobilenetv2-12.onnx --target rv1106 --dtype i8 --output_path ../model/mobilenet_v2.rknn`，导出后在模拟器推理 `bell.jpg`（§2.1.1）。
  - 输出写进检出中的 `model/`，供 artifact 与交叉编译使用（Q5）；CI 检出是一次性的。
  - 依次运行，不并发；某个失败时继续其余示例，最后列出失败项；每个示例的输出折叠在同名分组中并打印耗时。
- **核对**（Q3）：
  - 退出码为 0，`.rknn` 存在，头部含 `"version":"1.6.0+81f21f4d"`。
  - 模型字节数与 `MODELS` 中的值相差不超过 job 级 `env` 的 `SIZE_TOL`（64 字节，Q3）；`align_surf overflow!` 条数与 `MODELS` 中的值相同。
  - mobilenet 的 top-1 与 job 级 `env` 中的 `EXPECTED_MOBILENET` 类别相同，得分相差不超过 `SCORE_TOL`（0.02，Q3）。
  - 不符时打印期望与实际并失败。toolkit 锁定在 digest 上，正常情况下这些值不会变；变了说明换了 toolkit digest、改了 Dockerfile 或上游改了示例，确认合理后更新清单。
  - 步骤开头打印 runner 的 CPU 型号与核数，`SUMMARY.md` 中同样写入（toolkit 仓 yolov5 的量化结果随 CPU 型号变化，toolkit CI spec Q2）。
- **artifact** `rknn_model_zoo_models_rv1106_i8`，解压后约 55 MB，保留期默认 90 天：
  - 10 个 `.rknn`，按示例分目录。
  - 每个示例的完整转换日志。
  - 生成的 `SUMMARY.md`：runner 的 CPU 型号，镜像引用，每个示例的结果、耗时、模型大小、`align_surf` 条数与板上状态（1.6.0 上可用、需修正 demo、暂不可用，取自 PR #1 spec §2.12）。`SUMMARY.md` 也写入 run 摘要页。

### 3.5 `build-rv1106-demos`（Q4、Q5）

- **job 设置**：`needs: [build-image, convert-rv1106-models]`；容器 job；`schedule` 也运行；`permissions` 同上；`timeout-minutes: 30`。
- **检出两处**：
  - 本仓只取 §2.1.2 表中的路径。
  - uClibc 工具链：同 toolkit 仓，稀疏检出 `yuangezhizao/luckfox-pico` 的 `dev`（`tools/linux/toolchain`），日志打印 SHA，不锁提交（toolkit CI spec §6）。
- **模型**：`actions/download-artifact@v8` 下载上一个 job 的 artifact，把各 `.rknn` 放进对应示例的 `model/`（Q5）。
- **示例清单**：与转换 job 共用 workflow 级 `env` 中的同一份 `MODELS`，编译前做同样的完整性核对。
- **构建**：
  - 导出 `GCC_COMPILER`，并断言 `${GCC_COMPILER}-gcc` 可执行。
  - 对每个示例原样运行 `build-linux.sh -t rv1106 -a armhf -d <示例>`，即根 `AGENTS.md` 的命令；`build/`、`install/` 写在检出目录中，CI 检出是一次性的。
  - 某个示例失败时继续其余示例，最后列出失败项；输出折叠在同名分组中。告警不算失败（§2.1.2）。
- **兼容性检查**：沿用 toolkit 仓 uClibc 的检查。
  - 每个 `install/rv1106_linux_armhf/rknn_<示例>_demo/` 至少 1 个可执行文件；可执行文件查 ELF32、ARM、interpreter `/lib/ld-uClibc.so.0`、`NEEDED` 有 `libc.so.0` 且没有 `libc.so.6`。
  - `lib/*.so` 查除 interpreter 外的同样各项。
  - `model/` 中有 `.rknn`，且与转换 job 的产物逐字节相同。
  - 不查版本上限（工具链与板上的 libc 出自同一 SDK），不查 RPATH（§2.1.2）。
- **runtime 版本**（Q4）：从 `lib/librknnmrt.so` 中取版本串写入 run 摘要；不是 `1.6.0` 时输出 `::warning::`，说明该部署目录在作者的板子上不能运行，但不让 job 失败。文件缺失或取不到版本串是错误。固定 runtime 的 PR 把它改为不符即失败。
- **`SHA256SUMS` 与 artifact**：把 10 个部署目录收集到一个目录，递归生成 `SHA256SUMS`；artifact 名 `rknn_model_zoo_demos_rv1106_uclibc_on-ubuntu-24.04`，约 73 MB，`if-no-files-found: error`。
- **run 摘要**：前面的步骤失败时也写（`if: ${{ !cancelled() }}`）。
  - 工具链的 luckfox-pico SHA 与 gcc 版本。
  - 每个示例的可执行文件数、`lib/*.so` 数、兼容性检查结果、`librknnmrt` 版本与板上状态；编译失败、没有跑兼容性检查时写明。
  - artifact 名与其中的文件数。

### 3.6 `shellcheck`

- runner 上直接运行，不依赖 `build-image`，`schedule` 跳过。
- `shellcheck -x -P SCRIPTDIR`，默认级别（含 style），要求 0 条。
- 文件列表同 toolkit 仓，只取本仓独有的目录：`git ls-files -z -- '.cursor/*.sh' '.github/*.sh' 'tests/*.sh'`。当前为 `.cursor/install.sh`、`.cursor/start.sh`、`tests/tools/docs/check-samples.sh`；上游的 38 个脚本不在本仓维护范围。
- 检出只取 `.cursor`、`.github`、`tests`。

### 3.7 文档检查脚本与 `doc-check`

- **`check-headings.py`、`compare-tokens.py`**：逐字复制 toolkit 仓 `cd8463e` 的文件。
- **`check-samples.sh`**：以 toolkit 仓的文件为底，`mk` 样例改写的两份文档换成本仓 PR #1 的 spec 与 plan（变量名 `S1130`、`P1130`）；要替换的原文都存在（§2.1），样例写法与个数不变。
- **`doc-check` job** 照搬：容器 job，`needs: build-image`；用镜像中的 `python3-markdown-it` 依次运行 `check-headings.py` 与 `check-samples.sh`，每次完整运行；检出只取 `docs`、`tests`。
  - `docs/` 中还有上游的文档（`docs/` 是上游目录，`docs/superpowers/` 是本仓的），`check-headings.py` 只检查 `docs/superpowers/` 下的 spec 与 plan，不受影响。
  - 修改 `.cursor/Dockerfile` 的 PR 上与其他容器 job 一同被跳过（toolkit CI spec Q5 的取舍，本仓沿用）。
- **`docs/superpowers/AGENTS.md`「检查」一节**：改为在仓库根目录运行入库的脚本，删去临时克隆 toolkit 仓的说明；写明 `mk` 样例改写 PR #1 的 spec 与 plan，修改其原文时同步调整样例；「改写已有文档」中 `compare-tokens.py` 的取法同步修改。

### 3.8 `agents-md-size.yml`

照搬 toolkit 仓：单独的 workflow，`push`（`dev`）与 `pull_request`（`dev`）中改了根 `AGENTS.md` 时触发，在 runner 上运行，超过预算时失败。预算按 Q7 放宽到 9,216 字节，出处为本 spec。

### 3.9 两份 Dockerfile 的注释

两份同步修改，只改注释，非注释行与 toolkit 层（含注释）两份仍逐字相同：

- **「文档检查」组**：「脚本暂从 rknn-toolkit2 仓临时检出」改为「`tests/tools/docs/check-headings.py` 依赖 markdown-it-py」，并写明 CI 的 `doc-check` 用 `.cursor/Dockerfile` 的镜像运行它。
- **开头说明**：`.cursor/Dockerfile` 的交叉编译一句补上「CI 的 `build-rv1106-demos` 同样从 luckfox-pico 仓稀疏检出」；备选的那份没有这一句。
- **分组总述**中的 spec 指针加上本 spec；备选的那份写明 CI 只用 `.cursor/Dockerfile`。
- `.cursor/Dockerfile` 开头「本仓不改上游文件，只新增 …」一句改为 `.cursor/`、`.github/`、`docs/superpowers/`、`tests/` 与 `AGENTS.md`（`docs/` 是上游目录）。

影响：

- `.cursor/Dockerfile` 的内容哈希变化；本仓还没有任何 CI 镜像，不影响复用。
- 注释不属于指令，Environment Build 的层缓存不受影响。

### 3.10 `AGENTS.md`

按 lvgl 仓 PR #17 spec 的[放置原则](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/blob/11497f3d57d1e74eeade30a07e79a19c0f7f2369/docs/superpowers/specs/2026-11-01-lvgl-example-agents-md-slim-design.md) §3.1，根文件只写几乎每个任务都用得到的 CI 常识，其余写进 `.github/AGENTS.md`。

- **`.github/AGENTS.md`**（新增）：结构与 toolkit 仓相同（各 job、CI 镜像、检出范围、其他 job），内容改为本仓：
  - 转换：`MODELS` 清单与完整性核对、合并上游新标签后如何加新示例、期望值何时更新、ONNX 的来源与 SHA-256、下载失败时怎么办。
  - 交叉编译：工具链、编译需要的路径（§2.1.2）、模型从上一个 job 来、兼容性检查、`librknnmrt` 版本的告警与固定 runtime 后的改法、RPATH 不查的原因。
  - artifact 的用途：转换的模型；带模型的部署目录在固定 runtime 之前不能直接上板。
  - CI 只证明转换与编译通过，模拟器结果不代表 NPU 上的精度与速度，板上行为要用物理板子验证。
  - CI 镜像、dest-lock（复用镜像前用 `gh attestation verify` 核对它由 `dev` 上的本 workflow 签名）恢复、排队与 schedule 的条目照搬；「公开与下游」一条改为写明 GHCR 包公开但没有下游、不承诺路径与旧版本（Q8）。
- **根 `AGENTS.md`**（Q7）：
  - 「测试与检查」：「本仓暂无测试与 CI」改为「本仓暂无单元测试」，加上 CI 常识（触发范围、同一 PR 的新推送会取消 CI、改 `.cursor/Dockerfile` 的 PR 上 `build-image` 必然失败、容器 job 被跳过）与入库的 `check-headings.py`；列出上游改动的 `git diff` 排除 `.github`、`tests`。
  - 去向表加「改 workflow、排查 CI 失败 → `.github/AGENTS.md`」。
  - 「本文件不超过 8 KiB」按 Q7 修改。
- **`.cursor/AGENTS.md`**：
  - 「CI」一条（原为「本仓暂无 CI」）改为指向 `.github/AGENTS.md`，写明镜像 tag 取 `.cursor/Dockerfile` 的内容哈希、改它的 PR 上容器 job 被跳过。
  - 「用户与远程接入」一条写明新仓不再请作者从本地测试 tailnet SSH（Q9）。
- **`docs/superpowers/AGENTS.md`**：§3.7。

### 3.11 不做的事

- 不改上游的任何文件（示例、`3rdparty/`、`build-linux.sh`、`download_model.sh`）；yolov8_obb、yolov8_pose 的 `CMakeLists.txt`、RPATH 等上游问题只记录。
- 不固定 runtime、不修正 yolov5 等 demo（PR #1 spec §7 的下一个 PR）。
- 不对检测模型做模拟器推理：上游的 `convert.py` 只导出模型，`<模型>.py` 推理 `.rknn` 时要连板子；为此另写脚本属于新增功能，不在本 PR。
- 不在 CI 中运行 ARM 二进制、不连板推理；不锁 uClibc 工具链的提交；不加 README 徽章、不发布 Release。

## 4. 验证

| 编号 | 验证 | 方式 |
|---|---|---|
| V1 | 静态检查 | 见下方 V1 的各项 |
| V2 | 本机镜像 | 当前 VM 临时安装 Docker（`.cursor/AGENTS.md`「核对镜像内容」），构建 `.cursor/Dockerfile` 的镜像；以 `--user 0` 在其中原样执行三个容器 job 各步的 `run:`（检出用本地克隆的副本，plan 附录 A.3） |
| V3 | 门禁的反例 | 见下方 V3 的各项，每项都应失败并给出原因 |
| V4 | 开发期 CI | 按 §2.4 的临时提交推送：全部 job 通过；记录 `build-image` 的耗时、各容器 job 拉取镜像与运行的耗时、ONNX 的下载耗时；两个 artifact 的文件清单与 `SHA256SUMS` 正确；另推一个改坏 spec 标题的临时提交，`📝 文档检查` 失败；run 编号记入 plan |
| V5 | 最终形态 CI | rebase 去掉临时提交后：`build-image` 因无 dev 签名镜像失败，容器 job 跳过；`🐚 ShellCheck` 与 `📏` 体积检查通过 |
| V6 | 合并后 | `push(dev)` 走可信首建并 attest；下一次 PR 走 dest-lock 复用。由下一个 PR 记录 |
| V7 | PR #1 的 V6、V7 | §2.5 |

V1 静态检查：

- `actionlint`（仓库外下载的二进制）对两个 workflow 0 条；§3.6 的文件列表 ShellCheck 0 条。
- `check-headings.py` 检查全部 spec 与 plan 为 0 处，`check-samples.sh` 不符合 0 个；根 `AGENTS.md` 不超过 Q7 定的预算。
- 与 toolkit 仓比较：`check-headings.py`、`compare-tokens.py` 逐字相同；`check-samples.sh`、`build-image`、`agents-md-size.yml` 只差预期部分。
- 两份 Dockerfile 去掉注释后与改前相同。
- `git diff --stat v2.5.0 -- . ':!.cursor' ':!.github' ':!tests' ':!docs/superpowers' ':!AGENTS.md'` 为空。

V3 门禁的反例：

- 转换：`MODELS` 漏掉或多出一个示例；某个 SHA-256 不符；字节数超出容差、`align_surf` 条数改动、top-1 的类别或得分超出容差；某个示例的转换脚本以非 0 退出时后面的示例照常运行。
- 交叉编译：`GCC_COMPILER` 指向不存在的路径；删去一个可执行文件；把 glibc 工具链编出的程序放进部署目录；`model/` 中的 `.rknn` 被替换；`librknnmrt.so` 缺失时报错；它不是 1.6.0 时只告警、job 通过。

## 5. 提交与 PR

- 分支 `cursor/github-actions-ci-9d91`：`cursor/` 前缀区分 Cursor Cloud Agent 与 pi 开发的 `pi/` 分支。PR 指向 fork 的 `dev`，开发期为草稿；spec 与 plan 先推送，设计问题定下后再实施。
- 提交按主题拆分，一个提交只做一件事（根 `AGENTS.md`「提交约定」），清单以 `git log` 为准。拆分的约定沿用 toolkit CI spec §5：
  - 检查脚本与运行它的 job 同一个提交；`compare-tokens.py` 与改写后的 `docs/superpowers/AGENTS.md`「检查」一节同一个提交。
  - 引用某个文件或 job 的注释，放在该文件或 job 入库之后的提交中：两份 Dockerfile 的注释单独一个 `chore(cloud-env): 🐳` 提交，排在 workflow 之后。
  - 体积检查单独成一个：它是另一个 workflow，触发方式不同（§3.8）。
  - 回填 PR #1 文档单独一个提交。
  - spec 与 plan 放在最后一个提交，开发期最先推送，最终用 rebase 移到末尾。
- §2.4 的临时提交只在开发期存在，验证后用 rebase 删去，运行记录见 plan。
- rebase、`--amend` 保留 author time；提交身份与 `Co-authored-by` 按根 `AGENTS.md`「Cursor Cloud specific instructions」。
- 合并前精简 plan，只保留未入库的内容：验证证据、偏离、合并后步骤与可复用的命令。

## 6. 风险

- **本 PR 的 CI 最终显示失败**：最终形态下 `build-image` 必然失败（§2.4），评审时以 V4 的 run 为准；合并后的 `push(dev)` 首建。
- **模型下载依赖 Rockchip 网盘**：10 个 ONNX 每次运行都从 `ftrg.zbox.filez.com` 下载（Q6）。
  - 网盘暂时不可用时转换 job 失败，重跑即可；频繁时改用 `actions/cache`（Q6 的备选 B）。
  - 地址失效或内容变化时 SHA-256 核对失败；上游通常会同步改 `download_model.sh`，届时随合并上游新标签更新清单。
- **期望值要人工维护**：模型大小与 mobilenet 的 top-1 得分按容差比较，`align_surf` 条数与 top-1 的类别逐字比较（Q3）。升级 toolkit digest、合并上游新标签后可能变化，要确认合理后更新；新的 runner CPU 型号使大小或得分差出更多时，同样要调整。
- **artifact 中的部署目录不能直接上板**：固定 runtime 之前其中的 `librknnmrt` 是 2.5.0（Q4）；run 摘要与 `.github/AGENTS.md` 都写明。
- **镜像与磁盘**：约 4 GB 的镜像在 14 GB 的 runner 上能运行；三个容器 job 各拉取一次。
- **toolkit 的 digest 不随 toolkit 仓更新**：本仓 CI 验证的始终是 Dockerfile 锁定的那个 toolkit；toolkit 仓每月重建出新 digest 后，本仓要手动升级（PR #1 spec §6），CI 不会提醒。
- **GHCR 的旧版本**：月度重建留下未打标签的版本，每个约 1.5 GB，目前免费；本仓没有下游，需要时可清理。
- **workflow 被停用**：本 fork 的两个 workflow 首次推送后即为 `active`（plan §5.4）；scheduled workflow 在公开仓库 60 天无活动时停用（[Disabling and enabling a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)），停用时在 Actions 页或用 `gh workflow enable` 启用。
- **第三方 Action 与工具链**：`docker/login-action@v4` 是可变标签，uClibc 工具链跟随 luckfox-pico 的 `dev`；与 toolkit 仓一样暂时接受，以后各仓一起改（toolkit CI spec §6、§7）。
- **有写权限的人可以发布镜像**：与 toolkit 仓相同，`require_dev` 只是 workflow 中的检查（toolkit CI spec §6）；本仓镜像没有下游，影响只在本仓 CI。
- **稀疏检出的路径要人工维护**：各 job 只检出用到的路径，交叉编译约 94 MB，完整检出要 707 MB（其中 OpenCV 522 MB）。合并上游新标签后示例引用了新路径时构建会明确失败（§2.1.2），再补路径。
- **临时 tag 留在 GHCR**：§2.4 的 `pr-…` tag 不被复用路径信任，合并后可在包页面删除。

## 7. 后续

- 合并后核对 V6（§4），记入下一个 PR。
- 固定 runtime 的 PR：`build-rv1106-demos` 的 runtime 版本检查从告警改为不符即失败，期望值为固件中的 ②（PR #1 spec Q9）；之后 artifact 中的部署目录可直接上板验收。该 PR 同时修正 RPATH（PR #1 spec Q9），之后可以考虑在兼容性检查中加查 RPATH。
- 升级 toolkit digest 时，本仓 CI 的转换结果即为验收的一部分；期望值变化时在该 PR 中说明。
- 跨仓：各仓 `build-image` 去掉 `docker/login-action`、uClibc 工具链锁定提交、GHCR 发布改用 environment 保护的凭据（toolkit CI spec §7）。

## 8. QA（grilling 记录）

grilling 指按决策树逐轮向作者提问、每题附推荐答案的设计访谈。只记录设计决策与约束澄清，命名、验证方式、提交拆法等能从代码与 git 历史看出的问答不记。每条先写结论，再按决定点列出备选、理由与代价；「答」是作者回答经润色后的版本。

**Q1. CI 镜像从哪里来**

结论：以本仓 `.cursor/Dockerfile` 构建自己的 CI 镜像（A）。

- **备选**：
  - A：照搬 toolkit 仓的 `build-image`，构建本仓镜像 `rknn-model-zoo-ci`，dev 签名、PR 复用、每月无缓存重建。
  - B：不构建，容器 job 直接用 Dockerfile 中锁定的 toolkit 仓镜像（`rknn-toolkit2-ci@sha256:ae88d2aa…`），workflow 中核对两处 digest 相同。
- **推荐 A**：
  - CI 与 Cloud Agent 用同一份 Dockerfile，CI 通过即 Agent 中可复现；B 测的是 toolkit 仓的镜像，本仓的 `COPY --from`、`python3.11` 链接重建与冒烟 `RUN` 都没被测到。
  - 月度重建正好暴露 PR #1 spec §6 的跨仓风险（toolkit 仓的包改为私有或删除了被锁定的版本）。
  - 与另外 4 个有 CI 的仓结构相同，`build-image` 只差镜像名。
- **B 的好处**：省去 GHCR 包、attest 与 dest-lock，PR 改 Dockerfile 时容器 job 不会被跳过；两个镜像的 toolkit 部分逐字节相同。
- **代价（A）**：多一个约 4 GB 的 GHCR 包；改 `.cursor/Dockerfile` 的 PR 上容器 job 被跳过，要按 §2.4 用临时提交验证。
- **答**：按推荐 A。

**Q2. 转换与编译哪些示例**

结论：10 个 RV1106 示例都转换、都编译（A），`SUMMARY.md` 中标出板上状态。

- **备选**：
  - A：10 个都转换、都编译。
  - B：只做 1.6.0 上实测可用的 6 个（mobilenet、yolov5、yolov6、yolov7、yolov8、yolox）。
  - C：10 个都转换，只编译 6 个。
- **推荐 A**：
  - 10 个在 1.6.0 上都能转换、编译（§2.1），失败只发生在板上（PR #1 spec §2.12）；CI 守住的正是「能转换、能编译」这一层。
  - 暂不可用的 4 个是后续研究的对象（PR #1 spec §7），`align_surf` 条数正是研究改写 ONNX 时要看的指标（Q3）。
  - 4 个多花约 45 秒转换、15 秒编译。
- **与 toolkit 仓的规则不同**：toolkit 仓只运行「产物在 RV1106 板上能用」的示例（toolkit CI spec Q2）。那里跳过的是 RV1106 的 API 根本不支持的功能；本仓这 4 个是 runtime 1.6.0 缺 CPU 算子，换了 runtime 或改写 ONNX 后可能可用。
- **完整性核对**：清单外的 RV1106 示例在运行前报错，判据是有没有 `cpp/rknpu2/*_rv1106_1103.cc`（§3.4）。
- **答**：按推荐 A。

**Q3. 转换结果核对到什么程度**

结论：核对模型版本、字节数、`align_surf` 条数与 mobilenet 的 top-1（A）。字节数与 top-1 的得分随 runner 的 CPU 型号变化，分别按 64 字节与 0.02 的容差比较；版本、`align_surf` 条数与 top-1 的类别逐字比较。

- **备选**：
  - A：版本 + 字节数 + `align_surf` 条数 + mobilenet top-1，都作为门禁。
  - B：版本 + mobilenet top-1；字节数与 `align_surf` 条数只写进 `SUMMARY.md`。
  - C：只看退出码与版本。
- **推荐 A**：
  - toolkit 锁定在 digest 上，没有 toolkit 仓那样的依赖漂移，结果应当稳定。
  - 字节数能发现模型结构的变化（上游改了 ONNX、改了转换参数），`align_surf` 条数能发现 3 个注意力模型的编译行为变化，都比只看退出码灵敏。
  - mobilenet 是唯一有模拟器结果的示例；其余 4 行得分都是 0.00、顺序可能随 CPU 变化，不比较。
- **代价**：上游合并新标签、升级 toolkit digest 后期望值可能要更新。runner 的 CPU 型号若影响某一项，对那一项改为容差比较或只记录。
- **答**：按推荐 A。
- **哪些项按容差比较**：字节数与 top-1 的得分。
  - 依据：开发期 CI 的三种 runner CPU 上，有 4–5 个模型与 Cloud Agent 中的产物差 4 字节，差在文件头第一段的长度字段；Intel Xeon 6975P-C 上 mobilenet 的得分为 0.98（§2.1.1）。`align_surf` 条数与 top-1 的类别在三处都相同。
  - 备选：容差比较；只写进 `SUMMARY.md`；接受已知的几组确切数值。
  - 选容差：只记录会失去这两项检查；确切数值的组合会随新的 CPU 型号增加，与 toolkit 仓 Q2 否决的理由相同。
  - 字节数取 64 字节：模型结构变化会差出几 KB 以上，64 字节是观测到的最大差的 16 倍，仍能发现这类变化。
  - 得分取 0.02：与 toolkit 仓 yolov5 的 `SCORE_TOL` 相同；得分只有两位小数，观测到的差为 0.01。

**Q4. demo 中的 2.5.0 runtime 怎么处理**

结论：照常编译，记录版本并告警（A）；固定 runtime 的 PR 再改为不符即失败。

- **背景**：`dev` 的 `3rdparty/rknpu2/` 仍是 2.5.0，编出的部署目录带 2.5.0 的 `librknnmrt`，在作者板子上不能运行（§2.1.2）。
- **备选**：
  - A：照常编译，run 摘要写出 `librknnmrt` 版本，不是 1.6.0 时 `::warning::`，job 不失败。
  - B：版本不是 1.6.0 即失败：在固定 runtime 的 PR 合入前，CI 一直是红的。
  - C：不检查版本，只在 `.github/AGENTS.md` 中说明。
- **为什么会有这个问题**：PR #1 spec §7 把 CI 排在固定 runtime 之后，本 PR 提前，好处是固定 runtime 的 PR 一开始就有 CI。
- **推荐 A**：编译、链接与 ABI 检查在 2.5.0 下照样有意义（两版的 demo 代码相同）；告警在 run 页面醒目，下载 artifact 的人不会误把它拷到板上；固定 runtime 的 PR 只需把告警改为失败。
- **答**：按推荐 A。

**Q5. job 怎么拆、部署目录是否带模型**

结论：转换与编译分成两个 job，编译 job 等转换完成后下载模型、打进部署目录（B）。

- **备选**：
  - A：同 toolkit 仓，两个 job 并行，部署目录只有上游自带的测试图，不带模型。
  - B：两个 job，编译 job `needs` 转换 job，用 `actions/download-artifact` 取模型放进 `model/`。
  - C：一个 job 先转换再编译。
- **推荐 B**：
  - 部署目录带模型就是一个可以直接上板的完整包（§2.1.2），固定 runtime 之后，板上验收可以直接用 CI 的 artifact，不必在 Agent 中重新转换、编译。
  - 两个 job 在页面上分开显示，失败时一眼看出是转换还是编译；两个 artifact 各自可下载。
  - C 少拉取一次镜像（约 45 秒），但转换与编译的日志、失败与 artifact 混在一起。
- **代价**：编译 job 要等转换 job（约 3–5 分钟）完成，整个 run 变长；多用一个 `actions/download-artifact@v8`。
- **答**：按推荐 B。

**Q6. ONNX 怎么下载**

结论：每次从上游地址下载并核对 SHA-256，不引入缓存（A）。

- **备选**：
  - A：每次下载，地址取自上游 `download_model.sh`，核对 SHA-256，同 toolkit 仓下载 `resnet50v2.onnx` 的做法。
  - B：`actions/cache@v6` 以清单中 SHA-256 的哈希为 key 缓存 10 个 ONNX，同 luckfox-pico 仓缓存 buildroot 下载。
  - C：把 ONNX 上传到本 fork 的 Release，从那里下载。
- **推荐 A**：与 toolkit 仓一致；186 MB 在本 VM 71 秒（§2.1）；地址取自上游脚本，上游改动时 SHA-256 核对会提醒。toolkit 仓 Q2 中作者也不想现在引入缓存。
- **B 的好处**：只在 key 变化时下载，不怕网盘偶发不可用；代价是多一个 Action，缓存 7 天不用会被清除。
- **C 被否决**：重新分发上游的模型，许可与更新都要自己维护。
- **答**：按推荐 A。网盘不稳定时再改用 B。
- **runner 上的下载**：开发期 CI 的 7 次运行中，6 次下载并核对共 49–214 秒；1 次连不上网盘，`curl` 按 `--retry 3` 共试 4 次后失败，重跑后通过（plan §5.4）。
- **追问：网盘出过一次失败、一次 214 秒后是否改用 B**：不改。作者认为下载在 5 分钟内完成即可；偶发连不上时重跑，频繁失败时再改用 B。

**Q7. 根 `AGENTS.md` 的预算**

结论：本仓预算放宽到 9 KiB（A），内容只增加 CI 常识与去向表一行。

- **背景**：根 `AGENTS.md` 已有 8,168 字节。按 §3.10 补上 CI 常识、去向表一行与几处措辞后为 8,625 字节，超出 8 KiB。
- **备选**：
  - A：本仓预算改为 9,216 字节，`agents-md-size.yml` 与根文件中的说法同步修改。
  - B：保持 8 KiB，「交叉编译」一条的稀疏检出命令改为「按 CI 交叉编译 job 的写法检出」（省约 100 字节），仍超出，还要再移走「分支」一条中同步上游的操作步骤或「板上运行」一条，放到子目录的 `AGENTS.md`。
  - C：保持 8 KiB，CI 常识只写在 `.github/AGENTS.md`，根文件只加去向表一行与几处措辞（省约 300 字节）；仍超出，还要再删一处。
- **推荐 A**：
  - 根文件中现有的条目都是本仓几乎每个任务都用得到的（转换、交叉编译与板上运行的命令，分支规则）；B、C 要把它们移到不会自动加载的位置，或让读者去 workflow 里找命令。
  - 篇幅只是提示：改后 66 行，离 Claude 的 200 行与 Codex 的 32 KiB 合并预算都很远。
  - 代价：与另外 4 个仓的 8 KiB 不再一致；以后同步其他仓的规则时要注意这一处差异。
- **答**：按推荐 A。

**Q8. CI 镜像的 GHCR 包是否公开**

结论：保持公开（A）。

- **背景**：包由开发期 CI 首次推送临时 tag 时创建，可见性为公开，与公开的本仓相同（§2.3）。本仓镜像没有下游，§3 不对外承诺路径与旧版本。
- **备选**：
  - A：保持公开，文档写明它没有下游、不承诺路径与旧版本。
  - B：作者在包设置中改为私有；容器 job 用 `GITHUB_TOKEN` 拉取，workflow 不用改。
- **推荐 A**：
  - 镜像不含密钥，内容是 Dockerfile 中的公开软件加从 toolkit 仓公开镜像复制的 toolkit，与 toolkit 仓已公开的镜像同构（toolkit CI spec §2.6）。
  - 公开后匿名可拉取，以后在别处复现 CI 环境更方便。
- **B 的好处**：不暴露任何以后可能误放进镜像的内容；代价是作者要手动改一次设置。
- **答**：按推荐 A。

**Q9. 新仓是否还要从本地测试 tailnet SSH**

结论：不测。环境验证只核对 Tailscale 节点名与 sshd 配置，写进 `.cursor/AGENTS.md`「用户与远程接入」。

- **背景**：PR #1 plan Task 9 的 V7 要求作者从本地机器 `ssh` 登录 Agent、并确认 `root` 被拒。
- **理由**：Tailscale 与 sshd 的配置在各仓逐字相同（`install.sh` 与 `start.sh` 只差 `repo_slug`，PR #1 spec §3.3），作者已在其他仓验证过；节点名与 `sshd -T` 的结果在 Agent 内即可核对（§2.5）。
- **写进 `.cursor/AGENTS.md`**：以后从本仓复制环境的新仓会读到它，不再把这一项列为待作者执行的验证。
- **答**：作者已在其他仓验证过，新仓不再测试。
