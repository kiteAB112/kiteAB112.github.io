---
title: "Risk Assessment and Treatment"
description: "从风险评估准则走到风险处置、差距分析与管理汇报。"
published: 2026-12-06
tags: [Compliance]
draft: false
kind: article
discussionId: articles/risk-treatment
---

> 这里我们来专门学习了解信息安全风险评估和风险处理，这会是很重要的一个点，Risk-based，下面主要记录过程中遇到的值得记录的点

#### Foreward
**信息安全风险评估**和**风险处置**，在`ISO27005` 文档**第 1 页 1. Scope** 原文明确写 "本文件唯一作用就是指导组织做**信息安全风险评估**和**风险处置**，完全服务于 ISO 27001"

![](/articles/risk-treatment/64081f4562c0a8.png)

上面这张图是 **ISO/IEC 27005:2022 标准中的「信息安全风险管理流程」核心流程图**，可以理解此文档就是围绕着这个图展开的，信息安全风险评估和风险处置

#### Risk Assessment Framework
![风险评估示意图](/articles/risk-treatment/85996e7efae261.svg)




#### Establish Risk Criteria
建立风险评价准则，就和前面的 `Deliverables` 中所提到的类似，下面稍微展开介绍一下：

我们需要有一个标准来衡量风险，一方面是风险评估方法，一般来说有 `Asset-based` `Event-based` `Scenario-based` 三种，个人倾向于结合资产和场景化的风险评估，既保证关键资产得到覆盖，又能围绕具体场景开展分析；

一般来说从资产层面出发进行风险识别的话，我们已经有了一个资产的 `CIA` 后的资产重要评分，接下来就需要识别风险 (*威胁使用此资产的脆弱点造成风险*)，然后加上 `Likelihood Criteria` && `Impact Criteria` ，同时对于影响得分我们还可以将其影响拆为不同的维度来协助更细化的评分以及一些特殊评分引入，例如下面这个例子如果可以更细化我们的评价准则模型，加一些字段，就可以帮我们更好的判断和处置

当然在这一步我们也还是在建立准则，没有真正开始识别风险，but 磨刀不误砍柴工嘛

![](/articles/risk-treatment/acd11c0a05910e.png)

*ISO 27001 Clause 6.1.2 b 所强调的评估结果的一致性、有效性和可比性*

我们可以对原有模型**增加以下机制**：

|机制|实施方式|
|---|---|
|Impact Threshold|影响等级为 5 的风险必须提交专项评审|
|Critical Asset Classification|识别和标记关键业务及关键资产|
|Risk Override|满足预定义条件时允许上调风险等级|
|Tie-breaking Rules|同分风险根据业务关键性、影响程度等因素进行排序|
|Mandatory Requirements|法律法规及强制性合同义务单独考虑|

> I would also recommend refining the risk assessment criteria to ensure that risks involving critical business operations receive appropriate attention, rather than relying solely on numerical risk scores.


##### Risk Acceptance Criteria
_风险接受准则_

计算出风险等级之后，就需要按照我们的风险接受准则来结合得分和一些特殊情况来判断如何处理了，下面举例：

|风险等级|分值|处理要求|
|---|---|---|
|Low|1–4|可由风险所有者接受并监控|
|Medium|5–9|评估处理成本，履行风险接受审批|
|High|10–16|原则上必须制定处理计划|
|Critical|17–25|立即启动处理并向管理层报告|

如果*涉及强制性的法律法规或合同义务，则不能单凭风险评分较低就决定接受*，类似的也可以加上一些前面提到的加一些特殊字段来有特殊的处理方式


#### Risk Identification

这里其实并不难，基本上跟着过一遍内审结合看一些案例就可以很好的风险识别了，后续的优化和其他另说；基本逻辑就是我们需要完整的描述风险，而不是只说存在什么漏洞，一般来说一个完整的风险描述应当包含以下字段：`Asset` `Threat` `Vulnerability` `Risk Event + Consequence + Business Impact`

其中后面三个倾向于放在一起进行描述即可，实际看需求也可以拆开填写；举例(包含有上述所有字段)：

Due to weak authentication controls, unauthorized individuals may gain access to the production database, resulting in unauthorized disclosure or modification of critical production data and potential disruption to manufacturing operations.

即：由于身份认证控制薄弱，未经授权的人员可能访问生产数据库，导致关键生产数据泄露或被篡改，并可能影响生产运营。


#### Risk Analysis & Evaluation
*Analysis is about understanding the risk. Evaluation is about making decisions based on that understanding.*
没错，前面一步是风险识别，只是识别出来字段填入，下面才是分析和评价时刻，按照我们前面的风险评价准则，先进行分析，结合已有字段和 `Likelihood` & `Impact` 分析赋值并计算出最终的风险值，下面顺带介绍一下常见的几个概念

`Inherent Risk`，`Current Risk` `Task Residual Risk` `Actual Residual Risk`，这几个字段也完全可以顺带加在我们的风险账本表中，不过如果要涉及到追踪和具体的一些内容还是建议可以抽取数据单独做一个表格，类似风险整改计划之类的

需要注意的是我们在填写一个实际的风险分析表的时候，需要考虑的东西可能会远超想象，没事儿，一步一步来，我们不是来缔造完美的，这个系统本身就是循环向上的，落地比完美更重要

`Evaluation` ，将风险分析结果与之前制定的风险准则进行比较，并确定处理优先级；这里原文 6.1.2 e) 说的是 “ 将风险分析结果与 6.1.2a) 中建立的风险准则进行比较” && “ 为风险处置排序已分析风险的优先级”，其实我并没有很懂很懂，可能是因为风险准则还没有好好做吧，不然对比就可以得到每个 risk 应该采取哪类行动了,*又或者主要是通过评价来得到重要性顺序*；后续就要开始 `Treatment` 了，是很常见的一轮

