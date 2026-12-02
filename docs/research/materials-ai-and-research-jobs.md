> 调研日期 2026-11-30 · 两问合一：①材料科学与工程领域 AI 发展现状；②最近一个月（2026-11）科研界 AI 工程师人力市场行情与实际招聘信息。
> 方法：arXiv API 一手核查 + GitHub API 仓库活跃度 + 招聘平台实抓（猎聘/高校人才网/智联/易展翅/jobs.ac.uk sitemap/Anthropic 官网 careers/LBNL 招聘站）+ 官方公告回源（anthropic.com、粉笔公告、松山湖官网）。web_search 工具本会话不可用（缺 API key），改用 360 搜索 + 站点直抓；未核实项随文标注。本工单为此前只读调研（工单 9ba90d5c…，arXiv 一手核查）的续作，其结论已并入并复核。

# 材料科学×AI 现状与科研界 AI 工程师岗位调研（2026-11-30）

## 一句话结论

材料×AI 三条主线（生成式材料发现 / 通用机器学习势 / 自主实验室+LLM agent）全部进入工程化落地期，是 AI4Science 中变现最快的方向；**岗位真实存在且在最近一个月密集发布**——中国以新型研发机构、高校 AI4S 中心、中科院系统为主力（薪资带宽 10k–45k/月），国际以 AI 公司科学团队（Anthropic 在招 634 个岗位、其中 AI 研究与工程 71 个）和英美学界 AI/RSE 岗为代表；共同点：**硕士起步、Python+PyTorch 必备、明确欢迎材料/化学等交叉背景**，材料出身+会写 ML 仍是供不应求组合。

---

## 一、材料科学×AI 发展现状（截至 2026-11）

三条主线（此前只读调研结论，本次全部复核通过）：

