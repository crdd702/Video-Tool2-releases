# 第三方组件与文件校验

在「设置 → 关于 VideoTool2 → 组件与许可」查看组件来源及许可。2.0.5 仅提供 Windows x64 主程序。部分历史版本附带 media-engine.zip，供重建对应版本的媒体引擎使用。

语音模型由外部项目提供，使用前请阅读对应模型页面的许可及使用条件。

## 手动核对下载文件

在文件所在目录打开 PowerShell，执行下列命令，将示例文件名换为实际下载的文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\VideoTool2_0_5.exe'
```

将输出的 Hash 与同一版本发布页的 SHA-256 逐位对照，大小写不影响结果。如果不一致，请勿运行该文件。
