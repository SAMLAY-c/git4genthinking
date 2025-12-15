# 第二章实验手册指南：构建你的第一个知识工作流雏形

> 📌本节将完成第二课最终目标：建立可运行的 MVW。


## 1 任务：绘制你的知识工作流雏形

要求：选择一个你最常反复做的知识任务，例如：

    - 写周报
    - 写行业点评
    - 分析新闻材料
    - 做阅读笔记
    - ......


最终成果将存放于 `08-Workspace/Assignment-M02/`

---

##  2. 文件命名规范

每个小组需在`08-Workspace/` 中创建自己的提交文件夹。

### 路径格式

```
08-Workspace/
   └── Assignment-M02/
         └── <GroupName>-MVW.md
```

### 文件命名规则

```
<GroupName>-MVW.md
```

**示例：**

- `银河护卫队-MVW.md`
- `AlphaTeam-MVW.md`
- `StarBuilders-MVW.md`

###  命名要求：

- **必须使用英文或中文，不可混合符号**

- **不允许空格，使用中划线 - 连接**
- 小组名必须与组队表一致
- 同一小组只提交一个文件

---

## 3. 文件内容结构（模板）

以下为本课堂练习使用的 Markdown 模板。
学员需完整填写所有字段。

`<GroupName>-MVW.md` 模板：

````markdown
# <GroupName> · 第二章课堂练习：最小可行工作流（MVW）

## 1. 任务名称
（示例：基于新闻文本生成行业分析单页）

---

## 2. 任务背景（为什么选择它？）
- 简述真实使用场景
- 说明为什么它是你们的高频任务

---

## 3. 输入（Input）
请填写你们执行此任务需要的输入类型，例如：
- 原始材料来源
- 必要的约束条件
- 角色/受众

---

## 4. 结构化方式（Structure）
请填写你们如何将原始信息结构化，例如：
- 大纲结构
- 表格结构
- 信息分类方式（如：事实 / 数据 / 观点）

---

## 5. SCORE Prompt（核心提交内容）
```text
S（Setting）：
C（Context）：
O（Objective）：
R（Requirements）：
E（Evaluation）：
````
---

## 4. 迭代记录（Iterate）

至少写下 **2 轮迭代日志**，附加在文件后面，更新后再次提交：

- 发现的问题（Problem）
- 修正指令（Fix Prompt）
- 改进后的输出（Improved Output）

---

## 5. Issue 提交流程（用于小组互评）

每个小组在完成 MVW 草稿后，需提交一个 Issue，供其他小组与助教点评。

### 步骤 1：前往仓库 Issues 区

进入课程主仓库 → 点击 **Issues**。

### 步骤 2：选择指定模板

请选择模板：

```

[M02] Workflow Review（第二章课堂练习）

```

### 步骤 3：填写 Issue 内容

Issue 标题格式：

```

<GroupName>提交Assignment-M02-MVW互评

```

Issue 正文需填写：

- 小组名称
- 文件路径：`08-Workspace/Assignment-M02/<GroupName>-MVW.md`
- 希望其他小组重点关注的部分
- 想获得的反馈类型（如：Prompt 结构、工作流逻辑、表达质量等）

### 步骤 4：指派（Assignees）与标签（Labels）

请添加：

- Label：`Module-02`、`workflow`、`review`
- 指定至少 **1 个其他小组**作为审核者

### **步骤 5：等待其他小组与助教留言**

其他小组需在你的 Issue下给出：

- 优点
- 建议
- 可以改进的点
- 有必要时附上修改后的 Prompt 或工作流建议

---

## 5. Pull Request 作业提交流程（正式提交）

当小组完成互评并进行修正后，需由 **组长** 提交最终 PR。

### 步骤 1：Fork & Clone（已在第一周完成）

确保你们在队长的 Fork 仓库上工作。

### **步骤 2：将最终文件放入正确路径**

```

08-Workspace/
└── Assignment-M02-/

```

确保没有拼写错误。

### 步骤 3：Commit 规范

Commit message：

```

[M02] <GroupName>提交MVW最终版本

```

### **步骤 4：Push 至队长仓库**

```bash
git push origin main
```
### 步骤 5：Pull Request到主仓库

PR 标题规范：

```
<GroupName>提交第二章MVW成果

```

PR 内容须包含：

- 文件路径
- 本次更新摘要
- 所采用的迭代策略
- 是否已完成互评（附上 Issue 链接）

### 步骤 6：等待讲师Review → Merge

助教会按照评分标准审核并给予意见。

---

## 6. 小结：第二章课堂练习的三个“提交物”

| 提交物            | 说明                   | 位置                             |
| -------------- | -------------------- | ------------------------------ |
| **MVW 文件**     | `<GroupName>-MVW.md` | `08-Workspace/Assignment-M02/` |
| **Issue 互评记录** | 一个 Issue + 至少 1 次互评  | 仓库 Issues                      |
| **最终 PR**      | 由组长提交，作为本章最终作业       | Pull Requests                  |

---

## 许可声明

本文档采用 [知识共享署名--相同方式共享 4.0 国际许可协议 (CC BY--SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh) 进行许可， &copy; 2025 Gitconomy Research社区。
