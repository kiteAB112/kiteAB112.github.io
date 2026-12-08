---
title: "DE & OE: Control Effectiveness Testing"
description: "用离职账号管理理解控制的设计有效性与运行有效性，记录测试方法和工作底稿。"
published: 2026-12-07
tags: [Compliance]
draft: false
kind: article
discussionId: articles/de-oe
---

> *如何证明我们建立的安全控制真正有效？*

**Design Effectiveness · DE** -- 控制措施的设计是否合理？
	**Doing the right thing.**

**Operating Effectiveness · OE** -- 控制措施是否按照设计有效运行？
	**Doing things right.**

_DE(Design Effectiveness) 和 OE(Operating Effectiveness) 是审计与控制有效性评估中的常见概念，并不是 ISO 27001 正文明确规定的两个独立审核阶段_
根据这两个维度可以帮助我们从 Security Management（安全管理）走向 Security Assurance（安全保证）的一项基础能力

#### DE

DE 关注的是：假设控制措施完全按照设计执行，是否足以应对所识别的风险，并实现预期的控制目标，**经典的控制变量法是说**

举个例子，企业面临以下风险：

> 离职员工仍然保有企业信息系统访问权限，导致未经授权的信息访问或数据泄露。

企业设计了一个控制措施：IT 部门每月最后一个工作日统一禁用当月离职员工的账号，即使 IT 部门每个月都严格执行，仍然可能存在近一个月的未授权访问窗口。因此，这个控制设计本身就可能无法满足企业的风险控制目标，这是一个 **Design Deficiency（设计缺陷）**。

DE 的判断**不依赖于安全事件是否已经发生，而是关注设计本身能否合理地应对风险** -- 沙盘推演嘛



#### OE
OE 关注的是：**在指定的评估期间内，控制措施是否按照设计要求持续、正确地运行？**

企业重新设计了离职账号管理流程，要求所有员工的访问权限在离职生效时撤销，并建立 HR 与 IT 之间的自动通知机制；假设经过评估，认为该设计充分覆盖了风险，但在实际运行过程中，部分 IT 人员未及时处理离职工单，导致账号延迟禁用。这就是一个 **Operating Deficiency（运行缺陷）**。

不是做法本身有问题，而是在实际运行过程中没有正确执行


> PCAOB 的审计标准 AS 2201 中，第 42 至 45 段就分别讨论了设计有效性和运行有效性的测试。这虽然是财务内部控制审计标准，但其控制评估思维同样可以借鉴到信息安全领域


#### ToDE
- **ToD — Test of Design：** 设计测试。
- **ToE — Test of Effectiveness：** 有效性测试，在 DE/OE 配对语境下通常指运行有效性测试，也常称 Test of Operating Effectiveness（ToOE）

##### 常用测试方法

| 方法   | 英文            | 说明               |
| ---- | ------------- | ---------------- |
| 询问   | Inquiry       | 向相关人员了解控制情况      |
| 检查   | Inspection    | 检查制度、记录、日志及配置    |
| 观察   | Observation   | 现场观察控制执行过程       |
| 穿行测试 | Walkthrough   | 跟踪一项业务从开始到结束的全过程 |
| 重新执行 | Reperformance | 独立重复控制操作，验证结果    |

我说实话，就是望闻问切


##### 完整测试流程

1. **Understand the Risk**
    理解控制措施针对的风险
    
2. **Identify the Control Objective**
    确定控制应当实现的目标
    
3. **Understand the Control Design**
    理解控制的执行机制、责任人、范围及频率
    
4. **Perform Design Testing**
    判断控制设计是否合理，以及是否已经实施
    
5. **Define the Population & Sample**
    确定测试总体、评估期间及抽样方法
    
6. **Perform Operating Effectiveness Testing**
    获取运行证据，验证控制是否有效执行
    
7. **Identify Exceptions & Findings**
    识别偏差、分析缺陷及其风险影响
    
8. **Conclude & Remediate**
    形成评估结论，提出整改建议并跟踪改进

流程确实是完整了，不过相对来说我关注到的点为，其一就是需要**理解我们这个的测试是测什么**，测试分别就是 DE 和 OE，明确目标之后其实出发点就是理解控制措施，以及控制措施所针对的风险，以及预期的目标等，还有控制措施相关联的执行机制等，这些就是**控制措施的上下文**，我们需要收集足够信息才可以更好的理解和测试


#### Practical Case

**Control Effectiveness Assessment** -- 其实就是在我们进行控制措施有效性评估的时候，给我们一个思路或者说框架，首要是去看 DE 是否有缺陷，然后在 DE  修复并且运行了一段时间之后再去进行 OE 测试


#### Final Chat

ISO 27001:2022 并没有明确要求企业建立名为 DE 和 OE 的两个独立测试流程。它们是一套可以*引入 ISMS 的评估方法，而不是 ISO 27001 的额外强制条款*

| ISO 27001 条款                                         | 与控制有效性的关系           |
| ---------------------------------------------------- | ------------------- |
| 6.1.3 Risk Treatment                                 | 选择适当控制以处置风险         |
| 8.1 Operational Planning and Control                 | 按计划实施和管理相关过程        |
| 8.3 Risk Treatment                                   | 实施风险处置计划            |
| 9.1 Monitoring, Measurement, Analysis and Evaluation | 监测、测量并评价绩效及有效性      |
| 9.2 Internal Audit                                   | 独立评价体系符合性及有效实施、维护情况 |
| 9.3 Management Review                                | 管理层审视体系持续有效性        |
| 10.2 Corrective Action                               | 针对不符合采取纠正措施并验证其有效性  |

其中，Clause 9.1 与 Clause 9.2 是应用 DE/OE 思维的重要场景，嗯嗯，确实嗷


---

控制测试工作底稿（Control Testing Working Paper）

![](/articles/de-oe/IMG-20261207231213495.png)