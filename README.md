# Max Moodboard Style Control

一个面向 Codex 的情绪板控画风 Skill：先筛选参考图并提炼共同视觉规则，再用标准案例、双语提示词和可替换内容模块维持整组图像的画风一致性。

方法依据木辛的抖音图文《别再堆提示词了，试试用情绪版控制画风》进行逐页分析和结构化整理。原作地址：<https://www.douyin.com/note/7677460225008527359>

## 安装

在 Codex 中输入：

```text
使用 $skill-installer，从 https://github.com/wings6407/max-moodboard-style-control 安装这个 skill。
```

也可以把本仓库下载或克隆到个人 Skill 目录：

```text
~/.agents/skills/max-moodboard-style-control
```

确保 `SKILL.md` 位于该目录的第一层。Codex 一般会自动发现新 Skill；如果没有出现，请重启 Codex。

## 使用

```text
使用 $max-moodboard-style-control，分析这些参考图，为《山海经》建立情绪板，并生成 10 组中英文提示词。
```

## 工作流

1. 明确目标画面和情绪方向。
2. 收集并筛选同一视觉谱系的参考图。
3. 分析造型、线条、色彩、材质、构图与氛围。
4. 删除泛词、重复词和不会改变画面的描述。
5. 二次筛图，把 Moodboard 建成视觉规则库。
6. 完成一个标准案例，再扩展成双语提示词组。
7. 分离可替换的题材模块和稳定的风格模块。
8. 通过调整对应模块迭代，而不是继续堆叠风格词。

## 文件

- `SKILL.md`：技能入口与核心约束。
- `references/source-method.md`：原图文的逐步方法分析。
- `references/prompt-structures.md`：情绪板规则卡、人物型与异兽型提示词结构。
- `agents/openai.yaml`：Codex 界面信息与默认调用提示。

