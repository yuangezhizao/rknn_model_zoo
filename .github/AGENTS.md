# GitHub Actions

改 `.github/workflows/` 下的 workflow 或排查 CI 失败前读本文件。设计与取舍见 spec [`2026-12-15-rknn-model-zoo-github-actions-ci-design.md`](../docs/superpowers/specs/2026-12-15-rknn-model-zoo-github-actions-ci-design.md)；示例在板上的情况见环境 spec [`2026-11-30-rknn-model-zoo-cloudagent-env-design.md`](../docs/superpowers/specs/2026-11-30-rknn-model-zoo-cloudagent-env-design.md)。CI 成功只证明 10 个 RV1106 示例能按 `rv1106 i8` 转换、demo 能交叉编译；模拟器结果不代表 NPU 上的精度与速度，板上行为要用物理板子验证。

## 示例清单（workflow 级 `env`）

- **`MODELS`**：每行「示例 ONNX 文件名 SHA-256 模型字节数 `align_surf` 条数」，两个示例 job 共用。
- **完整性**：`examples/` 下每个有 `cpp/rknpu2/*_rv1106_1103.cc` 的示例要恰好在 `MODELS` 中一次，两个 job 运行前都核对；合并上游新标签后多出来的 RV1106 示例在这里报错。
  - 判据是源文件，不是 `CMakeLists.txt`：yolov8_obb、yolov8_pose 的 `CMakeLists.txt` 引用了不存在的 RV1106 源文件，不能为 RV1106 编译（上游遗留）。
  - 新示例要补 ONNX 文件名、SHA-256、字节数与 `align_surf` 条数，在 Cloud Agent 中按根 `AGENTS.md` 转换一次取得；转换 job 的稀疏检出、交叉编译 job 的稀疏检出与 `BOARD_STATUS` 同步加上。
- **`BOARD_STATUS`**：每行「示例 板上状态」，只写进两个 job 的摘要，取自环境 spec §2.12；固定 runtime、修好 demo 后同步修改。

## 转换（`convert-rv1106-models`）

- **下载**：ONNX 的地址取自上游 `examples/<示例>/model/download_model.sh` 中以该文件名结尾的那一行（找不到或多于一条即失败），每次从 Rockchip 网盘 `ftrg.zbox.filez.com` 下载并核对 SHA-256。
  - 网盘暂时不可用时重跑；频繁失败时按 workflow 注释加 `actions/cache`。
  - SHA-256 不符说明上游换了模型或地址：确认后更新 `MODELS`，字节数与 `align_surf` 条数一般也要跟着更新。
- **转换**：原样运行上游脚本，即根 `AGENTS.md` 的用法；模型写进检出中的 `model/`，名称同各脚本的默认值（mobilenet 为 `mobilenet_v2.rknn`，其余为示例名小写）。
  - `mobilenet.py` 不看 `--model`：写死的 `../model/mobilenetv2-12.onnx` 不存在时会从网盘另下一份未核对的，所以先把已核对的文件复制到那里。
- **核对**：退出码、头部 `"version":"1.6.0+81f21f4d"`、`align_surf overflow!` 条数与 `MODELS` 相同，字节数与 `MODELS` 相差不超过 job 级 `env` 的 `SIZE_TOL`；mobilenet 的模拟器 top-1 与 job 级 `env` 的 `EXPECTED_MOBILENET` 类别相同、得分相差不超过 `SCORE_TOL`。
  - 字节数与得分随 runner 的 CPU 型号变化（AMD EPYC 7763 上 4 个模型差 4 字节，Intel Xeon 6975P-C 上 mobilenet 得 0.98），所以按容差比较；日志与 `SUMMARY.md` 开头记有 CPU 型号，结果变化时先对照它。
  - toolkit 锁定在 `.cursor/Dockerfile` 的 digest 上，这些值正常不变；变了说明升级了 toolkit digest、改了 Dockerfile 或上游改了示例，确认合理后更新。
  - 不能比较 SHA-256：toolkit 1.6.0 的模型文件头有几个字是写文件时的进程地址（环境 spec §2.13.2）。
  - `align_surf overflow!` 只出现在 yolov10、yolo11、yolo26，是它们板上失败的前兆（环境 spec §2.12.3）。
