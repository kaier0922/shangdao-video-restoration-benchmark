# 老旧视频高清修复工具评测

这是一个**老旧视频高清修复工具评测项目**：比较视频超分、时域降噪、单帧修复和传统滤镜对旧片画质、字幕、伪影及处理成本的影响。

《商道》第一集只作为本轮样片。参与测试的源片片段为 **608×456、4:3、23 fps**，取 38:42 起15秒；它不能代表所有旧片。项目报告专门讨论片源年代、介质、扫描和损坏类型变化后，工具效果为何可能不同。

本项目用于学习和非商业评测。同步对照中的路线使用同一片段、统一显示尺寸，并保留同一条原片音轨。

## 测试硬件

- **GPU：** NVIDIA GeForce RTX 3060，12 GB 显存；NVIDIA 驱动 595.112.07。
- **CPU：** Intel Xeon E5-2680 v4 @ 2.40 GHz，14 核 / 28 线程。
- **内存：** 32 GB（系统可见约 31 GiB）。
- **系统盘/测试文件盘：** Solidigm SSDPFKNU010TZH，1 TB NVMe SSD；测试目录位于该盘上的 `/home` 文件系统。

以上为 AISERVER 实测主机配置。不同机器、驱动和软件版本的速度可能不同；本报告中的耗时只代表这台测试主机。

### 操作系统与显卡驱动

- **操作系统：** Ubuntu 24.04 LTS（Noble）；当前运行内核 `6.8.0-151-generic`。
- **NVIDIA 驱动：** 595.112.07，Ubuntu APT 的 `595-server` 软件包；使用预编译的 `linux-modules-nvidia-595-server` 内核模块，当前内核对应包已安装，未检测到 NVIDIA DKMS 构建记录。
- **驱动管理方式：** 由 Ubuntu 软件包管理器安装和维护，不是通过 NVIDIA `.run` 安装程序。`nvidia-smi` 已识别 RTX 3060 和 12 GB 显存。

联系：GitHub [@kaier0922](https://github.com/kaier0922)。

## 当前结论摘要

- **综合画面首选：FlashVSR v1.1。** 这段样片的整体色彩、对比度和画面清晰感最好；短板是字幕可能发糊、涂抹或不稳定。
- **字幕笔画候选：Real-ESRGAN 0.3.0 x2plus。** 字幕相对清楚、整体可接受；画面色彩和对比度弱于 FlashVSR，逐帧增强也有细节变化风险。
- **SeedVR2 3B Int8：** 原成片为3840×2880，但大尺寸不等于真实4K细节；此前24秒4K推理约5.5小时，且用户认为该版画面不如普通版本，适合作路线参考，不适合当前效率要求。
- **其余路线：** RVRT 与 OpenCV NLM 主要做降噪，噪声不明显时可能抹细节；VapourSynth Median偏柔；BasicVSR++/NanoVSR短样改善有限；CodeFormer会明显重绘脸部；RIFE v4.26只插帧、不增加真实空间细节；RealBasicVSR有油画/块状纹理，已否决。

### 分辨率速览

| 文件/路线 | 输出分辨率 |
|---|---:|
| 本次源片 | 608×456，23fps |
| 15秒主对照中的各路线 | 统一为1024×768 |
| 2×单路短样（BasicVSR++、NanoVSR、CodeFormer、Real-ESRGAN等） | 1216×912 |
| NanoVSR 4×短样 | 2432×1824 |
| SeedVR2 3B Int8原成片 | 3840×2880 |
| 八格评测视频画布 | 4096×1632；每格1024×768 |

完整排序、适用条件和测试边界见[详细评测报告](高清修复工具排名与片源差异分析.md)。

## 推荐先看的对照成片

- `商道01_38分42秒起15秒_八格对比_含SeedVR2版本标注.mp4`：八路对照。标签标明原片608×456/23fps、FlashVSR v1.1、Real-ESRGAN 0.3.0 x2plus FP16、FFmpeg 6.1.1滤镜参数、VapourSynth R82 Median、RVRT 006 DAVIS-16frames sigma 50、OpenCV 4.10.0 temporal NLM proxy参数、SeedVR2 3B Int8。
- `商道01_38分42秒起15秒_四格对比_A_基础与FlashVSR.mp4`：原片、FlashVSR、Real-ESRGAN、传统滤镜。
- `商道01_38分42秒起15秒_四格对比_B_时序降噪.mp4`：原片、VapourSynth、RVRT、OpenCV temporal NLM proxy。
- `商道01_38分42秒起15秒_四格对比_C_SeedVR2.mp4`：原片、FlashVSR、SeedVR2 4K 缩小版、RVRT。

## 单路素材

| 文件 | 路线 |
|---|---|
| `商道01_38分42秒起15秒_原片.mp4` | 统一15秒输入片段 |
| `商道01_38分42秒起15秒_FlashVSR_v1.1_单次直出.mp4` | FlashVSR v1.1 直出 |
| `商道01_38分42秒起15秒_Real-ESRGAN_x2plus_CUDA.mp4` | Real-ESRGAN x2plus CUDA |
| `商道01_38分42秒起15秒_FFmpeg传统滤镜.mp4` | FFmpeg 传统滤镜基线 |
| `商道01_38分42秒起15秒_VapourSynth_Median.mp4` | VapourSynth Median |
| `商道01_38分42秒起15秒_RVRT_降噪_sigma50.mp4` | RVRT 官方视频降噪模型，sigma=50 |
| `商道01_38分42秒起15秒_OpenCV_时域NLM代理.mp4` | OpenCV temporal NLM 代理实现，不是 KNLMeansCL |
| `商道01_38分42秒-39分06秒_SeedVR2_3B_Int8_4K原成片.mp4` | 已有 SeedVR2 3B Int8 4K成片，24秒；不是本轮重新推理 |
| `商道01_原片_38分42秒-39分06秒.mp4` | 对应24秒源片 |

## 补充五秒候选测试

`补充_5秒候选测试/` 集中存放 BasicVSR++、NanoVSR、CodeFormer、RIFE 和 FlashVSR / Real-ESRGAN 的早期短样；各片段顶部标注模型版本或权重。RIFE 是插帧路线，CodeFormer 是人脸局部修复，不能与全画面超分直接按清晰度排位。

## 评测依据与限制

详见 `高清修复工具排名与片源差异分析.md`。本次排名只针对这一份数字片源和该15秒片段。SeedVR2 对照沿用既有4K输出，并包含轻微后期对比度/饱和度调整；OpenCV NLM 是替代实现；VRT已按要求停止，KNLMeansCL插件在当前 VapourSynth 环境不兼容。这两项不作为完整画质路线成片排名。

源片副本原位置均保留；本目录文件是为评测集中复制的副本。
