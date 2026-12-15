# 基于SpringBoot+Vue的研学旅行课程与安全保障管理系统

**项目编号** `NEW-011`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-011，基于SpringBoot+Vue的研学旅行课程与安全保障管理系统」。具体材料以回复为准。

## 项目简介

把研学课程、行程、报名、缴费、保险、随队报备、应急事件串成闭环，带队老师用手机即可点名与上报，管理端随时掌握每支队伍的实时状态。

研学旅行涉及学校、承办机构、家长三方，行程、保险、随队人员、应急联系人分散在 Excel 和微信群里。一旦孩子在异地出现走失或受伤，带队老师手里没有完整的名单和处置流程。

#### 适用角色

- **家长**　选课报名、缴费、签署知情同意、查看行程与孩子动态。
- **带队老师**　点名、行程执行、异常上报、每日简报。
- **机构管理员**　课程与线路维护、人员排班、保险与合同、应急指挥。

#### 核心功能

**课程与报名**

- **课程发布**　填写线路、天数、费用、承载量与集合信息。
- **在线报名**　提交学生信息与过敏史，签署知情同意。
- **名额控制**　满员自动停止报名，支持候补队列。
- **退改规则**　出发前 7 天可退，之后按比例扣费。

**行程执行**

- **每日行程**　按天展示节点、地点与风险提示。
- **三次点名**　上车、到点、入住扫码或勾选签到。
- **缺席预警**　点名缺席立即推送带队与机构负责人。
- **每日简报**　提交当日情况与照片。

**安全保障**

- 应急能力是这类系统的核心价值。
- **应急预案**　按线路预置处置流程与就近医院。
- **一键上报**　选择学生与事件类型，自动通知三级联系人。
- **保险管理**　批量投保、保单归档、出险报案。

#### 业务流程与规则

**核心业务流程**

机构发布研学课程与线路，标明学段、天数、费用与承载人数。学校或家长选课报名，提交健康与过敏信息，签署知情同意书。机构编排带队人员，提交行程备案与应急预案。出发后每日点名，记录上车、到点、入住三次签到。出现走失、伤病等异常，一键上报并推送应急联系人。行程结束生成研学报告与评价，归档全部过程数据。

**关键业务规则**

未签署知情同意的学生不可进入行程名单。点名缺席 5 分钟内未处理，自动升级通知机构负责人。应急事件未关闭前，该队伍不可继续后续行程节点。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **研学课程**　相关记录包括课程名称、适用学段、天数、人均费用、承载人数、出发日期、待发布、报名中、已满、已结束。
- **行程节点**　相关记录包括课程、第几天、开始、结束、活动内容、地点、风险提示。
- **报名记录**　相关记录包括课程、学生姓名、身份证号、监护人电话、过敏史、知情同意是否签署、未付、已付、已退。
- **带队队伍**　相关记录包括课程、队伍名、带队老师、协助人员、车号、学生数。
- **点名记录**　相关记录包括队伍、学生、上车、到点、入住、返程、签到时间、1 到 0 缺席。
- **应急事件**　相关记录包括队伍、涉及学生、走失、伤病、交通、其他、事件描述、上报时间、处置人、处置结果。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-011/10.jpg)

### 功能要点

- 课程与报名

- 行程执行

- 安全保障

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-011」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
