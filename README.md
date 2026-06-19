# Should I Use This?

> 贴一个 GitHub 链接，30 秒告诉你：这东西是干嘛的、适不适合你、装不装得动、值不值得用。

一个 Claude / Cowork Skill。把别人发布的 agent、开源项目或一份黑话很多的 README，拆解成普通人 30 秒能读完的一张**判断卡**——专治"看到一个看起来很厉害的项目，但 README 一堆黑话不知道该不该上手"。

它不是又一个 README 美化工具。它的核心目标是回答你心里真正的那个问题：**「我该不该用这个？」**

## 它会产出什么

一张精简的图文卡片（编辑排版风格，少字、一行一条、可扫读），固定六块：

1. **一句话定位** —— 去黑话，先给结论
2. **适不适合你** —— 适合谁 / 不适合谁，正反对照
3. **能干 / 不能干** —— 产出什么 + 能力边界
4. **门槛 / 风险预警** —— 把 README 爱藏的劝退点（要装在哪、吃多少资源、要哪些 key、还在内测）捞到显眼处
5. **上手几步** —— 能照抄的具体命令
6. **黑话翻译** —— 技术名词当场翻成大白话

## 两档深度

- **默认（只读 README）** —— 快，30 秒初判，够你决定要不要点进去细看。
- **深挖档** —— 你说「深入看看 / 靠不靠谱 / 值不值得装」时，它会额外去抓仓库元信息（star、最后更新、open issues）、依赖文件和 issues，多给一块「靠谱度」，并区分标注哪些坑是 README 说的、哪些是从代码里挖出来的。

## 怎么用

安装后，直接对 Claude 说：

```
帮我看看这个 https://github.com/<user>/<repo> 该不该用
```

或者：

```
这个 agent 是干嘛的，怎么用？<贴链接或 README>
```

想要更深的判断：

```
深入看看这个项目靠不靠谱，值不值得装
```

## 安装

**Cowork（桌面版）**：下载本仓库里的 `.skill` 文件，在 Cowork 里点「保存 skill」，或到「设置 → Capabilities」添加。

**Claude Code**：把 `should-i-use-this/` 文件夹复制到 `~/.claude/skills/`：

```bash
git clone https://github.com/<你的用户名>/should-i-use-this.git
cp -R should-i-use-this/should-i-use-this ~/.claude/skills/
```

## 目录结构

```
.
├── README.md                          # 你正在看的这个（GitHub 分享页）
├── LICENSE
└── should-i-use-this/                 # 真正要安装的 skill
    ├── SKILL.md                       # 主指令：触发、六块模板、两档逻辑、工作流程
    └── references/
        └── card-template.md           # 卡片 HTML 版式模板
```

真正需要安装的是 `should-i-use-this/` 子目录。根目录的 README、LICENSE 是 GitHub 分享文档。

## 设计来源

这个 skill 的方法论参考了三个项目：

- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) —— 一个黑话最多的 README 反面教材，验证了「名词解码」和「门槛预警」的必要。
- [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) —— 借鉴它「锁定读者、先讲为什么、给非技术读者看」的方法论。
- [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) —— 借鉴它那套漂亮的说明书章节结构，尤其是「不适合谁 / 不输出什么」的反向清单。

## License

MIT
