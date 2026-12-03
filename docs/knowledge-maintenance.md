# GIStudio Notes 知识维护规范

## 当前状态

- [done] 元数据、内部链接与 Quartz 构建基线（证据：`npm run check:content` 通过；2026-07-29）
- [done] Awesome Autonomous GeoAI 已拆分并发布（证据：commit `e2b185b`）
- [done] 全站知识架构复核（证据：2026-08-27 审计覆盖 120 个公开页面，孤立页、导航缺口、重复候选和未连接关系候选均为 0；人工决策见 `docs/knowledge-architecture/review.md`）
- [done] arXiv 科学链接与 Trackback 双链接规范（证据：公开页面已改为 `/abs/<id>` + `/tb/<id>`，Pages workflow `34314222372` 发布通过；提交工具继续 POST `/trackback/<id>`；2026-09-09 线上抽检无客户端接口残留，且未重复提交此前 16 条记录）
- [done] 发布并修订降维可视化方法笔记（范围：PCA、t-SNE、UMAP 与 PaCMAP；证据：载荷、主成分方向和样本得分已经区分，PCA 的线性投影边界已经展开；8 条论文记录通过 citation key 自动生成 References，4 个官方文档单独列出；131 个 Markdown 文件审计及 Quartz 5 全量构建通过；Pages workflow `34336834059` 成功；2026-09-09 线上抽检确认参考文献表、论文链接与 KaTeX 公式可见）
- [done] 发布 Riemannian Metric Matching 结构化精读（范围：条件 CDC、低秩实现、实验边界、与降维方法的关系及 arXiv v1 符号校读；证据：公开内容审计与中文学术行文检查无问题，132 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；Pages workflow `34489559830` 成功；2026-09-10 线上抽检返回 HTTP 200，标题、KaTeX 公式、arXiv 双链接与自动生成的 References 可见；针对 arXiv:2606.14334 的单篇 Trackback 提交返回错误码 0，已进入 arXiv 审核流程，不等同于已公开展示）
- [done] 完成 Scaling Monosemanticity 本地结构化解读（范围：稀疏自编码器目标、规模实验、特征验证、行为干预、方法比较与未解决问题；证据：公开内容严格审计和中文学术行文检查无问题，133 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建，生成页包含 KaTeX、4 条自动参考文献及 arXiv 双链接；2026-09-12；本次请求未包含发布，未推送）
- [done] 发布 XPlant 1.0 项目解析（范围：Rhino 中的 Grasshopper 组件插件定位、61 个组件分类、参数化种植流程、GIS 与 HEC-RAS 分工、邻近工具及当前开发状态；证据：公开内容严格审计和中文学术行文检查无问题，133 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；内容提交 `33e2f3a`，Pages workflow `34759117217` 成功；2026-09-13 线上抽检返回 HTTP 200，标题、“61 个组件”和 Grasshopper 平台关系可见）
- [done] 新增“每周推书”入口与首期《场景》选读推荐（范围：书目核验、阅读理由、核心问题、阅读路线和空间决定论提醒；证据：新增页通过公开内容严格审计与中文公共行文检查，135 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；2026-09-13；本次请求未包含发布，未推送）
- [done] 发布 Gander 全模态交互智能体技术解读（范围：小脑与大脑的分层架构、一秒流式 chunk、交互数据、8% 抢话率的准确含义、任务准确率和音视频理解回退；证据：公开内容严格审计与中文学术行文检查无问题，134 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；内容提交 `a79db4c`，Pages workflow `34811625788` 成功；2026-09-14 线上抽检返回 HTTP 200，标题、指标解释、数据集尚未开放说明、arXiv 双链接与自动参考文献可见）
- [done] 发布 Agentero 开源论文阅读工作台调研（范围：本地 Vault 与 Catalog、PDF 和视觉批注、ACP 与 MCP 分工、Zotero Connector、遥测、同类工具比较及安全试用方案；证据：已删除个人工作流、私人路径和内部研究信息，公开内容严格审计与中文学术行文检查均无问题，135 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；内容提交 `9fd4707`，Pages workflow `34815188639` 成功；2026-09-14 线上抽检返回 HTTP 200，标题、“本地优先具体意味着什么”和安全试用方案可见）
- [done] 发布 BenchCAD 参数化 CAD 基准解读（范围：17,900 个可执行零件程序、四类任务、体素 IoU 与编辑归一化指标、论文结果、当前评分器差异、公开真值风险及模型代码执行安全；证据：依据 arXiv v2 全文、官方网站、数据集及代码提交 `52087ef4b08811c21c09b8b16d0ae36c70844865` 核验，公开内容严格审计与中文学术行文检查均无问题，136 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；内容提交 `7938d81`，Pages workflow `34822403870` 成功；2026-09-14 线上抽检返回 HTTP 200，标题、公式、参考文献与 Trackback 双链接可见，单篇 Trackback 已提交 arXiv 审核）
- [done] 发布 Windows Developer Config 项目解读（范围：整机配置、WSL Comfort、单语言 Workload、WinGet 与 DSC 机制、签名链、CI 覆盖及破坏性卸载边界；证据：依据 Microsoft 仓库提交 `06200f0819136c528e09533e3c8afac7e5f46ed7`、夜间 CI `36391406880` 与 Microsoft Learn 文档核验，公开内容扫描无错误且命名假阳性经人工复核，技术行文检查通过，141 个 Markdown 文件与 15 个资源通过 Quartz 5 全量构建；内容提交 `7b04892`，Pages workflow `36508219410` 成功；2026-09-29 线上抽检返回 HTTP 200，标题、源码快照与“幂等不等于无风险”段落可见）
- [done] 整理“端到端”共享术语页（范围：AI、加密、测试与业务流程中的两端、责任边界和常见误解；证据：公开内容严格审计与中文技术行文检查无问题，142 个 Markdown 文件与 15 个资源通过 Node 22.16.0 下的 Quartz 5 全量构建，生成页标题、术语表回链与外部来源链接可见；2026-09-29；本次请求未包含发布，未推送）
- [blocked] 核实 Gander 的 arXiv Trackback 提交状态（原因：单篇客户端提交先遇到连接超时，随后一次系统 HTTP 请求没有返回可验证的响应；为避免重复提交，未继续重试；解阻条件：arXiv 返回明确客户端响应，或 Trackback 记录页出现该条目；下一动作：先检查 `/tb/2609.08977`，确认需要重试后使用单篇筛选参数）
- [plan] 定期复查时效性内容（触发：季度维护或上游更新；下一动作：运行内容审计并检查 `verified_at`）

