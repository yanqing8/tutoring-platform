# 学贝家教

基于 `uni-app + Java + QQ机器人` 的家教撮合平台方案，覆盖家长发布需求、老师接单、运营审核、线索分发、AI 解析录入等核心业务场景。

本仓库用于公开展示项目能力与产品界面，便于交流、合作与业务对接。  
当前公开内容以 `README` 和本地截图资源为主，完整业务代码暂不在本仓库直接开放。

## 项目简介

学贝家教面向本地家教业务场景，围绕「家长找老师、老师找单子、运营做撮合」构建完整闭环。

它不是单一页面的小程序，而是一套可运营、可扩展的家教平台方案：

- 前端承接家长找老师与教员接单双入口
- 后台支持教员审核、线索管理、匹配跟进与售后处理
- 通过 QQ 机器人采集线索，并结合 AI 做结构化整理与辅助匹配
- 支持平台自营与区域代理协同扩展

## 核心亮点

| 模块 | 说明 |
| --- | --- |
| 双入口获客 | 同时承接家长找老师和教员接单，提高首页转化效率 |
| 双线索池 | 平台单与网络单协同运转，兼顾质量与规模 |
| 小程序业务闭环 | 从浏览、筛选、提交需求到接单与留存，路径完整 |
| 运营后台完善 | 教员审核、线索流转、匹配管理、退款售后均可在线处理 |
| QQ机器人采集 | 支持从群消息等渠道抓取线索，减少人工搬运 |
| AI辅助运营 | 结构化解析非标准文本，提升录入与匹配效率 |

## 适用场景

- 本地家教创业项目
- 教培机构拓展一对一家教业务
- 城市代理/合伙人模式运营
- 需要把私域流量沉淀为可管理平台的团队

## 技术组成

| 端/模块 | 技术方案 |
| --- | --- |
| 小程序端 | `uni-app` |
| 服务端 | `Java` 后端 |
| 管理后台 | 教员、线索、交易、代理、运营管理 |
| 线索采集 | `QQ机器人` 自动采集/同步 |
| AI能力 | 线索解析、结构化录入、匹配辅助、运营分析 |

## 产品全景

![项目全景图](assets/diagrams/overview.png)

## 业务流程

### 线索协同流程

![线索协同流程](assets/diagrams/leads-flow.png)

### 运营与交易闭环

![运营与交易闭环](assets/diagrams/ops-transaction-flow.png)

### 代理协同模式

![代理协同模式](assets/diagrams/partner-model.png)

## 功能概览

| 模块 | 核心能力 |
| --- | --- |
| 家长端 | 找老师、筛选老师、提交家教需求、查看服务入口 |
| 教员端 | 进入接单大厅、查看线索详情、完善简历、参与活动裂变 |
| 运营后台 | 教员审核、线索录入、跟进管理、成交关闭、售后处理 |
| 增长体系 | 邀请有礼、区域流量沉淀、网络线索汇总 |
| 自动化能力 | QQ 机器人采集、AI 解析录入、AI 匹配建议 |

## 小程序截图

<p align="center">
  <img src="assets/screenshots/miniapp/home-entry.png" alt="首页获客入口" width="19%">
  <img src="assets/screenshots/miniapp/teacher-list.png" alt="老师列表页" width="19%">
  <img src="assets/screenshots/miniapp/order-hall.png" alt="接单大厅" width="19%">
  <img src="assets/screenshots/miniapp/profile.png" alt="个人中心" width="19%">
  <img src="assets/screenshots/miniapp/help-center.png" alt="帮助中心" width="19%">
</p>

<p align="center">
  <img src="assets/screenshots/miniapp/find-tutor-form.png" alt="找家教表单" width="19%">
  <img src="assets/screenshots/miniapp/find-tutor-filter.png" alt="找家教筛选" width="19%">
  <img src="assets/screenshots/miniapp/order-detail.png" alt="线索详情" width="19%">
  <img src="assets/screenshots/miniapp/invite-campaign.png" alt="邀请有礼" width="19%">
  <img src="assets/screenshots/miniapp/resume-edit.png" alt="简历编辑" width="19%">
</p>

## 后台截图

<p align="center">
  <img src="assets/screenshots/admin/leads-management.png" alt="线索管理" width="48%">
  <img src="assets/screenshots/admin/ai-intake.png" alt="AI 录入线索" width="48%">
</p>

后台目前可覆盖的核心能力包括：

- 教员审核与资料管理
- 线索录入、分发、跟进与关闭
- 多渠道线索 AI 解析录入
- 匹配分析与运营辅助决策
- 交易留痕、退款售后与过程追踪

## AI 与 QQ 机器人

项目不是单纯依赖人工录单，而是把自动化能力真正接入业务：

- QQ 机器人可抓取群内线索文本
- AI 可对非标准文本做字段抽取与结构化整理
- 解析结果可直接进入后台，减少人工清洗成本
- 后续还可扩展匹配打分、转化分析和风险提示

![AI 自动化链路](assets/diagrams/ai-automation-flow.png)

## 为什么这个方向有价值

家教业务天然依赖本地流量、供需匹配和运营效率。  
如果只有流量入口，没有后台和线索机制，很难持续做大。  
这个项目的重点就在于把“小程序承接 + 后台管理 + 自动化采集 + AI 辅助”串成一套完整系统，更适合长期运营。

## 体验入口

可扫码查看小程序：

<p align="center">
  <img src="assets/qrcode/miniapp-qrcode.png" alt="学贝家教小程序二维码" width="200">
</p>

## 商户合作

商户合作可添加微信咨询：`一半一半`

<p align="center">
  <img src="assets/contact/wechat-qrcode.jpg" alt="商户合作微信二维码" width="260">
</p>

## 仓库说明

- 本仓库用于项目展示与交流，不直接提供完整商业源码
- 当前公开内容包含 `README` 与本地截图资源
- 如果你也在做家教平台、城市代理、本地流量撮合或类似项目，这套方案可以作为参考
