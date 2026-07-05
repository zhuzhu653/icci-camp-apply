# icci-camp-apply｜ICCI 夏令营投递助手

上海交大-南加州大学文化创意产业学院（ICCI）**夏令营/暑期学术交流营**投递助手——一个开源的 Claude Code skill，由 ICCI 数字文创与管理在读学姐整理（小红书 **@啾啾**）。

它会带你走完投递全程：

```
刷新最新简章 → 背景建档 → 五维度诊断 → 简历改写(中英)
→ 综述/推荐信/作品集 → 材料清单核对 → 笔试特训 → 全英文面试 mock
```

## 不会代码？也能用

`SKILL.md` 和 `references/` 里的三个文档全部是人话，**直接当攻略文档读**：

| 文档 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 投递全流程（8 步工作法） |
| [references/links-and-facts.md](references/links-and-facts.md) | 官方链接全集 + 关键事实快照 |
| [references/materials-playbook.md](references/materials-playbook.md) | 简历/综述/作品集改写手册 + 经历文创化对照表 |
| [references/exam-interview.md](references/exam-interview.md) | 笔试真题回忆与题型规律 + 全英文面试特训 |

## 配合 Claude Code 使用（三步）

1. 安装 [Claude Code](https://claude.com/claude-code)
2. 把本文件夹放进 `~/.claude/skills/`（Windows：`C:\Users\<你>\.claude\skills\`）：
   ```bash
   git clone https://github.com/zhuzhu653/icci-camp-apply.git ~/.claude/skills/icci-camp-apply
   ```
3. 打开 Claude Code，对它说：**"帮我准备 ICCI 夏令营"**

它会先去官网抓最新简章（所以明年也能用），再一步步帮你诊断背景、改简历、核对材料、陪练笔试和英文面试。

## 重要声明

- 所有日期、材料要求**以学院官方最新发布为准**：https://icci.sjtu.edu.cn/announcement
- 本项目只做"真实经历的重新表述"，不编造经历，请勿用于材料造假
- 欢迎 PR：新一年的真题回忆、录取/复盘经验，让下一届少走弯路

## License

MIT。内容整理自个人亲历，转载请注明出处：小红书 **@啾啾**。
