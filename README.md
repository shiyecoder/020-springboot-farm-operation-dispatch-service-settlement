# 农机作业派单与服务结算管理系统

**项目编号** `020`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 020，农机作业派单与服务结算管理系统」。具体材料以回复为准。

## 项目简介

系统面向农机合作社，管理机具、操作员、农户作业需求、报价、排程派单、作业记录、验收、油耗、维修和内部结算。不接入线上支付和实时轨迹，只记录线下收款状态。

#### 适用角色

- **农户客户**　维护地块、提交耕地、播种、植保、收割等服务需求并验收。
- **调度员**　审核需求、制作报价、安排机具和操作员、处理冲突。
- **农机手**　接单、记录到场、起止时间、实际面积、油耗、图片和异常。
- **机务管理员**　管理机具档案、保养、故障、配件和可用状态。

#### 核心功能

- **机具档案**　类型、型号、功率、作业宽度、购置日期、累计工时、年检、保养和状态。
- **农机手档案**　驾驶证、操作证、可驾机型、有效期、排班和评分。
- **服务与价目**　按作业类型、作物、计费单位、基础价、路程附加费配置。
- **需求申请**　选择地块、面积、作物、服务类型、希望日期、紧急度和特殊要求。
- **报价确认**　调度员根据面积、价目和附加项生成报价，农户确认后进入排程。
- **排程派单**　选择有对应能力且时间可用的机具和农机手，后端校验冲突。
- **作业执行**　记录出车、到场、完工时间，实际面积、油耗、工时和现场图片。
- **验收评价**　农户确认面积、作业质量，可提交返工要求或服务评分。
- **结算管理**　按验收面积和附加费生成应收，登记线下已收、未收和农机手绩效。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统先校验农机手资质和机具能力，再根据空闲时段、到场距离、油耗水平、历史准时率和当前工时计算推荐组合，调度员可查看各项依据后派单。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **农机手作业页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **验收结算单**　单独呈现“机具能力与成本联合派单”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **订单**　待报价→待确认→待排程→待作业→作业中→待验收→已完成。
- 实际面积超报价面积阈值时需农户二次确认，然后才可结算。
- 已结算订单不可修改金额，退款/减免只记录线下调整单。

#### 系统设计

**技术要求**

地块图片、作业前后图片、维修附件和线下收款凭证使用上传组件。价格、面积、油耗和结算均由后端精确计算。

#### 可演示的业务场景

**统计与验收**

统计服务类型、月度面积、机具利用率、操作员工时、平均油耗、完工及时率、返工率和收款情况。验收覆盖报价、排程冲突、证书过期、作业中断、验收返工、面积变更、线下结算和权限隔离。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/020/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 020」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
