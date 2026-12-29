---
title: AI 研究范式与学科地图
description: 把 AI 研究拆成范式、框架、流程、数据、方法、处理与指标，先定位问题属于哪个传统，再逐环检查证据链；含最小研究例子与延伸阅读。
tags:
  - Think
  - 人工智能
  - 方法论
  - 研究范式
  - 学科地图
verified_at: 2026-12-29
---

# AI 研究范式与学科地图

这是 [[Think/think-in-ai|Think in AI]] 的详细解析页。在线入口：[SKILL.md](https://mappedinfo.github.io/think-series/think-in-ai/SKILL.md) · [主题页 research-paradigms](https://mappedinfo.github.io/think-series/think-in-ai/research-paradigms.html) · [参考文献表](https://mappedinfo.github.io/think-series/think-in-ai/references.html)。

> [!summary] 一句话
> AI 研究是一张从范式到指标的地图：范式决定问题与证据，流程决定结论是否可信，数据与指标决定结论能走多远；读论文或做研究，先在地图上定位，再逐环检查。

> [!warning] 请谨慎引用
> 本站笔记为个人整理，可能存在更新不及时、解释能力有限或错误；请谨慎使用，关键论点请回到原始文献自行求证。

## 这个学科研究什么

人工智能研究如何让计算系统从数据、交互与奖励中学习，并完成感知、推理、规划、语言与行动等任务。它同时是工程学科与经验科学：工程上追求可用的系统与基准分数，科学上要求可检验的假设、对照与消融。两重身份叠在一起，正是"论文刷分"和"科学结论"常被混为一谈的原因。

研究对象可以分三层看：

- **任务与能力**：分类、生成、检索、规划、控制、对话等；不同能力对数据、反馈和评价的要求不同，见 [[AI/Classification of AI|如何给人工智能分类]]。
- **方法与表征**：从手工特征到分布式表征、端到端训练、预训练与适配，见 [[DL/index|深度学习]] 与 [[AI/GenAI/Representation-Learning/index|表征学习]]。
- **证据与评价**：在哪个数据集、哪个分布、用什么指标、与什么基线比；AI 的"进步"通常以基准分数与实验比较呈现，见 [[Data/index|数据与空间分析]] 中关于数据与测量的讨论。

研究者的日常问题可以固定为五问：给谁做（能力类型）？在什么分布上？拿什么当证据（演示、基准分数、部署表现）？优化什么目标（会不会被钻空子）？影响谁？范式不同，这五问的答案不同。

## 范式：六条传统

### 1. 符号主义 / GOFAI

- **核心假设**：智能是对符号结构的操作与启发式搜索；物理符号系统是一般智能行为的必要充分条件 (Newell & Simon, 1976)。
- **典型问题**：棋类、定理证明、规划、专家系统、知识表示。
- **代表作**：Samuel (1959) 的跳棋程序、Newell & Simon (1976) 的符号系统假设；Searle (1980) 的中文房间是对"符号操作即理解"的哲学反驳。
- **优劣**：规则明确、可验证、可解释；但感知、运动、常识与模糊模式识别难以手工编码。今天它以外部验证器、规划器的角色回到系统里 (Kambhampati et al., 2024)。

### 2. 连接主义与深度学习

- **核心假设**：知识分布在网络权重与分布式表征中；反向传播、大数据与 GPU 可端到端学出层级特征 (Rumelhart et al., 1986; LeCun et al., 2015)。
- **典型问题**：图像与语音识别、文本理解与生成、推荐与预测。
- **代表作**：阈值神经元 (McCulloch & Pitts, 1943)、AlexNet (Krizhevsky et al., 2012)、ResNet (He et al., 2016)、Transformer (Vaswani et al., 2017)。视觉路线的演变见 [[AI/Vision/history-and-theories|计算机视觉简史：问题、方法与研究范式的演变]]。
- **优劣**：表征可学习、可扩展；但依赖训练分布，存在捷径学习与分布外退化 (Geirhos et al., 2020; Recht et al., 2019)，可解释性与公平风险突出 (Rudin, 2019; Buolamwini & Gebru, 2018)。

### 3. 概率图模型与贝叶斯方法

- **核心假设**：学习是对隐变量与参数的不确定性推断（先验、似然、后验），概率图表达条件独立结构 (Ghahramani, 2015)。
- **典型问题**：小数据学习、不确定性量化、潜变量与生成建模、结构化推断。
- **代表作**：概率机器学习综述 (Ghahramani, 2015)、变分自编码器 (Kingma & Welling, 2013)、GAN 的隐式生成视角 (Goodfellow et al., 2014)、扩散模型 (Ho et al., 2020)。
- **优劣**：给出校准的不确定性与数据高效的先验；但精确推断难，依赖近似推断与先验设定，面对超大规模端到端模型时其"统一视角"的主张仍有争议 (Ghahramani, 2015)。

### 4. 强化学习与决策

- **核心假设**：智能体通过与环境交互、试错最大化累积奖励；序贯决策可写成马尔可夫决策过程 (Sutton & Barto, 2018)，见 [[RL/concepts/MDP|Markov Decision Process]]。
- **典型问题**：控制、博弈、机器人、序贯推荐、LLM 对齐。
- **代表作**：Q-learning (Watkins & Dayan, 1992)、DQN (Mnih et al., 2015)、AlphaGo Zero (Silver et al., 2017)、偏好奖励与 PPO (Christiano et al., 2017; Schulman et al., 2017)。
- **优劣**：能优化长期回报并在规则清晰的领域超越人类先验 (Silver et al., 2017)；但奖励难写且会被钻空子 (Amodei et al., 2016)，样本效率低、方差大 (Agarwal et al., 2021)，开放任务缺可廉价试错的模拟器。入门与导航见 [[RL/index|强化学习]]。

### 5. 大模型、基础模型与对齐

- **核心假设**：广谱数据上的自监督预训练产出可适配多任务的通用底座，适配靠提示、微调或 RLHF (Devlin et al., 2019; Brown et al., 2020; Bommasani et al., 2021)。
- **典型问题**：语言理解与生成、上下文学习、指令遵循、检索与工具使用、代码与多模态【经验】。
- **代表作**：Transformer (Vaswani et al., 2017)、BERT (Devlin et al., 2019)、GPT-3 上下文学习 (Brown et al., 2020)、InstructGPT/RLHF (Ouyang et al., 2022)、LoRA (Hu et al., 2021)、RAG 与 ReAct (Lewis et al., 2020; Yao et al., 2022)。
- **优劣**：一个底座适配多任务、开发门槛下降；但幻觉与规划不可靠 (Ji et al., 2023; Kambhampati et al., 2024)，基准污染 (Sainz et al., 2023)，同质化与系统性风险 (Bommasani et al., 2021)。导航见 [[AI/LLM/index|大语言模型]]。

### 6. 神经符号、多模态与具身

- **核心假设**：纯连接主义缺显式推理与接地；要么组合符号验证、规划与学习，要么让智能从感知与行动的耦合中涌现 (Brooks, 1991; Lake et al., 2017; Kambhampati et al., 2024)。
- **典型问题**：严格约束下的规划、可验证推理、机器人控制与导航、因果与组合泛化。
- **代表作**：包容架构 (Brooks, 1991)、LLM-Modulo (Kambhampati et al., 2024)、认知科学路线 (Lake et al., 2017)；多模态多为基础模型与跨模态对齐的延伸【经验】。
- **优劣**：补上验证、接地与行动；但外部验证器要正确完备，反应式架构缺长期规划，神经符号与具身的规模化评测标准未成熟【经验】。

## 研究框架

- **监督 / 自监督 / 强化学习**：监督学习用标签学映射 (Hastie et al., 2009)；自监督从数据自身造监督信号（掩码语言建模、下一 token 预测）(Devlin et al., 2019; Brown et al., 2020)；强化学习优化序贯决策的累积奖励 (Sutton & Barto, 2018)。大模型把三者串起来：自监督预训练 → 监督微调 → 偏好奖励模型 + 强化学习 (Christiano et al., 2017; Ouyang et al., 2022)。
- **泛化与偏差—方差**：偏差—方差权衡 (Geman et al., 1992)、没有免费午餐 (Wolpert, 1996)、PAC 的独立同分布前提 (Valiant, 1984)、双下降 (Belkin et al., 2019) 与"随机标签也能拟合" (Zhang et al., 2021)。实务上先写清目标分布与偏移类型 (Recht et al., 2019; D'Amour et al., 2022)。
- **缩放律与计算最优**：测试损失随参数、数据、训练算力按幂律变化 (Kaplan et al., 2020)；给定训练算力，参数与数据应大致同步扩展 (Hoffmann et al., 2022)。幂律只预测损失，不保证下游能力或对齐 (Kaplan et al., 2020; Schaeffer et al., 2023)；推理成本主导时可有意"过训练"小模型 (Hoffmann et al., 2022)。
- **评测、基准与对齐**：基准让进展可比，也会饱和并被捷径刷分 (Wang et al., 2018; Geirhos et al., 2020)；污染让高分可能来自背诵 (Sainz et al., 2023)；比较要控制调参预算、随机源与统计功效 (Dodge et al., 2019; Bouthillier et al., 2021; Agarwal et al., 2021)；对齐从人类偏好学奖励，也以人类偏好评估 (Christiano et al., 2017; Ouyang et al., 2022)，LLM 裁判要测偏差 (Zheng et al., 2023)。
- **可解释性、不确定性与公平**：事后解释与内在可解释两条路 (Ribeiro et al., 2016; Lundberg & Lee, 2017; Rudin, 2019)，事后解释可被操纵 (Slack et al., 2020)；公平指标在基础率不等时不可兼得 (Chouldechova, 2017; Kleinberg et al., 2016)；不确定性建模把预测与决策连起来 (Ghahramani, 2015)。

## 典型研究流程

| 步骤 | 做什么 | 输入/输出 | 检查点 |
|---|---|---|---|
| 1 问题与假设 | 写清任务、输入/输出、目标分布、指标与基线 | 研究问题 → 可检验假设 | 属于哪类能力？在哪个分布上成立？ |
| 2 数据构建与划分 | 先划分 train/val/test，再预处理；查重复与分组泄漏 | 原始数据 → 带划分与文档的数据集 | 有无特征、重复或预处理泄漏 (Kapoor & Narayanan, 2023)？ |
| 3 基线与预算 | 先跑强基线，给所有方法同等调参预算 | 基线结果 → 预算—性能曲线 | 基线调够了吗 (Musgrave et al., 2020; Dodge et al., 2019)？ |
| 4 模型与训练 | 选架构、损失、优化器与搜索空间，记录算力 | 配置 → 训练好的模型 | 参数量、数据量、算力与随机种子记录了吗？ |
| 5 验证与调参 | 只用验证集选模型，报多种子与区间 | 模型/超参 → 验证结果 | 是否只报最好一次 (Dodge et al., 2019)？ |
| 6 测试与压力测试 | 测试集只用一次；加分布外、子群体与压力测试 | 模型 → 测试/压力结果 | 同分布等价但偏移下呢 (D'Amour et al., 2022)？ |
| 7 消融与误差分析 | 去掉组件、查增益来源、按子群体看错误 | 完整模型 → 消融/误差表 | 增益来自方法还是调参、算力 (Lipton & Steinhardt, 2019)？ |
| 8 报告与复现 | 披露数据划分、超参、运行次数、算力与能耗 | 结果 → 报告/代码 | 可复现性清单逐项对照 (Pineau et al., 2021)？ |

## 常用数据

| 数据类型 | 来源/例子 | 典型用途 | 主要局限 |
|---|---|---|---|
| 大规模图像分类 | ImageNet (Deng et al., 2009) | 视觉预训练、分类基准 | 单标签、类别偏物体名词，有标签噪声与文化偏差；高分不等于鲁棒场景理解 |
| 跨领域视觉数据集 | 12 个视觉基准 (Torralba & Efros, 2011) | 数据集偏差诊断、跨数据集迁移 | 每个数据集是带偏置的封闭世界，跨数据集迁移会掉分 |
| 通用文本理解基准 | GLUE (Wang et al., 2018) | 多任务 NLU 评测、排行榜 | 静态公开榜单会饱和，被统计捷径刷分 |
| 综合知识与推理基准 | MMLU 等 (Chang et al., 2024) | 测大模型的多学科知识与推理 | 公开题库可能进训练语料，高分不能排除背诵 (Sainz et al., 2023) |
| 偏好与对话对战 | MT-Bench、Chatbot Arena (Zheng et al., 2023)；成对轨迹偏好 (Christiano et al., 2017) | 人类偏好评估、奖励模型、RLHF | 标注员与任务分布有限；LLM 裁判有位置、冗长、自我偏好偏差 (Zheng et al., 2023) |
| 领域高风险数据 | 医疗风险预测 (Obermeyer et al., 2019)；带肤色/性别标注的人脸基准 (Buolamwini & Gebru, 2018) | 公平审计、部署风险与子群体误差 | 代理标签写入结构性偏见；子群体样本少、测量口径敏感 |
| 交互环境与模拟器 | Atari (Mnih et al., 2015)、围棋 (Silver et al., 2017) | 强化学习训练与评测 | 完美信息、清晰奖励与高速模拟器是特例，迁移到开放任务难 |
| 预训练语料 | 大规模网页与文本 (Brown et al., 2020; Bommasani et al., 2021) | 自监督预训练与基础模型 | 不透明、难审计；基准污染难查 (Sainz et al., 2023) |

选数据时先问：它测的是目标构念还是方便拿到的代理？标注者是谁、按什么规范？训练与测试是否同分布？数据卡与文档是否齐全 (Gebru et al., 2021)？

## 常用方法

| 方法族 | 何时用 | 代表做法 | 局限/注意 |
|---|---|---|---|
| 线性模型、树模型与集成 | 表格/小数据、必须先有强基线 | 正则化线性模型与 Boosting (Hastie et al., 2009)、随机森林 (Breiman, 2001a) | 外推弱；高维原始感知信号上常不如深度网络 |
| 卷积与残差网络 | 图像、语音等局部结构明显的感知任务 | AlexNet (Krizhevsky et al., 2012)、ResNet (He et al., 2016)、BatchNorm (Ioffe & Szegedy, 2015; Santurkar et al., 2018) | 依赖大数据与算力；捷径与分布外脆弱 (Geirhos et al., 2020) |
| Transformer 与预训练 + 微调 | 文本与序列建模、需要迁移的任务 | BERT (Devlin et al., 2019)、GPT 式自回归与上下文学习 (Brown et al., 2020)、LoRA (Hu et al., 2021) | 注意力开销随序列长度二次增长 (Vaswani et al., 2017)；提示敏感 (Brown et al., 2020) |
| 生成建模与自监督 | 无标注或数据稀缺、生成与表示学习 | 掩码/自回归预训练 (Devlin et al., 2019; Brown et al., 2020)、VAE (Kingma & Welling, 2013)、GAN (Goodfellow et al., 2014)、扩散 (Ho et al., 2020) | 训练不稳、样本模糊或采样慢等各自局限；生成质量评测困难 |
| 强化学习与 RLHF | 序贯决策、奖励可定义或可从偏好学习 | Q-learning/DQN (Watkins & Dayan, 1992; Mnih et al., 2015)、PPO (Schulman et al., 2017)、偏好奖励模型 (Christiano et al., 2017) | 样本效率低、奖励黑客 (Amodei et al., 2016)、方差大 (Agarwal et al., 2021) |
| 检索、工具与验证器增强 | 要事实溯源、外部动作或严格约束 | RAG (Lewis et al., 2020)、ReAct (Yao et al., 2022)、LLM-Modulo 外部验证 (Kambhampati et al., 2024) | 依赖检索、工具与验证器的质量；错误累积与成本上升 (Yao et al., 2022) |
| 解释与公平审计 | 高风险决策、合规与子群体检查 | LIME/SHAP (Ribeiro et al., 2016; Lundberg & Lee, 2017)、公平约束 (Hardt et al., 2016)、子群体审计 (Buolamwini & Gebru, 2018) | 事后解释可被操纵 (Slack et al., 2020)；公平定义不可兼得 (Chouldechova, 2017) |

## 数据处理：步骤与坑

1. **来源与授权**：记录数据从哪来、许可、隐私与敏感属性；写数据卡 (Gebru et al., 2021)。坑：来源不明，事后无法审计。
2. **清洗与去重**：处理缺失、异常值、近似重复；重复样本可能同时落进训练与测试 (Kapoor & Narayanan, 2023)。坑：清洗规则改变分布，却只对测试集有利。
3. **标签与标注**：先写标注规范，再抽检一致性；警惕代理标签——用支出代理健康需求会把可及性不平等学进去 (Obermeyer et al., 2019)。坑：不报标注者间一致性【经验】。
4. **划分**：先划分、后预处理；时序数据按时间切，分组数据按用户/地点/机构切。坑：随机切分在时空数据上典型泄漏 (Kapoor & Narayanan, 2023)。
5. **归一化与预处理**：均值方差只在训练集拟合，再应用到验证/测试；图像缩放、文本规范化规则要保持一致。坑：切分前 fit 或全量 fit (Kapoor & Narayanan, 2023)。
6. **Tokenization**：确定分词器、词表、截断与长度分布；分词器要与预训练语料匹配 (Devlin et al., 2019; Brown et al., 2020)。坑：截断把关键信息切掉；不同语言长度差异被忽略。机制见 [[AI/GenAI/Representation-Learning/tokenization-and-embeddings|从 token 到向量：分词、嵌入与上下文]]。
7. **数据增强与不平衡**：增强要保标签语义，不用测试分布来调增强；类别不平衡用重采样或加权，并报少数类结果 (Krizhevsky et al., 2012; Buolamwini & Gebru, 2018)。坑：增强把标签改了或引入泄漏。
8. **污染与审计**：大模型预训练语料与基准去重、查 n-gram 重叠；用私有/动态测试集与污染声明 (Sainz et al., 2023)。坑：公开基准高分来自背诵。
9. **版本与文档化**：数据版本、改动记录、划分文件随代码一起归档。坑：换了数据版本，旧结果无法复现 (Pineau et al., 2021)。

## 评价指标

| 指标 | 衡量什么 | 注意 |
|---|---|---|
| Accuracy / 错误率 | 预测正确的样本比例 | 类别不平衡会掩盖少数类错误；按子群体报告 (Buolamwini & Gebru, 2018) |
| Precision / Recall / F1 | 查准、查全与两者调和平均 | 阈值、类别分布与宏/微平均会改变结论；同时报混淆矩阵，见 [[DL/confusion-matrix|混淆矩阵与分类指标]] |
| AUC-ROC / PR-AUC | 排序能力（与阈值无关） | 极不平衡下 ROC 偏乐观；排序好不等于校准好【经验】 |
| Perplexity / 交叉熵 | 语言模型对测试文本的平均负对数似然 | 只衡量分布拟合，不衡量事实性、指令遵循或安全 (Kaplan et al., 2020; Chang et al., 2024) |
| BLEU / ROUGE | 生成文本与参考文本的 n-gram / 最长公共子序列重叠 | 与人类判断和事实正确性不是一回事，对同义改写与幻觉不敏感 (Ji et al., 2023) |
| pass@k | 采样 k 个候选中至少一个通过测试的比例 | 依赖 k、采样温度与测试用例质量，不等于真实工程能力【经验】 |
| Win rate / 人类偏好 | 成对比较的胜率或偏好比例 | 受标注员、任务与提示影响；LLM 裁判有位置、冗长、自我偏好偏差 (Zheng et al., 2023; Ouyang et al., 2022) |
| 校准（calibration） | 预测概率与经验频率是否一致 | 与准确率可背离；不同群体可有不同校准误差 (Chouldechova, 2017; Kleinberg et al., 2016) |
| 鲁棒性 / OOD | 分布偏移、压力测试与子群体上的性能保持 | 同分布留出集看不出捷径；要指定偏移类型与测试集 (Recht et al., 2019; Geirhos et al., 2020; D'Amour et al., 2022) |
| 效率 / 成本 | 延迟、显存、FLOPs、能耗与碳排 | 与精度和规模一起报；2019 年的能耗估算不能当当前固定值 (Strubell et al., 2019; Hoffmann et al., 2022) |
| 公平 / 安全 | 子群体误差、伤害率、拒答/越狱与对齐表现 | 公平定义是价值选择且不可兼得 (Chouldechova, 2017; Mehrabi et al., 2022)；对齐受标注规范限制 (Ouyang et al., 2022) |

交叉熵与似然的细节见 [[DL/likelihood-nll-and-cross-entropy|似然、负对数似然与交叉熵]]。

## 一个最小研究例子

**问题**：数据增强能否提升图像分类器在分布偏移下的鲁棒性？

- **假设**：在 ImageNet (Deng et al., 2009) 上训练的 ResNet (He et al., 2016)，加增强后同分布准确率可能持平或略升，但在加噪、模糊、遮挡构造的偏移测试集上的准确率应明显提升。
- **数据**：ImageNet 训练集/验证集按原始划分；另建偏移测试集（按扰动类型与类别分层，固定随机种子）；记录来源与划分 (Gebru et al., 2021; Kapoor & Narayanan, 2023)。
- **基线与预算**：无增强 vs 有增强，同架构、同训练轮数、同调参预算 (Dodge et al., 2019; Musgrave et al., 2020)；各跑 5 个随机种子【经验】。
- **指标**：同分布 accuracy、偏移集 accuracy、最差子群体 accuracy、校准误差；报均值与区间，不只报最好一次 (Bouthillier et al., 2021; Agarwal et al., 2021)。
- **消融**：分别去掉颜色扰动、几何扰动、cutout 类遮挡；把增强换成单纯增加训练轮数，检查增益是否来自数据而非训练更久 (Lipton & Steinhardt, 2019)。
- **判读**：若同分布提升而偏移集不提升，说明模型可能学到捷径或只拟合了训练分布 (Geirhos et al., 2020; Recht et al., 2019)；若增益在消融后消失，说明机制解释不成立。
- **报告**：写清数据划分、增强配方、超参搜索范围、随机种子、算力与能耗 (Pineau et al., 2021; Strubell et al., 2019)。

这个例子刻意做小：一个假设、两组实验、三个指标、一次消融。真实论文在此基础上加数据规模、更多基线与跨数据集验证，但检查点不变。

## 延伸阅读

- 主入口：[[Think/think-in-ai|Think in AI]]；线上 [SKILL.md](https://mappedinfo.github.io/think-series/think-in-ai/SKILL.md)、[research-paradigms 主题页](https://mappedinfo.github.io/think-series/think-in-ai/research-paradigms.html)、[参考文献表](https://mappedinfo.github.io/think-series/think-in-ai/references.html)。
- 基础与分类：[[AI/index|人工智能与 GeoAI]]、[[AI/Classification of AI|如何给人工智能分类]]、[[DL/index|深度学习]]。
- 表征、分词与微调：[[AI/GenAI/Representation-Learning/index|表征学习]]、[[AI/GenAI/Representation-Learning/tokenization-and-embeddings|从 token 到向量：分词、嵌入与上下文]]、[[AI/GenAI/Representation-Learning/probing-and-fine-tuning|换一个输出头，模型还能回答什么？]]。
- 视觉与多模态：[[AI/Vision/index|视觉模型的发展与系统接入]]、[[AI/Vision/history-and-theories|计算机视觉简史：问题、方法与研究范式的演变]]。
- 大模型与强化学习：[[AI/LLM/index|大语言模型]]、[[RL/index|强化学习]]、[[RL/concepts/MDP|Markov Decision Process]]。
- 指标与科学方法：[[DL/confusion-matrix|混淆矩阵与分类指标]]、[[DL/likelihood-nll-and-cross-entropy|似然、负对数似然与交叉熵]]、[[Philosophy/falsifiability|可证伪性让城市理论有失败的可能]]。
- 研究与写作：[[Writing/paper-knitting-guide|织毛衣指南 — 从选题到投稿的学术写作方法论]]、[[Data/index|数据与空间分析]]。