## NSFC 科研基金专题

- [done] 发布 `/nsfc/` 科研基金专题（2026-10-08；范围：专题首页、基金入门、申请流程、博士训练、选题和申请书写作，共六页；政策依据为 2026 年基金委指南、问答、管理办法及高校试点通知，训练建议与官方要求分别表述；证据：公开内容扫描无错误，英文 Foundation 命中 NDA 子串的名称假阳性已人工排除；六页中文教学行文检查通过，161 个 Markdown 文件与 15 个资源通过 Node 22.16.0 下的 Quartz 5 全量检查；内容提交 `9059560` 已推送至 `origin/v5`，对应 Pages workflow `37722954701` 成功；六个正式页面与站点首页、写作索引均返回 HTTP 200，标题、独有正文、首页三列表格及五个专题链接已在线核对；仓库原有 `.gitignore` 和站点首页引言改动保持未提交）

## Harness² 论文解读

- [done] 发布 Harness² 深度解读与 RSI 比较（2026-10-19；依据 arXiv `2610.14224v1` 全文 37 页、官方项目主页及源码提交 `1cfe254e8d25b15f37048c3730134686abe60335`；分析与核验见 `docs/readings/harness2-2026-evidence.md`；公开内容严格扫描与中文教学行文检查通过，171 个 Markdown 文件和 21 个资源通过 Quartz 5 全量检查；内容提交 `4b73453` 已推送至 `origin/v5`，对应 Pages workflow `39228480249` 成功；正式页面 `/ai/llm/harness2-recursive-agent-harnessing-and-rsi` 与 LLM 索引返回 HTTP 200，标题、正文、4 条自动参考文献、4 组 arXiv 双链接、2 个展示公式和 4 张表已在线核对；没有重跑基准或提交通知到 arXiv，原有三项工作树改动保持原状）

## 《城市，地域，星球》书目导读

