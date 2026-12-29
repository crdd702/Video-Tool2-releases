# 语音转字幕与模型下载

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
