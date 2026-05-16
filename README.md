# pm-resume-writing-skill

一个面向中国区求职语境的简历写作 skill，重点服务产品经理，也适用于需要把项目经历压缩成清晰、结果导向表述的求职者。

这个仓库提供一套可复用的 `SKILL.md` 规则，用来把零散材料改写成更适合 AI agent 执行的中文简历表达：一条宏观项目概述，加若干条动作明确、结果匹配的项目 bullet。

## 适用场景

- 重写产品经理项目经历
- 把零散项目笔记整理成简历 bullet
- 优化标题，如把“数据分析”“项目推进”改成可感知的工作动作
- 区分“设计依据”和“上线结果”，避免把证据写成结果

## 不适用场景

- 自我介绍长文
- 行为面试故事
- 通用文案润色
- 非简历场景的长篇写作

## 仓库结构

```text
.
├── AGENTS.md
├── LICENSE
├── README.md
├── SKILL.md
└── references/
    └── examples.md
```

## 安装到 Codex

把仓库内容放到你的本地 skills 目录中，并确保目录名为 `pm-resume-writing`：

```bash
mkdir -p ~/.codex/skills/pm-resume-writing
cp SKILL.md ~/.codex/skills/pm-resume-writing/SKILL.md
cp -R references ~/.codex/skills/pm-resume-writing/references
```

重启 Codex 后，agent 就能在合适场景下调用这个 skill。

## 安装到 Claude Code

Claude Code 当前明确支持的方式是：把 skill 放进一个已有 plugin 的 `skills/` 目录里。插件根目录需要已有 `.claude-plugin/plugin.json`。

目标结构应当是：

```text
your-plugin/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── pm-resume-writing/
        ├── SKILL.md
        └── references/
            └── examples.md
```

你可以手动复制：

```bash
mkdir -p your-plugin/skills/pm-resume-writing
cp SKILL.md your-plugin/skills/pm-resume-writing/SKILL.md
cp -R references your-plugin/skills/pm-resume-writing/references
```

修改完成后，退出并重新启动 Claude Code，使新 skill 被重新发现。

## 使用方式

当你把项目经历、实习内容、截图文字或零散笔记交给 agent 时，可以明确要求它使用 `pm-resume-writing` skill，并限制输出层级。

示例提示词：

```text
使用 pm-resume-writing skill，把下面这段项目经历改成中文简历表述。
先给 1 句项目概述，再给 3 条项目要点。
每条要点都用“问题/目标；动作；结果”的压缩结构。
如果某条没有独立结果，不要硬编数据。
```

如果你只要单条 bullet，也可以直接说：

```text
使用 pm-resume-writing skill，把这段经历改成 1 条简历 bullet。
标题不要写成“数据分析/项目推进”这种泛词。
```

## 设计原则

- 结论先行，不写过程日记
- 标题按具体动作组织，而不是按空泛工作项组织
- 先写局部业务问题，再写决定性动作
- 结果尽量量化，但不伪造归因
- 区分“证据”与“结果”

## 兼容说明

- 仓库主文件是根目录 `SKILL.md`
- `references/examples.md` 只提供风格校准和边界示例
- 仓库本身不绑定 Codex 或 Claude Code 插件壳，避免维护两套结构

## License

MIT
