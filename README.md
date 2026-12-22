# 老旧视频高清修复工具评测

这是一个**老旧视频高清修复工具评测项目**：比较视频超分、时域降噪、单帧修复和传统滤镜对旧片画质、字幕、伪影及处理成本的影响。

《商道》第一集只作为本轮样片。参与测试的源片片段为 **608×456、4:3、23 fps**，取 38:42 起15秒；它不能代表所有旧片。项目报告专门讨论片源年代、介质、扫描和损坏类型变化后，工具效果为何可能不同。

本项目用于学习和非商业评测。同步对照中的路线使用同一片段、统一显示尺寸，并保留同一条原片音轨。

联系：GitHub [@kaier0922](https://github.com/kaier0922)。

## 推荐先看的对照成片

- `商道01_38分42秒起15秒_八格对比_含SeedVR2版本标注.mp4`：八路对照。标签标明原片608×456/23fps、FlashVSR v1.1、Real-ESRGAN 0.3.0 x2plus FP16、FFmpeg 6.1.1滤镜参数、VapourSynth R82 Median、RVRT 006 DAVIS-16frames sigma 50、OpenCV 4.10.0 temporal NLM proxy参数、SeedVR2 3B Int8。
- `商道01_38分42秒起15秒_四格对比_A_基础与FlashVSR.mp4`：原片、FlashVSR、Real-ESRGAN、传统滤镜。
- `商道01_38分42秒起15秒_四格对比_B_时序降噪.mp4`：原片、VapourSynth、RVRT、OpenCV temporal NLM proxy。
- `商道01_38分42秒起15秒_四格对比_C_SeedVR2.mp4`：原片、FlashVSR、SeedVR2 4K 缩小版、RVRT。
- `商道01_38分42秒起15秒_八格对比_原版含路线状态.mp4`：早期八格；最后一格显示 VRT / KNLMeansCL 状态说明，保留作历史记录。新评测请使用含版本标签的新版。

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
