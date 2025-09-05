# MCP信息服务设计文档

## 1. 整体架构图

```mermaid
flowchart TD
    subgraph 客户端层
        A[MCP客户端] --> B1[HTTP/SSE连接]
        A --> B2[STDIO连接]
        A --> B3[MCP HOST连接]
    end
    
    subgraph 传输层
        B1 --> C[Transport适配器]
        B2 --> C
        B3 --> C
    end
    
    subgraph 核心服务层
        C --> D[MCP服务器核心]
        D --> E1[请求处理器]
        D --> E2[工具管理]
        D --> E3[资源管理]
        D --> E4[提示模板管理]
    end
    
    subgraph 业务逻辑层
        E1 --> F1[文件检索]
        E2 --> F2[规范查询工具]
        E3 --> F3[文档资源访问]
        E4 --> F4[规范提示模板]
        F1 --> G[数据转换]
    end
    
    subgraph 数据层
        G --> H1[本地缓存数据库]
        H1 <--> I[文件系统]
        J[日志系统] --> H2[日志存储]
    end
    
    D --> J
```

## 2. 分层设计和核心组件

### 2.1 传输层

传输层负责处理与客户端的通信连接，支持多种连接方式：

- **HTTP/SSE传输**：提供基于HTTP的JSON-RPC请求处理和SSE事件流
- **STDIO传输**：通过标准输入输出与客户端通信
- **MCP HOST传输**：与MCP HOST进行集成

所有传输方式通过统一的Transport接口适配器与核心服务层通信，确保底层通信细节对业务逻辑透明。

### 2.2 核心服务层

核心服务层是整个MCP服务器的中枢，负责处理协议层面的逻辑：

- **MCP服务器核心**：初始化服务器、管理连接状态、协调各模块工作
- **请求处理器**：处理各类JSON-RPC请求并路由到相应的业务逻辑
- **工具管理**：注册、管理和执行各类工具
- **资源管理**：管理可被客户端访问的资源
- **提示模板管理**：管理和提供预定义的提示模板

### 2.3 业务逻辑层

业务逻辑层实现具体的业务功能：

- **文件检索**：扫描Workspace目录，检索MCP相关文档和规范
- **规范查询工具**：提供查询MCP开发规范的工具实现
- **文档资源访问**：提供对MCP文档资源的访问能力
- **规范提示模板**：提供预定义的提示模板，帮助用户快速了解MCP规范
- **数据转换**：将检索到的信息转换为符合MCP规范的数据格式

### 2.4 数据层

数据层负责数据的存储和访问：

- **本地缓存数据库**：使用LevelDB或SQLite存储检索到的MCP规范信息，提高访问速度
- **文件系统**：实际存储MCP文档和规范的原始文件
- **日志系统**：独立的日志记录系统，与业务数据隔离

## 3. 模块依赖关系图

```mermaid
flowchart TD
    subgraph 主要模块
        A[server] --> B[cache]
        A --> C[search]
        A --> D[transform]
        A --> E[logging]
        A --> F[config]
    end
    
    subgraph 辅助模块
        G[utils] --> A
        G --> B
        G --> C
        G --> D
        H[schema] --> A
        H --> D
    end
    
    subgraph 外部依赖
        I[@modelcontextprotocol/sdk] --> A
        J[level/ sqlite] --> B
    end
    
    B --> C
    C --> D
    E --> F
```

## 4. 接口契约定义

### 4.1 核心接口

#### 4.1.1 MCP服务器接口

```typescript
interface MCPInfoServer {
  // 初始化服务器
  init(): Promise<void>;
  // 启动服务器
  start(): Promise<void>;
  // 停止服务器
  stop(): Promise<void>;
  // 设置请求处理器
  setRequestHandlers(): void;
  // 连接传输层
  connectTransport(transport: Transport): Promise<void>;
}
```

#### 4.1.2 缓存管理器接口

```typescript
interface CacheManager {
  // 初始化缓存
  init(): Promise<void>;
  // 获取缓存项
  get<T>(key: string): Promise<T | null>;
  // 设置缓存项
  set<T>(key: string, value: T): Promise<void>;
  // 删除缓存项
  delete(key: string): Promise<void>;
  // 清空缓存
  clear(): Promise<void>;
  // 检查并刷新缓存
  refreshCacheIfNeeded(): Promise<void>;
}
```

#### 4.1.3 文件检索器接口

```typescript
interface FileSearcher {
  // 搜索文件
  searchFiles(pattern: string, directory: string): Promise<string[]>;
  // 读取文件内容
  readFileContent(filePath: string): Promise<string>;
  // 检查文件是否更新
  checkFileUpdates(filePath: string): Promise<boolean>;
  // 扫描目录收集MCP相关信息
  scanForMcpInfo(): Promise<McpInfo[]>;
}
```

#### 4.1.4 数据转换器接口

```typescript
interface DataTransformer {
  // 转换为MCP资源格式
  toResourceFormat(filePath: string, content: string): Resource;
  // 转换为MCP工具格式
  toToolFormat(toolInfo: ToolInfo): Tool;
  // 转换为MCP提示格式
  toPromptFormat(promptInfo: PromptInfo): Prompt;
  // 从JSON-RPC请求提取参数
  extractParamsFromRequest(request: JSONRPCRequest): Record<string, unknown>;
}
```

