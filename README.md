# Basalt ・炒饭之皇个人优化版

这是一个基于 Basalt 0.8 优化的完成度较高的电脑本地大模型运行引擎：电脑端使用 Basalt 引擎加载本地模型并提供控制台，手机端通过局域网或 Tailscale 等异地组网连接电脑上的引擎，随时随地和同一个模型对话。两端共用同一份对话存档，手机和电脑的消息互通，在电脑上聊到一半，拿起手机可以继续。

## 主要功能

- 文字 / 图片 / 文件对话
- 语音输入
- 联网搜索与网页浏览
- 知识库
- 对话重命名与分叉
- 编辑消息并重新发送
- 重新生成回答
- 消息统计（模型名、tok、tok/s、TTFT）
- 手机端与电脑端功能对齐

## 下载与安装

前往本仓库的 [Releases](https://github.com/wjun4996-spec/basalt-/releases) 页面，下载压缩分卷：

- `Basalt-Personal-Edition-1.0.zip.001`
- `Basalt-Personal-Edition-1.0.zip.002`

将两个分卷下载到同一目录后，用 7-Zip 打开 `.001` 即可解压；或者在 CMD 中执行：

```cmd
copy /b "Basalt-Personal-Edition-1.0.zip.001"+"Basalt-Personal-Edition-1.0.zip.002" "Basalt-Personal-Edition-1.0.zip"
```

合并出的普通 zip 可用任意解压软件打开。本包不附带大模型，请自行准备 Basalt 模型并放入程序目录的 `model\` 文件夹。

## 说明

底层 Basalt 本地大模型引擎由 Jesús Gulfo（[@jesdga95](https://github.com/jesdga95)，MIT 协议）研发；本软件为「炒饭之皇」制作和维护的个人优化版，并非 Basalt 官方版本，与原作者无关。

联系邮箱：wjun4996@gmail.com