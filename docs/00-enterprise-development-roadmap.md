# LabOps 智能实验室设备预约与运维管理平台 - 企业开发步骤

## 1. 项目定位

LabOps 是一个面向高校实验室的智能设备预约与运维管理平台，用于考研复试展示。系统形态为数据看板型中后台，参考智能制造运营平台、ERP 管理后台与实验室信息化系统。

核心目标：

- 展示完整的软件工程开发流程，而不是只做页面 Demo。
- 前端使用 Vue 3 构建浅色科技风后台系统。
- 后端使用 FastAPI 提供 RESTful API。
- 数据库使用 PostgreSQL。
- 全部环境 Docker 化，便于复试现场演示与部署。
- 功能覆盖预约、设备、报修、数据分析、用户权限、系统运维等模块。

## 2. 企业开发总流程

### 阶段 0：项目初始化

交付物：

- 项目目录结构
- Git 规范
- Docker 基础环境
- 前后端代码工程骨架
- README 与启动说明

主要工作：

- 建立 `frontend`、`backend`、`docs`、`deploy` 等目录。
- 规划开发、测试、生产环境配置。
- 编写 Docker Compose，包含前端、后端、PostgreSQL、Redis、Nginx 可选服务。
- 制定分支规范、提交规范、接口联调规范。

### 阶段 1：需求分析文档

交付物：

- 需求规格说明书
- 用户角色说明
- 功能清单
- 非功能需求
- 复试展示脚本

主要工作：

- 明确系统面向的用户：学生、教师、实验室管理员、维修人员、系统管理员。
- 梳理核心场景：设备预约、预约审批、设备借用、故障报修、维修处理、数据统计。
- 明确展示重点：看板首页、设备运行状态、预约趋势、维修闭环、权限管理。

### 阶段 2：功能模块设计

交付物：

- 模块拆分文档
- 页面清单
- 菜单结构
- 业务流程图
- 权限矩阵

主要模块：

- 工作台：首页指标卡、预约趋势、设备状态、维修统计、实验室利用率。
- 预约管理：预约申请、预约审批、预约记录、日历视图。
- 设备管理：设备档案、设备分类、设备状态、设备维保计划。
- 报修运维：故障上报、工单派发、维修处理、维修评价。
- 数据分析：预约分析、设备利用率、故障分析、实验室负载。
- 用户权限：用户、角色、权限、组织/实验室归属。
- 系统管理：通知公告、操作日志、字典配置。

### 阶段 3：数据库设计

交付物：

- 数据库表结构文档
- ER 关系说明
- 初始化 SQL 或 Alembic 迁移
- 种子数据

设计原则：

- 使用 PostgreSQL。
- 主键统一使用 UUID 或 BigInt，建议演示项目使用 UUID。
- 所有核心表包含 `created_at`、`updated_at`、`deleted_at`。
- 业务状态字段使用枚举或字典表统一维护。
- 预约、设备、报修三条主业务线之间保持清晰外键关系。

核心表：

- `users`：用户表
- `roles`：角色表
- `permissions`：权限表
- `user_roles`：用户角色关联表
- `role_permissions`：角色权限关联表
- `labs`：实验室表
- `device_categories`：设备分类表
- `devices`：设备表
- `device_maintenance_plans`：维保计划表
- `reservations`：预约表
- `reservation_approvals`：预约审批表
- `repair_orders`：报修工单表
- `repair_logs`：维修处理日志表
- `notifications`：通知表
- `operation_logs`：操作日志表

### 阶段 4：接口文档设计

交付物：

- API 模块清单
- 请求/响应字段说明
- 错误码规范
- FastAPI OpenAPI 文档
- Mock 数据约定

接口分类：

- 认证接口：登录、刷新 Token、获取当前用户。
- 工作台接口：指标汇总、趋势图、状态分布、待办列表。
- 预约接口：创建预约、审批预约、取消预约、查询预约。
- 设备接口：设备列表、设备详情、新增设备、更新状态。
- 报修接口：创建报修、派单、处理、完成、评价。
- 分析接口：设备利用率、预约趋势、故障类型分布、实验室负载。
- 系统接口：用户、角色、权限、日志、通知。

### 阶段 5：前端架构设计

交付物：

- Vue 3 项目骨架
- 路由结构
- 状态管理
- API 请求封装
- UI 规范与主题变量

技术建议：

- Vue 3 + TypeScript + Vite
- Pinia 状态管理
- Vue Router
- Element Plus 或 Naive UI
- ECharts 图表
- Axios 请求封装

页面结构：

- 登录页
- 主布局：左侧导航、顶部栏、面包屑、用户菜单
- Dashboard 首页
- 预约管理页
- 设备管理页
- 报修工单页
- 数据分析页
- 用户权限页
- 系统设置页

UI 风格：

- 浅色科技风
- 左侧导航固定
- 顶部栏展示搜索、消息、用户信息
- 指标卡片使用轻渐变、图标、同比环比数字
- 图表以蓝、青、绿、橙为辅助色，避免单一蓝色铺满
- 数据表格保持清晰密度，适合中后台扫描

### 阶段 6：后端架构设计

交付物：

- FastAPI 工程骨架
- 模块化目录
- 数据库连接
- JWT 鉴权
- RBAC 权限校验
- Alembic 迁移
- 单元测试基础

技术建议：

- FastAPI
- SQLAlchemy 2.x
- Alembic
- Pydantic v2
- PostgreSQL
- Redis 可用于缓存、验证码、任务状态
- Pytest

后端目录建议：

```text
backend/
  app/
    api/
      v1/
    core/
    models/
    schemas/
    services/
    repositories/
    dependencies/
    utils/
  alembic/
  tests/
```