- [done] 发布《城市，地域，星球》导读（2026-10-19；范围：正式书目核验、批判城市理论、尺度重组、新自由主义化、星球城市化和阅读路线；接入阅读与哲学专题导航；来源与冲突处理见 `docs/readings/city-territory-planet/source-map.md`；正文明确未逐章核读全书，研究应用与来源主张分别表述；公开内容扫描与中文教学行文检查通过，阅读索引既有书目名称的扫描假阳性经人工复核，172 个 Markdown 文件和 21 个资源通过全量构建；内容提交 `ce098fc` 已推送至 `origin/v5`，匹配 Pages workflow `39234568516` 成功；正式页面 `/reading/city-territory-planet-critical-urban-theory` 与两个专题索引均返回 HTTP 200，标题、正文、书目表、6 条自动参考文献及导航已在线核对；原有三项工作树改动保持原状）

## UTL 实验室介绍

- [done] 发布 UTL 实验室介绍（2026-10-19；范围：实验室定位、组织关系、11 位芝加哥大学研究人员与 12 位外部研究伙伴、代表项目和学习入口；已按当前官网将 Swarnabh Ghosh 更新为芝加哥博士后，来源与时效边界见 `docs/readings/urban-theory-lab/source-map.md`；公开边界与中文教学行文检查通过，173 个 Markdown 文件和 21 个资源通过 Node 22.16.0 下的全量构建；内容提交 `ec84dc4` 已推送至 `origin/v5`，匹配 Pages workflow `39255242006` 成功；正式页 `/reading/urban-theory-lab`、书目导读及阅读与哲学索引均返回 HTTP 200，实际正文中的三张表、23 位成员、Ghosh 博士后身份、3 条参考文献与双向链接已在线核对；原有三项无关工作树改动保持原状）

## 能源政策工具概念笔记

- [done] 发布命令与控制政策、财政政策的概念比较（2026-10-20；范围：标准类型、碳税、补贴、教学算例、排放交易边界及政策组合；交付页 `content/Sustainability/energy-policy-instruments.md`，关联可持续发展、SDG 7 与 SDG 13；六项官方来源与验收表见 `docs/readings/energy-policy-instruments/source-map.md`；四页公开边界扫描与新页中文教学行文检查通过，174 个 Markdown 文件和 21 个资源通过全量检查；内容提交 `a503d36` 已推送至 `origin/v5`，匹配 Pages 工作流 `39386479677` 成功；正式笔记及三处索引均返回 HTTP 200，实际正文中的 2 张表、5 条自动参考文献、13 处引用、SPM 官方链接与三处导航已在线核对；原有三项无关工作树改动保持原状）

## 轨迹数据乒乓效应

- [done] 发布轨迹数据的乒乓效应概念笔记（2026-10-20；范围：小区振荡、教学算例、表观速度、城市出行指标影响、真实往返与 GPS 漂移边界、识别和清洗；交付页 `content/Data/trajectory-ping-pong-effect.md`，关联数据索引与四阶段模型；五项来源及验收见 `docs/readings/trajectory-ping-pong-effect/source-map.md`；三页公开边界与新页中文教学行文检查通过，175 个 Markdown 文件和 21 个资源通过全量检查；内容提交 `dc1799f` 已推送，匹配 Pages 工作流 `39413346059` 成功；正式页、数据索引及四阶段模型均返回 HTTP 200，实际正文中的教学算例、2 张表、1 个展示公式、3 条自动参考文献、6 处引用及导航互链已在线核对；原有三项无关改动保持原状）

## SGNS 与词向量专题

- [done] 发布 7 页词向量专题（2026-10-22；范围：阅读导航、SGNS、负采样与 NCE、PMI 与矩阵分解、GloVe、fastText、图随机游走嵌入；接入 DL、Graph 与 LLM 索引；10 篇原始论文与验收见 `docs/readings/sgns-and-embeddings/source-map.md`；公开边界、中文教学行文、数值计算和桌面抽检通过，182 个 Markdown 与 21 个资源通过全量检查；内容提交 `e478b03` 已推送，匹配 Pages 工作流 `39707312881` 成功；7 个新页及 3 个索引均返回 HTTP 200，实际正文中的 13 条自动文献条目、22 处引用、9 张表、19 个展示公式、CPC 双链接与专题导航已在线核对；原有三项无关改动保持原状）

## Transformer 位置编码

