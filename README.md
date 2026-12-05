# dsh-preset-general-assistant

为 DeepSeek Harness 声明一个名为 `通用助手` 的 Agent preset：**标准工具面 + 一套通用工作准则**。

DSH 的 preset 决定三件事：给模型哪些工具、用哪个模型、persona 里写什么。这个 preset 只做前者的默认值和一个经过实跑的 persona，不绑定任何特定领域。

## 推荐环境

- DeepSeek Harness
- 任意模型（persona 与工具面都和具体模型无关）

## 做什么用

`preset.patch.yml` 里声明：

- **工具面**：沿用 DSH 的标准工具集合（文件读写、命令执行、子 agent、记忆、定时任务等），不做裁剪
- **persona**：一套纯文字的工作准则，覆盖任务复杂度分级、主从 agent 分工、执行闭环、交付标准、事实核查、变更纪律等

准则全部是抽象原则，不含具体项目信息，可以原样用于任何长期协作场景。

## 包含哪些

| 文件 | 说明 |
|---|---|
| `preset.patch.yml` | preset 声明本体（工具面 + persona 全文） |
| `package.json` | 包信息，`dsh.bundle.patch` 指向上面那份 yml |

## 怎么用

1. 克隆：

   ```bash
   git clone https://github.com/Rumiya233/dsh-preset-general-assistant.git
   ```

2. 在 profile 的 `package.json` 里加依赖：

   ```json
   "dsh-preset-general-assistant": "link:<克隆目录的绝对路径>"
   ```

3. 在 `dsh.profile.bundles` 数组里加入 `"dsh-preset-general-assistant"`。

4. 重启 DSH，在 preset 列表里选择 `通用助手`。

## 装完后的文件结构

```
dsh-preset-general-assistant/
├── preset.patch.yml    # preset 声明
└── package.json
```

## 注意

- persona 是纯文本注入，每轮都占上下文。觉得太长可以按需删减 section，但删之前先想清楚少了哪条约束。
- 如果同时启用其他会写 persona 的插件，注意 order 冲突，后写入的会覆盖同名 section。
