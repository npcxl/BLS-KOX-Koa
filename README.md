# BLS-KOX Koa Server

Koa + TypeScript + MySQL + JWT 多租户 SaaS 后端框架，适配 Ant Design Pro 前端。

## 仓库关系

本仓库是从 [BLS-KOX](https://github.com/npcxl/BLS-KOX) 总仓库拆分出的独立后端子项目，对应总仓库中的 `bls-server` 目录。

| 独立仓库 | 说明 | 总仓库路径 |
|---------|------|-----------|
| [BLS-KOX-Admin](https://github.com/npcxl/BLS-KOX-Admin) | React 前端 | `bls-admin/` |
| **BLS-KOX-Koa** (当前) | Koa 后端 | `bls-server/` |
| [BLS-KOX-Java](https://github.com/npcxl/BLS-KOX-Java) | Java 后端 | `bls-java-server/` |
| [BLS-KOX-Event-Service](https://github.com/npcxl/BLS-KOX-Event-Service) | 事件微服务 | `bls-event-service/` |
| [BLS-KOX-Deploy](https://github.com/npcxl/BLS-KOX-Deploy) | 部署配置 | 根目录部署文件 |

## 快速开始

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 填入数据库连接等信息

# 3. 初始化数据库（使用 sql/ 目录下的 SQL 脚本）
npm run db:init

# 4. 启动开发服务器
npm run dev
```

## 默认账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 平台超级管理员 | `admin` | `123456` |
| 租户管理员 | `admin` | `123456` |
| 租户普通用户 | `user` | `123456` |

## 特性

- 共享库共享表，`tenant_id` 行级隔离
- `tenant_id = 0` 平台超级管理员
- RBAC：用户 → 角色 → 菜单/权限标识
- Skill 按钮权限，例如 `system:tenant:add`
- JWT 鉴权与当前用户上下文
- 统一响应、异常处理、参数校验
- Controller / Service / Repository / Model 分层
- 新业务优先使用 `Kysely` 编写类型安全查询

## 技术栈

- **Koa** + **TypeScript**
- **MySQL** + Kysely 查询构建器
- **JWT** 身份认证
- **RBAC** 权限模型
- **Zod** 参数校验

## 目录结构

```
src
├── app.ts              # 应用入口
├── config              # 环境配置
├── core                # 数据库、路由、错误、响应等基础能力
├── middleware           # JWT、租户、权限、错误中间件
├── modules             # 业务模块
│   ├── auth
│   ├── business        # 新业务（优先使用 Kysely）
│   └── system
│       ├── tenant
│       ├── user
│       ├── role
│       └── menu
├── scripts             # 初始化脚本
├── shared              # DTO、类型、工具
└── types               # 类型扩展
```

## 核心 API

- `POST /api/auth/login` — 登录
- `GET /api/auth/profile` — 获取当前用户信息
- `GET /api/system/tenant/list` — 租户列表
- `POST /api/system/tenant/add` — 新增租户
- `PUT /api/system/tenant/edit` — 编辑租户
- `DELETE /api/system/tenant/remove` — 删除租户
- `PUT /api/system/tenant/status` — 更新租户状态

用户、角色、菜单等模块也已按相同规范提供完整 CRUD 接口。

## 数据访问约定

本项目保留现有 MySQL 连接、事务、租户上下文和权限体系不变，仅在"新业务代码"里使用 `Kysely` 编写类型安全的查询。

### 推荐查询写法

```ts
const db = await getDb();

const rows = await db
  .selectFrom('biz_product')
  .select((eb) => [
    eb.ref('product_id').as('id'),
    eb.ref('product_code').as('productCode'),
    eb.ref('product_name').as('productName'),
    eb.ref('created_at').as('createdAt'),
  ])
  .where('deleted', '=', 0)
  .where('tenant_id', '=', tenantId)
  .orderBy('product_id', 'desc')
  .limit(20)
  .offset(0)
  .execute();
```

### 常见约束

- 所有多租户表都要保留 `tenant_id` 过滤
- 所有软删除表都要保留 `deleted = 0`
- 列表接口统一分页、排序、模糊搜索
- 新增/修改时只写允许字段，不要把整段请求体直接入库