- [done] 发布 Transformer 位置编码笔记（2026-10-22；范围：置换等变、正余弦与可学习绝对编码、Shaw、T5、ALiBi、RoPE、注入流程及外推边界；8 篇论文及官方实现的来源、数值检查与验收见 `docs/readings/transformer-positional-encoding/source-map.md`；公开、中文、数学、生成 HTML 与桌面抽检通过，183 个 Markdown 与 21 个资源通过全量检查；内容提交 `c2b1d60` 已推送，匹配 Pages 工作流 `39740661751` 成功；正式正文、LLM 索引及词向量专题均返回 HTTP 200，实际正文中的 8 条自动参考文献、10 处引用、3 张表、11 个展示公式、两组 arXiv 双链接与专题互链已在线核对；此前待同步的 SGNS 验收记录 `5e1bd40` 已同步，原有三项无关改动保持原状）

## Slurm 资源与作业管理

- [done] 发布 Slurm 渐进学习笔记（2026-10-23；范围：架构、分配与执行、CPU 资源形状、批处理、交互式作业、排队排错、GPU 与数组；来源与验收见 `docs/readings/slurm-workload-manager/source-map.md`；公开边界、中文行文、7 个 Bash 区块语法及本地 Python 算例核对通过，184 个 Markdown 与 21 个资源通过 Node 22.16.0 下的全量检查；内容提交 `0c0bd9b` 已推送，匹配 Pages 工作流 `39887373523` 成功；正文及开发索引均返回 HTTP 200，实际标题、13 条文献、15 处引用、4 张表、8 个代码区块与导航已在线核对；不访问私人集群或提交真实作业，原有三项无关改动保留）

## 视觉模型发展专题

- [done] 发布公开视觉模型专题（2026-10-26；12 篇正文、1 个首页、24 幅原创 SVG；范围包含历史、理论、CNN、密集预测、ViT、patch 与动态分辨率、CLIP/SigLIP、自监督、视觉塔、视频、系统及 2026 年近期模型；完成审计见 `docs/readings/vision-models/plan.md`，来源及验收见同目录 `source-map.md`；197 个 Markdown、45 个资源通过全量构建；内容提交 `9fed65c` 已推送，匹配 Pages 工作流 `40259736900` 成功，13 个专题页、3 个主题入口、24 图通过线上 HTTP/内容检查，68 条逐页文献、16 个展示公式及全部正文内链已核对；未读取私人研究，原有三项无关改动保留）

## 全站写作审读

