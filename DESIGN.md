# Writing Skills — 项目设计

**当前方向（2026-11-30）：专业写作规划、基于框架的正文写作与编辑。**

## 定位

重点在于帮助用户建立清晰的专业认识及论述脉络，根据用户已有的具体内容框架完成正文初稿，审查已有文稿是否符合专业写作要求，并针对实际问题润色、修改和完善。不是为模型已有的知识解释、初稿生成等通用能力分别建立说明书，也不要求 Skill 保证从零生成完全符合个人要求的成稿。

## 当前 Skill

| Skill | 核心任务 | 交付 |
| --- | --- | --- |
| knowledge-outline | 从宏观层次识别专业知识的核心对象、动机、主要内容及关系 | 清晰的知识脉络稿 |
| outline-refinement | 完善已有框架的必要内容、认识、层次及实际论述关系 | 结构化写作提纲 |
| outline-to-draft | 完善用户已有的具体内容框架，按论述对象展开必要内容 | 专业文稿初稿 |
| writing-editor | 依据专业写作标准审查已有文稿并针对实际问题进行编辑 | 审查意见、修订稿或两者 |

knowledge-outline 保持原实现不变。writing-editor 首版合并审查、润色与实质修改的任务，共享同一套质量判断标准，按用户要求确定交付及修改边界。各 Skill 可独立使用；不强制依次调用，不要求全部写作经过多阶段审批。

## 写作理念

以任务目的决定核心认识，以核心认识决定内容取舍，以认识的发展决定论述顺序，以读者的理解过程决定语言表达，以必要性决定解释深度。凡论断皆有依据。Logical Flow、Old-to-New、Topic–Evidence–Link 是指导具体论述的思想，不是格式模板。研究写作重在真实洞见及证据边界（Truth vs. Tweak）。

不同论述对象具有不同的认识维度。结合对象类型、写作目的及读者的实际理解需求确定论述任务，再选择内容、论述顺序与展开深度。这一经验源自原 knowledge-explanation，继续用于 writing-editor 的内容与论述审查，也作为后续写作类 Skill 的设计依据；不恢复独立知识解释入口，不将认识维度设为固定模板。

## 本轮调整

用户确认不再为通用知识解释及完整知识总结单独开发 Skill，重点转向审查和润色已有文稿。移除 knowledge-explanation 与 knowledge-summary 的任务入口及其独立执行文件，移除重叠的旧 academic-writing 四阶段入口及工作流，避免不同 Skill 重复触发。已认可或有参考价值的内容迁入 writing-editor：保留原相似对角化、向量空间、Jordan 标准型完整范例；整合专业表达及正文编辑对照；保留 SVD 关键构造引入范例和研究证据边界；原 knowledge-outline 的完整参考与测试不变。移除重复指导及已停用任务的独立测试。旧内容全部可从 Git 历史追溯，不在当前运行时保留失效入口。

此前多轮整章生成、给定脉络、分节生成和独立编辑未能稳定达到认可范例；知识解释的单次 SVD 输出有合理内容，但未证明相对基础模型的独立增益。此决策基于任务价值与实际使用需求，而非证明旧 Skill 完全无效。新增编辑 Skill 尚未通过真实用户文稿的独立生成检验。

## 2026-11-30：新增 outline-to-draft

用户提出经常需要根据自己给出的分层主题、具体知识要点、公式及部分衔接撰写正文。与此前从零生成知识总结不同，已有框架提供了主要认识、结构与范围，模型承担必要完善及具体论述。用户确认框架不必完备，模型应主动补充必要内容、纠正实际问题并合理调整局部组织；重大范围或核心认识变化须说明并确认，已有明确授权时直接执行。

新增 outline-to-draft 候选版。主文件明确输入、框架完善、正文展开、交付边界；沿用不同对象的认识维度及专业写作思想。参考文件采用用户实际左逆与右逆框架，给出完善框架、候选正文及取舍依据；开发测试包含实际回归、迁移和边界。默认只交付正文，不强制先交框架或调用其他 Skill。没有新增脚本、固定输入模板或跨 Skill 运行依赖。其他 Skill 不变。

开发原则：以具体、常见且具有明确特殊要求的任务为起点，沉淀有效工作方法与专业经验；不为基础模型的通用能力建立重复指令。参考 [Agent Skills Specification](https://agentskills.io/specification)、[OpenAI Build skills](https://developers.openai.com/plugins/build/skills)、[Anthropic skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) 与 [Rethinking skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)。首版为候选实现，范例未逐字审定，独立运行效果待实际使用验证。

## 2026-11-30：新增 outline-refinement

基于已有框架的左逆与右逆初稿实际输出保持了四个主题，专业内容基本合理，但仍有局部论证缺口、重复及补充内容的必要性问题。用户进一步明确需要先完善自己的初步框架，并提供线性空间第一章的递进式连续脉络作为期望认识尺度；交付形式应为有层次的列表及嵌套列表，既明确具体内容、主要认识，也表达实际论述关系。

新增 outline-refinement 候选版，专门处理已有框架的完善，区别于 knowledge-outline 的宏观脉络、outline-to-draft 的正文初稿、writing-editor 的正文编辑。以用户给定的框架为基础，不重新设计整体文稿；补充必要知识、成立条件、依据及中间认识，保留关键公式和论证思路，不展开全文。采用第一章结构化提纲与左逆右逆框架完善两个候选范例；后者基于用户框架与通用数学关系，未对照讲义原文。参考与开发测试独立存放，保持轻量指令，不强制形成串行工作流。现有三个 Skill 无须修改，可独立使用；outline-to-draft 仍可直接局部完善框架，只有用户明确要求先交付提纲时才使用独立提纲任务。实际输出效果与新范例质量待用户实际使用检验。

## 实际反馈：直接论述知识，而非转述材料安排

用户在 knowledge-outline 的投影变换实际输出中指出“讲义先将……”“讲义用……”等表达不符合知识脉络的写作要求。明确一项通用专业写作原则：以知识本身为论述对象，以材料为认识依据，直接表达研究对象、实际问题、知识关系与结论，不用材料的内容安排代替实质论述。必要的观点归属、证据来源、引用、文献比较及材料结构分析仍须保留。

将该原则简洁地补入 knowledge-outline、outline-refinement、outline-to-draft、writing-editor 的现有写作要求，并在 knowledge-outline 的表达对照中增加投影变换实际案例及候选改进。保持各 Skill 的任务、交付尺度和独立使用方式不变，不新增流程或测试机制。实际效果待后续使用观察。

## 后续

先实际使用 writing-editor、outline-to-draft 和 outline-refinement，结合真实文稿中的问题积累具体诊断与修订经验，不预先扩充大量规范和任务类型。只有存在独特专业经验及可独立评价的交付需求时，才考虑新增研究论证规划等 Skill。保留专业事实、依据、用户意图和修改范围，不追求统一模板或无意义改写。

## 历史与依据

原开发记录、测试、所有旧入口及参考资源见 [调整前的完整版本](https://github.com/lianmin-chen/writing_skills/tree/dc066e79288b460a3e59a7c61966c6a02c9aaa43) 与 [历史设计记录](https://github.com/lianmin-chen/writing_skills/blob/dc066e79288b460a3e59a7c61966c6a02c9aaa43/DESIGN.md)。沿用 [Agent Skills Specification](https://agentskills.io/specification) 的任务聚焦、简明主文件和按需参考原则。历史范例的认可范围及数学条件沿用原文件说明。
