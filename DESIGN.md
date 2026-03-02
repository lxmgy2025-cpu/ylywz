# 项目管理系统（软件项目全过程管理）V1 设计方案

> 技术栈：Java（Spring Boot）+ Vue3 + MySQL，支持多租户、可配置审批流、甘特图和高级图表，私有化部署。

## 1. 目标与约束

- 目标用户规模：几百人并发协作。
- 部署方式：本地私有化部署。
- V1必须具备：
  - 多租户隔离
  - 可配置审批流程
  - 甘特图与高级图表
  - 软件项目全生命周期管理（立项→需求→计划→开发→测试→发布→复盘）
- 暂不接入：企业微信/钉钉通知（预留扩展点）。
- 历史数据导入：建议支持 Excel，Jira 作为V1.5扩展（可选）。

## 2. 总体架构

## 2.1 系统分层

- 前端层（Vue3 + TS + Element Plus）
  - 管理后台
  - 甘特图（如 dhtmlx-gantt / frappe-gantt / ECharts 自绘）
  - 高级图表（ECharts）
- 网关/API层（Spring Boot）
  - 统一鉴权（JWT）
  - 请求审计与租户上下文注入
- 业务层（模块化单体，后续可拆微服务）
  - 项目域、需求域、计划域、任务域、测试域、发布域、报表域、流程域
- 数据层（MySQL + Redis）
  - MySQL：业务数据、流程定义与流程实例
  - Redis：会话、热点缓存、分布式锁

## 2.2 多租户策略（V1推荐）

采用“共享数据库 + 共享Schema + tenant_id 列隔离”模式：

- 每张业务表必须包含 `tenant_id`。
- 所有查询自动附加 `tenant_id` 条件（ORM拦截器/SQL注入器）。
- 超管租户可跨租户查看（需显式授权）。
- 优点：上线快、运维成本低、适合几百人规模。

## 2.3 审批流策略

采用“可配置状态机 + 节点审批人规则”实现V1（轻量替代重型BPM）：

- 支持流程定义：节点、条件、流转、会签/或签。
- 支持审批人规则：指定人、角色、部门负责人、项目负责人。
- 支持抄送、驳回到任意节点、撤回。
- 若后续复杂度上升，可平滑迁移到 Flowable（表结构可兼容扩展）。

## 3. 功能架构（V1）

### 3.1 平台与组织

- 租户管理（超管）
- 用户、角色、权限（RBAC）
- 组织架构（部门/岗位）
- 数据权限（本人/项目/部门/租户）

### 3.2 项目生命周期管理

1. 立项管理
   - 立项单、预算、成员、里程碑、风险初评
   - 立项审批流程
2. 需求管理
   - 需求池、优先级、业务价值、验收标准
   - 需求评审与版本归属
3. 计划与迭代
   - 版本计划、Sprint、里程碑
   - 甘特图（任务依赖、关键路径、进度）
4. 任务执行
   - 看板（待办/进行中/待测/完成）
   - 工时登记与燃尽趋势
5. 缺陷管理
   - 缺陷生命周期、严重级别、回归结果
6. 测试管理
   - 用例库、测试计划、执行记录
7. 发布管理
   - 发布单、变更记录、回滚预案、发布审批
8. 风险与问题
   - 风险登记册、问题跟踪、闭环记录
9. 度量与报表
   - 项目健康度、缺陷趋势、需求变更率、交付准时率、资源负载

## 4. 业务流程设计

## 4.1 立项流程（可配置模板）

`草稿 -> 部门审批 -> PMO审批 -> 已立项/驳回`

## 4.2 需求流程

`新建 -> 评审中 -> 待排期 -> 开发中 -> 测试中 -> 待发布 -> 已发布 -> 已关闭`

## 4.3 缺陷流程

`新建 -> 已分配 -> 修复中 -> 待回归 -> 已关闭 / 重新打开`

## 4.4 发布流程

`提测通过 -> 发布申请 -> 审批中 -> 发布执行 -> 发布完成 / 回滚`

## 5. 数据库设计（核心表）

> 统一公共字段建议：`id, tenant_id, created_by, created_at, updated_by, updated_at, is_deleted, version`。

## 5.1 组织与权限

- `sys_tenant` 租户
- `sys_user` 用户
- `sys_role` 角色
- `sys_permission` 权限点
- `sys_user_role` 用户-角色
- `sys_role_permission` 角色-权限
- `sys_dept` 部门

## 5.2 项目域

