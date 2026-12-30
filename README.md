# CTF 图片隐写自动分析工具

给 CTF 图片隐写题准备的一键分析工具：把图片丢进去，自动跑完六个阶段，直接把可疑的 flag 顶到结果最前面。考试、比赛现场不用再逐个工具手动试。

## 功能

| 阶段 | 检查内容 |
| --- | --- |
| 文件结构 | PNG chunk / JPEG 段解析、尾部附加数据 |
| 元数据 | EXIF / GPS / XMP / ICC、PNG 文本块 |
| 内嵌文件 | ZIP 等内嵌文件雕刻提取 |
| RSA | **完全离线**分解：小因子试除、费马分解、维纳攻击、Pollard p-1、Pollard rho、低指数开根 |
| LSB | 位平面暴力提取，自动识别可读文本 |
| 二次解码 | Base64 / Hex / ROT13 / 凯撒 / 单字节 XOR 链式解码 |

结果汇总会把标了来源的高置信 flag 单独列出，随机像素产生的乱码误报会标为「可疑」，不用自己分辨。

## 使用

命令行版（纯 Python 标准库即可运行，装了 Pillow / numpy 会自动加速）：

```bash
python ctf_steg.py 图片.png        # 单张全分析
python ctf_steg.py ./题目目录      # 批量扫描整个目录
python ctf_steg.py 图片.png --deep # 深度扫描
```

图形界面版（选图、点按钮、出结果，flag 行高亮）：

```bash
python ctf_steg_gui.py
```

Windows 用户可以直接下载 Releases 里的 `tools.exe`，双击打开选图片即可，无需装 Python。

## 说明

- RSA 解密**不联网**：不查 FactorDB，所有分解都在本地完成，断网考试环境也能用。正常生成的强 RSA 离线解不了，可以手动喂 `--p --q`。
- 工具只做分析提取，不修改原图。

## 自测

仓库附带自测样图（LSB、尾部 ZIP、PNG 文本块、弱 RSA 四种藏法），跑一遍四个 flag 全出即说明工具在你的机器上工作正常。

---

觉得有用欢迎点个 Star ⭐，有新藏法或误报欢迎提 Issue。
