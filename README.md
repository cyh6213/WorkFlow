# WorkFlow - AI Agent 工作流编排平台

<div align="center">

[![License](https://img.shields.io/badge/license-apache2.0-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen.svg)](https://spring.io/)

</div>

## 项目介绍

**WorkFlow** 是一个企业级 AI Agent 工作流编排平台，支持用户通过可视化方式编排大模型节点、插件与逻辑控制。平台提供了强大的工作流引擎，能够将 JSON 定义的节点、边与数据引用解析转换为 DAG 图，实现复杂的业务流程编排。

## 技术栈

| 分类 | 技术 | 说明 |
|------|------|------|
| 框架 | Spring Boot 3.5 | 微服务框架 |
| 持久层 | MyBatis-Plus 3.5 | ORM 框架 |
| 数据库 | MySQL | 业务数据存储 |
| 缓存 | Redis | 分布式缓存 |
| 对象存储 | MinIO | 文件存储 |
| 大模型 | Spring AI | AI 模型统一抽象层 |
| 实时推送 | SSE | 服务端事件推送 |
| 插件协议 | MCP | 模型上下文协议 |

## 核心架构

### 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                    前端表达层 (React)                      │
│     工作流编排 │ 节点配置 │ 执行监控 │ 实时预览               │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  控制台中枢层 (Hub)                        │
│   用户鉴权 │ 模型管理 │ 流程元数据 │ 执行调度                │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    工作流引擎层                            │
│   DSL解析 │ DAG构建 │ 节点执行 │ 消息回调                  │
└─────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│     节点执行器        │         │      插件适配器       │
│  (策略模式 + 模板方法)│         │   (适配器模式)       │
└─────────────────────┘         └─────────────────────┘
```

### 核心技术实现

#### 1. DSL 到 DAG 图解析转换

基于 JSON 定义节点、边与数据引用，完成 DSL 到 DAG 图的解析转换，构建节点依赖与分支路由逻辑。

**节点六种状态设计：**
- `INIT` - 初始化状态
- `RUNNING` - 执行中
- `SUCCESS` - 执行成功
- `ERROR` - 执行失败
- `SKIP` - 跳过执行
- `INTERRUPT` - 中断

**解决的核心问题：**
- 多分支汇聚：支持并发分支的汇聚与合并
- 无效节点自动跳过：根据条件判断自动跳过不必要的节点

#### 2. 实时消息推送机制

基于 `WorkflowMsgCallback` 消息总线搭建异步消费线程，实时消费队列事件并通过 `SseEmitter` 推送到前端。

**实现效果：**
- **LLM 流式打字机效果**：实时推送 token 级响应
- **节点执行进度实时展示**：可视化显示每个节点的执行状态

#### 3. 节点执行器设计模式

基于**模板方法 + 策略模式**抽象 `AbstractNodeExecutor` 通用基类：

**父类统一实现：**
- 超时控制
- 重试机制（支持固定间隔、线性退避、指数退避）
- 分级异常捕获

**子类差异化实现：**
- 根据节点类型动态匹配执行策略
- 实现具体业务逻辑

**执行器层次结构：**

```java
AbstractNodeExecutor (模板方法)
    ├── StartNodeExecutor
    ├── LLMNodeExecutor
    ├── PluginNodeExecutor
    └── EndNodeExecutor
```

#### 4. 插件体系兼容统一

通过**适配器模式**实现三种插件体系兼容统一，基于 Link + Tool 核心联动架构：

**核心能力：**
- FastJSON 实现 JSON Schema 自动解析
- 转化为可直接调用的插件对象
- 支持多种插件协议（MCP、Link、自定义）

## 项目结构

```
WorkFlow/
├── console/                    # 控制台服务
│   ├── backend/                # Spring Boot 后端
│   │   ├── hub/               # 核心 API 服务
│   │   ├── commons/           # 公共模块
│   │   └── toolkit/           # 工具服务
│   └── frontend/               # React 前端
├── core/                       # Python 工作流引擎（稳定版）
│   ├── agent/                  # Agent 核心实现
│   ├── plugin/                 # 插件服务
│   ├── workflow/               # 工作流引擎
│   └── common/                 # 公共工具
├── core-workflow-java/         # Java 工作流引擎
│   └── src/main/java/
│       └── com/example/workflow/
│           ├── WorkflowApplication.java
│           ├── engine/         # 工作流引擎核心
│           │   ├── WorkflowEngine.java
│           │   ├── VariablePool.java
│           │   └── node/       # 节点执行器
│           │       ├── AbstractNodeExecutor.java
│           │       ├── NodeExecutor.java
│           │       └── callback/
│           │           └── WorkflowMsgCallback.java
│           └── flow/           # 工作流服务
└── docker/                     # Docker 部署配置
```

## 快速开始

### 环境要求

- JDK 21+
- Maven 3.8+
- Docker 20.10+
- MySQL 8.0+
- Redis 7.0+

### 本地开发

```bash
# 进入 Java 工作流引擎目录
cd core-workflow-java

# 编译项目
mvn clean package -DskipTests

# 运行应用
java -jar target/workflow-java.jar

# 健康检查
curl http://localhost:7881/actuator/health
```

### Docker 部署

```bash
# 构建镜像
docker build -t workflow-engine:latest .

# 运行容器
docker run -p 7880:7880 \
  -e MYSQL_HOST=localhost \
  -e REDIS_HOST=localhost \
  -e MINIO_ENDPOINT=http://localhost:9000 \
  workflow-engine:latest
```

## 核心功能

### 1. 可视化工作流编排

- 拖拽式节点编排
- 实时预览和调试
- 支持条件分支、并行执行
- 节点参数可视化配置

### 2. 工作流执行引擎

- DSL 定义解析
- DAG 图构建与拓扑排序
- 节点间数据传递（VariablePool）
- 多分支汇聚与条件路由

### 3. SSE 实时推送

- LLM 流式响应实时推送
- 节点执行进度实时更新
- 支持多种消息类型（开始、执行中、结束、中断）

### 4. 插件集成

- 支持 MCP 协议插件
- 支持自定义插件注册
- JSON Schema 自动解析

## API 示例

### 执行工作流

```bash
curl -X POST http://localhost:7880/api/workflow/execute \
  -H "Content-Type: application/json" \
  -d '{
    "workflowId": "wf-001",
    "inputs": {
      "input": "用户输入内容"
    }
  }'
```

### SSE 实时流

```bash
curl -N http://localhost:7880/api/workflow/stream/wf-001
```

## 配置说明

### 应用配置 (`application.yml`)

```yaml
server:
  port: 7880

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/example_db
    username: admin
    password: password
  
  data:
    redis:
      host: localhost
      port: 6379

minio:
  endpoint: http://localhost:9000
  access-key: minioadmin
  secret-key: minioadmin
```

## 技术亮点

1. **DSL 驱动架构**：基于 JSON 的工作流定义，支持灵活的流程编排
2. **策略模式应用**：节点执行器支持动态策略匹配
3. **异步消息总线**：基于队列的消息传递机制
4. **SSE 实时推送**：实现低延迟的实时状态更新
5. **适配器模式**：统一多种插件协议的接入方式

## 学习资源

- [Spring AI 官方文档](https://docs.spring.io/spring-ai/reference/)
- [MyBatis-Plus 文档](https://baomidou.com/)
- [MCP 协议规范](https://mcp.langchain.com/)

## 贡献指南

欢迎提交 Issue 和 Pull Request。

## 开源协议

本项目基于 Apache 2.0 协议开源。

---

**WorkFlow** - 让 AI Agent 工作流编排更简单