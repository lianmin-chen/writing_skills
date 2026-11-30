# Writing Skills

面向专业知识与学术写作的 Agent Skill。帮助用户围绕主题明确意图、建立专业认识、完善论述脉络、完成具体写作及判断文稿质量。

## 当前版本

推荐仅安装 [professional-writing](professional-writing/SKILL.md) 完整目录。它是自包含的统一入口，不需要调用其他 Skill。根据用户已经形成的认识与写作准备程度，灵活运用专业认识经验、专业写作经验和协作约定，按照明确任务、建立认识、组织论述、完成写作、审阅完善的工作逻辑灵活推进，不重复用户已完成的工作。

- [主文件](professional-writing/SKILL.md)：任务判断、工作逻辑、协作与执行边界、参考资料使用方式。
- [认识经验](professional-writing/references/understanding.md)：不同对象的认识思路、认识目的与深度、系统认识。
- [写作经验](professional-writing/references/writing.md)：五条核心写作原则、具体方法、质量判断和精选短对照。
- [宏观脉络范例](professional-writing/references/macro-examples.md) 与 [专业正文范例](professional-writing/references/article-example.md)：按任务及尺度使用。

## 使用方式

在支持 Agent Skills 的环境中安装完整目录，可显式调用 `$professional-writing`，也可通过自然语言描述任务触发（具体自动匹配取决于运行环境）。例如：

- 我想整理一下矩阵函数这部分内容，主要参考指定讲义。
- 我想从某个研究问题出发，与 AI 共同讨论写作思路。
- 请完善已有的论述脉络，或按已经确定的脉络完成文稿。
- 请补充已有文稿中的必要推导、解释，或审阅修改这篇专业文稿。

不必等到写作思路成熟再调用。普通事实查询、单独解题等无需自动使用本 Skill。任务已明确时直接推进；仅确定主题而重要认识目的尚未明确时，先协助明确目的。

## 历史版本

原有 writing-coauthoring、knowledge-outline、outline-refinement、outline-to-draft、writing-editor 五个目录暂时保留原样，作为历史实现；不建议与当前统一 Skill 一并安装或启用，避免任务重叠。旧版 professional-writing 的完整参考资料及全部历史 Skill 可在 [此前版本 6be675f](https://github.com/lianmin-chen/writing_skills/tree/6be675fb0f08b145ade77a9158dbab0f567e1e1c) 查看，未入选新版的长文稿及经验记录仍可追溯。项目设计、调整依据与历史记录见 [DESIGN.md](DESIGN.md)。

新版的文件结构和引用已静态核查，实际写作及协作质量待使用验证。