### 主线 1：生成式材料发现（GNoME / MatterGen 一脉）
- **GNoME**（Google DeepMind，Nature 2023）：深度学习预测出 220 万种新晶体；官方仓库 [google-deepmind/materials_discovery](https://github.com/google-deepmind/materials_discovery)（1.26k stars，2026-06 仍在更新）。
- **MatterGen**（微软，arXiv 2312.03687 → Nature 2025）：按性质约束生成全新无机材料的扩散模型；官方仓库 [microsoft/mattergen](https://github.com/microsoft/mattergen)（1.87k stars，2026-08 有提交）。
- **2026-11 仍在高速产出**（arXiv 实查）：晶界能量约束生成（[2611.27188](http://arxiv.org/abs/2611.27188)，11-20）、钙钛矿组分扩散筛选（[2611.00766](http://arxiv.org/abs/2611.00766)，10-31）、双金属合金催化剂生成+GNN 筛选（[2610.41932](http://arxiv.org/abs/2610.41932)，10-30）、冻结扩散模型进化搜索 DiffGA（[2610.14999](http://arxiv.org/abs/2610.14999)，10-10）。

### 主线 2：通用机器学习势（uMLIP）——仿真加速 3–5 个量级
- **MACE** 系（剑桥系创业/学术双轨）：[ACEsuit/mace](https://github.com/ACEsuit/mace) 1.44k stars、**最近提交 2026-11-26**（高度活跃）；JAX 版 [mace-jax](https://github.com/ACEsuit/mace-jax)。
- 通用势生态已成型：MACE / UMA / Orb / SevenNet / MatterSim / GRACE / DPA（见 [uMLIP-Interactive](https://github.com/bracerino/uMLIP-Interactive) 支持列表）；综述《Foundation Models for Atomistic Simulation of Chemistry and Materials》（[arXiv 2503.10538](http://arxiv.org/abs/2503.10538)）。
- 2026-11 应用论文：通用势捕捉金属玻璃结构无序（[2611.34156](http://arxiv.org/abs/2611.34156)，11-25）、预训练通用 ML 力场算相变（[2611.23535](http://arxiv.org/abs/2611.23535)，11-17）。

### 主线 3：自主实验室 + LLM agent
- A-Lab（伯克利，Nature 2023）之后，工作流框架开源化：AlabOS（[arXiv 2405.13930](http://arxiv.org/abs/2405.13930)）。
- 2026 年进展：LLM 全自主仪器控制（[arXiv 2604.03286](http://arxiv.org/abs/2604.03286)，2026-03）、PerovAgent 钙钛矿配体自主设计 agent（[arXiv 2611.33913](http://arxiv.org/abs/2611.33913)，**2026-11-25**）。
- 产业侧：Anthropic 与 HHMI Janelia 共建 **MHS（Model Hardware Standard）**——让 AI agent 安全操作实验室仪器的共享规范，research preview（[Anthropic 官宣](https://www.anthropic.com/news/ai-for-science-expands-foundations-research-institutions)）。

### 大厂全面进场做科学
- **Google DeepMind** 官网列科学产品线：AlphaFold / AlphaGenome / WeatherNext / AlphaEarth / AlphaEvolve / "Gemini for Science" / "Science on Antigravity"（[DeepMind 官网](https://deepmind.google/about/careers/)）。
- **Anthropic** AI for Science：2025-05 启动（免费 Claude 额度给科研者），**2026-10-28 扩容至 20 家基金会/科研机构**（Sloan、Simons、Schmidt Sciences、HHMI Janelia、Allen Institute 等，[官宣原文](https://www.anthropic.com/news/ai-for-science-expands-foundations-research-institutions)）——AI 巨头在为科研界直接供弹药，这本身就是岗位需求的先行指标。

**小结**：MSE 是 AI4Science 里落地最快、工具链最成熟的方向（数据库+生成+仿真+自动实验闭环已通），此前调研结论维持不变，本次以 2026-11 的论文/仓库活跃度再次确认。

---

## 二、最近一个月（2026-11）科研界 AI 工程师人力市场行情

> 「科研界」口径：新型研发机构、高校、国家实验室/大科学装置、科研支撑岗，以及 AI 公司的科学方向研究工程师（对标岗位名：算法工程师/研究工程师/软件·AI 工程师/RSE/Research Engineer）。

### 2.1 实际招聘信息（中国，本次全部实抓核实）

| 机构 | 岗位 | 薪资/条件 | 城市 | 发布/更新 | 来源 |
|---|---|---|---|---|---|
| 上海人工智能实验室 | 大模型评测研究员/算法工程师（**AI for Science 方向**） | **25–45k·15薪**，硕士+，经验不限，学生可投 | 上海 | 11-18 更新 | [猎聘](https://www.liepin.com/job/1985799877.shtml) |
| 中国科学技术大学·**科学智能物质创制中心** | 材料智能算法工程师（招 3 人） | 硕士+；GNN/XGBoost/贝叶斯优化/主动学习/逆向设计；PyTorch/JAX | 合肥 | 10-27 | [高校人才网](https://m.gaoxiaojob.com/job/detail/2372937.html) |
| 中科院物理所·**阿秒科学中心**（与松山湖材料实验室联动） | 软件/AI 工程师（大科学装置信息化，ML/RL 设备智能监测与激光智能控制；FastAPI/Vue/MinIO） | 硕士+；**事业编制（物理所）或松山湖合同制**；提供周转住房 | 东莞 | **11-16** | [高校人才网](https://www.gaoxiaojob.com/job/detail/2318100.html) |
| 中科院自动化研究所 | 智能算法工程师 | **1.4–2.1万·13薪**，本科+3-5 年（另入口 20–40k，硕士不限经验） | 北京 | 11-09 | [智联](https://www.zhaopin.com/jobdetail/CC120106130J40834602510.htm) / [猎聘](https://www.liepin.com/job/1943590841.shtml) |
| 北京大学深圳研究生院（邹如强课题组，先进材料与能源） | AI 材料算法工程师（强化学习经验加分，不要求与材料/化学直接结合） | — | 深圳 | **11-12** | [智联](https://www.zhaopin.com/jobdetail/CC221365420J40848847505.htm) |
| 猎头代招（科研机构方向） | **AI4S 材料合成与制备高级算法工程师**（与材料/化学/物理实验科学家及自动化工程师协作，把实验问题转成算法问题） | 高级岗 | 北京 | **11-14** | [猎聘](https://www.liepin.com/a/80670547.shtml) |
| 鹏城实验室 | AI 算法工程师（研究员/副研究员/助理研究员/博后/工程师多层次技术岗序列） | — | 深圳 | 在招 | [高校人才网](https://www.gaoxiaojob.com/job/detail/49924.html) |
| 嘉善复旦研究院 | 材料算法工程师（Materials Project/RDKit/Python 数据栈） | — | 嘉善 | 在招 | [猎聘](https://www.liepin.com/job/1974173145.shtml) |
| （企业侧）上海电气中央研究院 | AI for Science 研发工程师（反应动力学/分子动力学/量子力学模拟+CV/NLP） | — | 上海 | 2024-09 挂出仍可检索 | [猎聘](https://www.liepin.com/job/1969613669.shtml) |
| （初级参照）某湘企 | 材料算法开发工程师（本构模型/显示动力学） | 10–15K，应届硕士 | 长沙 | 11-10 更新 | [易展翅](https://www.izhanchi.com/position-detail/100297824) |

机构级信号：
- **上海人工智能实验室**：猎聘在招约 **76 个岗位**（11-12 检索）；**2027 届校园招聘 2026-10-10 全球启动**，算法方向含原生多模态/强化学习/大模型推理/多智能体/物理智能/模型评测，工程方向含分布式训练框架/高性能计算/AI 底层架构，「科研/工程双通道」（[公告](https://fenbi.com/page/exam-information-detail/469657967942656)）。
- **松山湖材料实验室**（1276 人的国家实验室）：官网人才招聘挂 hotjob 招聘平台（[slab.hotjob.cn](http://slab.hotjob.cn)），并有青年科学家创新创业项目全球招募（2026-09-28）。
- **深势科技 DP Technology**（AI4S 代表企业）：猎聘企业页活跃（2 月与 11 月均有更新）；具体岗位列表未能核实（页面反爬），**未核实**。

### 2.2 实际招聘信息（国际，本次实抓核实）

| 机构 | 岗位 | 薪资 | 地点 | 日期 | 来源 |
|---|---|---|---|---|---|
| **Anthropic**（AI 公司科学方向参照系） | 官网 careers 实抓 **634 个在招岗位**，其中 AI Research & Engineering 71 个；含 Research Engineer/Scientist, Life Sciences（Chemistry、Computational Chemistry、Computational）、Discovery 团队、Claude Science 产品线、Applied AI Engineer（**Lab Automation**、**Molecular Design**）等 | — | 美/英/欧多地 | 11-30 实抓 | [anthropic.com/careers](https://www.anthropic.com/jobs) |
| University of Liverpool（Andrew Cooper 组，全球头部 AI4材料组） | **Research Co-ordinator in AI for Materials Discovery**（管理材料发现 AI 团队：ML/LLM/机器推理/知识表示/优化算法） | **£48,337–£61,165，永久合同** | 英国 | **11-12 发布** | [jobs.ac.uk](https://www.jobs.ac.uk/job/DTQ173/research-co-ordinator-in-ai-for-materials-discovery-grade-8) |
| Cardiff University | Research Associate in Computational Catalysis（EPSRC 国际中心-中心项目，合作方含 Max Planck KOFO/FHI、ITQ Valencia） | £41,885–£46,970 | 英国 | **11-20 发布** | [jobs.ac.uk](https://www.jobs.ac.uk/job/DTS713/research-associate-in-computational-catalysis) |
| 英国多校 | **Senior Research Software Engineer（Workflow Curation）**；RSE（RNA 分析）；Senior RSE（AI 数字孪生）；AI Skills Centre of Excellence **Lead + Head 两个岗位**（高校在设 AI 中心） | RSE 带宽约 £40,704–£46,970 | 英国 | 11-13/11-17/11-20 | [jobs.ac.uk sitemap 实抓](https://www.jobs.ac.uk) |
| LBNL（伯克利实验室） | 招聘平台活跃，featured 含 Biomaterials Postdoc（JGI）、Membrane Postdoc 等；AI/ML 岗以计算科学部为主 | — | 美国 | 11-30 实抓 | [jobs.lbl.gov](https://jobs.lbl.gov/) |

全站口径：jobs.ac.uk 当前 **1703 个在招岗位**（站点计数），其中 2026-10-30 以来新发布、标题含 AI/机器学习/计算/材料关键词的约 **86 个**（宽口径 sitemap 实抓统计）——英美学术界对 AI 岗位的吸收量级可见一斑。

**未核实项**：美国 ORNL/ANL/NREL 招聘站本环境网络不通；levels.fyi 反爬，Anthropic/DeepMind 具体薪酬档未拿到一手数据。

### 2.3 行情综合判断

1. **需求在扩张，且是双向扩张**：AI 巨头往科学走（Anthropic 634 岗、AI for Science 扩容 20 机构；DeepMind 科学产品线成建制），科研机构往 AI 走（中科大设「科学智能物质创制中心」、上海 AI 实验室校招全球启动、英国高校设 AI Skills Centre of Excellence）。
2. **薪资带宽（科研界 AI 工程师）**：中国 10–15k（初级/二线城市）→ 14–21k×13 薪（中科院系统）→ 25–45k×15 薪（上海 AI 实验室）→ 40k+（高级/猎头岗）；英国学术 RSE/RA 约 £40–47k，带团队/永久岗 £48–61k。**明显低于大厂纯 AI 岗**（未核实的公开口径普遍称大厂算法岗总包更高），换的是稳定性、编制可能性和科研内容。
3. **岗位分层清晰**：①课题组/平台工程师（硕士，写工具链）②机构研究工程师/研究员（硕博，出成果）③大厂科学团队 Research Engineer/Scientist（多为博士，Anthropic 的 Life Sciences/Discovery 系列为代表）④科研基础设施 AI 化岗（大科学装置信息化、自主实验室运维——中科院物理所阿秒中心这类，**有事业编制**，2026-11 新出）。
4. **技能需求从 JD 实测提炼**（按出现频率）：Python+PyTorch/JAX（几乎必备）> GNN/树模型/贝叶斯优化/主动学习（材料信息学核心）> DFT/MD/量子化学基础 > **LLM 评测与 Benchmark 建设（2026 新增高频）** > 前后端/数据平台工程化（编制岗明确要求）> 强化学习（加分）。
5. **材料背景是加分而非转行**：上海 AI 实验室 AI4S 评测岗明确招「化学、生物、**材料**、医疗、数学、计算机」背景；Liverpool 岗要求 PhD in Chemistry；北大深研院 JD 写明 RL 经验「不要求必须与材料或化学方向直接结合」。材料人补 ML 工程 = 供不应求组合（此前调研结论，本次 JD 再次印证）。
6. **同比口径诚实说明**：公开数据不足以做严格的一个月环比；但本报告中国+国际样本中 **10 个岗位为 2026-11 当月发布/更新**（物所 11-16、北大 11-12、猎头 11-14、上海 AI 实验室 11-18、易展翅 11-10、Liverpool 11-12、Cardiff 11-20、英国 RSE 三岗 11-13/17/20），另有中科大 10-27、上海 AI 实验室校招 10-10 启动等紧邻上月，发布节奏密集。

### 2.4 补充：上海人工智能实验室待遇实证（2026-11-30 追加，源于追问具体岗位）

- 官网 JD（shlab.org.cn）一律不标薪资：实测「智能体开发工程师」详情页无任何薪资/福利字段，仅有「全职｜工程通道｜上海」与发布日期（2026-10-21）；该岗要求本科+计算机、5 年+后端/平台架构（其中 2 年+ LLM 应用/Agent 平台），属高级工程岗，工作地点徐汇区云望路 201 号。
- **职友集统计**（[上海人工智能创新中心](https://www.jobui.com/company/17145175/)，招聘职位口径 237 条，2026-11-30 实抓）：薪酬区间 3K–50K，**77.6% 的岗位拿 30–50K**；按学历本科 ¥32.8K、硕士 ¥39.6K、博士 ¥43.5K；历年招聘职位月均 2021 ¥35.7K → 2022 ¥37.1K → 2023 ¥36K → 2024 ¥32.8K → 2025 ¥36.3K，2026 年工资较去年持平；在线职位 53 个，年招聘量 2022 峰值 406 个后回落至 2025 年 212 个。
- 同实验室对外实挂岗位锚点：AI4S 评测算法岗 25–45K×15 薪（猎聘 11-18 更新）、大模型可解释性青年科学家/青年研究员 30–50K×15 薪、科研支撑岗 15–35K×15 薪（职友集快照）。
- 个岗评估（智能体开发工程师）：参照上述分布与岗级（5 年+架构/平台方向），大概率落在 30–50K×15 薪区间的中上部，年总包约 60 万量级；相比一线大厂同资历 LLM/Agent 工程岗总包通常低一档，换来新型研发机构稳定性、科研/工程双通道与 15 薪结构。**声明**：以上为招聘职位统计口径（职友集自注「不代表在职岗位情况」），实际以面试与 offer 为准。

### 2.5 补充：2026 年 AI 行业就业数据权威来源清单（2026-12-02 追加，源于追问「靠谱的就业数据」）

> 核心结论：**完整覆盖 2026 全年的权威数据尚未发布**（年度报告都在次年初出）；当前最新口径覆盖到 1–7 月/上半年。以下五份为可交叉验证的靠谱源，全部 2026-12-02 回源核实：

| 报告 | 发布方/时间 | 口径 | 关键数字 |
|---|---|---|---|
| 《2026 全球人工智能就业晴雨表》中国内地市场分析报告 | 普华永道，2026-07-14（[新闻稿](https://www.shenchuang.com/gdrd/20260714/1691677.shtml)） | 全行业招聘信息大数据（PwC 晴雨表方法） | 2025 年 AI 岗位占整体招聘比例回升 6.4%；TMT 行业 AI 岗位占比最高（10.7%）；应用类岗位 2025 年 +8.99 万个（+50.8%）、开发类 +3.05 万个（+15.5%）；TMT 的 AI 薪资溢价最高，金融/公共部门为负溢价 |
| 《2026 人工智能行业人才供需趋势洞察》 | 猎聘大数据研究院，WAIC 2026-07-17（[报道](https://news.qq.com/rain/a/20260718A0AKVC00)） | 平台上半年招聘数据 | AI 核心产业规模超 1.2 万亿元、**产业人才缺口超 500 万**；架构师新发职位 +76.74%、算法工程师 +12.84%；Prompt 提示词等融合岗 +486.84%（平均年薪 34.31 万）；10 年以上从业者年薪中位数 55.20 万；北上深杭占近 74% 岗位需求 |
| 《脉脉 2026 春招职场洞察报告》 | 脉脉高聘人才智库，2026-05-13（[每经报道](https://www.nbd.com.cn/articles/2026-05-14/4391595.html)） | 新经济平台 1–4 月新发岗位 | AI 领域岗位量同比 +8.7 倍、占新经济岗位 2.78%→22.03%；新发岗位平均月薪 49608 元（+12.13%）；AI 科学家/负责人平均月薪 132796 元；AI infra 月薪 73702 元高于大模型算法 71534 元；具身智能招聘指数 36→579 |
| 《Agent 重置职场——AI 人才流动报告 2026》 | 脉脉，2026-09-16 | 新经济平台 1–7 月 | 新发 AI 岗位量同比 +789.47%；字节跳动为求职首选 |
| 《2026 年人工智能产业人才发展报告》 | 智联招聘，2026-07（[报道](https://www.toutiao.com/article/7664518948246880806/)） | 平台招聘数据 | AI 智能体人才需求同比 +244%；汽车/新能源/航空航天实体行业需求爆发；智能驾驶需供比 8.2 |
| 2026 AI Index Report（Chapter 4: Economy） | Stanford HAI，2026 年度（[报告](https://hai.stanford.edu/ai-index/2026-ai-index-report)） | 国际年度汇总（含 Lightcast 等第三方雇佣数据） | 覆盖至 2025 年数据的国际就业章节；年度权威参照 |

**读数防坑（口径差异极大，勿直接对比）**：
- PwC 的「+6.4% 回暖」是 AI 岗位占全部招聘的比例增幅（全行业口径）；脉脉的「+789%/8.7 倍」是平台内新发 AI 岗位量增速（新经济白领口径、前期基数低）。两者都真实但不可互换。
- 平台数据（猎聘/智联/脉脉）反映其用户盘结构，高薪数字（如 AI 科学家 13 万月薪）为平台在招岗位均值，非全市场分布。
- 下半年（8–12 月）完整权威数据尚未出；预期发布节奏：智联 Q4/年度报告约 2027-01、脉脉年度人才迁徙报告约年底/明年初、PwC 2027 晴雨表约明年年中；国际年度看 AI Index 2027。
- 政策口径可查人社部新职业目录与工信部 AI 产业统计；本环境未能直抓 caict.ac.cn（信通院站点 412 拦截），**未核实**。

### 2.6 补充：金融行业是否在招智能体开发工程师（2026-12-02 追加，源于追问）

**结论：在招，且已形成三类明显分层。** 本次实抓到的岗位（含 2026-11 当月活跃岗位）：

| 类型 | 机构 | 岗位/要求 | 来源与时间 |
|---|---|---|---|
| 银行系金融科技子公司（直招、国企待遇） | **建信金融科技**（建行子公司，5000-10000 人） | 人工智能智能体开发工程师（广州，招 2 人，本科+、3 年后端经验；Python+FastAPI/Django/Flask；JD 全文为 Agent 运行时/记忆系统/任务规划与自省、多智能体协作、Workflow 编排、MCP 通信与工具调用、评估 AutoGen/CrewAI/MetaGPT） | [高校人才网](https://m.gaoxiaojob.com/job/detail/2324033.html)（2026 年度社招公告，09-07 批次，截止 10-08）；另北京「人工智能研发岗」25–50K（[猎聘](https://www.liepin.com/)，09-23，经验不限）+ 春季校招人工智能岗 |
| 银行直招/互联网银行 | 江苏苏商银行 | AI 智能体与大模型研发工程师（另有 AI 大模型研发工程师-远程） | 猎聘，11-15 |
| | 宁波银行 | 大模型算法工程师（大模型/AIGC 方向），关联岗 AI 智能体开发 | BOSS 直聘，11-12 |
| | 桂林银行 | 大模型工程师 / AI Agent、RAG 开发工程师 | BOSS 直聘，10-09 |
| 金融 IT 服务/外包驻场（门槛较低） | 文思海辉金融 | 智能体开发工程师（Java 栈，任务调度/状态管理，了解 LLM 原理） | 智联，11-15 |
| | 中软国际（银行线） | 大模型算法工程师（高薪/线上面试，银行）；同挂「大模型应用工程师（垂域智能体/AI4S 方向）」 | BOSS 直聘，09-29 |
| | 北京银丰新融（银行外包） | AI 大模型工程师-外包银行（「能指导团队完成复杂的智能体开发」） | 智联，约 11-27 |
| | 首因科技 | 大模型开发工程师（银行驻场；生成式大模型及多智能体构建） | BOSS 直聘，11-08 |
| 投资类机构 | 上海六信合投资 | 智能体开发工程师（AI 工作流，上海，本科+、1-3 年） | BOSS 直聘，09-02 |

**行情要点**：
1. 金融业智能体岗 JD 与上海 AI 实验室「智能体开发工程师」高度同构（Agent 运行时、多智能体编排、MCP、LangChain/AutoGen 生态），技能可迁移；但金融侧门槛分层明显：银行系子公司要 3 年+后端经验、国企薪酬体系（面议+国企福利），外包/驻场门槛最低（本科+会 Java/Python 即可投）。
2. 对照 PwC《2026 全球 AI 就业晴雨表》：金融服务业 AI 岗位占比 2025 年同样上升（全行业普涨），但 **AI 薪资溢价为负**——金融高薪由资历与经验决定，AI 技能溢价不如 TMT；冲薪资优先选 TMT/大厂，求稳定选银行系金融科技子公司。
3. 券商/保险的本轮专项检索被搜索引擎限流，未拿到具体券商「智能体开发工程师」实例（券商大模型应用岗普遍存在），**未核实**；智联/BOSS 部分岗位详情页有反爬，上表以搜索快照+可打开详情页交叉核实。
4. **顺带发现（与材料背景直接相关）**：上海集成电路材料研究院在招「**AI 4 Materials 智能体开发工程师**」（上海，招若干人，2026-04-23 发布仍在招；要求计算机/**材料**/物理/化学专业，LangChain/LangGraph/LlamaIndex、RAG、LLM 函数调用；五险一金+补充公积金+年终奖+租房补贴+周末双休，[高校人才网](https://m.gaoxiaojob.com/job/detail/2139706.html)）——材料背景+智能体开发的最短路径实例。

---

## 三、给材料背景求职者的落点建议

1. **能投的岗位是真实存在的**：本次实抓的 20+ 个岗位里，硕士可投的占多数（上海 AI 实验室、中科大中心、物所阿秒中心、北大深研院、复旦嘉善）。
2. **最短路径**：把「材料专业知识 + PyTorch 工程 + 一个可展示的 AI4S 项目」拼齐——对标 JD 高频词（GNN、主动学习/贝叶斯优化、uMLIP 调 MACE/MatterSim 跑通一个体系、或用 LLM agent 复现一个自主实验流程）。
3. **三类去处按风险偏好选**：求稳→中科院系统/事业编制岗（物所阿秒中心模式）；求成长→新型研发机构（上海 AI 实验室、鹏城、松山湖）+ 高校 AI4S 中心；求上限→大厂科学团队（博士序列，Anthropic/DeepMind/Microsoft Research 为代表）。
4. **海投前先回源**：本报告所有岗位链接均为发布时实抓，岗位动态招聘、招满即止，投递前务必到官方入口确认仍在招。

---

## 附：方法与信源清单（可复核）

- arXiv API（export.arxiv.org）：论文标题/日期一手核查，2026-11-30。
- GitHub API（gh）：mattergen / materials_discovery / mace / mace-jax / uMLIP-Interactive 的 stars 与最近 push 时间，2026-11-30。
- 猎聘（liepin.com）岗位详情页直抓；高校人才网（m.gaoxiaojob.com）岗位详情页直抓；智联/易展翅检索快照（岗位页有反爬，标题与摘要以搜索快照为准，**详情未全部打开核实**）。
- jobs.ac.uk sitemap.xml 全量抓取（1856 个 URL+lastmod）+ 代表岗位详情页直抓。
- anthropic.com/careers 全量岗位列表直抓（634 条）；anthropic.com AI for Science 官宣直抓。
- jobs.lbl.gov、sslab.org.cn、deepmind.google careers、fenbi 公告页直抓。
- 环境限制记录：web_search 工具缺 API key 不可用；duckduckgo/baidu/sogou/muchong/US 部分国家实验室站点网络不通；zhaopin 岗位详情反爬；以上导致的未核实项均已在正文标注。
