
# GT-Workflow-Course-2025: 生成式思维与知识工作流实战

![Duration](https://img.shields.io/badge/Duration-2%20Weeks-orange) ![Mode](https://img.shields.io/badge/Mode-Team%20Learning-blue) ![Stack](https://img.shields.io/badge/Tech-CherryStudio%20%7C%20ModelScope%20%7C%20MCP-violet) ![License](https://img.shields.io/badge/License-CC--BY--4.0-green)

> **面向未来的知识工作者特训营：从“单兵作战”到“人机团队”。**
>
> 欢迎来到 **GT-Workflow-Course-2025**。这不是一门被动听讲的课程，而是一场为期 **2周** 的黑客松式自主学习之旅。在这里，你将与队友并肩作战，通过开源协作的方式，重构你的思维模式，打造自动化的知识工作流。

---

##  1. 课程时间轴

本课程分为两个阶段，每个阶段包含若干里程碑（Milestones）。

### 第一周: 思维重构与结构化

*目标：掌握结构化输入与生成式推理。*

| 时间          | 模块      | 核心任务 (Key Tasks)                                     | 交付物 (Deliverables)                     |
| :---------- | :------ | :--------------------------------------------------- | :------------------------------------- |
| **Day 1-2** | M01-M02 | **思维转变**<br>组建团队，定义团队的知识工作流图谱。                       | 📄 `Workflow-Diagram.png` (工作流可视化图)    |
| **Day 3-4** | M03     | **结构化输入**<br>配置 Obsidian，将非结构化资料转化为 Markdown/Canvas。 | 📝 `Structured-Note.md` (Obsidian 笔记包) |
| **Day 5-7** | M04     | **生成与迭代**<br>使用Qwen/DeepSeek进行模型竞技，记录 Prompt 迭代过程。   | 📊 `Prompt-Log.md` (迭代日志对比表)           |

### 第二周: 资产沉淀与自动化

*目标：从手动操作进阶为智能体开发。*

| 时间            | 模块      | 核心任务 (Key Tasks)                                   | 交付物 (Deliverables)                 |
| :------------ | :------ | :------------------------------------------------- | :--------------------------------- |
| **Day 8-9**   | M05     | **SOP 资产化**<br>将第一周的最佳实践固化为标准作业程序 (SOP)。           | 📄 `SOP-Template.md` (可复用模板)       |
| **Day 10-12** | M06-M07 | **智能体开发**<br>配置Cherry Studio + MCP，构建能联网/读文件的AI助手。 | 🤖 `Agent-Config.json` (智能体配置文件)   |
| **Day 13-14** | M08     | **成果路演**<br>整合所有成果，提交最终项目，进行团队互评。                  | 📦 `Final-Project-Package` (综合项目包) |

---

## 2. 组队与协作模式

本课程采用 **3-5人小组制**。AI 时代不再有独行侠，我们需要学会“人-人协作”与“人-机协作”。

### 建议角色分工
* **Product Owner (队长)**: 统筹进度，负责最终 Pull Request 的提交与质量把控。
* **Prompt Architect (提示词架构师)**: 负责设计结构化 Prompt，优化生成效果。
* **Tool Specialist (技术专家)**: 负责 Cherry Studio 环境配置、MCP 调试与工具链打通。
* **Knowledge Curator (知识库管理员)**: 负责 Obsidian 笔记整理与资产归档。

---

## 3. 学习路径与作业提交

我们模拟真实的开源软件开发流程：

### 1. 环境准备 (Pre-flight Check)
* 阅读 `📁 01-guidebook/Tool-Setup-Guide.md`。
* 全员安装**Obsidian**和**Cherry Studio**。
* 申请**ModelScope**API Key。

### 2. 获取仓库 (Fork & Clone)
* **由队长 Fork** 本仓库到个人GitLink账号。
* 队员Clone队长的仓库到本地进行协作。

### 3. 完成任务 (Mission Execution)
* 进入 `📁 03-Modules` 自主学习课件。
* 参考 `📁 04-Labs` 进行实验操作。
* 使用 `📁 05-Templates` 中的脚手架快速开始。

### 4. 提交作业 (Submission via PR)
所有作业均提交至 `📁 08-Workspace` 目录下对应的模块文件夹中。

1.  **Commit**: 确保存放路径正确（例如 `08-Workspace/Assignment-M07-Agent/`）。
2.  **Push**: 推送到队长的 Fork 仓库。
3.  **Pull Request**: 由队长向**课程主仓库 (本仓库)** 发起 PR。
    * **PR 标题规范**: `[Week X - 小组名] 任务名称`
    * *例如*: `[Week 2 - 银河护卫队] 智能体开发交付`

---

## 4. 仓库导航 (Directory Map)

```text
GT-Workflow-Course-2025/
├── 📁 01-guidebook/      # [必读] 包含工具安装、评分标准、Git操作指南
├── 📁 02-syllabus/       # [大纲] 详细的学习目标与能力地图
├── 📁 03-Modules/        # [课件] 所有的理论学习材料 (Markdown/PPT)
├── 📁 04-Labs/           # [实验] Step-by-Step 的技术实操手册
├── 📁 05-Templates/      # [模板] 拿来即用的 Prompt 和 Config 文件
├── 📁 06-Tools/          # [工具] 辅助脚本与软件下载清单
├── 📁 07-Assets/         # [素材] 课程演示用的图片与数据
└── 📁 08-Workspace/      # [作业] **你们的主战场，请在此提交代码**
````

---

## 5. 互助与支持

- **Issues**: 遇到技术难题或发现课件错误，请在仓库的`Issues` 区提问（请使用提供的 Issue Template）。

- **Discussions**: 分享灵感、寻找队友或讨论非技术话题，请前往`Wiki`区。


---

**Ready to upgrade your mind? Fork this repo and start hacking!** 🚀