- **产物**：artifact `rknn_model_zoo_models_rv1106_i8`，按示例分目录的 `.rknn` 与转换日志，以及 `SUMMARY.md`（也写入 run 摘要页）。

## 交叉编译（`build-rv1106-demos`）

- **顺序**：`needs` 转换 job，用 `actions/download-artifact` 取模型放进各示例的 `model/`；`CMakeLists.txt` 把 `model/*.rknn` 装进部署目录，所以部署目录是带模型的完整包。转换失败时这个 job 不运行。
- **工具链**：`GCC_COMPILER` 指向 CI 内 `yuangezhizao/luckfox-pico@dev` 的稀疏检出（`tools/linux/toolchain/`，跟随 `dev`，日志打印 SHA）。`build-linux.sh` 在该变量为空或编译器不存在时打印提示后以 0 退出，所以先断言编译器存在。
- **构建**：原样运行 `build-linux.sh -t rv1106 -a armhf -d <示例>`；每个 demo 有 8–10 条上游代码的编译告警，不算失败。
- **兼容性检查**：可执行文件为 ELF32、ARM，interpreter `/lib/ld-uClibc.so.0`，`NEEDED` 有 `libc.so.0` 且没有 `libc.so.6`；`lib/*.so` 查除 interpreter 外的同样各项；`model/` 中的模型与转换 job 的产物逐字节相同。
  - 不查版本上限：工具链与板上的 libc 出自同一 SDK。
  - 不查 RPATH：yolov5、yolov7、yolox 写 `$ORIGIN/lib`，其余写不存在的 `$ORIGIN/../lib`（上游的写法问题，环境 spec §2.11），板上用 `LD_LIBRARY_PATH` 运行。
- **runtime 版本**：从 `lib/librknnmrt.so` 取版本串写入摘要，不是 1.6.0 时 `::warning::`、job 不失败；文件缺失或取不到版本串是错误。`dev` 的 `3rdparty/rknpu2/` 固定为 1.6.0 之前都是 2.5.0，这时的部署目录**不能拷到板上运行**；固定 runtime 的 PR 把告警改为不符即失败。
- **产物**：artifact `rknn_model_zoo_demos_rv1106_uclibc_on-ubuntu-24.04` 是 10 个部署目录，`SHA256SUMS` 覆盖全部文件。
- **run 摘要**：工具链的 SHA 与 gcc 版本，每个示例的产物数、兼容性结果、`librknnmrt` 版本与板上状态，artifact 的文件数；编译失败时也会写。

## CI 镜像

- **构建与复用**：CI 镜像 `ghcr.io/<owner>/rknn-model-zoo-ci` 只在 `dev` 上构建并 attest；`pull_request` 只复用 dest-lock（signer/source=`dev`）通过的 digest，失败即退出，不覆盖 GHCR。在非 `dev` 分支手动触发时同样只能复用：勾选 `force_rebuild`，或 tag 不存在需要首建时，`build-image` 在推送前报错退出。
- **tag**：取 `.cursor/Dockerfile` 内容哈希（含注释），所以修改该文件的 PR 在合并前 `build-image` 必然失败，三个容器 job 被跳过，合并后 `dev` 推送重建镜像才恢复。合并前要在 PR 上验证时，用只在开发期存在的临时提交把镜像推到 `pr-<PR 号>-<哈希>` 这类临时 tag，合并前用 rebase 删去（spec §2.4）。
- **toolkit 不随重建变化**：镜像中的 toolkit 由 Dockerfile 从 `rknn-toolkit2-ci` 按 digest 复制，重建只更新 apt 层；月度重建同时验证那个 digest 仍能拉取。升级 toolkit digest 按 [`.cursor/AGENTS.md`](../.cursor/AGENTS.md)「toolkit 层」，转换 job 的结果即验收的一部分。
- **dest-lock 失败**：不一定是投毒。正式 tag 存在但没有 `dev` 签名（如 run 在推送之后、签名之前中断）时同样报「强验证未通过」，宽松复验会打印实际的 signer/source 或「未取到 attestation」。确认 tag 不是外部推送的之后，在 `dev` 上手动触发并勾选 `force_rebuild`，重建并重新签名即可恢复。
- **排队**：`dev` 推送、手动触发与 `schedule` 的 run 排队而不互相取消，只有 `pull_request` 取消旧 run，以免在推送与签名之间被打断。
- **容器用户**：镜像末尾 `USER ubuntu`，三个容器 job 以 `options: --user 0` 运行（Actions 要求 job 容器为超级用户）。
- **体积**：镜像约 4 GB，三个容器 job 各拉取一次；GHCR 包随本仓为公开（spec Q8），容器 job 用 `GITHUB_TOKEN` 拉取。没有下游引用它，不承诺路径与旧版本。
- **run 摘要**：`build-image` 把触发事件、分支、镜像来源（复用、首建、强制重建）与完整镜像引用写入 run 摘要页。
- **月度重建**：`schedule` 每月 1 日北京时间 08:00 无缓存重建镜像并 attest，随后用新镜像运行全部容器 job；在 `dev` 上手动触发并勾选 `force_rebuild` 同样无缓存重建。公开仓库 60 天无活动时 scheduled workflow 会停用，停用时在 Actions 页或用 `gh workflow enable` 启用。