- [done] 2026-10-28 全站审读及剩余问题专项修复：原 197 页中审读 188 页，Awesome GeoAI 的 9 页按用户要求保持原样；首轮 77 页、本轮进一步核验和修订 40 页，合计 109 个不同页面。SDG 全部 18 页、开发安全、空间数据、AI 与阅读写作的依据及测试见 [审读汇总](writing-audit/2026-10-28-summary.md)和其中的专项记录。Node 22.16.0 下 `npm run check:content` 通过，覆盖当前 198 个 Markdown 和 45 个资源；有限测试与未取得全文等证据边界已分别记录。用户已授权本批推送发布，部署版本与结果由对应 [Pages 工作流](https://github.com/GIStudio/GIStudioNote/actions/workflows/deploy.yml)及线上正文核验确认。Urban Dictionary 为先前独立交付，用户原有三项改动不纳入本批。

## CartoGuophy 制图作品导览

- [done] 发布 CartoGuophy 作品与知识导览（2026-10-28；五组作品覆盖视觉层级、多变量符号、空间聚合、气候图表、LEGO 地形和轨迹表达；来源与范围见 `docs/readings/cartoguophy/source-map.md`）。两页公开边界检查及中文行文检查通过，Node 22.16.0 下 199 个 Markdown 与 45 个资源通过 `npm run check:content`；内容提交 `b4dfdf4` 已推送，匹配 Pages `40717874270` 成功，正式页 `/data/cartoguophy-cartographic-design` HTTP 200，标题与独有正文已核对。未转载地图文件、复现原作或扩展到其他维护任务，原有三项工作树改动保持原状。

## Ontology Playground 与城市科学本体分析

- [done] 发布工具／知识资源解析及城市科学本体分析两篇笔记（2026-11-01；公开来源与固定上游版本见 `docs/readings/ontology-and-urban-science/source-map.md`）。以虚构的旧校舍转图书馆情境解释对象、关系、制度、时间、边界、观测和八类教学模型；未读取或写入个人研究方向。公开边界与中文行文检查通过，Node 22.16.0 下201个Markdown和45个资源通过全量检查。内容提交 `7ae5851` 已推送，匹配 Pages `41281767281` 成功；两篇正文及三处索引／回链共5个URL均HTTP 200，实际正文中的4张表、1条自动论文条目与来源链接已核对。未安装上游、实测交互、连接外部账户或执行嵌入脚本，原有三项无关改动保留。
- [done] 发布城市科学本体交互图谱（2026-11-01）：8 类、48 个类属性、10 种关系；官方部件嵌入原分析文章，提供文本模型、JSON、两种 RDF/XML 和官方设计器编辑入口。7 项定向测试、官方格式／分享校验、XML 解析、公开边界、中文行文及全站检查通过（201 个 Markdown、50 个资源）；内容提交 `cf27f8b` 已推送，匹配 Pages `41283400910` 成功。两篇正文及5个静态文件共7个URL均HTTP 200，iframe、HTML/JSON/RDF 媒体类型和线上文件内容已核对；未做浏览器交互验收，界面由用户手动检查。仅含公共教学定义，无个人研究方向；原有三项无关改动保留。实现及更新方法见同一 `source-map.md` 的“交互图谱扩展”。

## English Accent Coach 项目介绍

- [done] 整理英语语音听辨工具（2026-11-05）：`content/tools/english-accent-coach.md`，接入工具索引，区分听辨成绩、未练材料的迁移与发音自检。依据官方页面、早期 EAC 实验与两篇方法元分析，见 `docs/readings/english-accent-coach/source-map.md`。公开内容与中文科普检查无提醒；Node 22.16.0 下 202 个 Markdown 文件、50 个资源通过全站检查，生成页包含三条研究参考文献与工具导航。发布结果以该内容提交对应的 Pages 工作流及[正式页面](https://notes.gistudio.xyz/tools/english-accent-coach)核验为准。

## 岭回归双篇

- [done] 整理并构建岭回归数学篇与机器学习篇（2026-11-06）：从相关特征的闭式解、谱收缩与 MAP，到偏差—方差、折内标准化选参和 L2 模型对照。两篇互链，接入数学基础与 AI 索引的机器学习小节；依据与算例复算见 `docs/readings/ridge-regression/source-map.md`。两篇中文科普检查和全站构建通过（204 个 Markdown、50 个资源）；发布结果以对应 Pages 工作流及两篇正式页面核验为准。

## GCNII 论文图解

- [done] 整理 GCNII（2026-11-06）：`content/Graph/gcnii-deep-graph-convolution.md`，接入图学习索引；区分传播极限、初始残差和通道恒等项，解释表 3 的深度结果与图 2 消融。正式版 PDF 和两张裁切留作本地阅读；站点收录原创结构图和按表 3 重绘的曲线。来源及可复用图件入口见 `docs/readings/gcnii/source-map.md`。发布结果以该提交对应的 Pages 工作流及[正式正文](https://notes.gistudio.xyz/graph/gcnii-deep-graph-convolution)为准。
- [done] 补充 16/64 层问题（2026-11-06）：对照原文表 1–3、补充表 6–7 与准确率消融，区分峰值观察、可能解释和表示层诊断；新增按度缩放的稳态投影残差示例，未重训模型。图件和文章 URL 保持不变。

## RMSE 与 R²

- [done] 整理回归评价指标笔记（2026-11-08）：`content/AI/rmse-and-r-squared.md`，接入 AI 索引的机器学习小节。复算两组房价算例，并以 scikit-learn 回归指标指南和《Forecasting: Principles and Practice》第三版拟合优度小节核对定义及适用条件；均值基准与恒定目标的实现另链接官方 API 文档。发布结果以对应 Pages 工作流及[正式正文](https://notes.gistudio.xyz/ai/rmse-and-r-squared)核验为准。

## 潜空间的维度、范围与精度

- [done] 发布潜空间科普笔记（2026-11-09）：`content/AI/GenAI/latent-space-dimensions.md`，接入生成式 AI 索引；以 VAE、GAN 与潜空间扩散模型区分维度、数值范围与浮点精度，把 ImageNet 内在维度改为 26–43 的区间估计，并补充 SDXL VAE 的 float16 边界。来源与验收见 `docs/readings/latent-space-dimensions/source-map.md`。公开边界、中文行文与数值复算通过；内容提交 `07158c8` 已推送，匹配 Pages 工作流 `42592556778` 成功；[正式页](https://notes.gistudio.xyz/ai/genai/latent-space-dimensions)与生成式 AI 索引均返回 HTTP 200，实际正文中的 3 张表、14 条自动参考文献、28 处公式渲染、26–43 区间与索引互链已在线核对；原有三项无关改动保持原状。

## 降维方法地图

- [done] 整理降维方法笔记（2026-11-11）：`content/DL/dimensionality-reduction-methods.md`，按特征选择/特征投影、监督/无监督、线性/非线性组织 Encord 清单中的方法，补入 Isomap、LLE 与 kernel LDA，并修正 Sequential NMF、GDA、GAN 与自编码器等表述；新增 8 张原创 SVG 图与可复现脚本 `scripts/generate_dimred_method_figures.py`，接入深度学习索引并与降维可视化笔记互链。来源、图示设置与复算见 `docs/readings/dimensionality-reduction-methods/source-map.md`。公开边界与内容审计通过，`npm run check:content` 在 208 个 Markdown、68 个资源上通过；内容提交 `df5533c` 已推送至 `v5`，匹配 Pages 工作流 `43043996656` 成功；[正式页](https://notes.gistudio.xyz/dl/dimensionality-reduction-methods)与深度学习索引均返回 HTTP 200，实际正文中的标题、8 张图、28 条自动参考文献与 73 处公式渲染已在线核对，索引与降维可视化笔记的双向链接可见；原有三项无关工作树改动（`.gitignore`、`content/index.md`、`.zcodeignore`）保持原状。

## OpenAQ 空气质量数据

- [done] 整理 OpenAQ 使用笔记（2026-11-11）：`content/Data/openaq-air-quality-data.md`，把它定位为聚合平台而非监测网络或 AQI 来源，按收录标准、location/sensor/measurement 结构、区间结束的时间语义、Explorer/API/S3 三条取数路径、逐站点许可、覆盖与代表性限制组织；在 `content/Data/index.md` 新增「数据源与开放数据」一节。文档类引用改为指向具体文档页的行内链接，自动参考文献只保留两篇传感器评估论文与 2024/2025 两份 OpenAQ 材料。来源、差异与边界见 `docs/readings/openaq-air-quality-data/source-map.md`。公开边界与内容审计通过（209 个 Markdown、68 个资源），`npm run check:content` 通过；内容提交 `c01e91e` 已推送至 `v5`，匹配 Pages 工作流 `43051436455` 成功；[正式页](https://notes.gistudio.xyz/data/openaq-air-quality-data)与数据索引均返回 HTTP 200，实际正文中的 2 张表、1 段 JSON 示例与 4 条自动参考文献已在线核对，无 `n.d.-*` 引用；原有三项无关工作树改动（`.gitignore`、`content/index.md`、`.zcodeignore`）保持原状。

## 信息熵与可逆变换

- [done] 整理信息论短文（2026-11-12）：`content/Math/information-entropy-and-reversible-transforms.md`，把「无损变换是否等于信息等价」拆成信息量、表征、使用成本三层；用双射熵不变、$H(a\mid b,k)=0$ 与完美保密说明加密，用 RFC 4648 的 24 比特换 4 字符与「不增加熵」说明 Base64，并把「模型学 Base64 潜空间是模糊层」改写为可检验的假设。附 `scripts/check_entropy_invariance.py` 复算零阶经验熵，接入数学索引新增的「信息与编码」小节。来源、复算与边界见 `docs/readings/information-entropy-reversible-transforms/source-map.md`。公开边界与内容审计通过（210 个 Markdown、68 个资源），`npm run check:content` 通过；内容提交 `8844305` 已推送至 `v5`，匹配 Pages 工作流 `43154193422` 成功；[正式页](https://notes.gistudio.xyz/math/information-entropy-and-reversible-transforms)与数学索引均返回 HTTP 200，实际正文中的 3 张表、73 处公式与 3 条自动参考文献已在线核对，无 KaTeX 错误；原有三项无关工作树改动（`.gitignore`、`content/index.md`、`.zcodeignore`）保持原状。

- [done] 改写为故事线开头（2026-11-12）：上面那篇的初版从「换成你的例子」直接跳进加密推导，例子与论证脱节。改写后以一段 30 字节站点 JSON 与它 40 字符的 Base64 并置开场，三个问题挂在同一次提问上，按信息量 → 表征 → 模型的顺序回答，结尾回到同一对字符串；同步更新标题与来源页的叙事说明。改写提交 `f5126ac` 已推送至 `v5`，Pages 工作流 `43192184070` 成功；[正式页](https://notes.gistudio.xyz/math/information-entropy-and-reversible-transforms)返回 HTTP 200，两段代码块、3 张表、3 条参考文献与公式均在线核对通过。

## XGBoost 与 SHAP

- [done] 整理 XGBoost 可解释性笔记（2026-11-15）：`content/AI/xgboost-and-shap.md`，以「整体重要回答不了这一条为什么」为主线，讲加法树结构、Shapley 三条性质与 Tree SHAP 的多项式算法，给出带可加性自检的最小流程、四类图的用途，并把正负号、绝对值与业务价值拆成三个维度；补充相关特征分摊、概率空间与 log-odds 的区别等参考资料未覆盖的陷阱。附 `scripts/check_shap_xgboost.py` 复算可加性误差、gain 与平均绝对 SHAP 的排序差异、重复特征归因与概率输出限制，接入 AI 索引的机器学习小节。来源、复算与边界见 `docs/readings/xgboost-shap/source-map.md`。公开边界与内容审计通过（211 个 Markdown、68 个资源），`npm run check:content` 通过；内容提交 `85907f5` 已推送至 `v5`，匹配 Pages 工作流 `43729986590` 成功；[正式页](https://notes.gistudio.xyz/ai/xgboost-and-shap)与 AI 索引均返回 HTTP 200，实际正文中的 4 张表、2 段代码与 3 条自动参考文献已在线核对；原有三项无关工作树改动（`.gitignore`、`content/index.md`、`.zcodeignore`）保持原状。

## 表征学习专题

- [done] 整理表征学习专题（2026-11-17）：在生成式 AI 板块新增一个索引、六篇相互承接的正文；从编码、词元、嵌入和逐层激活，讲到读出、微调、LoRA 和潜空间生成，接入生成式 AI 与深度学习索引。问题覆盖与一手来源定位见 [来源表](readings/representation-learning/source-map.md)。发布结果以对应 Pages 工作流及[专题首页](https://notes.gistudio.xyz/ai/genai/representation-learning/)核验为准。
- [done] 将入口改写为可独立阅读的表征学习长文（2026-11-18）：原网址保留，基础表征和前向计算并入主文；以别名接续两篇旧网址。新增权重绑定的双梯度推导，其他独立文章保留具体实现与评价细节。叙事范围及资料定位见同一来源表。
- [done] 重写主文讲法（2026-11-18）：先说明表征，再用同一个 `bank` 在不同前文中的变化贯穿查表、隐藏状态、输出头、训练和迁移。把矩阵推导与探针对照留在独立文章；保留主文网址、旧址别名与被引用的小节锚点。

- [done] 补充表征与密度、SimCLR 两篇（2026-11-30）：用蘸酱区间概率与猫狗视图配对分别解释两个问题，区分投影头和编码器、增强一致性与信息可读性；互链并接入原长文。来源与数值见[专题来源表](readings/representation-learning/source-map.md)。

## City2Graph 项目介绍

- [done] 整理 City2Graph（2026-11-18）：比较街区共边与 15 分钟可达，说明四类构图、元路径、图格式转换及利物浦案例。资料核验见 [来源表](readings/city2graph/source-map.md)，正式文章接入图学习与城市计算板块。

## 术语表补充

- [done] 补充 arm 词条（2026-11-19）：`content/Glossary/arm.md`，区分多臂老虎机中的策略臂与实验设计中的实验组，补上 UCB 的直觉、代码示例、多重比较风险，并把「一次只改一个变量」改写为单因素与因子设计的取舍；接入术语表的人工智能小节。公开边界脚本 0 错误（术语表索引有 2 处既有的 `Foundation` 误报），`npm run check:content` 通过（219 个 Markdown、969 个文件）；提交 `abdafc6c` 已推送至 `v5`，Pages 工作流 `44509578720` 成功；[正式页](https://notes.gistudio.xyz/glossary/arm)与[术语表](https://notes.gistudio.xyz/glossary/)均返回 HTTP 200，2 张表、1 段代码与两条外部链接已在线核对。

## Jev 并行推理

- [done] 整理同状态多题与多状态批推理（2026-12-03）：区分输入复用、请求并发和省去逐词解码，核对官方单文档测试的串行基线。正文接入大语言模型索引，见[来源表](readings/jev-shared-state/source-map.md)。

## 公开页面的最小元数据

每个 `content/` 下的公开 Markdown 页面必须包含：

```yaml
---
title: 页面标题
description: 一句话说明页面解决什么问题
tags:
  - 主题标签
  - 内容类型标签
---
```

约束：

- `title`、`description`、`tags` 必填。
- 标签保持 2–8 个；技术缩写使用 `AI`、`GeoAI`、`GIS`、`LLM`、`RL`、`NER`、`NVM`。
- `draft: true` 仅用于不应发布的页面；不写冗余的 `draft: false`。
- 页面改名或合并时，用 `aliases` 保留旧路径。
- 单一外部来源可写 `source`；仓库快照同时写 `source_commit`。
- 多来源知识综合可写 `verified_at`，正文中仍需列出实际来源。
- 不手工维护 `created` 或 `modified`；Quartz 从 Git 历史生成。

## 内容边界

- 外部事实与个人判断必须可区分。
- 论文、项目和版本信息优先链接论文页、官方文档或官方仓库。
- 预印本应明确标记为预印本，不写成已同行评审结论。
- 尚未创建的概念页使用普通文本或明确的待扩展清单，不制造幽灵 wikilink。
- 重复页面合并到一个权威页面，旧路径通过 alias 继续可访问。

## arXiv 双链接与 Trackback

可见正文中的 arXiv 论文必须同时承担科学引用和 Trackback 状态查询两个职责。论文标题或编号首先链接到 `https://arxiv.org/abs/<id>`；紧接其后，再提供可在普通浏览器中打开的 `https://arxiv.org/tb/<id>`，例如：

```markdown
[论文标题](https://arxiv.org/abs/2604.19747) · [Trackback 记录](https://arxiv.org/tb/2604.19747)
```

正式出版版本存在时，DOI 或出版方页面仍是主要出版记录；arXiv 摘要页用于标明预印本版本。`/tb/<id>` 是读者可访问的 Trackback 记录页，不能替代 citation key、DOI 或摘要页。`/trackback/<id>` 则是 Trackback 客户端的 POST 提交接口，不支持普通浏览器访问，也不得写成公开 Markdown 链接。arXiv 只对 `/abs/<id>` 提供自动发现，并会审核 Trackback 后再决定是否公开显示；具体限制见 [arXiv Trackbacks 官方说明](https://info.arxiv.org/help/trackback.html)。

Trackback 必须在相关页面已经公开上线后提交。完整构建会生成可发送目标；默认命令只列出目标，不产生外部写入：

```bash
npm run trackback:arxiv
npm run trackback:arxiv -- --send
```

第二条命令会先确认正式站点仍包含对应的科学链接和 Trackback 记录页链接，再向 `/trackback/<id>` POST 提交。成功响应只表示进入 arXiv 的审核流程，不表示 Trackback 已经公开显示；不要因未立即显示而重复提交。

新页面只提交对应的单篇记录，避免重复发送其他已处理条目：

```bash
npm run trackback:arxiv -- --arxiv-id ARXIV_ID
npm run trackback:arxiv -- --send --arxiv-id ARXIV_ID
```

第一条命令应只列出预期页面与编号。编号不存在或页面未形成双链接时，命令会退出并阻止发送。

## 维护命令

```bash
source ~/.nvm/nvm.sh
nvm use
npm run audit:content
npm run audit:knowledge -- --write
npm run check:content
npm run trackback:arxiv
```

`audit:content` 检查元数据、标签、空正文、重复路径和内部链接。`check:content`
在审计后运行 TypeScript 检查和 Quartz 全量构建。`trackback:arxiv` 默认只从生成页面列出成对出现的 arXiv 科学链接与 Trackback 记录页链接。

`audit:knowledge` 生成页面清单，并把孤立页、索引缺口、疑似重叠、未显式关联和词典候选写入 `docs/knowledge-architecture/`。这些结果用于人工复核，不能直接授权移动、合并或删除页面。

## 状态流转

- `[plan] -> [doing] -> [done]`
- `[plan] -> [blocked] -> [doing]`
- `[plan] -> [drop]`

同时最多维护三个 `[doing]` 项；每个阻塞项必须写清解阻条件。
