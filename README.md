# KBMS — 硬件工程知识库

基于 Obsidian 的个人硬件工程知识管理系统，使用双链（wikilink）与 MOC（Map of Content）组织知识，从基础原理、器件、电路拓扑，到设计方法、应用领域、工程实践、测试调试、项目实践、参考资料、外部文章、AI 工作区、模板与仪表盘。

## 目录结构

| 目录 | 存放什么 | MOC 入口 |
| --- | --- | --- |
| 00_Inbox | 收集箱：未分类的临时笔记 | — |
| 01_Fundamentals | 基础原理：数学工具、物理基础、电路网络、信号系统、动态反馈、半导体物理 | [MOC](01_Fundamentals/00_地图导航/MOC.md) |
| 02_Components | 器件特性：无源器件、分立半导体、集成电路、传感器、光电器件、显示器件、机电与连接器件 | [MOC](02_Components/00_地图导航/MOC.md) |
| 03_Circuit_Topologies | 电路工作机理：电源转换、模拟电路、数字电路、信号调理、保护与隔离、通信接口、时钟与时序、数模混合电路 | [MOC](03_Circuit_Topologies/00_地图导航/MOC.md) |
| 04_Design_Methods | 计算和设计方法：需求与架构、元器件选型、电路计算、电源与热设计、PCB、SI/PI、EMC、WCCA、可靠性、设计优化 | [MOC](04_Design_Methods/00_知识地图/MOC.md) |
| 05_Application_Domains | 行业与应用领域：汽车电子、工业电子、消费电子、通信与网络、计算机硬件、医疗电子、航空航天与国防、能源与电力系统 | [MOC](05_Application_Domains/00_知识地图/MOC.md) |
| 06_Engineering | 工程规范和方法：产品开发、制造工艺、装配封装、质量管理、测试验证、生产测试、供应链、标准合规、工程文档、工程管理 | [MOC](06_Engineering/00_知识地图/MOC.md) |
| 07_Test_and_Debug | 测试和故障诊断：测试仪器、电气测量、示波器技术、电力电子测试、数字接口测试、故障诊断、元器件测试、PCB 调试、EMC 与噪声调试、仿真、调试案例 | [MOC](07_Test_and_Debug/00_知识地图/MOC.md) |
| 08_Projects | 实际项目：电力电子、汽车电子、模拟与数模混合、数字与嵌入式、PCB 与硬件设计、测试调试、仿真、个人学习、可复用设计模块、已完成项目 | [MOC](08_Projects/00_项目地图/MOC.md) |
| 09_References | 原始技术资料：数据手册、应用笔记、参考设计、标准与规范、书籍教材、论文研究、厂商资料、技术文章教程、在线课程、应用案例、研究工具 | [MOC](09_References/00_参考资料地图/MOC.md) |
| 10_External_Articles | 互联网文章与临时资料：待读文章、分类文章、技术社区、新闻动态、已整理文章、历史归档 | [MOC](10_External_Articles/00_文章知识地图/MOC.md) |
| 11_AI_Workspace | AI 处理中间产物：提示词库、工程工作流、硬件工程工具、技术研究、知识处理、实验测试、自动化、编程开发、输出验证、对话归档 | [MOC](11_AI_Workspace/00_AI工作区地图/MOC.md) |
| 12_Templates | 模板库：知识笔记、元器件分析、电路分析、电路设计、工程计算、PCB 与布局、测试调试、项目管理、技术文档、学习课程、AI 研究、可复用检查清单 | [MOC](12_Templates/00_模板地图/MOC.md) |
| 13_Dashboard | 仪表盘：知识库总览、学习/项目进度、参考资料与文章总览、AI 工作区、待办任务、知识复习、最近更新、孤立笔记、失效链接、知识缺口、每周复盘 | [仪表盘总入口](13_Dashboard/仪表盘总入口.md) |

## 各目录的定位

- Fundamentals：解释为什么。
- Components：解释器件是什么、有什么特性。
- Circuit Topologies：解释电路如何工作。
- Design Methods：解释工程上如何设计。
- Application Domains：解释在什么行业与场景中应用。
- Engineering：解释如何把设计变成可制造、可交付的产品。
- Test and Debug：解释如何测量、验证与排查故障。
- Projects：把知识落到实际项目与可复用模块。
- References / External Articles：资料输入与来源管理。
- AI Workspace：用 AI 辅助分析、知识处理与自动化的中间工作区。
- Templates / Dashboard：模板复用、知识维护与复盘巡检。

## 组织约定

- 根目录采用 `NN_Name` 编号形式；二级目录采用 `序号_中文` 命名；最后一级目录与 `.md` 文件名只保留中文、不带序号（专有缩写如 MOSFET、EMC、CAN、BMS 等除外）。
- 每个知识分区在 `00_*地图`（01–03 为 `00_地图导航`）下设有 `MOC.md`，按推荐学习顺序用 Obsidian 双链导航全部笔记。
- 不同目录存在同名笔记时，使用带路径的双链（如 `[[目录/子目录/笔记名|显示名]]`）区分。
- 当前多数笔记为结构占位，随学习与实践逐步补充内容；新内容先进入 `00_Inbox`，整理后再归入对应分区。
