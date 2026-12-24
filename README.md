# DeepSeek 鲸鱼娘 🐳

[下载宠物包 deepseek-whale.zip](https://github.com/likuiku1/deepseek-whale-pet/raw/refs/heads/main/deepseek-whale.zip)

这只蓝发鲸鱼娘有 9 组动作和 16 个注视方向。压缩包里只有宠物配置 `pet.json` 和完整动画图 `spritesheet.png`，无需运行安装程序。

## 在桌面端使用

1. 登录有权访问此私有仓库的 GitHub 账号，点击上方链接下载。也可以打开仓库里的 `deepseek-whale.zip`，点击 **Download raw file**。
2. 解压后，找到直接包含 `pet.json` 和 `spritesheet.png` 的 `deepseek-whale` 文件夹。
3. 在支持本地自定义宠物的客户端中，把整个文件夹复制到下表对应的目录。如果没有 `pets` 文件夹，可以新建。若已设置 `CODEX_HOME`，请使用该目录下的 `pets` 文件夹。

| 系统 | 打开方式 | 目标目录 |
| --- | --- | --- |
| Windows | 在文件资源管理器地址栏输入 | `%USERPROFILE%\.codex\pets` |
| macOS | 在访达按 ⌘ ⇧ G | `~/.codex/pets` |

4. 打开 ChatGPT 桌面端的 **设置 → Pets**，刷新列表并选择 **DeepSeek 鲸鱼娘**。输入 `/pet` 显示宠物。

如果列表没有显示，请重启客户端并检查目录层级。解压时有些工具会多套一层同名文件夹，最终结构应为

```text
pets/
└── deepseek-whale/
    ├── pet.json
    └── spritesheet.png
```

动画图采用 v2 格式，尺寸为 1536 × 2288。请保留原始文件名和尺寸。宠物功能和本地加载支持取决于客户端版本及工作区设置。

[ChatGPT Pets 使用指南](https://learn.chatgpt.com/docs/pets) · [角色参考](https://genderswapai.com/zh-CN/ai-gijinka/deepseek)
