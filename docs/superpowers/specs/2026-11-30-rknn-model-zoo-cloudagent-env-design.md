# rknn_model_zoo — Cloud Agent 环境设计规格

- **日期**：2026-11-30
- **状态**：已落地。V1–V5 在当前 VM 通过，验证证据与中途遇到的问题见 plan §5、§6；V6 与 V7 已在合并后为本 fork 启动的 Cloud Agent 中核对通过，tailnet SSH 作者已在其他仓验证过、不在本仓重复测试（GitHub Actions CI spec [`2026-12-15-rknn-model-zoo-github-actions-ci-design.md`](2026-12-15-rknn-model-zoo-github-actions-ci-design.md) §2.5）
- **分支**：`pi/cloudagent-env`（起点 `dev` `837db8e`，即上游标签 `v2.5.0`），PR [#1](https://github.com/yuangezhizao/rknn_model_zoo/pull/1)
- **范围来源**：作者要求为本 fork 补充 Cursor Cloud Agent 运行所需的文件，并评估「在 1.6.0 上使用 2.5.0 中的模型」是否可行。参考 luckfox_pico_lvgl_example（下称 lvgl 仓）PR #1–#3、#9，luckfox_pico_rkmpi_example（下称 rkmpi 仓）PR #1，luckfox_pico_rknn_example（下称 rknn 例程仓）PR #1，rknn-toolkit2（下称 toolkit 仓）PR #1、#2，优先参考 toolkit 仓
- **参考实现**：toolkit 仓 [`dev` `cd8463e`](https://github.com/yuangezhizao/rknn-toolkit2/tree/cd8463e)（[PR #2](https://github.com/yuangezhizao/rknn-toolkit2/pull/2) 合入）：`.cursor/` 6 个文件、根 `AGENTS.md`、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md`，以及公开的 CI 镜像 `ghcr.io/yuangezhizao/rknn-toolkit2-ci`
- **关联计划**：[`../plans/2026-11-30-rknn-model-zoo-cloudagent-env.md`](../plans/2026-11-30-rknn-model-zoo-cloudagent-env.md)

---

## 1. 概述与目标

本 PR 让 Cloud Agent 在镜像内直接转换模型，按根 `AGENTS.md` 检出 SDK 工具链后即可交叉编译 RV1106 demo；toolkit 从 toolkit 仓的 CI 镜像复制，只新增文件、不改上游。

本仓是 [airockchip/rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo) 的 fork，内容是各模型的部署示例：

- 每个示例由转换脚本（多数为 `python/convert.py`，mobilenet 为 `mobilenet.py`）、Python 推理脚本与 C/C++ demo 组成；转换脚本调用 RKNN-Toolkit2（下称 toolkit）把 ONNX 转成 `.rknn`，`build-linux.sh` 交叉编译 demo。
- 作者的板子是 Luckfox Pico Max 与 Pico Ultra W（RV1106，Buildroot），固件的 runtime `librknnmrt` 是 1.6.0，只能加载 1.6.0 及更早的 toolkit 转出的模型（toolkit 仓 `AGENTS.md`「项目」）。
- 上游 `v1.6.0` 对 RV1103 / RV1106 只支持 mobilenet、yolov5，`v2.5.0` 增加到 10 个；但 `v2.5.0` 自带 2.5.0 的 runtime，在作者的固件上不能用（§2.2、§2.3）。

长期目标：在 1.6.0 的 toolkit 与 runtime 上使用 `v2.5.0` 中支持 RV1106 的模型，先在板上跑通本仓的 demo，再把验证过的模型与后处理提供给 rknn 例程仓（Q1）。上板实测已确认 10 个中 6 个可用（§2.12）。

本 PR 的目标：

1. `dev` 由上游标签 `v2.5.0` 创建并设为默认分支，以后以合并标签的方式同步上游（Q2，已执行）。
2. Cloud Agent 中可直接用 toolkit 1.6.0 转换模型，并交叉编译 RV1106 demo。
3. 环境与另外五个仓同构；toolkit 不在本仓安装，从 toolkit 仓 CI 镜像复制（§3.4、Q5）。
4. 只新增 `.cursor/`、`docs/` 与 `AGENTS.md`，不改上游文件。

**不在本规格范围**：

- 把 RV1106 的 runtime 固定为 1.6.0、修正 demo、模型的板上验收、CI（后续 PR，§7、Q3）。
- RV1103 与 glibc（Ubuntu 固件）（Q1、Q4）。
- 修改 toolkit 仓、rknn 例程仓；本仓对 toolkit 仓的需求以评论交给其 PR #2（Q8）。

## 2. 背景

### 2.1 本仓现状（2026-11-30）

| 方面 | 现状 |
|---|---|
| remote | `origin` = `yuangezhizao/rknn_model_zoo`，`upstream` = `airockchip/rknn_model_zoo` |
| 分支 | `main` = 上游 `v2.5.0`（`837db8e`），只同步上游；`dev` 由标签 `v2.5.0` 创建，为 GitHub 默认分支（Q2） |
| 标签 | `v1.5.0`–`v2.5.0` 共 8 个；`v1.6.0` 为 `eaa94d6`（2023-12-13） |
| 体积 | `.git` 287 MB；文件树 `v1.6.0` 628 MB、`v2.5.0` 707 MB；远小于 toolkit 仓的 4.4 GB |
| 组成 | `examples/<模型>/{python,cpp,model}`、`3rdparty/`、`utils/`、`py_utils/`、`datasets/`、`build-linux.sh`、`build-android.sh` |
| `v1.6.0` → `v2.5.0` | 503 个文件；`utils/`、`3rdparty/` 与两个构建脚本占 60 个文件、+5113 行；新增 13 个示例 |
| Agent 文件 | 无 `.cursor/`、`AGENTS.md`、`docs/superpowers/`、`.github/`（前三者由本 PR 新增） |

- `3rdparty/` 有各平台的 runtime 与头文件（`rknpu2/`）、librga、jpeg_turbo、stb、allocator 等。
- `datasets/` 是量化用的 COCO 与 ImageNet 子集。

### 2.2 与相关仓库的关系

上游 `v2.5.0` 不提供转换环境，本 PR 从 toolkit 仓复制；板上运行依赖固件的驱动，2.x runtime 在作者固件上不能用的原因是内核驱动太旧。

```mermaid
flowchart LR
  TK["toolkit 仓 dev（v1.6.0）<br/>CI 镜像中预装 toolkit 1.6.0"] -->|"ONNX → .rknn（RKNN v5）"| MZ["本仓<br/>examples/*/python/convert.py<br/>+ C++ demo（build-linux.sh）"]
  MZ -->|"demo + 自带 lib/librknnmrt.so"| BOARD["Luckfox Pico 固件<br/>librknnmrt 1.6.0 + rknpu 驱动 0.9.2"]
  MZ -.->|"3rdparty/、utils/、后处理的早期版本"| EX["rknn 例程仓<br/>摄像头 + 屏幕例程"]
  SDK["luckfox-pico SDK<br/>uClibc 工具链"] -->|"GCC_COMPILER"| MZ
```

- **转换环境**：上游只写「依赖 RKNN-Toolkit2」；toolkit 仓已把 1.6.0 装进其 Cloud Agent 镜像与 CI 镜像，本 PR 从后者复制（§2.9）。
- **runtime**：本仓 demo 的部署目录自带 `lib/librknnmrt.so`，按上游 README 运行时加载它（§2.11）；各仓库中的版本见 §2.10。
- **2.x runtime 为何不能用**：不是缺文件，而是与内核驱动不匹配。
  - runtime 经 `/dev/rknpu` 的 ioctl 与内核 `rknpu` 驱动通信，初始化时检查驱动版本，过低时报 `Mismatch driver version, %s requires driver version >= %d.%d.%d`（1.6.0 与 2.5.0 的 `librknnmrt` 都有这条字符串）。
  - luckfox-pico 的内核为 5.10.160，驱动为 0.9.2（`DRIVER_DATE "20230825"`），以模块编译（`sysdrv/source/kernel/Makefile`、`drivers/rknpu/include/rknpu_drv.h`、`luckfox_rv1106_linux_defconfig` 中 `CONFIG_ROCKCHIP_RKNPU=m`）。
  - Rockchip 对 RKNPU2 平台（含 RV1103 / RV1106）的驱动升级方式是刷整个固件（本仓 `FAQ.md` §1.1「Upgrade by burning new firmware」；toolkit 仓 1.6.0《RKNPU User Guide》§10.1）。
  - 社区实测：0.9.2 驱动只能配 1.6.x 的 runtime（[LuckfoxTECH/luckfox-pico#328](https://github.com/LuckfoxTECH/luckfox-pico/issues/328)、[OOHehir/luckfox-pico-yocto](https://github.com/OOHehir/luckfox-pico-yocto)）。2.x 要求的最低驱动版本，Rockchip 的公开文档未写。
- **模型格式**：反方向也不兼容，2.x 的 toolkit 转出的模型 1.6.0 runtime 不认（toolkit 仓环境 spec §2.5）。

### 2.3 RV1103 / RV1106 的示例：`v1.6.0` 与 `v2.5.0`

`v2.5.0` 有 10 个示例带 RV1106 的 C++ 实现；判断一个示例能否用于 RV1106，要看它是否只用零拷贝 API、是否用到 RV1106 没有的 API 与数据类型。

| 示例 | `v1.6.0` | `v2.5.0` README | `v2.5.0` 有 `*_rv1106_1103.cc` |
|---|---|---|---|
| mobilenet、yolov5 | ✅ | ✅ | ✅ |
| yolov6、yolov7、yolov8、yolox | — | 只在子目录 README 列出 | ✅ |
| yolov10、yolo11、yolo26、LPRNet | — | ✅ | ✅ |
| yolov5_seg | — | 子目录 README 列出 | ❌ |
| 其余（RetinaFace、PPOCR、whisper、clip 等） | — | 不支持 | ❌ |

上述 demo 不依赖 2.5.0 新增的接口，能用 1.6.0 的头文件与库重新编译（§2.5）；这不代表两版 `rknn_api.h` 的布局兼容，见本段末的结构体变化。新增的有 4 个 flag、3 个错误码、`RKNN_TENSOR_BFLOAT16`、`RKNN_NPU_CORE_ALL`、`rknn_create_mem2()` 与模型加密；`rknn_init_extend` 的保留字段从 120 字节减为 112 字节，同时新增 `model_buffer_fd`、`model_buffer_flags` 两个 4 字节字段与指针 `user_key`，结构体变大一个指针宽度（32 位 ARM 上 132 → 136 字节，x86_64 上 136 → 144 字节）。上述 demo 不用这个结构体，固定 runtime 时也会换回 `v1.6.0` 的头文件。

判断依据（UG 指 toolkit 仓 `doc/` 中 1.6.0 的《RKNPU User Guide》，API 指《RKNNRT API Reference》）：

| 依据 | 怎么看 |
|---|---|
| 上游声明 | 子目录 README 的「Current Support Platform」 |
| 零拷贝实现 | `cpp/CMakeLists.txt` 在 `TARGET_SOC` 为 `rv1106` / `rv1103` 时是否改用 `rknpu2/*_rv1106_1103.cc` |
| 缺失的 API | 是否用到矩阵乘法 API |
| 数据类型 | 模型是否只有 FP16 |
| 资源 | 内存 64–256 MB、NPU 0.5 TOPS |

- **零拷贝**：RV1106 的实现由 `CMakeLists.txt` 中的 `add_definitions(-DRV1106_1103)` 与切换源文件启用。RV1106 / RV1103 只支持零拷贝 API（`rknn_create_mem` + `rknn_set_io_mem`），不支持通用 API `rknn_inputs_set`、`rknn_outputs_get`（UG 第 63 页「零拷贝介绍」；API 第 32、33 页）。
  - 这两个函数在 `librknnmrt` 中仍然导出，所以只用通用 API 的 demo 能编译链接，板上却会失败。
  - RetinaFace 就是这样：`rknpu2/retinaface.cc` 第 340、359 行用的是通用 API，没有零拷贝版本。模型本身可用，rknn 例程仓的 `luckfox_pico_retinaface_facenet` 用零拷贝 API 运行它。
- **矩阵乘法 API**：「RV1103/RV1106 暂不支持」（UG 第 45 页），`librknnmrt` 不导出 `rknn_matmul_*`，用它做后处理的 yolov8_seg 链接失败（§2.5）。
- **数据类型**：RV1106 的 NPU 只有 Int8 / Int16，没有 Float16（UG 表 5-7、表 8-3）。上游用法写明 `rv1103`、`rv1106` 用 `i8`，但 `convert.py` 解析参数时不按平台校验（多数也接受 `u8`，都接受 `fp`），转换时要显式传 `i8`；只发布 FP16 模型的示例（如 whisper、clip、PPOCR-Rec）不适用。
- **资源**：UG 多处提到「RV1103/RV1106 这种内存极为紧张的情况」；作者的两块板子为 256 MB。大模型即使能转换，也可能加载失败或太慢。
- **算子**：能转换、能编译还不够，模型的算子要能落在 NPU 或 runtime 支持的少数 CPU 算子上（§2.12.3、§2.12.4）。

### 2.4 实测：toolkit 1.6.0 转换 `v2.5.0` 的模型（2026-11-30）

`v2.5.0` 的转换脚本与 toolkit 1.6.0 的 API 兼容，不需要修改；RV1106 的 10 个示例都能转换。

- 环境：当前 VM 的临时 venv（Python 3.11、toolkit `1.6.0+81f21f4d`、`numpy` 1.26.4、`setuptools` 81.0.0，即 toolkit 仓环境 spec §2.4 的做法）。
- 做法：原样运行各示例的 `convert.py <onnx> rv1106 i8 <输出>`（mobilenet 为 `mobilenet.py --model … --target rv1106 --dtype i8`），ONNX 取自各示例 `download_model.sh` 的地址，产物写到 `/tmp`。
- 全部产物头部为 `"version":"1.6.0+81f21f4d"`；改用 toolkit 仓 CI 镜像转换的记录见 §2.13.2。

| 示例 | 模型 | 结果 |
|---|---|---|
| yolov5 | yolov5s_relu | ✅ 11 秒，7,589,747 字节 |
| yolov6、yolov7、yolox | yolov6n、yolov7-tiny、yolox_s | ✅ |
| yolov8 | yolov8n | ✅ 10 秒 |
| yolov8_obb、yolov8_seg | yolov8n-obb、yolov8s-seg | ✅（两者没有 RV1106 的 demo） |
| yolov10、yolo11、yolo26 | yolov10n、yolo11n、yolo26s | ✅，日志各有 1–2 条 `align_surf overflow!` |
| LPRNet、RetinaFace | lprnet、RetinaFace_mobile320 | ✅ |
| mobilenet | mobilenetv2-12 | ✅ |
| yolov8_pose | yolov8n-pose | ❌ |

- `align_surf overflow!` 是 yolov10、yolo11、yolo26 在板上失败的前兆（§2.12.3）。
- mobilenet 在模拟器中推理 bell.jpg 得 `chime, bell, gong` 0.99。
- yolov8_pose 的脚本第 4 个参数是混合量化步骤，传参方式不同；它本就没有 RV1106 的 demo，未深究。

### 2.5 实测：`v2.5.0` 的 C++ demo 改用 1.6.0 runtime 交叉编译（2026-11-30）

`v2.5.0` 中带 RV1106 实现的 10 个 demo 不改代码即可在 1.6.0 的头文件与库上编译链接。

- 做法：把 `v2.5.0` 的 `3rdparty/rknpu2/` 整个替换为 `v1.6.0` 的，用 luckfox-pico SDK 的 `arm-rockchip830-linux-uclibcgnueabihf` 运行 `build-linux.sh -t rv1106 -a armhf -d <示例>`。

| 示例 | 结果 |
|---|---|
| mobilenet、yolov5、yolov6、yolov7、yolov8、yolox、yolov10、yolo11、yolo26、LPRNet、RetinaFace | ✅ 部署目录中的 `librknnmrt.so` 为 1.6.0 |
| yolov8_seg | ❌ 链接失败：`rknn_matmul_run` 等未定义 |

- 能编译不等于板上能运行：RetinaFace 只用通用 API（§2.3），yolov5 与 4 个模型在板上失败（§2.12）。
- 改用固件中的 1.6.0 构建（§2.10 的 ②）后同样全部通过（§2.11）。

### 2.6 可行性结论

在 1.6.0 上使用 `v2.5.0` 的模型可以实现，而且比升级 toolkit 容易；但不是全部模型都能用，开发基线应取 `v2.5.0`。

- **为什么可行**：toolkit 不能升级是因为它是闭源二进制（toolkit 仓环境 spec §2.3）；本仓的示例全是开源的 Python 与 C++，版本号只是示例代码的版本。真正的约束只有两条：转换用 toolkit 1.6.0、板上用 runtime 1.6.0。
- **能用哪些**：10 个 RV1106 demo 中 6 个在板上验证通过；LPRNet 与带注意力的 yolov10、yolo11、yolo26 用到了 runtime 1.6.0 没有的 CPU 算子，暂不可用（§2.12）。
- **为什么基线取 `v2.5.0`**：以它为基线，改动只是固定 RV1106 的 runtime 与逐个模型的修正；以 `v1.6.0` 为基线要把示例、`utils/`、`3rdparty/`、构建脚本逐个移植回来，最后得到的几乎就是 `v2.5.0`（Q2）。

### 2.7 其他仓适配的芯片与作者的板子

作者的 Pico Max 与 Pico Ultra W 都是 RV1106，`librknnmrt` 均为 1.6.0；作者没有 RV1103 的板子，本仓只做 RV1106（Q1）。

| 仓库 | 适配范围 |
|---|---|
| [yuangezhizao/luckfox_pico_rkmpi_example](https://github.com/yuangezhizao/luckfox_pico_rkmpi_example) | 4 个例程 RV1103、RV1106 都支持，`luckfox_pico_rtsp_yolov5` 只支持 RV1106 |
| [yuangezhizao/luckfox_pico_rknn_example](https://github.com/yuangezhizao/luckfox_pico_rknn_example) | 不按芯片区分；spidev 例程按 Plus（RV1103）与 Pro/Max（RV1106）分引脚 |
| [yuangezhizao/luckfox_pico_lvgl_example](https://github.com/yuangezhizao/luckfox_pico_lvgl_example) | 只适配 Pico Ultra / Ultra W（RV1106） |
| [yuangezhizao/rknn_model_zoo](https://github.com/yuangezhizao/rknn_model_zoo/tree/v2.5.0)（本仓 `v2.5.0`） | `rv1103` 与 `rv1106` 的 demo 是同一个二进制，只有模型的 `target_platform` 不同 |

- 板型与芯片的对应取自 rkmpi 仓 README：RV1103 为 Pico、Pico Mini A/B、Pico Plus；RV1106 为 Pico Pro、Max、Ultra、Ultra W、Pi、Pi W。
- RV1103 的内存更小，rkmpi 仓的 yolov5 已只支持 RV1106；以后有 RV1103 的板子再补转换参数即可。
- `build-linux.sh` 把 `rv1103` 改写为 `rv1106`（第 133–135 行）。

### 2.8 分支维护方式

固定一个 `dev`、上游发新版时把新标签合并进来（下表 B）：不改写历史，分支名、PR base、Cloud Agent 与以后的 CI 都不必随版本改（Q2）。

| 做法 | 上游发新版时 | 优点 | 缺点 |
|---|---|---|---|
| A 每个标签一个分支 | 从新标签建新分支，cherry-pick 补丁，改默认分支 | 每个版本是「标签 + 一叠补丁」 | 补丁每次复制；分支名处处要改 |
| B 固定 `dev`，合并标签 | 在 `pi/sync-v<版本>` 上 `git merge v<版本>`，经 PR 并入 | 不改写历史；名称都不变 | 上游与本仓的提交交错 |
| C 固定 `dev`，rebase | `git rebase --onto` 后强推 | 补丁始终整齐 | 改写 `dev` 的历史 |

- A 即作者 [yuangezhizao/mastodon](https://github.com/yuangezhizao/mastodon/branches) 的做法：每个上游标签对应一个 `v<版本>-yuangezhizao` 分支（比标签多 13–17 个提交、落后 0 个），默认分支是最新的那个。
- A 要随版本改的有 PR 的 base、Cloud Agent 的默认分支、CI 的 `push` 分支、`AGENTS.md` 中的分支名；旧 PR 与 spec 中的链接指向冻结的分支。它适合「旧版本要并行维护」的场景，本仓不需要：板上的 runtime 始终是 1.6.0。
- B 的冲突面小：上游每个版本是一个大提交（如 `837db8e Update rknn_model_zoo to V2.5.0`），一年两三次，冲突只出现在本仓改过的文件上；`git diff v<版本> dev` 就是本仓的全部改动。
- C 作者不接受。选 B 不封死它：将来执行 `git rebase --onto <新标签> <上次合并的标签> dev` 并强推即可，git 会丢掉合并上游的合并提交、只重放本仓的提交，合并时解决过的冲突要再解决一次；PR 的合并提交同样被压平，可用 `--rebase-merges` 保留。

### 2.9 toolkit 仓的 CI 镜像与对下游的约定

toolkit 仓的 CI 镜像公开，对下游（本仓）约定了路径与依赖清单，并承诺不清理旧版本；本仓按 tag 与 digest 从中复制 toolkit（toolkit 仓 `.cursor/AGENTS.md`「对下游的约定」，CI spec §3.11）。

- **镜像**：`ghcr.io/yuangezhizao/rknn-toolkit2-ci`，由 toolkit 仓 CI 的 `build-image` job 以其 `.cursor/Dockerfile` 构建。
  - tag 取该 Dockerfile 内容（含注释）的 SHA-256 前 32 位，所以 Dockerfile 不变时 tag 不变。
  - 只有 `dev` 上的构建会 attest（用 GitHub 的构建来源证明签名）；PR 只复用 `dev` 签名的镜像。
  - 每月 1 日无缓存重建一次并 attest：tag 不变、digest 变化。
  - 没有 `latest`；旧 digest 不清理。
- **约定的路径**（属主 root；venv 中写着绝对路径，下游必须原样复制到同一路径）：

  | 路径 | 内容 |
  |---|---|
  | `/usr/local/bin/uv`、`/usr/local/bin/uvx` | uv |
  | `/usr/local/bin/python3.11` | 指向下一行解释器的链接 |
  | `/opt/uv/python/` | uv 管理的 CPython 3.11 |
  | `/opt/rknn-toolkit2/venv/` | toolkit 1.6.0 与全部依赖 |
  | `/opt/rknn-toolkit2/requirements.freeze.txt` | venv 的 `uv pip freeze`，供对比依赖变化 |

- **venv 与解释器是两个目录**：`/opt/rknn-toolkit2/venv/` 是 uv 建的虚拟环境（2.8 GB，`site-packages` 中 58 个包），本身不带解释器；解释器在 `/opt/uv/python/`（95 MB），两者靠绝对路径连在一起，所以必须一起复制到同一路径（作者在实施后追问，2026-12-05 在本仓镜像中核对）。
  - `venv/pyvenv.cfg` 写 `home = /opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin`，`venv/bin/activate` 写死 `VIRTUAL_ENV='/opt/rknn-toolkit2/venv'`。
  - `venv/bin/python` 链接到 `/opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin/python3.11`，后者是指向 `cpython-3.11.18-linux-x86_64-gnu/` 的小版本链接；`python3`、`python3.11` 再链接到 `python`。
  - 运行时 `sys.prefix` 为 `/opt/rknn-toolkit2/venv`，`sys.base_prefix` 为 `/opt/uv/python/cpython-3.11.18-linux-x86_64-gnu`。
  - 这些都在被复制的目录内部，`COPY --from` 原样保留；只有作为源路径直接写出的链接会被解引用（§2.13.2）。
- **下游自理**：在自己的 apt 层安装运行库 `libgl1`，`ubuntu:24.04` 另加 `libglib2.0-0t64`。
- **变更约定**：改动上述任何一项都是破坏性变更，要在 PR 中写明、通知下游，并同步修改其 CI 第一步的约定校验；下游只引用 `dev` 上 attest、且同一 run 中示例 job 通过的 digest。
- **来历**：本仓在其 PR #2 下以评论提出这四项需求（Q5、Q8），该 PR 全部采纳。

### 2.10 各仓库中的 `librknnmrt`

`/home/ubuntu` 下的仓库与 toolkit 1.6.0 的 whl 中，RV1103 / RV1106 用的 `librknnmrt` 共 6 种构建；作者固件上实际运行的是 ②；本仓 `v1.6.0` 与两个例程仓带的是 ①，当前 `dev`（= `v2.5.0`）带的是 ⑤。

| # | 版本字符串 | libc | `.so` SHA-256 |
|---|---|---|---|
| ① | `1.6.0 (9a7b5d24c@2023-12-13)` | uClibc | `675525b7`（`.a` 为 `6f627b97`） |
| ② | `1.6.0 (2de554906@2024-01-17)` | uClibc | `d6259f5f`（`.a` 为 `e68635f7`） |
| ③ | `1.6.0 (9a7b5d24c@2024-08-20)` | glibc | `3776739c` |
| ④ | `1.6.0 (585b3edcf@2023-12-11)` | uClibc | `0c8f0157` |
| ⑤ | `2.5.0 (74ea630ce8@2026-09-30)` | uClibc | `632d0e50`（`.a` 为 `a26ab05d`） |
| ⑥ | `1.4.1b9 (09eb4be80@2022-10-19)` | 静态库 | `6fae8d2b` |

- **①** Rockchip 1.6.0 SDK 的公开版本：toolkit 仓 `dev` 的 `rknpu2/runtime/Linux/librknn_api/armhf-uclibc/`、本仓 `v1.6.0` 的 `3rdparty/rknpu2/Linux/armhf-uclibc/`、rknn 例程仓与 rkmpi 仓的 `lib/uclibc/`。例程编译时链接它，但不装进部署目录。
- **②** 作者固件中实际运行的版本：luckfox-pico 仓（`dev` `665c7f1` 与上游 `main` 相同）的 `media/iva/iva/librockiva/rockiva-rv1106-Linux/lib/`。`media` 的产物经 `project/build.sh` 的 `__PACKAGE_RESOURCES` 装到 OEM 分区，即板上 `/oem/usr/lib/`（§2.12.1 在板上核对）。
- **③** Luckfox Ubuntu 固件用的板端库：luckfox-pico 仓 `project/cfg/BoardConfig_IPC/overlay/overlay-luckfox-glibc-rockchip/usr/lib/`，与 rknn 例程仓、rkmpi 仓的 `lib/glibc/` 逐字节相同。
  - 依赖 `libc.so.6`、`libm.so.6`（最高 `GLIBC_2.15`），是 32 位 ARM 的库，不能在 x86 的 Ubuntu 或 Docker 镜像中运行；x86 上只用来链接交叉编译的 glibc 产物。
  - 它原本由 Ubuntu 板型配置的 `RK_POST_OVERLAY` 引用。上游 `d2da6f0`（LuckfoxTECH/luckfox-pico#274，2025-05-09）停止支持 Ubuntu：删除 11 个 Ubuntu 板型配置（含 Max、Ultra W），并把所在目录从 `overlay-luckfox-ubuntu-rockchip/` 改名。现在没有任何配置引用它，Buildroot 固件里没有它。
- **④** toolkit 1.6.0 whl 内的 `rknn/3rdparty/platform-tools/runtime/Linux/librknn_api/armhf-uclibc/`，连板推理时由 toolkit 推送到板上；提交号与 1.6.0 模型头部的编译器版本相同（rknn 例程仓 spec §2.7）。
- **⑤** 上游最新：本仓 `dev` 的 `3rdparty/rknpu2/Linux/armhf-uclibc/`、toolkit 仓 `master` 的同一路径。本仓 demo 会把它装进部署目录，在作者板子上不能用（§2.2）。
- **⑥** luckfox-pico 仓 `project/app/rk_smart_door/…/lib/` 中智能门锁应用自带的静态库，与 Luckfox 板子无关。
- ①②④ 的 `.so` 都是 190,368 字节，但内容不同，是 Rockchip 内部不同提交、不同日期的构建。
- 各仓库还带有其他平台的 `librknnrt.so`（aarch64、armhf、Android），不属于 RV1103 / RV1106，表中不列。
- 固定 runtime 时用 ②（Q9）。

### 2.11 板上如何加载 demo 的 `librknnmrt`

决定加载哪个 `librknnmrt.so` 的是动态链接器的搜索顺序：`DT_RPATH` 在 `LD_LIBRARY_PATH` 之前，而 §2.5 交叉编译的 11 个 demo（10 个 RV1106 demo 加 RetinaFace）中 8 个的 `DT_RPATH` 写错了（7 个 RV1106 demo 与 RetinaFace），它们只有设了 `LD_LIBRARY_PATH` 才加载自带的那份。

- **部署目录**形如 `rknn_yolo11_demo/{rknn_yolo11_demo, lib/librknnmrt.so, lib/librga.so, model/}`；可执行文件 `NEEDED librknnmrt.so`，解释器为 `/lib/ld-uClibc.so.0`（uClibc-ng 1.0.31）。
- **搜索顺序**（[uClibc-ng 1.0.31 `ldso/ldso/dl-elf.c`](https://github.com/wbx-github/uclibc-ng/blob/v1.0.31/ldso/ldso/dl-elf.c) 的 `_dl_load_shared_library`）：
  1. 可执行文件的 `DT_RPATH`（只有这一步展开 `$ORIGIN`，即可执行文件所在目录）；
  2. `LD_LIBRARY_PATH`；
  3. `DT_RUNPATH`；
  4. `ld.so.cache`；
  5. 默认目录 `/lib`、`/usr/lib`。

| 因素 | 现状 |
|---|---|
| 固件中的 ② | 板上 `/oem/usr/lib/librknnmrt.so` |
| 登录 shell | `LD_LIBRARY_PATH=/oem/usr/lib:/oem/lib:…` |
| 上游 README | `export LD_LIBRARY_PATH=<demo>/lib`（RV1106 要求绝对路径） |
| demo 的 `DT_RPATH` | 3 个为 `$ORIGIN/lib`，8 个为 `$ORIGIN/../lib` |

- 登录 shell 的值来自固件 `rootfs_script.tar` 中的 `/etc/profile.d/RkEnv.sh`；README 的写法会整个替换它。
- `DT_RPATH` 来自各 demo `cpp/CMakeLists.txt` 中的 `set(CMAKE_INSTALL_RPATH …)`：yolov5（第 26 行）、yolov7（第 23 行）、yolox（第 30 行）写 `$ORIGIN/lib`；mobilenet、yolov6、yolov8、yolov10、yolo11、yolo26、LPRNet、RetinaFace 写 `$ORIGIN/../lib`（如 yolo11 第 29 行）。全仓 `v2.5.0` 共 14 个写 `$ORIGIN/lib`、17 个写 `$ORIGIN/../lib`。
- **结果**：写 `$ORIGIN/lib` 的 3 个总是加载自带的版本；另 8 个设了 `LD_LIBRARY_PATH` 时加载自带的，不设时加载固件的 ②。自带的也换成 ② 后，两种情况加载的是同一个文件（Q9）。
- **`$ORIGIN/../lib` 是复制粘贴遗留**，不是刻意设计：
  - 部署结构在各版本中始终是「可执行文件在顶层 + `lib/`」（`build-linux.sh` 第 173、208 行的安装前缀，`install(TARGETS … DESTINATION .)`，`3rdparty/CMakeLists.txt` 第 51、58 行的 `install(PROGRAMS … DESTINATION lib)`），`$ORIGIN/../lib` 指向不存在的目录。
  - 它从 `v1.6.0`（`eaa94d6`）引入 C++ demo 起就存在，当时 14 个写 `$ORIGIN/../lib`、4 个写 `$ORIGIN/lib`；全仓没有安装到 `bin/` 的示例，上游 issue 中也没有讨论。README 一直要求设 `LD_LIBRARY_PATH`，问题被掩盖。
  - 对照：toolkit 仓 `rknpu2/examples/` 写 `lib`，rknn 例程仓与 rkmpi 仓写 `$ORIGIN/lib`。
- **改用 ② 的编译实测**：
  - ② 与 ① 的导出符号逐个相同（各 21 个，其中 `rknn_*` 19 个），都只依赖 `libc.so.0`。
  - rockiva 目录不带 `rknn_api.h`，用本仓 `v1.6.0` 的，它与 toolkit 仓 `v1.6.0` 的逐字相同。
  - 把 §2.5 实验中的 `librknnmrt.{so,a}` 换成 ② 后，10 个 demo 与 RetinaFace 全部编译链接通过，部署目录中为 `1.6.0 (2de554906@2024-01-17)`。

### 2.12 上板实测（2026-11-30 至 12-05）

10 个 RV1106 demo 中 6 个在 1.6.0 上验证通过，其中 yolov5 要把输出查询与对应的后处理一起改回旧版；LPRNet 与带注意力的 yolov10、yolo11、yolo26 用到了 runtime 1.6.0 没有的 CPU 算子，暂不可用。用 toolkit 2.5.0 转换后这 4 个不再有已知的 CPU 算子缺口，但未在匹配驱动的板子上验证推理，且 2.x 要连同内核驱动一起升级。

| demo | 结果 | 详见 |
|---|---|---|
| mobilenet | ✅ `chime, bell, gong` 0.982 | |
| yolov5 | ✅（输出查询与后处理改回旧版后）4 个 person、1 个 bus | §2.12.2 |
| yolov6 | ✅ 4 个 person、1 个 bus，另有 2 个低分误检 | |
| yolov7、yolov8、yolox | ✅ 4 个 person、1 个 bus | |
| yolov10、yolo11 | ❌ 原样初始化失败；改写后能跑但无检测结果 | §2.12.3 |
| yolo26 | ❌ 原样初始化失败；改写后 `rknn_run` 失败 | §2.12.3 |
| LPRNet | ❌ 初始化失败 | §2.12.4 |

- 检测类 demo 都用 `model/bus.jpg`；mobilenet 的模拟器结果为 0.99，yolov8 的 bus 得分 0.864、yolox 0.930。
- yolov6 的两个误检为 `stop sign` 0.370 与小 `bus` 0.282。
- 原始输出见 PR 的[折叠评论](https://github.com/yuangezhizao/rknn_model_zoo/pull/1#issuecomment-7434938048)（Q10）。

#### 2.12.1 方法与环境

- **板子**：Luckfox Pico Max（`/proc/device-tree/model` 为 `Luckfox Pico Pro Max`）与 Pico Ultra W（`Luckfox Pico Ultra`），luckfox-pico SDK 构建的 Buildroot 固件。第 1、2 轮两块板子都跑了，结果逐行相同；第 3 轮与补测只在 Pico Max 上跑。
- **环境**：内核 5.10.160，`RKNPU driver: v0.9.2 for 20230825`；总内存 184 MB，可用约 145–160 MB；不需要屏幕与摄像头，demo 读 `model/` 中的图片；检测类 demo 把结果画到 `out.png`（yolox 为 `result.png`），mobilenet 打印类别与分数，LPRNet 成功时打印车牌文本。
- **运行前**：执行 `RkLunch-stop.sh` 停掉固件默认运行的 rkipc（摄像头推流），它占用内存与 NPU（RV1106 Quick Start 1.6.0 §6.3）。
- **runtime**：固件中为 `/oem/usr/lib/librknnmrt.so`，md5 `5118caec…`，即 ②；运行时设 `RKNN_LOG_LEVEL=4`，runtime 会打印 `RKNN Runtime Information, librknnmrt version: …`，据此确认实际加载的版本；登录 shell 的 `LD_LIBRARY_PATH` 为 `/oem/usr/lib:/oem/lib:…`。验证包中的 demo 都自带 ②，「不设 / 设 `LD_LIBRARY_PATH`」两种情况都打印 `librknnmrt version: 1.6.0 (2de554906@2024-01-17)`，结果相同。
- **验证包**：在当前 VM 的 `/tmp/mz-board-test/` 构建、不入库，经 Tailscale 的 Taildrop 发到作者的 NAS；每个包带一个 `run_all.sh`。做法与改正后的脚本见 plan 附录 A.6。
  - 第 1 轮：yolov5、yolov8、yolo11、mobilenet。
  - 第 2 轮：修正后的 yolov5、改写前后的 yolov10 / yolo11 / yolo26、原样的 yolov6、yolov7、yolox、LPRNet。
  - 第 3 轮与补测：不经管道直接运行，看完整输出与退出码。前两轮经 `grep` 管道运行，stdout 被缓冲，失败时信息不全；LPRNet 不在第 1 轮的包中，第 2、3 轮因脚本把文件名写成 `rknn_LPRNet_demo`（实为 `rknn_lprnet_demo`）而没有运行。
- **注意**：除 mobilenet（`return -1`）外，其余 9 个 demo 初始化失败后 `goto out` 再 `return 0`，实测也以退出码 0 返回；但 8 个检测类 demo 的 `goto out` 跳过了 `src_image` 的清零（如 `yolov5/cpp/main.cc` 第 59–60 行），清理时读到的是未初始化的值，退出码不可依赖，判断成败要看输出。

#### 2.12.2 yolov5：输出查询方式

yolov5 失败是因为上游后来改了 RV1106 demo 的输出查询方式，只有新版 runtime 支持；改回 `v1.6.0` 的写法后通过。

- 报错：`E RKNN: Unsupport output: output0 for NPU NHWC`，`rknn_set_io_mem` 返回 -5。同一报错见 [airockchip/rknn-toolkit2#433](https://github.com/airockchip/rknn-toolkit2/issues/433)，回复称换新版 `librknnmrt` 可解决。
- 来历：上游 `cc54163`（2025-02-11，「Update FAQ and Bugfix」）把 `rknpu2/yolov5_rv1106_1103.cc` 第 82 行的查询从 `RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR` 改为 `RKNN_QUERY_OUTPUT_ATTR`，`postprocess.cc` 的 RV1106 分支随之改为按 NCHW 读取（`dims[2]`、`dims[3]`、`process_i8`）。
- 其余 9 个 RV1106 demo 仍用 `RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR`。
- #433 中的板上日志为 `rknn_api/rknnrt version: 1.6.0 (2de554906@2024-01-17T14:53:41), drive version: 0.9.2`，即同样是 ② 加 0.9.2 驱动。
- 修正：查询改回 `NATIVE_NHWC`，后处理改回 `dims[1]`、`dims[2]` 与 `process_i8_rv1106`（`v2.5.0` 中仍保留）。

#### 2.12.3 注意力模块：yolov10、yolo11、yolo26

这三个模型的注意力中有一个矩阵乘法被 toolkit 1.6.0 分到 CPU，而 runtime 1.6.0 没有 CPU 上的 MatMul；改写后目标 MatMul 与新增的 Transpose 都落到 NPU，模拟器正确，但板上结果错误。在 1.6.0 上暂无可用方案。

- **原因**：三者的 ONNX 含 ultralytics 的注意力模块（`attn`），分别有 2、2、4 个以激活值为两个输入的 `MatMul`；其余 7 个 RV1106 示例没有。
  - `attn/MatMul`（`(1,2,400,32)×(1,2,32,400)`）在 NPU 上。
  - `attn/MatMul_1`（`(1,2,64,400)×(1,2,400,400)`，即 `v @ attnᵀ`）因 `MatMul: B align_surf overflow!` 分到 CPU，板上报 `unsupport cpu MatMul op` 与 `rknn fallback cpu failed`，`rknn_init` 返回 -1。
  - runtime 1.6.0 在 CPU 上只有 5 个算子（§2.12.5）。
- **改写**：按 `A·B = (Bᵀ·Aᵀ)ᵀ` 改写每个 `attn/MatMul_1`：`Transpose(v)`、`MatMul(attn, vᵀ)`（B 变为 `400×64`）、再 `Transpose` 回原形状。
  - onnxruntime 中与原模型的输出最大差 1.2e-5（yolo11n、yolov10n）；yolo26s 的 300 个候选顺序会变，按得分排序后阈值 0.25 以上的 5 个检测最大差 1.5e-5。
  - toolkit 1.6.0 转换后，`MatMul` 与新增的 `Transpose` 都在 NPU 上，CPU 上只剩 `Reshape` 与 `exSoftmax13`，runtime 都有。
  - 模拟器中推理 bus.jpg：yolo11n、yolov10n 都检出 4 个 person、1 个 bus（0.956、0.933），与原 yolo11n 的模拟器结果（0.952）一致。
- **板上结果**：
  - yolov10、yolo11：`rknn_init`、`rknn_run` 都成功，输出张量属性正常（NHWC、INT8），但三个尺度的 `validCount` 都是 0，即类别得分全部低于阈值。
  - yolo26：`rknn_run` 报 `failed to submit!, invalid task index: 1015`。
- **推断**（未定位）：
  - 改写后转换时仍有 `emitCHW_C1HWC2_regtasks: align_surf overflow!`：yolov10、yolo11 各 1 条，yolo26 2 条；没有注意力模块的其余 7 个模型都没有这条。
  - CPU 上 Softmax 的输出（yolov10、yolo11 为 `(1,2,400,400)`，yolo26 的头数不同）要由 NPU 任务从 CHW 转成 NC1HWC2，疑为这一转换的寄存器任务生成失败；模拟器不执行寄存器任务，所以不受影响。
  - yolo26 用的是 s 版（`download_model.sh` 只给出它的直链），层数更多，又多了改写引入的 `Transpose`，疑为任务数超出 runtime 1.6.0 的上限。
  - 定位需要连板的逐层比对，或在板上导出中间输出。
- **社区的类似报告**：
  - yolov8、yolov10 在 RV1106 上报 `failed to decode config data!`，未写明版本，疑为 toolkit 与 runtime 不匹配（[airockchip/rknn_model_zoo#185](https://github.com/airockchip/rknn_model_zoo/issues/185)）。
  - 所有公开 toolkit 版本转出的 yolov5n 在 RV1106 上输出全零（[rockchip-linux/rknn-toolkit2#383](https://github.com/rockchip-linux/rknn-toolkit2/issues/383)）。
  - RV1106 上大输出张量的转置失败、零拷贝 3 维输出只写一半等（[LdDl/rv1106-yolov8](https://github.com/LdDl/rv1106-yolov8)）。

#### 2.12.4 LPRNet

LPRNet 的全局归一化与一个非方形池化被 toolkit 1.6.0 分到 CPU，runtime 1.6.0 没有这些 CPU 算子；部分改写不足以解决。

- 报错：`E RKNN: unsupport cpu Pow op, op name: Pow:Pow_44`，`rknn_init` 返回 -1。
- 原因：模型有 4 处全局归一化 `x / mean(x²)`（ONNX 中 `Pow(·, 2)` → 全局 `ReduceMean` → `Div`），另有一个 `kernel 4×10、stride 4×2` 的 `AveragePool`；toolkit 1.6.0 把这些都分到 CPU。
- 改写实验：`Pow` 改为 `Mul(x, x)`、全局 `ReduceMean` 改为 `axes=[1,2,3], keepdims=1`。
  - onnxruntime 中输出完全相同，`Pow` 回到 NPU。
  - `ReduceMean`、`Div`、`AveragePool` 仍在 CPU；改写版没有上板，按算子分配推断同样无法初始化。
- 继续的话要把 `AveragePool` 换成等价的 depthwise 卷积、把除法改写成 NPU 支持的形式，并重新评估量化精度。toolkit 2.5.0 只做了前一半：池化换成了卷积，`Div` 仍在 CPU 上，由 2.5.0 的 runtime 支持（§2.12.5）。
- 上游 `v1.6.0` 本就不支持 LPRNet 跑在 RV1106 上。

#### 2.12.5 2.5.0 能否解决

从算子分配看能。2.5.0 的 runtime 在 CPU 上多了 7 个算子，toolkit 2.5.0 把注意力编译成 NPU 上的专用算子、把 LPRNet 的池化换成卷积，4 个模型都只剩 runtime 支持的 CPU 算子。这只是转换结果，没有在匹配驱动的板子上验证推理；§2.12.3 的改写模型也是算子都受支持、上板仍出错。2.x 的 runtime 还要求更新的内核驱动（§2.2），作者的固件不能单独升级。

板上报错都建议「updating to the latest version of the toolkit2 and runtime」。

| runtime | RV1103 / RV1106 能在 CPU 上执行的算子 |
|---|---|
| 1.6.0（②） | Gather、Reshape、ReduceL2、ScatterND、Softmax，共 5 个 |
| 2.5.0 | 以上 5 个，加 Concat、DataConvert、Div、exLayerNorm、Exp、ReduceMax、Pow，共 12 个 |

- 1.6.0 的列表由 `strings` 从 ② 中取得；1.6.0 的《RKNN Compiler Support Operator List》第五章只列完整版 runtime `librknnrt` 的全集，未单列 RV1106。
- 2.5.0 的列表取自 toolkit 仓 `master` 的 `doc/EN/06_RKNN2_Supported_Operators_and_Constraints_Reference_V2.5.0.pdf` 第 363 页（「RV1106/RV1103/RV1106B/RV1103B only support some CPU operators as follows」）；其修订记录 V2.4.0 写「Added Pow/CumSum to the CPU operator support list」。
- 同一文档中 RV1103 / RV1106 的 NPU 算子包含 `exMatMul`、`exSDPAttention`（缩放点积注意力）、`AveragePool`、`Pow`、`Div`。

用 toolkit 2.5.0（toolkit 仓 `master` `2c72317` 中的 cp311 whl，与 PyPI 上 `rknn-toolkit2==2.5.0` 的同名文件 SHA-256 相同，`21922dd3…`；`torch` 2.4.0+cpu、`onnx` 1.18.0；临时 venv，方法见 plan 附录 A.5）以 `rv1106`、`i8` 转换同样的 ONNX，看算子分到哪里（2026-12-05）：

| 模型 | 转换 | 留在 CPU 的算子（不含输入输出节点） |
|---|---|---|
| yolo11n、yolov10n | ✅ 无 `align_surf` | 无 |
| yolo26s | ✅ 无 `align_surf` | `Reshape` |
| lprnet | ✅ 无 `align_surf` | 4 个 `Div` |
| yolov8n（对照） | ✅ | 无 |

- 注意力被合并为 NPU 上的 `exSDPAttention`（节点名如 `/model.10/m/m.0/attn/MatMul_1#1_2sdpa`）。
- LPRNet 的 `Pow` 留在 NPU，`AveragePool_53` 被换成 depthwise 卷积（`AveragePool_53_2dw`），全局 `ReduceMean` 也不再出现在 CPU 上；`Div` 在 2.5.0 的 CPU 列表中。
- 产物头部为 `"version":"2.5.0"`，1.6.0 的 runtime 不能加载（§2.2）。所以在 1.6.0 上只能参照 2.5.0 的做法手工改写 ONNX。

### 2.13 toolkit 仓 CI 镜像的核对（2026-12-05）

toolkit 仓的首个签名镜像满足 §2.9 的全部约定，本仓用 `COPY --from` 复制到两个 FROM 后可直接转换 10 个 RV1106 示例；唯一要处理的是 `python3.11` 链接被解引用的问题。

#### 2.13.1 镜像本身

toolkit 仓 PR #2 于 2026-12-03 合并（`cd8463e`），`push(dev)` 的 run [47104590113](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/47104590113) 五个 job 全部成功。

| 项 | 结果 |
|---|---|
| 引用 | tag `37594ac1d1b373dce07ce995801d4728`，digest `sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871` |
| 公开 | 匿名 `imagetools inspect` 与 `pull` 成功；拉取 31 秒，解压后 3.94 GB |
| 签名 | `gh attestation verify` 通过 |
| 约定路径 | 6 个都在，属主 `root:root`；`ubuntu` 写 venv 报 Permission denied |
| 依赖清单 | 58 行，与 venv 的 `uv pip freeze` 逐行相同；`uv pip check` 通过 |
| 版本 | Python 3.11.18、uv 0.13.10、toolkit `1.6.0+81f21f4d` |

- tag 等于 toolkit 仓 `.cursor/Dockerfile` 的 SHA-256 前 32 位；镜像是单平台 manifest，不是 index。
- 匿名访问：root 的 Docker 没有任何登录信息。
- 签名：按 §3.4 的写法（锁定 `--source-ref` 与 `--signer-workflow`）验证通过，来源 `refs/heads/dev`、`cd8463e`，签名的 workflow 为 `.github/workflows/rknn-toolkit2-ci.yml@refs/heads/dev`。
- `python3.11` 指向 `/opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin/python3.11`。
- 主要依赖：`numpy` 1.26.4、`setuptools` 81.0.0、`torch` 1.13.1+cpu、`tensorflow` 2.14.0、`onnx` 1.14.1、`onnxruntime` 1.16.0。

#### 2.13.2 复制到本仓的两个 FROM 并转换

`COPY --from` 到 `ubuntu:24.04` 与 `luckfox_pico:1.0`（各自 apt 安装运行库）后，venv 可直接使用，10 个 RV1106 示例的转换结果与 venv 等价；`/usr/local/bin/python3.11` 要改为在 `RUN` 中重建。

- **可用性**：venv、`/opt/uv` 与目录内的符号链接原样保留；`uv pip check` 通过，`RKNN()`、`cv2`、`onnxruntime`、`torch` 均可导入；属主 root；每份构建约 1 分钟。
- **符号链接被解引用**：`COPY --from` 把作为源路径给出的 `/usr/local/bin/python3.11` 复制成 21 MB 的普通文件。
  - `--version` 照常输出版本号，因为它不初始化解释器；一旦初始化就因找不到标准库而崩溃。
  - 改为不复制它、在 `RUN` 中 `ln -s` 重建后，两份镜像中 `import ssl, sqlite3` 正常，系统 `python3` 不变（`luckfox_pico:1.0` 为 3.10.12）。
- **转换记录**：在两份镜像中，以只读挂载的 `v2.5.0` 文件树与 §2.4 的 ONNX，原样运行各示例的 `convert.py <onnx> rv1106 i8`（mobilenet 用 `mobilenet.py`）：

  | 示例 | 字节数 | `ubuntu:24.04` | `luckfox_pico:1.0` |
  |---|---|---|---|
  | yolov5 | 7,589,747 | ✅ 12 秒 | ✅ 11 秒 |
  | yolov6 | 5,019,979 | ✅ 9 秒 | ✅ 9 秒 |
  | yolov7 | 6,547,659 | ✅ 11 秒 | ✅ 12 秒 |
  | yolov8 | 4,026,434 | ✅ 9 秒 | ✅ 10 秒 |
  | yolox | 10,240,272 | ✅ 15 秒 | ✅ 16 秒 |
  | yolov10 | 3,383,690 | ✅ 12 秒 | ✅ 11 秒 |
  | yolo11 | 3,795,398 | ✅ 12 秒 | ✅ 13 秒 |
  | yolo26 | 11,380,709 | ✅ 22 秒 | ✅ 23 秒 |
  | LPRNet | 546,791 | ✅ 4 秒 | ✅ 3 秒 |
  | mobilenet | 3,907,736 | ✅ 10 秒 | ✅ 10 秒 |

- **与 venv 的产物等价**：三处（§2.4 的 venv、两份镜像）的产物大小相同，SHA-256 不同，差异只在文件头 3 个 8 字节字（偏移 24、48、56；LPRNet 另有偏移 519464、519472 两个）。
  - 这些字的内容形如 `0x7ffd…`、`0x55…`，是写文件时进程的栈与堆地址，随地址空间随机化变化。
  - 同一个 venv 连续转换两次，也恰好在这些字节上不同。
  - 所以比较 toolkit 1.6.0 的产物不能直接比 SHA-256：大小只作初筛，等长后差异只能落在上述偏移，否则视为不同（plan 附录 A.3 有列出差异位置的命令）。
- **glibc**：`luckfox_pico:1.0` 的 glibc 2.35 满足 toolkit 原生库所需的最高 `GLIBC_2.34`（toolkit 仓环境 spec §2.3），实测可用。
- **其他**：`align_surf overflow!` 的条数与 §2.4 相同（yolov10、yolo11 各 1 条，yolo26 2 条）；mobilenet 模拟器结果 0.99。

## 3. 设计（以 §8 QA 结论为准）

### 3.1 是否建议补充 Cloud Agent 文件

建议，理由同 toolkit 仓环境 spec §3.1。

- 本仓的两类工作都需要默认镜像没有的东西：转换模型要 toolkit 1.6.0（Python 3.11 与两条依赖约束），交叉编译要 uClibc 工具链。
- 与另外五个仓同构后，Secrets、Tailscale 节点名规则、SSH 接入、提交与 GitHub 约定直接复用。
- 本 PR 只新增文件，不碰上游文件。

### 3.2 分支（Q2）

`dev` = `v2.5.0` + 本仓改动，以合并标签的方式同步上游，PR 一律以合并提交并入。

```mermaid
gitGraph
  commit id: "…"
  commit id: "837db8e" tag: "v2.5.0"
  branch dev
  checkout dev
  branch pi/cloudagent-env
  checkout pi/cloudagent-env
  commit id: "本 PR（只新增文件）"
  checkout dev
  merge pi/cloudagent-env
  checkout main
  commit id: "上游新版" tag: "v2.6.0（假设）"
  checkout dev
  merge main id: "经 pi/sync-v2.6.0 的 PR 合并"
```

- `dev` 由标签 `v2.5.0` 创建，不是由 `main`：此刻两者是同一提交，但标签不会移动，`dev` 的起点含义固定。
- `main` 只同步上游、不提交。
- 同步上游：`git fetch upstream --tags`，从 `dev` 建 `pi/sync-v<版本>`，`git merge v<版本>`，解决冲突后开 PR 并入 `dev`。
- PR 用合并提交（Create a merge commit），不用 squash 或 rebase，否则上游的提交不会进入 `dev` 的历史；另外五个仓的 PR 也都以合并提交并入（`Merge pull request #N`）。
- 上游在标签之间的修复（如 `cc54163` 位于 `v2.3.0` 与 `v2.3.2` 之间），需要时再单独合并 `upstream/main`，同样经 PR；根 `AGENTS.md` 写明这一例外。
- 版本快照（如 `v2.5.0-luckfox.1` 标签）需要时再加。

### 3.3 文件清单

| 文件 | 处理 |
|---|---|
| `.cursor/environment.json`、`install.sh` | 逐字复用 |
| `.cursor/start.sh` | 只改 `repo_slug="rknn-model-zoo"` |
| `.cursor/Dockerfile`、`Dockerfile.luckfox_pico` | toolkit 层换成从 CI 镜像复制（§3.4），其余非注释行不变 |
| 根 `AGENTS.md`、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md` | 结构照搬，内容按本仓改写（§3.5） |
| `docs/superpowers/` 的 spec 与 plan | 本 spec 与 plan |

- 来源都是 toolkit 仓 `dev` `cd8463e`。
- `repo_slug`：三个 `luckfox_pico_*` 例程仓都把仓库名的下划线改为连字符（如 `luckfox-pico-rknn-example`）。`start.sh` 在其后拼上 bcId 去掉 `bc-` 后的第一段，作为 Tailscale 节点名（不是系统主机名），标准 bcId 得到 `cursor-agent-for-rknn-model-zoo-xxxxxxxx`，40 字节。
- Dockerfile 的其余部分随 toolkit 仓：Ubuntu 的 ARM 交叉工具链（`gcc-arm-linux-gnueabihf` 等）已在其 PR #2 中注释掉，原因同样适用于本仓：RV1106 只能用 luckfox-pico SDK 的 uClibc 工具链（Q6）。

### 3.4 toolkit 层：从 toolkit 仓 CI 镜像复制（Q5、Q7）

两份 Dockerfile 用逐字相同的一段，从锁定 tag 与 digest 的 CI 镜像复制 toolkit，重建 `python3.11` 链接，再做冒烟。

```mermaid
flowchart LR
  TK["toolkit 仓 dev<br/>.cursor/Dockerfile 的 toolkit 层"] -->|"CI build-image<br/>（dev 上构建并 attest）"| IMG["ghcr.io/yuangezhizao/rknn-toolkit2-ci<br/>:tag@sha256:digest（公开）"]
  IMG -->|"COPY --from<br/>uv、uvx、/opt/uv、/opt/rknn-toolkit2"| A["本仓 .cursor/Dockerfile<br/>（ubuntu:24.04）"]
  IMG -->|"同上"| B["本仓 .cursor/Dockerfile.luckfox_pico<br/>（luckfox_pico:1.0）"]
```

- **复制的内容**：`/usr/local/bin/uv`、`uvx`，`/opt/uv/`，`/opt/rknn-toolkit2/`（含 `requirements.freeze.txt`）。路径、属主与「不进 PATH」都与 toolkit 仓相同，以其「对下游的约定」为准（§2.9）。
- **`python3.11` 不复制**：在 `RUN` 中 `ln -s /opt/uv/python/cpython-3.11-linux-x86_64-gnu/bin/python3.11 /usr/local/bin/python3.11`，因为 `COPY --from` 会把它解引用成普通文件（§2.13.2）。
- **镜像引用**：`ghcr.io/yuangezhizao/rknn-toolkit2-ci:37594ac1d1b373dce07ce995801d4728@sha256:ae88d2aa9401a3fd393f7fdfa99ca72dd670e0e0febe51b588a0871a19419871`（§2.13.1）。
  - tag（`37594ac1…`）是 toolkit 仓 `.cursor/Dockerfile` 内容的哈希，可读、可据此找到构建它的 CI run；但每月重建会以同一 tag 推送新镜像，它会移动。
  - digest（`sha256:ae88d2aa…`）是镜像 manifest 的 SHA-256，内容不变它就不变，是真正的锁定。
  - 两者同时写时，Docker 按 digest 拉取，tag 只供人读，写法与 FROM、uv 相同。
  - 必须锁定 digest：这一层以 root 复制进来，之后镜像会拿到 Tailscale 与 SSH 的 Secrets。
- **更新方法**（Dockerfile 注释与 `.cursor/AGENTS.md` 中写明；与 toolkit 仓 CI 复用镜像前的核对相同，另外四个有 CI 的仓也是这一写法）：
  - digest 取自 toolkit 仓 `dev` 上 CI run 摘要页的「镜像」一行（只有 `IMAGE_REF@DIGEST`），只取同一 run 中示例 job 通过的。
  - tag 取自同一 run 中 `build-image` 日志的「镜像标签（Dockerfile 内容 hash）= …」，或对该提交的 `.cursor/Dockerfile` 算 `sha256sum | cut -c1-32`。
  - 签名：`gh attestation verify oci://…@<digest> --repo yuangezhizao/rknn-toolkit2 --source-ref refs/heads/dev --signer-workflow yuangezhizao/rknn-toolkit2/.github/workflows/rknn-toolkit2-ci.yml@refs/heads/dev --bundle-from-oci --format json`，失败就不升级。只写 `--repo` 是 toolkit 仓 CI 所说的「宽松复验」，不能证明镜像由 `dev` 上的该 workflow 签名；2026-12-05 实测上述写法对当前 digest 通过，把 `--source-ref` 换成别的分支则失败。
  - 三处引用与两份 Dockerfile 一并改；diff 新旧镜像的 `requirements.freeze.txt` 看依赖变化。
- **冒烟 `RUN`**：
  - `uv pip check --python /opt/rknn-toolkit2/venv` 与导入 `rknn.api`：FROM 不兼容（如缺运行库、glibc 太旧）时构建在这一层失败。
  - `python3.11 -c 'import ssl'`：防止 `python3.11` 被复制坏而无人察觉。
- **为什么用 `import ssl`**：它比 `--version` 多检查两件事，代价不到 0.1 秒；以后复制或移动 uv 管理的 Python 时都可以用它做冒烟。
  - `--version` 不初始化解释器，复制坏了也照常输出版本号，§2.13.2 中正是被它骗过。
  - `import ssl` 会初始化解释器并从标准库目录导入 `ssl.py`，找不到标准库就失败；同时确认 python-build-standalone 内建的 OpenSSL 可用。
  - 它不检查 `lib-dynload/` 中的 C 扩展：该发行版的 `_ssl` 是内建模块（在 `sys.builtin_module_names` 中），`lib-dynload/` 只有 `_crypt`、`_dbm`、`_tkinter` 三个扩展（2026-12-05 在镜像中核对）。
- **运行库**：`libgl1`（`ubuntu:24.04` 另加 `libglib2.0-0t64`）在本仓 apt 层安装，与 toolkit 仓相同。
- **apt 层的改动不再触发 toolkit 重装**：复制的内容只取决于锁定的 digest。

### 3.5 三份 `AGENTS.md`

以 toolkit 仓 `cd8463e` 的三份为底。

- **根 `AGENTS.md`**（8,168 字节）：
  - 「项目」：上游 fork 与目标平台（RV1106 Buildroot，RV1103 与 glibc 未验证）；分支规则（`dev` = `v2.5.0` + 本仓改动，合并标签同步上游，标签之间的修复需要时单独合并 `upstream/main`，PR 用合并提交）；只能用 toolkit 与 runtime 1.6.0；醒目写明固定 runtime 的 PR 合入前 `dev` 的 `3rdparty/rknpu2/` 仍是 2.5.0；1.6.0 上实测可用与暂不可用的示例（§2.12）。
  - 「转换与构建」：venv 位置与加包方法；`convert.py … rv1106 i8` 的用法与 ONNX 的下载；uClibc 工具链的稀疏检出与 `build-linux.sh -t rv1106 -a armhf` 的完整命令（Q6）；板上运行要设 `LD_LIBRARY_PATH`、先 `RkLunch-stop.sh`、除 mobilenet 外初始化失败也可能返回 0、要看输出（§2.11、§2.12.1）。
  - 测试与检查、提交约定、`Cursor Cloud specific instructions` 照搬，`gh pr create` 改为 `-R yuangezhizao/rknn_model_zoo --base dev`；去掉 toolkit 仓特有的 CI 说明与 `.github/AGENTS.md` 一行；检查上游文件改动的命令对已合入的上游标签 diff 并排除本仓新增的目录，有改动则在 PR 中写明。
  - 去向表新增「判断示例能否用于 RV1106、板上为何失败」一行，指向本 spec §2.3、§2.11、§2.12。
- **`.cursor/AGENTS.md`**：「toolkit 层」一条写本仓作为 toolkit 仓镜像的下游要做的事：tag 与 digest 的含义、升级与签名核对、按约定原样复制、`python3.11` 链接的处理；Tailscale 节点名、注释组、备选、生效条件、grilling、规则缓存照搬并改为本仓；「CI」一条改为「本仓暂无 CI」。
- **`docs/superpowers/AGENTS.md`**：照搬「写法」「格式」「改写已有文档」三节，范例改为本 spec 的 Q5 与 §3.4；「检查」一条改为每次用 `mktemp -d` 新稀疏检出 toolkit 仓 `dev` 的 `tests/tools/docs/`，运行 `check-headings.py` 与 `compare-tokens.py`，脚本随本仓的 CI PR 入库；去掉 toolkit 仓专用的 `check-samples.sh` 说明。

### 3.6 不做的事

- 不改上游的任何文件；新增的文件只放在 `.cursor/`、`docs/` 与根目录的 `AGENTS.md`。
- 不固定 runtime、不修正或验收 demo、不做 CI；不在本仓安装 toolkit。

## 4. 验证

本 PR 在当前 VM（pi，Docker 按 toolkit 仓的做法临时安装）完成 V1–V5，全部通过（plan §5）；V6、V7 由作者在合并后的 Cloud Agent 中核对。

| 编号 | 验证 | 方式 |
|---|---|---|
| V1 | 静态检查 | 与 toolkit 仓 `cd8463e` 逐字比对；ShellCheck 0 条；文档检查 0 处；根 `AGENTS.md` ≤ 8,192 字节；未改上游文件 |
| V2 | 镜像 | 两份 `docker build --check` 无告警、构建成功；匿名拉取；用户、属主、`python3.11` |
| V3 | toolkit | 两份镜像中以 `ubuntu` 身份转换与模拟器推理 |
| V4 | 交叉编译 | 镜像中按根 `AGENTS.md` 的命令交叉编译一个 RV1106 demo |
| V5 | `install.sh` | 连续运行两次 |
| V6 | Environment Build | 合并后首次为本 fork 启动 Cloud Agent |
| V7 | Agent Run | 用户、Tailscale 节点名、SSH 与 V3、V4 的命令 |

- **V1**：`environment.json`、`install.sh` 逐字相同，`start.sh` 只差 `repo_slug`；两份 Dockerfile 去掉注释后与 toolkit 仓相比只有 toolkit 层不同，两份的该段逐字相同；`git diff --stat dev --diff-filter=MDR` 为空。
- **V2**：构建前 `docker logout ghcr.io`；默认用户 `ubuntu`、`sudo -n` 可用；`/opt/uv`、`/opt/rknn-toolkit2` 属主 root、`ubuntu` 不可写；`python3.11` 是链接且能 `import ssl`；系统 `python3` 不变；记录体积。
- **V3**：`RKNN()` 正常、版本 `1.6.0+81f21f4d`；venv 的 `uv pip freeze` 与 `requirements.freeze.txt` 逐行相同；yolov5、yolo11 用 `convert.py … rv1106 i8` 转换成功、头部为 1.6.0；mobilenet 模拟器推理 bell.jpg 得 `chime, bell, gong` 0.99；仓库只读挂载，工作区无改动。§2.13.2 已在等价的试验镜像中做过全部 10 个示例。
- **V4**：稀疏检出 uClibc 工具链，`build-linux.sh -t rv1106 -a armhf -d yolov5` 成功，产物为 32 位 ARM、`NEEDED libc.so.0`；`git status` 不出现 `build/`、`install/`。
- **V5**：退出码 0，host key 不变，grilling 属主 `ubuntu`。
- **V6**：saved environment 指向本仓 `.cursor/environment.json`，Build 成功，记录耗时。
- **V7**：`whoami` 为 `ubuntu`；`start.sh` 设置的是 Tailscale 节点名，不是系统主机名：`tailscale status --json` 的 `.Self.HostName` 为 `cursor-agent-for-rknn-model-zoo-<bcId 去掉 bc- 后的第一段>`；tailnet SSH 成功、`root` 被拒；V3、V4 的命令在 Agent 中可直接运行。

## 5. 提交与 PR

- 分支 `pi/cloudagent-env`，PR 指向 fork 的 `dev`，开发期为草稿；spec 与 plan 先推送，作者审阅并同意后实施。
- 提交按改动对象拆分：Dockerfile、JSON 与脚本、根与 `.cursor/` 的 `AGENTS.md`、spec 与 plan 的写法规则、spec 与 plan，以 `git log` 为准。
- spec 与 plan 放在最后一个提交，开发期最先推送，最终用 rebase 移到末尾；修订以 fixup 或 amend 并入对应提交。
- 提交作者与提交者均为 `Cursor Agent <cursoragent@cursor.com>`，带签名；rebase 保留 author time，不用 `--reset-author`、`--ignore-date`、`--date`、`--committer-date-is-author-date`。
- 合并前精简 plan，只保留未入库的内容；合并前审查的做法沿用 toolkit 仓 PR #1（其 plan 附录 A.6），结果与收敛标准见 plan §5.6。
- 本仓对 toolkit 仓的需求以[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/2#issuecomment-7269610927)交给其 PR #2（Q8），已全部落地（§2.9）。

## 6. 风险

- **跨仓依赖**：toolkit 仓的 GHCR 包改为私有、删除被锁定的版本，或 GHCR 不可达时，本仓构建在 `COPY --from` 一步失败。toolkit 仓改了路径约定而本仓未跟进时，影响解释器与 `rknn.api` 导入的变化会让升级 digest 后的冒烟 `RUN` 失败；`requirements.freeze.txt` 等不参与冒烟的文件，靠升级时的 diff 核对（plan 附录 A.3）。
- **环境沿用既有设计**：`install.sh` 与另外五个仓逐字相同，`start.sh` 只差主机名（luckfox-pico 仓不带 `repo_slug`）；Dockerfile 在 toolkit 层以外的非注释行与 toolkit 仓相同，其中的 Tailscale 安装与 `safe.directory` 也是另外五个仓共同的做法。因此沿用了它们的取舍。合并前审查提出过下列几点（plan §5.6），作者决定本 PR 不改，要改就跨仓一起改：
  - Tailscale 注册密钥经命令行参数传给 `tailscale up`。
  - 同一 Build 快照派生的各个 Run 共用 SSH 主机密钥（`install.sh` 每个快照只轮换一次）。
  - `tailscale up` 向 tailnet 广播出口节点与 `172.30.0.0/24` 子网路由，`tailscale serve` 再把 5901 / 1054 / 1055 端口暴露给 tailnet。
  - sshd 监听 `0.0.0.0:22`，没有限定在 tailnet 地址上，`start.sh` 也以此为成功条件。
  - Dockerfile 以 `git config --system --add safe.directory '*'` 对所有仓库关闭 Git 的属主检查。
  - Tailscale 的 apt 公钥与源配置都从 `pkgs.tailscale.com` 在线下载，没有独立核对公钥指纹。
- **调试加包不加 `--no-build`**：根 `AGENTS.md` 与 Dockerfile 注释给出的 `sudo -n /usr/local/bin/uv pip install --python /opt/rknn-toolkit2/venv …` 遇到只有 sdist 的包时，构建脚本会以 root 运行。toolkit 仓只在构建镜像的两条 root 安装中加 `--no-build`，调试加包的写法不带；作者决定本仓与它对齐，`ubuntu` 本就有免密 sudo（plan §5.6）。
- **首次启动**：合并前不要在 Cursor 中为本 fork 启动 Cloud Agent；首次启动时 `dev` 上还没有 `.cursor/environment.json`，saved environment 的 location 会是 None（同 toolkit 仓环境 spec §6）。
- **digest 不会自动更新**：toolkit 仓修了依赖问题后，本仓要手动升级两份 Dockerfile 的 digest，期间两仓的环境不同。
- **镜像体积**：toolkit 内容约 2.9 GB，本仓镜像与 toolkit 仓相近（约 4 GB）；Environment Build 时要拉取 toolkit 仓整个镜像。
- **`dev` 上的 runtime 仍是 2.5.0**：固定 runtime 的 PR 合入前，`build-linux.sh -t rv1106` 编出的 demo 自带 ⑤，在作者的板子上不能运行；根 `AGENTS.md` 写明。
- **4 个模型在 1.6.0 上暂不可用**（§2.12）：带注意力的 yolov10、yolo11、yolo26 与 LPRNet。候选方向：参照 toolkit 2.5.0 的做法改写 ONNX（§2.12.5）；把 Softmax 也留在 NPU；缩小输入（如 320×320，注意力矩阵变为 100×100）；按行拆分注意力矩阵。

## 7. 后续

```mermaid
flowchart LR
  P1["本 PR<br/>Cloud Agent 环境"] --> P2["固定 RV1106 runtime 为 ②<br/>+ 修正 demo、6 个 demo 板上验收"]
  P2 --> P3["RetinaFace 零拷贝版本"]
  P2 --> P4["需要改写 ONNX 的 4 个模型（研究）"]
  P2 --> P5["CI"]
  P2 --> EX["rknn 例程仓：引入验证过的模型"]
```

- 后续 PR 怎么拆以后再定（Q3）。下面的代码修正都不在本 PR（本 PR 不改上游文件），作者同意放到后续 PR。
- **固定 runtime 的 PR**：
  - RV1106 的 `librknnmrt` 换成 ②（Q9）；其他平台的 runtime 是否保持 2.5.0 待定。
  - `$ORIGIN/../lib` 改为 `$ORIGIN/lib`（§2.11）：只改 7 个 RV1106 demo 与 RetinaFace 共 8 个，还是全仓 17 个，到时再定；也可以向上游报告。
  - yolov5 的输出查询改回 `NATIVE_NHWC`，后处理随之改回（§2.12.2）。
  - 6 个可用 demo 的板上验收，结果放在该 PR 的 plan（Q10）。
- **RetinaFace 的零拷贝版本**（§2.3）：单独一个 PR，排在固定 runtime 之后；照 rknn 例程仓 `luckfox_pico_retinaface_facenet` 的写法新增 `rknpu2/retinaface_rv1106_1103.cc`，`CMakeLists.txt` 按 `TARGET_SOC` 切换。
- **需要改写 ONNX 才能在 1.6.0 上运行的 4 个模型**（§2.12.3–§2.12.5）：单独研究，有结论前不入库；可行时以 ONNX 改写脚本的形式入库，`convert.py` 转换前调用。
- **CI** 与 **rknn 例程仓引入新模型**。
- **V6、V7**：合并后由作者在 Cursor 中核对，结果记入下一个 PR。

## 8. QA（grilling 记录）

只记录设计决策与约束澄清。每条先写结论，再按决定点列出备选、理由与代价；「答」是作者回答经润色后的版本；追问并入对应条目，涉及的事实写在 §2。

**Q1. 目的与范围**

结论：两个目标都做，先在板上跑通本仓的 demo，再为 rknn 例程仓提供模型；只做 RV1106。

- **用在哪里**：作者两者都要：在板上跑本仓的 demo（读图片，输出结果图或识别结果），也为 rknn 例程仓（摄像头 + 屏幕）提供新模型。
  - 后者依赖前者：rknn 例程仓要引入新模型，需要本仓先在板上验证模型与后处理，再移植到其流程中（在该仓另开 PR）。
- **芯片范围**：
  - 备选：A 只做 RV1106，README 注明 RV1103 未验证；B 两者都做，RV1103 只转换、不验证。
  - 推荐 A：作者的两块板子都是 RV1106（§2.7）；`rv1103` 与 `rv1106` 的 demo 是同一个二进制，以后有板子再补 RV1103 的转换参数即可。
  - 答：按推荐 A。
- **追问：其他仓适配的是 RV1103 还是 RV1106**：见 §2.7。

**Q2. `dev` 的基线与维护方式**

结论：`dev` 由上游标签 `v2.5.0` 创建并设为默认分支，以后以合并标签的方式同步上游，不 rebase（§3.2）。2026-11-30 已执行。

- **基线**：
  - 备选：A 由 `v1.6.0` 创建（与 toolkit 仓相同），再把 `v2.5.0` 的示例逐个移植回来；B 由 `v2.5.0` 创建，固定 RV1106 的 runtime 后逐个验证模型；C 同 A，但移植时整体合入 `v2.5.0`。
  - 推荐 B：`v2.5.0` 中带 RV1106 实现的 10 个示例不改代码就能用 1.6.0 转换、编译（§2.4、§2.5）；上板时 5 个原样通过，yolov5 修正后通过（§2.12）。
  - A、C 最终得到的也几乎是 `v2.5.0`，却要多移植 60 个公共文件（§2.6）。
  - 答：按推荐 B。
- **维护方式**：
  - 备选：A 每个上游标签一个分支（作者 mastodon 仓的做法）；B 固定 `dev`，合并新标签；C 固定 `dev`，rebase 到新标签。对比见 §2.8。
  - 推荐 B：不改写历史；分支名、PR base、Cloud Agent 的默认分支与以后的 CI 都不随版本改，与另外五个仓一致。A 适合旧版本要并行维护的场景，本仓不需要。
  - 答：按推荐 B；作者不接受 C。
- **追问：选 B 后将来能否改用 C**：能，`git rebase --onto` 即可，合并时解决过的冲突要再解决一次（§2.8）；反过来 C 改 B 也只是「从某次起不再 rebase」。
- **追问：从 `main` 还是从标签检出**：从标签。此刻两者都是 `837db8e`，但上游 `main` 会出现标签之间的提交（如 `cc54163` 位于 `v2.3.0` 与 `v2.3.2` 之间），标签不会移动，`dev` 的起点含义更明确。
- **操作**：`git switch -c dev v2.5.0`，推送到 fork，GitHub 默认分支从 `main` 改为 `dev`。

**Q3. PR 的拆分**

结论：本 PR 只补齐 Cloud Agent 环境；后续 PR 怎么拆以后再定。

- **推荐**：PR1 环境；PR2 固定 runtime 与第一个模型；CI 放到 PR3。板上验证要作者参与，先跑通一个模型能尽早暴露风险。
- **答**：本次只确认当前 PR 的范围。后来的上板实测已暴露主要风险（§2.12），候选拆法见 §7。

**Q4. 板子与固件**

结论：只做 Buildroot（uClibc），glibc 不做。

- **板子**：Pico Max 与 Pico Ultra W 都在作者本地，`librknnmrt` 为 1.6.0；固件由 luckfox-pico 仓构建。
- **推荐**：先只做 Buildroot；本仓 `build-linux.sh -t rv1106` 只支持 uClibc，`3rdparty/` 也只有 `armhf-uclibc` 的 `librknnmrt`。
- **答**：按推荐。
- **追问：luckfox-pico 仓是否只有 Buildroot**：是。Max 与 Ultra 只有 Buildroot（另有 Busybox 快启）配置，工具链只有 uClibc；上游已停止支持 Ubuntu（§2.10 的 ③）。
- **追问：rknn 例程仓的 glibc 版 runtime 能否在 Ubuntu 镜像中使用**：不能，它是 32 位 ARM 的板端库（§2.10 的 ③）。
- **追问：SDK 中有哪些 `librknnmrt`、具体路径**：见 §2.10。

**Q5. toolkit 从哪里来**

结论：从 toolkit 仓 CI 镜像 `COPY --from`，锁定 tag 与 digest（B，§3.4）。

- **备选**：
  - A：逐字复制 toolkit 仓两份 Dockerfile 的 toolkit 层（自包含，但几个仓的副本要同步）。
  - B：从 toolkit 仓 CI 镜像 `COPY --from`。
  - C：toolkit 仓另发一个只含 toolkit 的精简镜像。
  - 不预装、只在 `AGENTS.md` 中指向 toolkit 仓：一开始就排除，本仓每个示例都从 `convert.py` 开始。
- **推荐 B**：toolkit 只在一个地方安装，复制进来的 toolkit 文件与该仓镜像逐字节相同，改依赖时本仓只需换成同一 run 的 tag 与 digest；镜像 4 GB 中 toolkit 占 2.9 GB，C 省得不多，还要多维护一份 Dockerfile 与一个 job。
- **代价**：本 PR 要等 toolkit 仓 PR #2 合并并发布首个签名镜像（Q7）；升级 digest 要手动改两份 Dockerfile。
- **B 要求 toolkit 仓做的事**：① GHCR 包公开，Cursor 的 Environment Build 才能匿名拉取；② 路径、属主与运行库写成对外约定；③ 不清理被下游锁定的旧 digest；④ 可选：附一份 `uv pip freeze` 清单。四项都已落地（§2.9）。
- **答：按推荐 B**。作者最初问能否利用 toolkit 仓 PR #2 的产物，该 PR 当时还在开发，可以补上本仓需要的产物。
- **追问：镜像引用中两个哈希的含义**：tag 是 toolkit 仓 Dockerfile 的内容哈希，会随月度重建移动；digest 是镜像内容的哈希，是真正的锁定（§3.4）。
- **追问：复制的目录是否包含虚拟环境**：包含。`/opt/rknn-toolkit2/venv/` 就是完整的 venv，它依赖的解释器在 `/opt/uv/python/`，两者靠绝对路径相连，所以一起原样复制（§2.9）。

**Q6. uClibc 工具链放在哪里**

结论：不进镜像，`AGENTS.md` 写稀疏检出 luckfox-pico SDK 的命令（A）。

- **备选**：A 与 rknn 例程仓相同，不进镜像；B 在 Dockerfile 中稀疏检出并固定提交。
- **推荐 A**：与另外五个仓一致，Dockerfile 不必改；CI 时再按 rkmpi 仓的做法缓存。
- **代价**：每个新环境要先稀疏检出一次工具链才能交叉编译（V4 中连同编译 yolov5 共 11 秒），转换模型不受影响。
- **答：按推荐 A**。

**Q7. 本 PR 与 toolkit 仓 PR #2 的先后**

结论：先推送 spec、plan，等 toolkit 仓 PR #2 合并、首个签名镜像发布后再实施（A）。该镜像已于 2026-12-03 发布。

- **备选**：
  - A：先推送 spec 与 plan，等镜像发布后实施。
  - B：先逐字复制 toolkit 层落地，镜像发布后另开 PR 改为 `COPY --from`。
  - C：开发期引用 PR #2 的临时 tag，合并前换成 `dev` 的 digest。
- **推荐 A**：B 让同一段内容先进后出，多一次 Environment Build；C 依赖未签名、合并后会被删除的临时 tag。
- **答：按推荐 A**。

**Q8. 怎么把本仓的需求交给 toolkit 仓 PR #2**

结论：用 `gh`（作者账户）在该 PR 下发评论（A）。已发出，需求全部落地（§2.9）。

- **备选**：A 在 PR #2 下发评论；B 作者自己转告该 PR 的 Agent；C 直接修改 PR #2 分支上的 spec。
- **推荐 A**：评论留在 PR 上可追溯，该 PR 的 Agent 下次读取时就能看到；C 会与那边正在进行的 grilling 冲突。
- **答：按推荐 A**。

**Q9. 固定 runtime 时用哪个 1.6.0**

结论：用固件中的 ②（`2de554906@2024-01-17`）；固定 runtime 的后续 PR 同时修正 7 个 RV1106 demo 与 RetinaFace 的 `DT_RPATH`。

- **备选**：§2.10 中的 ①（本仓 `v1.6.0`、toolkit 仓）、②（固件）、④（toolkit whl 内）。
- **理由**：② 是板上实际运行的版本；自带的也换成 ② 后，「设 / 不设 `LD_LIBRARY_PATH`」加载的是同一个文件，消除了其中 7 个 RV1106 demo 的 `DT_RPATH` 写错带来的差异（§2.11）。
- **代价**：rockiva 目录不带头文件，要用本仓 `v1.6.0` 的 `rknn_api.h`（与 toolkit 仓 `v1.6.0` 的逐字相同，§2.11）。
- **答：②**。
- **验证**：导出符号与 ① 逐个相同，10 个 demo 改链 ② 后编译通过（§2.11）；上板时 6 个可用（§2.12）。
- **追问：板上如何加载 demo 自带的版本，`DT_RPATH` 写在哪几行，`$ORIGIN/../lib` 是否有特殊考量**：见 §2.11。
- **追问：2.5.0 的 runtime 为什么不能用**：与内核驱动不匹配（§2.2）。
- **追问：2.5.0 是否支持失败的 4 个模型，CPU 算子是否增加**：CPU 算子从 5 个增加到 12 个，toolkit 2.5.0 转换后 4 个模型不再有已知的 CPU 算子缺口；未在板上验证推理，且要连同驱动一起升级（§2.12.5）。

**Q10. 上板实测结果放在 spec 还是 plan**

结论：按用途分。决定设计的实测放 spec，验收本 PR 交付物的实测放 plan「验证证据」，原始日志贴 PR 评论（折叠）、文档只写摘要与链接。本 PR 的上板实测是为后续 PR 做的调研，放在 §2.12。

- **历史做法**（2026-12-05 查 4 个仓库 `dev` 上的全部 spec 与 plan：lvgl 仓 `11497f3`、rkmpi 仓 `cf2a0db`、rknn 例程仓 `2bd2737`、toolkit 仓 `cd8463e`）：只有 lvgl 仓有上板记录，且前后不一致。
  - 早期的功能 PR（wifi-detect、brightness-slider、fix-existing-defects 等）把真机步骤写成 plan 的 Task、结果写进 plan「验证证据」，spec 只写「验证证据见 plan」。
  - 从 PR #10（board-test-followups）起，板上对比与复测写进 spec，plan 的 Task 只勾选并指向 spec。
  - rkmpi、rknn 例程、toolkit 三个仓只分析了板上能否运行，没有实测。
- **推荐（不考虑历史）**：
  - 决定设计的实测（可行性、原因、选哪个方案）放 spec：它是 spec 的论据，合并后仍要保留。
  - 验收交付物的实测放 plan，spec 的状态行只写结论并指向 plan。
  - 原始日志不进文档。
- **答：按推荐**。三轮原始输出已作为折叠评论贴到 PR；以后固定 runtime 的 PR 中，「固定后 demo 能在板上运行」放那个 PR 的 plan。