nop，是在这一步就对 `Risk` 选取了我们后续的 `Treatment` ，嗯嗯，然后后续再来看我们每个处置方式介绍

#### Risk Treatment
_风险处理_

这里其实有点哇塞了，我之前了解是有一个 `Risk Accepted` 的，但是看问答以及实际 `ISO 27005` 中 `8	​Information security risk treatment process` 中竟然是没有的，只有四个 `Risk avoidance` `Risk modification` `Risk retention` `Risk sharing`，犯蠢了，写完之后发现原来是 `Retention` ，这样看来保留确实更适配一点，接受偏向于一个决定动作，书面还是得这样专业一点嗷

**RTP**（Risk Treatment Plan... + Implementation + Monitoring + Review


### Gap Assessment Project
_From assessing the current state to developing a security improvement roadmap._

这个其实并不是标准中的强制规定，但是也可以说是体系建设必备的一环了

![风险评估示意图](/articles/risk-treatment/a126b58815a369.svg)

这里的 Target State 可以来自 ISO 27001、NIST CSF、等保、GDPR，也可以来自企业内部安全标准或客户合同要求；Gap Assessment 在安全咨询行业具有很强的通用性：**评估框架可以变化，但咨询实施逻辑基本相通**

无论是咨询还是内部自查都是很好的项目点，实际在建立好体系并开始运行之后，无论是外审还是内审抑或找咨询专家来评价，都可以理解为这个过程，只是关注点和精细度差距以及其余目的性不同；

---

下面记录几个和 GPT 对话中的 GAP 相关思考：

咨询在问询的时候多数情况下针对对方提供的一个场景，很好的方式就是 xxx 的**全生命周期**，从全流程去思考哪里存在可能的问题，以及需要查看哪些来覆盖这个场景涉及的大多数甚至全部

*更加专业的咨询工作底稿* -- 对于账号权限管理的补充点和关注点 (场景为 ：我们已经制定了账号权限管理制度。所有员工入职时都会由 HR 提交申请，由 IT 创建账号。员工离职后，HR 会通过邮件通知 IT 删除相关权限。我们每年也会开展一次权限审查。所以我认为我们的账号权限管理是没有什么问题的。

|Assessment Area|Interview Question|Required Evidence|
|---|---|---|
|Access Provisioning 权限授予|如何根据岗位和业务需求分配权限？由谁审批？|入职申请单、审批记录、岗位权限矩阵、实际账号权限|
|Policy Management 制度管理|制度是否定期审查，并根据业务变化更新？|管理制度、版本记录、审批及评审记录|
|Access Review 权限审查|如何开展年度权限审查？发现异常后如何处理？|权限审查报告、审查范围、整改及关闭记录|
|Access Revocation 权限撤销|如何确保离职通知及时传达、权限完整撤销并得到确认？|HR 离职清单、通知邮件、工单、系统账号状态及注销时间|
|Privileged Access 特权访问|IT 管理员的权限如何审批、限制、监督？|特权账号清单、审批记录、操作日志、职责分离机制|

有三个补充点值得记住：

- **Joiner–Mover–Leaver（JML）**：你覆盖了入职和离职，但还缺少员工*转岗时的权限调整* (这个当时外审老师也明确问过的)。转岗后旧权限未撤销容易导致权限累积（Privilege Creep）。
- **邮件通知本身不是缺陷。** 关键在于通知机制是否及时、完整、可追踪，以及是否存在执行确认机制。
- **抽样不能只从 IT 提供的账号清单出发。** 离职权限检查可以从 HR 的离职人员清单出发，反向核查各业务系统中的账号状态。

下一个场景是，**3名 IT 管理员共用一个管理员账号**，我的 Finding 为：

|维度|你的判断|补充|
|---|---|---|
|Gap|共用账号，无法准确追责|已确认的控制缺陷|
|Gap|可能存在权限过大|待验证，不能直接认定|
|Risk|误操作、影响范围扩大|补充恶意操作、责任无法追溯|
|Recommendation|独立账号、最小权限|补充日常账号与特权账号分离、操作审计|
|Verification|检查权限、审计日志、定期审查|区分设计有效性与运行有效性|

这里我的想法一上来就是三人三权限，给 `Role` 忘记了，即使三个人工作内容范围完全一样，也可以创建一个 `Role` 但是 `Account` 还是需要各自使用，我们考虑两个点 -- **Accountability（可追责性）** + **Least Privilege（最小权限原则）**


F09 -- **漏洞优先级评价维度单一**，需要关注的是在漏洞管理中的这个点其实如果使用 `CVSS` 并不足以直接证明违反 ISO 27001 的要求，还需要结合客户的风险管理要求及实际评价结果判断，可以暂时作为 `Improvement Opportunity`

`Roadmap` == `**Phase 01 · Immediate Remediation**` + `**Phase 02 · Process Improvement**` + `**Phase 03 · Continuous Optimization**`


##### Management Reporting
管理层通常没有时间听顾问逐一解释9项 Finding，我们需要将复杂的技术和管理问题提炼为管理层真正关心的内容

**Risk 和 Action 不要混在一起**，回答 Key Risks 时，提到了权限收敛、漏洞修复和资产暴露面梳理。但这些实际上是整改行动，而不是风险本身，管理层需要先理解为什么值得投入资源，然后才是具体怎么做
