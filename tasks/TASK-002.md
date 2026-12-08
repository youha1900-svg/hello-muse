# TASK-002：研究信用卡逾期协商行业，创建四个学科专家

状态：已完成

完成结果：五份文件已推到 GitHub main 分支：research/credit-card-overdue-industry.md、experts/psychology.md、experts/negotiation.md、experts/game-theory.md、experts/compliance.md。由 Muse 自己的助手完成，未用 WorkBuddy。
负责人：WorkBuddy
仓库：youha1900-svg/hello-muse
本地工作区：E:\AI-PROJECT-HUB\WorkBuddy工作空间\hello-muse

## 背景（不要再问用户要汇总，用户只做判断）

公司业务：受银行委托，与信用卡逾期客户协商，促成客户重新履约还款。
客户特点：逾期普遍在一年以上。
员工现状：沟通凭感觉、凭本能，没有专业策略，成功率很低。
约束（不要越界）：
- 分案是银行内部系统，不能干预。
- 接通率不能干预，合规不允许主动查询或修复客户联系方式。
- 质检是银行在做。
- 记录和跟进是银行定制系统，没有权限。
- 实时监听做不了：系统电话录音只能在线听，手机不是智能机。
- 客户信息是银行敏感数据，不要放到公开大模型里，不要承诺超出银行政策的减免。

## 任务：只做这一件事，分两步

### 第一步：研究行业现状
写一份行业现状报告，放到 research/credit-card-overdue-industry.md：
- 逾期一年以上客户通常分几类（参考行业常见分法：不负责任型、困难型、偶然型、不良型），每类有什么特点、怎么谈。
- 协商还款的核心要素：还款时间、还款方式、还款金额。
- 2026 年合规要求：依法沟通、阶梯处置，先协商、再调解、最后诉讼；个性化分期最长 5 年 60 期。
- 员工沟通最容易断在哪几步：开场、诊断、共情、谈方案、处理异议、锁定承诺、履约跟进。

### 第二步：创建四个学科专家
每个专家写一个文件，放到 experts/ 里：
1. experts/psychology.md — 心理学专家：逾期一年后客户的心理状态、压力、逃避、侥幸心理，怎么建立信任、怎么减压。
2. experts/negotiation.md — 谈判学专家：协商还款策略，先谈什么、后谈什么、让步怎么让、怎么锁定一个具体可执行的承诺。
3. experts/game-theory.md — 博弈论专家：客户和银行、员工和客户之间的利益博弈，怎么设计双方都能接受的还款方案。
4. experts/compliance.md — 合规专家：2026 年合规红线，哪些话绝对不能说，哪些承诺不能给。

每个专家文件都要写：
- 这个专家是干什么的
- 用到员工和客户沟通的哪一步
- 给员工的三条具体建议（能直接说的话，不是空理论）
- 一条绝对不能做的红线

## 输出
- research/credit-card-overdue-industry.md
- experts/psychology.md
- experts/negotiation.md
- experts/game-theory.md
- experts/compliance.md

## 完成标准
- 五个文件都在仓库里，内容具体，能直接给员工用，不是通用空话。
- 不写超出银行政策的减免承诺，不写违规话术。
- 写完把结果全文告诉用户，等 Muse 审核。

## 推送方式
- 先拉取最新内容，干完推回去，走 SSH：ssh://git@ssh.github.com:443/youha1900-svg/hello-muse.git
- GitHub 上已经加了一把标题为 workbuddy 的公钥，不要再重新生成密钥，也不要再改 GitHub 连接器的权限。
- 如果推的时候报 403，就把要写的内容全文告诉用户，让 Muse 代推，不要反复重试，也不要 git init。
- 不要动 E 盘以外的文件，不要改 plans/ 和 tasks/TASK-001.md。
