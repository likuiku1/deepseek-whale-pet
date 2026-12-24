<div align="center">

# DeepSeek 鲸鱼娘 🐳

<img src="./preview.gif" width="192" height="208" alt="鲸鱼娘眨眼、跑动、挥手、跳跃，最后转头环顾四周">

**[下载宠物包](https://github.com/likuiku1/deepseek-whale-pet/releases/latest/download/deepseek-whale.zip)** · [查看所有版本](https://github.com/likuiku1/deepseek-whale-pet/releases)

</div>

鲸鱼娘会在等你回复时歪头，思考时托腮，检查结果时探身张望。上方动图循环展示 9 组动作和 16 个注视方向。

## 安装

1. 登录有权访问此私有仓库的 GitHub 账号，点击上方 **下载宠物包**。也可以在 Releases 的 **Assets** 中选择 `deepseek-whale.zip`。
2. 解压后，将包含 `pet.json` 和 `spritesheet.png` 的 `deepseek-whale` 文件夹复制到下表中的目录。如果没有 `pets` 文件夹，可以新建。若设置过 `CODEX_HOME`，请使用该目录下的 `pets` 文件夹。
3. 在支持本地宠物的 ChatGPT 桌面端打开 **设置 → Pets**，刷新列表并选择 **DeepSeek 鲸鱼娘**。输入 `/pet` 显示或隐藏宠物。

| 系统 | 如何打开宠物目录 |
| --- | --- |
| Windows | 在文件资源管理器地址栏输入 `%USERPROFILE%\.codex\pets` |
| macOS | 在访达按 ⌘ ⇧ G，输入 `~/.codex/pets` |

## 直接使用仓库文件

也可以把仓库根目录的 [pet.json](./pet.json) 和 [spritesheet.png](./spritesheet.png) 保存到同一个 `deepseek-whale` 文件夹。安装时只需要这两个文件，`preview.gif` 仅供预览。

如果刷新后找不到宠物，请确认目录没有多套一层，然后重启客户端。

```text
pets/
└── deepseek-whale/
    ├── pet.json
    └── spritesheet.png
```

精灵图采用 v2 格式，尺寸为 1536 × 2288。请保留原文件名和分辨率。

[ChatGPT Pets 使用指南](https://learn.chatgpt.com/docs/pets) · [角色参考](https://genderswapai.com/zh-CN/ai-gijinka/deepseek)