- `pm_project` 项目
- `pm_project_member` 项目成员
- `pm_milestone` 里程碑
- `pm_requirement` 需求
- `pm_requirement_review` 需求评审记录
- `pm_sprint` 迭代
- `pm_task` 任务
- `pm_task_dependency` 任务依赖（甘特图）
- `pm_worklog` 工时日志

## 5.3 质量与交付

- `pm_bug` 缺陷
- `pm_test_case` 测试用例
- `pm_test_plan` 测试计划
- `pm_test_execution` 测试执行
- `pm_release` 发布单
- `pm_release_item` 发布内容项

## 5.4 流程与审计

- `wf_definition` 流程定义
- `wf_node` 流程节点
- `wf_transition` 节点流转
- `wf_instance` 流程实例
- `wf_task` 审批任务
- `wf_task_action_log` 审批动作日志
- `sys_audit_log` 审计日志
- `sys_operation_log` 操作日志

## 6. API 设计（REST，V1清单）

## 6.1 鉴权与组织

- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `GET /api/users`
- `POST /api/users`
- `GET /api/roles`
- `POST /api/roles`
- `GET /api/tenants`（超管）

## 6.2 项目与需求

- `GET /api/projects`
- `POST /api/projects`
- `GET /api/projects/{id}`
- `POST /api/projects/{id}/members`
- `GET /api/requirements`
- `POST /api/requirements`
- `POST /api/requirements/{id}/review`
- `POST /api/requirements/{id}/status`

## 6.3 计划、任务、甘特

- `GET /api/sprints`
- `POST /api/sprints`
- `GET /api/tasks`
- `POST /api/tasks`
- `PATCH /api/tasks/{id}`
- `POST /api/tasks/{id}/worklogs`
- `GET /api/gantt/projects/{projectId}`
- `POST /api/gantt/tasks/{id}/dependency`

## 6.4 缺陷、测试、发布

- `GET /api/bugs`
- `POST /api/bugs`
- `POST /api/bugs/{id}/status`
- `GET /api/test/plans`
- `POST /api/test/plans`
- `POST /api/test/executions`
- `GET /api/releases`
- `POST /api/releases`
- `POST /api/releases/{id}/submit-approval`

## 6.5 流程与报表

- `GET /api/workflows/definitions`
- `POST /api/workflows/definitions`
- `POST /api/workflows/instances/start`
- `POST /api/workflows/tasks/{id}/approve`
- `POST /api/workflows/tasks/{id}/reject`
- `GET /api/reports/project-health`
- `GET /api/reports/defect-trend`
- `GET /api/reports/resource-load`

## 7. 前端信息架构（菜单与路由）

- 工作台
  - 我的待办
  - 我的项目
  - 我的报表
- 项目管理
  - 项目列表
  - 立项审批
  - 里程碑
- 需求管理
  - 需求池
  - 评审记录
- 计划与执行
  - 迭代管理
  - 任务看板
  - 甘特图
  - 工时填报
- 质量管理
  - 缺陷管理
  - 用例库
  - 测试计划
  - 测试执行
- 发布管理
  - 发布单
  - 发布审批
- 流程中心
  - 流程定义
  - 流程实例
  - 审批任务
- 报表中心
  - 项目健康度
  - 缺陷趋势
  - 资源负载
  - 交付效率
- 系统管理
  - 租户管理（超管）
  - 用户角色
  - 部门岗位
  - 字典配置

## 8. 非功能与安全

- 安全：JWT + RBAC + 数据权限 + 密码加密（BCrypt）+ 操作审计。
- 性能：分页查询、索引优化、热点缓存、异步导出。
- 稳定性：幂等设计、关键操作事务控制、乐观锁。
- 可观测性：接口日志、链路ID、慢SQL监控、告警。
- 合规：审计留痕、附件访问鉴权、数据备份策略。

## 9. 里程碑计划（“尽快上线”版本）

## 9.1 三阶段交付

- 第1阶段（2周）
  - 租户、用户、角色、项目、需求、任务看板
- 第2阶段（2周）
  - 审批流引擎（可配置）、缺陷、测试、发布
- 第3阶段（1~2周）
  - 甘特图、高级图表、性能优化、上线准备

## 9.2 验收标准

- 支持多租户数据隔离并通过权限回归。
- 支持至少3类可配置审批流（立项/发布/变更）。
- 甘特图可展示任务依赖并可拖拽更新时间。
- 报表可按项目、迭代、时间区间筛选。
- 私有化部署脚本可一键启动（Docker Compose）。

## 10. 下一步（进入开发前）

建议先冻结以下产物：

1. 详细ER图（字段级、索引级）
2. OpenAPI 3.0 接口契约
3. 页面原型（低保真）
4. 审批流配置DSL（JSON）
5. 迭代排期与人力计划