## 检出范围

- 各 job 只稀疏检出用到的路径：`build-image` 为 `.cursor`；`convert-rv1106-models` 为 10 个示例目录与 `datasets`；`build-rv1106-demos` 为 10 个示例目录、`3rdparty/` 的 `rknpu2`、`librga`、`jpeg_turbo`、`stb_image`、`timer`、`allocator`、`libsndfile`、`opencv/opencv-linux-armhf` 与 `utils`；`shellcheck` 为 `.cursor`、`.github`、`tests`；`doc-check` 为 `docs`、`tests`。
- 交叉编译的路径中有两个不显然：`libsndfile` 是 `utils/audio_utils.c` 要的头文件（每个 demo 都编 `utils/`），`opencv-linux-armhf` 是 LPRNet 的 `find_package(OpenCV REQUIRED)` 要的。
- 文件树有 707 MB（其中 OpenCV 522 MB），不要改回完整检出。示例引用了新的上游路径时同步修改，漏掉时 CMake 会明确报错。

## 其他 job

- **`🐚 ShellCheck`**：在 runner 上直接运行（不用容器、不依赖 `build-image`），对 `.cursor/`、`.github/`、`tests/` 下的 `*.sh` 执行 `shellcheck -x -P SCRIPTDIR`，要求 0 条（含 style 级）；上游的 38 个脚本不在本仓维护范围。两份 Dockerfile 都不装 `shellcheck`，本地检查前 `sudo apt-get install -y shellcheck`。
- **`📝 文档检查`**（`doc-check`）：用同一镜像，每次完整运行，不按改动文件跳过：先 `tests/tools/docs/check-headings.py` 检查全部 spec 与 plan，再 `check-samples.sh` 运行检查器自身的样例（用法见 [`docs/superpowers/AGENTS.md`](../docs/superpowers/AGENTS.md)）。修改 `.cursor/Dockerfile` 的 PR 上它与其他容器 job 一同被跳过；只改 `.md` 的 `dev` 推送因 `paths-ignore` 不触发 workflow，文档在 PR 上已检查。`compare-tokens.py` 要人逐条确认结果，不在 CI 中运行。
- **`📏 检查根 AGENTS.md 的体积`**：单独的 workflow `agents-md-size.yml`，`dev` 的推送与指向 `dev` 的 PR 中改了根 [`AGENTS.md`](../AGENTS.md) 时触发，在 runner 上直接运行，所以只改 `.md` 的 `dev` 推送与改 Dockerfile 的 PR 上也照常检查；超过 9,216 字节时失败（另外 4 个仓为 8 KiB，spec Q7）。超限时先按 lvgl 仓的[放置原则](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/blob/11497f3d57d1e74eeade30a07e79a19c0f7f2369/docs/superpowers/specs/2026-11-01-lvgl-example-agents-md-slim-design.md) §3.1 把内容移到子目录说明或代码注释，再考虑调整预算。