#### 4.1.5 日志管理器接口

```typescript
interface LogManager {
  // 初始化日志系统
  init(): void;
  // 记录调试信息
  debug(message: string, meta?: Record<string, unknown>): void;
  // 记录普通信息
  info(message: string, meta?: Record<string, unknown>): void;
  // 记录警告信息
  warn(message: string, meta?: Record<string, unknown>): void;
  // 记录错误信息
  error(message: string, error?: Error, meta?: Record<string, unknown>): void;
}
```

### 4.2 MCP协议接口实现

根据MCP 2025-06-18规范，实现以下核心接口：

#### 4.2.1 初始化接口

```typescript
// 实现InitializeRequest处理器
function handleInitialize(request: InitializeRequest): Promise<InitializeResult> {
  // 验证协议版本
  // 返回服务器能力
}
```

#### 4.2.2 工具接口

```typescript
// 实现ListToolsRequest处理器
function handleListTools(request: ListToolsRequest): Promise<ListToolsResult> {
  // 返回可用工具列表
}

// 实现CallToolRequest处理器
function handleCallTool(request: CallToolRequest): Promise<CallToolResult> {
  // 根据工具名调用相应的工具实现
}
```

#### 4.2.3 资源接口

```typescript
// 实现ListResourcesRequest处理器
function handleListResources(request: ListResourcesRequest): Promise<ListResourcesResult> {
  // 返回可用资源列表
}

// 实现ReadResourceRequest处理器
function handleReadResource(request: ReadResourceRequest): Promise<ReadResourceResult> {
  // 根据URI读取资源内容
}
```

#### 4.2.4 提示接口

```typescript
// 实现ListPromptsRequest处理器
function handleListPrompts(request: ListPromptsRequest): Promise<ListPromptsResult> {
  // 返回可用提示模板列表
}

// 实现GetPromptRequest处理器
function handleGetPrompt(request: GetPromptRequest): Promise<GetPromptResult> {
  // 根据名称获取提示模板
}
```

## 5. 数据流向图

```mermaid
flowchart TD
    subgraph 客户端
        A[客户端请求]
        Z[客户端响应]
    end
    
    subgraph MCP服务器
        B[请求解析]
        C[请求路由]
        D[业务处理]
        E[数据访问]
        F[响应生成]
    end
    
    subgraph 数据存储
        G[缓存数据库]
        H[文件系统]
        I[日志存储]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> G
    E --> H
    D --> I
    G --> D
    H --> D
    D --> F
    F --> Z
    
    J[文件变更] --> K[缓存刷新]
    K --> G
```

### 5.1 主要数据流程

1. **请求处理流程**：
   - 客户端发送JSON-RPC请求
   - 传输层接收请求并传递给核心服务器
   - 服务器解析请求并路由到相应处理器
   - 业务处理器根据请求类型执行相应逻辑
   - 如需数据，从缓存或文件系统获取
   - 生成响应并返回给客户端

2. **缓存更新流程**：
   - 服务启动时，检查文件系统变更
   - 如果检测到变更，重新扫描相关文件
   - 将新内容更新到缓存数据库
   - 缓存更新完成后，通知相关组件

3. **日志记录流程**：
   - 各组件在关键操作点生成日志
   - 日志管理器收集并处理日志
   - 日志按级别分类并存储到独立位置

## 6. 异常处理策略

### 6.1 错误类型与处理

| 错误类型 | 错误码 | 处理策略 |
|---------|-------|---------|
| 解析错误 | -32700 | 返回标准JSON-RPC解析错误响应 |
| 无效请求 | -32600 | 返回标准JSON-RPC无效请求响应 |
| 方法未找到 | -32601 | 返回标准JSON-RPC方法未找到响应 |
| 参数无效 | -32602 | 返回标准JSON-RPC参数无效响应 |
| 内部错误 | -32603 | 记录详细错误日志，返回通用错误响应 |
| 文件未找到 | -32001 | 返回友好错误信息，引导用户检查路径 |
| 权限不足 | -32002 | 返回权限不足错误，提示用户获取权限 |
| 缓存错误 | -32003 | 记录错误，尝试重建缓存或直接访问文件 |

### 6.2 异常处理机制

1. **全局异常捕获**：在核心服务层实现全局异常捕获机制，确保所有未处理的异常都能被正确处理并返回适当的错误响应

2. **重试机制**：对网络请求、文件操作等容易失败的操作实现重试机制

3. **降级策略**：当缓存服务不可用时，直接从文件系统读取数据

4. **优雅停机**：在服务关闭时，确保所有资源都被正确释放，避免数据损坏

5. **详细日志**：记录详细的错误信息，包括错误类型、堆栈跟踪和上下文信息，便于问题排查

## 7. 技术栈与依赖

| 类别 | 技术/库 | 用途 | 来源 |
|------|---------|-----|------|
| 主要语言 | Node.js + TypeScript | 服务端开发 | <mcfile name=