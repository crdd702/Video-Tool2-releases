# VideoTool2 v2.0.2｜三栏组合拼接

适用于 Windows 10 / 11 64 位。使用 2.0.1 的用户可以在「设置 → 检查更新」中下载并安装。手动下载请选择 VideoTool2_0_2.exe，保存项目并退出旧版后再启动。已安装的语音模型可以继续使用。

## 组合拼接

- 在「组合拼接」选择 A + A + B，分别把素材拖入 **A面1、A面2、B面**。每栏独立导入、排序和清空，按从左到右的顺序拼接。
- 从 A + B 切到三栏时，原 A面成为 A面2。切回两栏只隐藏 A面1，保留其中的素材。
- 交叉组合会生成全部搭配。例如三栏分别有 2、3、4 条素材，就会生成 24 个成品。也可以选择逐行或循环配对。
- 默认按 {a}+{a2}+{b} 命名。导出前可在拼接清单中核对素材顺序和成品名。
- 旧版使用同一组 A 素材的项目需要手动补充 A面1。旧三栏项目会按原播放顺序映射到新列表，建议先检查清单再导出。

## 从 2.0.0 升级

保存项目并退出旧版，手动下载并启动 VideoTool2_0_2.exe。使用旧版 Whisper 的用户需重新选择听写模型。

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

## GPU 听写（可选）

直接使用 CPU 即可离线听写，无需安装 CUDA。使用 AMD 或 Intel 显卡的用户可跳过本节。

如需使用 NVIDIA 显卡加速，请在程序内打开「输出设置 → 高级设置 → 检测 CUDA」。驱动显示的 CUDA 版本不代表已安装相应运行库。请先确认显卡型号、驱动和现有软件的兼容要求，再按程序提示配置 Windows x64 组件。

不确定时请继续使用 CPU，无需为本工具卸载或降级现有驱动。公司设备请先咨询 IT 管理员。

## 文件校验

VideoTool2_0_2.exe SHA-256 · 7eaf9d05e6cb67d1a4003359e5bcbf1779806340b4c62acc2d0db6ca25950c4e

## 第三方组件

附件 media-engine.zip 包含 FFmpeg 8.0.3 原始归档、本版媒体引擎的修改、重建脚本与组件许可。普通用户无需下载。