### 阶段 7：Docker 化部署

交付物：

- `docker-compose.yml`
- 前端 Dockerfile
- 后端 Dockerfile
- 数据库初始化脚本
- `.env.example`
- 一键启动说明

服务规划：

- `frontend`：Vue 构建后的静态资源或开发服务
- `backend`：FastAPI + Uvicorn
- `postgres`：业务数据库
- `redis`：缓存和异步任务辅助，可选
- `nginx`：生产网关，可选

开发启动目标：

```bash
docker compose up -d --build
```

访问目标：

- 前端：http://localhost:5173
- 后端：http://localhost:8000
- API 文档：http://localhost:8000/docs

### 阶段 8：前后端联调

交付物：

- 联调接口清单
- Mock 数据替换计划
- 页面接口绑定
- 错误处理规范

联调顺序：

1. 登录与当前用户
2. Dashboard 指标和图表
3. 设备列表与状态更新
4. 预约创建与审批
5. 报修工单闭环
6. 分析图表接口
7. 权限控制与菜单过滤

### 阶段 9：测试与质量保障

交付物：

- 后端接口测试
- 前端核心页面测试
- Docker 启动验证
- 演示数据检查
- 复试演示路径验证

重点测试：

- 预约时间冲突校验
- 设备状态变更限制
- 报修工单状态流转
- 角色权限访问控制
- Dashboard 图表数据聚合
- Docker 一键启动是否稳定

### 阶段 10：复试展示准备

交付物：

- 项目介绍 PPT 提纲
- 演示账号
- 演示数据
- 技术亮点总结
- 问答准备

推荐展示顺序：

1. 说明系统背景：高校实验室设备预约混乱、设备利用率难统计、报修流程不透明。
2. 展示架构：Vue 3 + FastAPI + PostgreSQL + Docker。
3. 展示首页看板：关键指标、趋势图、状态分布。
4. 展示核心业务：预约申请、审批、设备状态、报修处理。
5. 展示数据库设计：预约、设备、工单、权限之间的关系。
6. 展示接口文档：FastAPI 自动生成 OpenAPI。
7. 展示 Docker：一键启动，体现工程化能力。

## 3. 推荐迭代节奏

### 第 1 天：需求与设计

- 完成需求文档
- 完成功能模块文档
- 完成角色权限矩阵
- 完成业务流程说明

### 第 2 天：数据库与接口

- 完成 ER 设计
- 完成数据表结构
- 完成 API 文档
- 确定 Mock 数据

### 第 3 天：项目骨架

- 初始化 Vue 3 前端
- 初始化 FastAPI 后端
- 配置 PostgreSQL
- 配置 Docker Compose

### 第 4 天：核心功能

- 登录与权限
- Dashboard 首页
- 设备管理
- 预约管理

### 第 5 天：运维与分析

- 报修工单
- 数据分析
- 通知日志
- 种子数据

### 第 6 天：美化与联调

- 页面视觉优化
- ECharts 图表完善
- 接口联调
- Docker 启动验证

### 第 7 天：复试材料

- README
- PPT 提纲
- 演示脚本
- 技术亮点与问答准备

## 4. 项目目录规划

```text
LabOps/
  docs/
    00-enterprise-development-roadmap.md
    01-requirements.md
    02-modules-rbac-workflows.md
    03-database-er-design.md
    04-api-specification.md
  frontend/
    src/
      api/
      assets/
      components/
      layouts/
      router/
      stores/
      views/
  backend/
    app/
      api/
      core/
      models/
      schemas/
      services/
      repositories/
    alembic/
    tests/
  deploy/
    nginx/
    postgres/
  docker-compose.yml
  .env.example
  README.md
```

## 5. 开发规范

### Git 提交规范

- `feat:` 新功能
- `fix:` 修复问题
- `docs:` 文档
- `style:` 样式调整
- `refactor:` 重构
- `test:` 测试
- `chore:` 工程配置

### 分支建议

- `main`：稳定演示版本
- `dev`：日常开发版本
- `feature/dashboard`：看板开发
- `feature/reservation`：预约模块
- `feature/device`：设备模块
- `feature/repair`：报修模块

### 接口规范

- 统一前缀：`/api/v1`
- 成功响应统一包装：

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

- 分页响应统一结构：

```json
{
  "items": [],
  "total": 0,
  "page": 1,
  "page_size": 10
}
```

### 状态码建议

- `0`：成功
- `40001`：参数错误
- `40101`：未登录或 Token 失效
- `40301`：无权限
- `40401`：资源不存在
- `40901`：业务冲突，例如预约时间冲突
- `50001`：服务器内部错误

## 6. MVP 范围

为了保证复试展示效果，第一版优先做完整闭环，而不是追求功能数量。

MVP 必做：

- 登录页
- 首页 Dashboard
- 设备列表与详情
- 预约申请与审批
- 报修工单流转
- 数据分析图表
- 角色权限基础控制
- Docker 一键启动

MVP 可后置：

- 文件上传
- 短信/邮件通知
- 复杂审批流
- IoT 实时采集
- 多校区组织架构
- 大屏独立展示模式

## 7. 技术亮点包装

复试时可以重点说明：

- 采用前后端分离架构，职责清晰。
- FastAPI 自动生成 OpenAPI 文档，便于接口联调。
- 使用 PostgreSQL 设计真实业务关系，体现数据库建模能力。
- 基于 RBAC 实现角色权限管理。
- 使用 ECharts 做业务数据可视化。
- Docker Compose 实现一键部署，体现工程化与可复现环境。
- 预约、设备、报修形成业务闭环，不只是静态页面。

