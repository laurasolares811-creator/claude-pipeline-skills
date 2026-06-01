# Claude Code 五条 AI 内容生产线 Pipeline Skills

五条从 0 到 1 的 AI 内容生产 Pipeline，每条 Pipeline 编排多个子 Skill 自动跑通全流程。适用于公众号写作、热点选题、小红书运营、推特运营、AI 视频批量生成。

## 五条生产线

| Pipeline | 触发词 | 阶段 |
|----------|--------|------|
| **公众号文章一键生成** | `写一篇公众号` `公众号一键生成` | 选题→诊断→写作→配图→格式化→发布 |
| **热点选题生成** | `热点选题` `今天写什么` `选题报告` | 趋势采集→解构→预测→评分→决策→报告 |
| **小红书图文生成** | `小红书` `种草文案` `小红书图文` | 标题→钩子→诊断→写作→配图→卡片→压缩→存档 |
| **推特运营** | `推特` `发推` `X运营` | 趋势→解构→钩子→翻译→配图→发布→监控→复盘 |
| **AI视频批量生成** | `批量生成视频` `AI视频` `复刻视频` | 样本解构→指令工厂→云端生成→质控→迭代→报告 |

## 目录结构

```
claude-pipeline-skills/
├── README.md
├── 公众号文章一键生成/SKILL.md
├── 热点选题生成/SKILL.md
├── 小红书图文生成/SKILL.md
├── 推特运营/SKILL.md
└── AI视频批量生成/SKILL.md
```

## 安装

将 5 个目录复制到 Claude Code 的 skills 目录：

```bash
cp -r 公众号文章一键生成 ~/.claude/skills/
cp -r 热点选题生成 ~/.claude/skills/
cp -r 小红书图文生成 ~/.claude/skills/
cp -r 推特运营 ~/.claude/skills/
cp -r AI视频批量生成 ~/.claude/skills/
```

## 依赖的子 Skill

每个 Pipeline 编排了多个子 Skill，完整列表见各 SKILL.md 中的 Pipeline 总览图。使用前请确保对应子 Skill 已安装。

## 算力调度原则

- **GPU 任务（唯一稀缺）**：ComfyUI 本地生图 — 所有生产线共用，排队执行
- **云端任务（零 GPU）**：Codex 图片生成、小云雀视频生成 — 可与 GPU 并行
- **CPU 任务**：所有文本类 Skill — 随便跑，零成本

## License

MIT
