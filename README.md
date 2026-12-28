# VideoTool2 v2.0.1｜本地听写与自动加速

适用于 Windows 10 / 11 64 位。下载本页附件 **VideoTool2.exe** 即可运行。首次启动需要 Microsoft Edge WebView2 运行时。仅做视频剪辑、拼接、压缩或截图，无需下载语音模型或 CUDA。

## 从 2.0.0 升级

1. 先保存项目并退出旧版。2.0.0 用户需手动下载本次更新。
2. 将 VideoTool2.exe 放到原程序目录并启动。新版沿用个人设置，仅尝试清理同目录中能确认版本的旧程序。
3. 如果用过 Whisper，请在「更多工具 → 语音转字幕 → 选择模型」重新下载一款模型。旧模型文件保留，不再用于听写。

## 本次更新

- **听写**　四款模型按需安装，支持自选目录和断点续传。中文优先推荐 FireRedASR2-AED，多语种可选 Qwen3-ASR。识别在本机完成，生成可校对的 SRT 字幕。
- **自动加速**　听写与视频编码独立设置，硬件不可用时自动切换到 CPU。可在「输出设置 → 高级设置」调整。已有编码偏好保留。
- **素材导入**　改善从文件管理器拖入视频、音频及多文件时的兼容性，移除调试入口。
- **外观**　启动时预加载自定义壁纸，修复「更多工具」后排卡片没有依次出现的问题。
- **版本更新**　后续新版可在应用内下载并校验。安装目录受保护时，仅在替换程序时申请管理员权限。

## 语音转字幕 · 可选下载

只需视频处理可直接跳过。打开「更多工具 → 语音转字幕 → 选择模型」，选中一个模型，点击「下载并安装」。文件从下列外部来源获取，本发布页不托管模型或加速库。

模型官网介绍原始模型。VideoTool2 使用社区转换的 ONNX 文件，原始权重无法直接导入。手动安装时请按下方文件名保存，保留子文件夹，然后点击「使用已有组件」选择模型所在目录。

### [FireRedASR2-AED](https://modelscope.cn/models/FireRedTeam/FireRedASR2-AED)

中文高精度首选，自动识别中英文，暂不支持热词。默认从魔搭下载，失败时自动尝试 Hugging Face。

<details><summary>兼容文件直链（社区转换版）</summary>

- [decoder.int8.onnx · 魔搭](https://modelscope.cn/models/csukuangfj/FireRedASR2-AED-onnx/resolve/master/aed/decoder.int8.onnx) · [Hugging Face 备用](https://huggingface.co/csukuangfj2/sherpa-onnx-fire-red-asr2-zh_en-int8-2026-02-26/resolve/374cff185e952c40fcf2f6da972a3b6cf340608d/decoder.int8.onnx)
- [encoder.int8.onnx · 魔搭](https://modelscope.cn/models/csukuangfj/FireRedASR2-AED-onnx/resolve/master/aed/encoder.int8.onnx) · [Hugging Face 备用](https://huggingface.co/csukuangfj2/sherpa-onnx-fire-red-asr2-zh_en-int8-2026-02-26/resolve/374cff185e952c40fcf2f6da972a3b6cf340608d/encoder.int8.onnx)
- [tokens.txt · 魔搭](https://modelscope.cn/models/csukuangfj/FireRedASR2-AED-onnx/resolve/master/aed/tokens.txt) · [Hugging Face 备用](https://huggingface.co/csukuangfj2/sherpa-onnx-fire-red-asr2-zh_en-int8-2026-02-26/resolve/374cff185e952c40fcf2f6da972a3b6cf340608d/tokens.txt)

</details>

### [Fun-ASR-Nano-2512](https://modelscope.cn/models/FunAudioLLM/Fun-ASR-Nano-2512)

中文、英语、日语，支持热词。

<details><summary>兼容文件直链（社区转换版）</summary>

- [embedding.int8.onnx](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/embedding.int8.onnx)
- [encoder_adaptor.int8.onnx](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/encoder_adaptor.int8.onnx)
- [llm.int8.onnx](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/llm_int8_compat/llm.int8.onnx)
- [Qwen3-0.6B/merges.txt](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/Qwen3-0.6B/merges.txt)
- [Qwen3-0.6B/tokenizer.json](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/Qwen3-0.6B/tokenizer.json)
- [Qwen3-0.6B/vocab.json](https://modelscope.cn/models/zengshuishui/FunASR-nano-onnx/resolve/master/Qwen3-0.6B/vocab.json)

</details>

### [Qwen3-ASR-0.6B](https://modelscope.cn/models/Qwen/Qwen3-ASR-0.6B)

轻量多语种，支持 30 种语言。

<details><summary>兼容文件直链（社区转换版）</summary>

- [conv_frontend.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_0.6B/conv_frontend.onnx)
- [decoder.int8.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_0.6B/decoder.int8.onnx)
- [encoder.int8.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_0.6B/encoder.int8.onnx)
- [tokenizer/merges.txt](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/merges.txt)
- [tokenizer/tokenizer_config.json](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/tokenizer_config.json)
- [tokenizer/vocab.json](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/vocab.json)

</details>

### [Qwen3-ASR-1.7B](https://modelscope.cn/models/Qwen/Qwen3-ASR-1.7B)

高配多语种，支持 30 种语言。

<details><summary>兼容文件直链（社区转换版）</summary>

- [conv_frontend.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_1.7B/conv_frontend.onnx)
- [decoder.int8.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_1.7B/decoder.int8.onnx)
- [encoder.int8.onnx](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/model_1.7B/encoder.int8.onnx)
- [tokenizer/merges.txt](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/merges.txt)
- [tokenizer/tokenizer_config.json](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/tokenizer_config.json)
- [tokenizer/vocab.json](https://modelscope.cn/models/zengshuishui/Qwen3-ASR-onnx/resolve/master/tokenizer/vocab.json)

</details>

## GPU 听写 · 可选下载

请先点击「高级设置 → 检测 CUDA」。仅安装缺失的 Windows x64 组件，CPU 听写无需安装。

- [NVIDIA 驱动](https://www.nvidia.com/zh-cn/drivers/)
- [CUDA Toolkit 12.8.1](https://developer.nvidia.com/cuda-12-8-1-download-archive)
- [cuDNN 9.10.2，选择 CUDA 12.x](https://developer.nvidia.com/cudnn-9-10-2-download-archive)
- [微软 ONNX Runtime GPU 1.28.2 官方 ZIP](https://github.com/microsoft/onnxruntime/releases/download/v1.28.2/onnxruntime-win-x64-gpu_cuda12-1.28.2.zip)，在「高级设置 → 检测 CUDA」中点击「导入官方 ZIP」。

## 文件校验

VideoTool2.exe SHA-256 · be18676a2abdc387164a56f30ab5c720656c443304816cf4e833fd650fd365a9

## 第三方组件

附件 media-engine.zip 包含 FFmpeg 8.0.3 原始归档、本版媒体引擎的修改、重建脚本与组件许可。普通用户无需下载。

