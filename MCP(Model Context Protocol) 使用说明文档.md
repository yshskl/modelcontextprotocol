<!--
 * @Author: yumiao 3892438971@qq.com
 * @Date: 2025-09-04 11:07:36
 * @LastEditors: yumiao 3892438971@qq.com
 * @FilePath: /modelcontextprotocol/MCP(Model Context Protocol) 使用说明文档.md
 * @Description: 
 * 
-->
# MCP(Model Context Protocol) 使用说明文档

## 1. 项目概述

### 1.1 MCP的定义与价值

MCP(Model Context Protocol)是一种用于AI模型与外部工具、资源交互的标准化通信协议。它的主要目的是为AI模型提供一种统一、安全、高效的方式来访问和使用各种外部功能，从而扩展AI模型的能力边界。

MCP的核心价值在于：
- **标准化接口**：提供统一的通信协议，简化AI模型与外部系统的集成过程
- **安全可控**：实现严格的权限控制和安全审计机制
- **功能扩展**：允许AI模型访问各种外部工具、数据和服务
- **跨平台兼容**：支持多种连接方式和运行环境

### 1.2 MCP的整体架构

MCP采用客户端-服务器架构，主要包含以下组件：

**客户端**：
- 通常是AI模型或集成了AI模型的应用程序
- 负责发起请求并处理响应
- 支持多种连接方式(stdio、HTTP等)

**服务器**：
- 接收并处理来自客户端的请求
- 提供各种工具和资源的具体实现
- 执行安全性检查和权限验证
- 返回处理结果给客户端

**通信流程**：
1. 客户端通过选定的连接方式连接到MCP服务器
2. 客户端发送符合JSON-RPC规范的请求消息
3. 服务器解析请求，执行相应的功能或操作
4. 服务器将执行结果封装为JSON-RPC响应消息并返回
5. 客户端接收并解析响应，获取结果

### 1.3 MCP支持的核心功能

MCP支持以下核心功能：

**工具(Tools)**：
- 各种可执行的功能模块，如文件操作、网络请求、数据处理等
- 每个工具都有明确的输入参数和输出格式
- 支持自定义工具扩展

**资源(Resources)**：
- 可供AI模型访问的数据和内容
- 包括提示模板、知识库、配置信息等
- 支持动态加载和更新

**提示(Prompts)**：
- 预定义的提示模板，帮助AI模型生成更精准的输出
- 支持参数化和动态填充
- 可根据场景需求进行定制

## 2. 连接方式详解

### 2.1 stdio连接方式

#### 2.1.1 工作原理

stdio连接方式是指客户端启动MCP服务器作为子进程，并通过标准输入输出流(stdin/stdout)进行通信。这种方式适合于单机部署的场景，具有低延迟、高吞吐量的特点。

#### 2.1.2 消息传输机制

- 客户端通过标准输入(stdin)向服务器发送消息
- 服务器通过标准输出(stdout)向客户端发送消息
- 消息采用UTF-8编码的JSON-RPC格式
- 每条消息以换行符(\n)作为分隔符

#### 2.1.3 消息格式要求

- 必须是有效的JSON格式
- 必须符合JSON-RPC 2.0规范
- 采用UTF-8编码
- 每条消息以换行符(\n)结尾

#### 2.1.4 日志处理

- 服务器的日志输出到标准错误(stderr)流
- 客户端可以捕获并处理这些日志信息
- 支持不同级别的日志(DEBUG、INFO、WARN、ERROR等)

#### 2.1.5 安全注意事项

- 由于stdio连接方式在同一进程空间内通信，需要注意进程权限问题
- 客户端应确保启动的服务器进程具有适当的权限
- 避免在高权限环境下运行不受信任的服务器代码

#### 2.1.6 连接示例代码

```python
# Python示例：使用stdio方式连接MCP服务器
import subprocess
import json
import sys

# 启动MCP服务器作为子进程
server_process = subprocess.Popen(
    ['path/to/mcp-server'],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)

# 发送请求函数
def send_request(method, params):
    request = {
        'jsonrpc': '2.0',
        'method': method,
        'params': params,
        'id': 1
    }
    # 发送请求，注意添加换行符
    server_process.stdin.write(json.dumps(request) + '\n')
    server_process.stdin.flush()
    
    # 读取响应
    response_line = server_process.stdout.readline()
    return json.loads(response_line)

# 示例：调用一个工具
result = send_request(
    'mcp.tool.example',
    {'param1': 'value1', 'param2': 'value2'}
)

print(f"响应结果: {result}")

# 关闭服务器进程
server_process.terminate()
```

### 2.2 Streamable HTTP连接方式

#### 2.2.1 工作原理

Streamable HTTP连接方式是指MCP服务器作为独立的HTTP服务运行，客户端通过HTTP请求与服务器通信。这种方式适合于网络分布式部署的场景，支持跨网络、跨平台通信。

#### 2.2.2 支持的HTTP方法

- **POST**：用于发送请求并接收响应
- **GET**：主要用于查询服务器状态和获取元数据
- 支持标准的HTTP状态码

#### 2.2.3 SSE流的使用

- 支持Server-Sent Events(SSE)实现流式通信
- 适用于需要长时间运行或实时更新的操作
- 客户端可以通过监听SSE流获取实时更新

#### 2.2.4 必要的HTTP头

- **Mcp-Session-Id**：会话标识，用于维持会话状态
- **MCP-Protocol-Version**：使用的MCP协议版本
- **Content-Type**：通常为application/json
- **Accept**：指定可接受的响应格式

#### 2.2.5 安全注意事项

- 建议在生产环境中使用HTTPS加密通信
- 服务器应验证Origin头，防止跨站请求伪造
- 实现适当的身份验证和授权机制
- 设置合理的请求大小和频率限制

#### 2.2.6 连接示例代码

```python
# Python示例：使用HTTP方式连接MCP服务器
import requests
import json

# 服务器URL
server_url = 'http://localhost:8080/mcp'

# 会话ID和协议版本
headers = {
    'Mcp-Session-Id': 'session-123456',
    'MCP-Protocol-Version': '2.0',
    'Content-Type': 'application/json'
}

# 发送请求函数
def send_http_request(method, params):
    request = {
        'jsonrpc': '2.0',
        'method': method,
        'params': params,
        'id': 1
    }
    response = requests.post(
        server_url,
        headers=headers,
        data=json.dumps(request)
    )
    return response.json()

# 示例：调用一个工具
result = send_http_request(
    'mcp.tool.example',
    {'param1': 'value1', 'param2': 'value2'}
)

print(f"响应结果: {result}")

# SSE流示例
import sseclient

def listen_to_sse():
    stream_url = f"{server_url}/stream?session_id=session-123456"
    response = requests.get(stream_url, stream=True, headers=headers)
    client = sseclient.SSEClient(response)
    for event in client.events():
        if event.data:
            print(f"收到SSE事件: {event.data}")
```

## 3. 请求响应规范

### 3.1 MCP使用的JSON-RPC消息格式

MCP基于JSON-RPC 2.0规范，使用以下消息格式：

**请求消息格式**：
```json
{
  "jsonrpc": "2.0",
  "method": "方法名称",
  "params": {"参数名": "参数值"},  // 可选
  "id": "请求ID"  // 可选，如果不需要响应则省略
}
```

**响应消息格式**：
```json
{
  "jsonrpc": "2.0",
  "result": {"结果字段": "结果值"},  // 成功时返回
  "error": {"code": 错误码, "message": "错误消息"},  // 失败时返回
  "id": "请求ID"  // 与请求中的ID对应
}
```

### 3.2 必须包含的字段

**请求消息必须包含**：
- `jsonrpc`: 固定值为"2.0"
- `method`: 要调用的方法名称

**响应消息必须包含**：
- `jsonrpc`: 固定值为"2.0"
- `id`: 与请求中的ID对应
- `result` 或 `error`: 二选一，成功时返回result，失败时返回error

### 3.3 请求-响应的标准流程

1. 客户端构建并发送符合JSON-RPC规范的请求消息
2. 服务器接收请求并进行验证
3. 服务器根据请求方法执行相应的操作
4. 服务器构建响应消息
   - 如果执行成功，包含result字段
   - 如果执行失败，包含error字段
5. 服务器发送响应消息给客户端
6. 客户端接收并解析响应消息
7. 客户端根据响应结果执行后续操作

### 3.4 各种类型请求的示例

**调用工具请求**：
```json
{
  "jsonrpc": "2.0",
  "method": "mcp.tool.file.read",
  "params": {
    "filePath": "/path/to/file.txt"
  },
  "id": "req-001"
}
```

**获取资源请求**：
```json
{
  "jsonrpc": "2.0",
  "method": "mcp.resource.get",
  "params": {
    "resourceType": "prompt",
    "resourceId": "welcome-message"
  },
  "id": "req-002"
}
```

**查询服务器能力请求**：
```json
{
  "jsonrpc": "2.0",
  "method": "mcp.server.capabilities",
  "id": "req-003"
}
```

### 3.5 各种类型响应的示例

**成功响应示例**：
```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": "文件内容示例",
    "status": "success"
  },
  "id": "req-001"
}
```

**错误响应示例**：
```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32601,
    "message": "Method not found",
    "data": "未找到指定的方法: mcp.tool.nonexistent"
  },
  "id": "req-004"
}
```

**批量响应示例**：
```json
[
  {
    "jsonrpc": "2.0",
    "result": {"status": "success"},
    "id": "req-001"
  },
  {
    "jsonrpc": "2.0",
    "error": {
      "code": -32602,
      "message": "Invalid params"
    },
    "id": "req-002"
  }
]
```

## 4. 错误处理方法

### 4.1 标准的JSON-RPC错误代码及含义

MCP使用标准的JSON-RPC 2.0错误代码，具体如下：

| 错误代码 | 错误名称 | 含义 |
|---------|---------|------|
| -32700 | Parse error | JSON解析错误 |
| -32600 | Invalid Request | 无效的请求格式 |
| -32601 | Method not found | 未找到请求的方法 |
| -32602 | Invalid params | 无效的参数 |
| -32603 | Internal error | 服务器内部错误 |
| -32000 至 -32099 | Server error | 服务器自定义错误 |

### 4.2 工具错误(isError字段)的处理方式

在工具执行过程中，除了JSON-RPC标准错误外，还可能出现工具特定的错误。这些错误通常包含在响应的result字段中，并通过isError标记来识别：

```json
{
  "jsonrpc": "2.0",
  "result": {
    "isError": true,
    "errorType": "FileNotFound",
    "errorMessage": "找不到指定的文件",
    "details": {
      "filePath": "/path/to/nonexistent.txt"
    }
  },
  "id": "req-005"
}
```

处理工具错误的建议方式：
1. 检查响应中的result.isError字段
2. 如果isError为true，根据errorType和errorMessage进行相应处理
3. 可以利用details字段中的额外信息进行更精细的错误处理

### 4.3 常见连接问题的排查步骤

当遇到连接问题时，可以按照以下步骤进行排查：

1. **检查服务器是否正常运行**
   - 对于stdio方式，检查进程是否存在
   - 对于HTTP方式，尝试使用curl或浏览器访问服务器URL

2. **验证连接配置是否正确**
   - 检查服务器地址、端口是否正确
   - 确认认证信息(如会话ID)是否有效
   - 检查必要的HTTP头是否正确设置

3. **检查消息格式是否符合规范**
   - 验证JSON格式是否正确
   - 确认是否包含所有必需的字段
   - 检查参数类型和值是否符合要求

4. **查看日志信息**
   - 检查服务器日志(stderr或日志文件)
   - 检查客户端日志，查看发送和接收的消息

5. **网络问题排查(仅HTTP方式)**
   - 检查网络连接是否正常
   - 确认防火墙设置是否允许通信
   - 尝试使用telnet测试端口连通性

### 4.4 常见错误情况的处理建议

**连接超时**
- 增加超时时间设置
- 检查网络状况和服务器负载
- 考虑使用异步请求方式

**认证失败**
- 检查认证信息是否正确
- 确认会话是否过期，必要时重新建立会话
- 联系服务器管理员确认权限设置

**方法不存在**
- 检查方法名称拼写是否正确
- 确认服务器是否支持该方法
- 查阅服务器文档，了解支持的方法列表

**参数无效**
- 仔细检查参数名称和值是否符合要求
- 确认参数类型是否正确(字符串、数字、布尔值等)
- 参考方法文档，了解参数的格式和约束

**服务器内部错误**
- 记录错误详情，包括时间、请求内容等
- 尝试重试请求，看是否是临时问题
- 联系服务器管理员进行排查

## 5. 获取服务能力

### 5.1 如何获取服务器支持的所有工具

要获取MCP服务器支持的所有工具，可以发送以下请求：

```json
{
  "jsonrpc": "2.0",
  "method": "mcp.server.list_tools",
  "id": "tools_query_001"
}
```

响应将包含服务器支持的所有工具列表，以及每个工具的详细信息，如名称、描述、参数要求等。

### 5.2 如何获取服务器支持的所有资源

要获取MCP服务器支持的所有资源，可以发送以下请求：

```json
{
  "jsonrpc": "2.0",
  "method": "mcp.server.list_resources",
  "params": {
    "resourceType": "all"  // 可选，指定资源类型，如"prompt"、"schema"等
  },
  "id": "resources_query_001"
}
```

响应将包含服务器支持的所有资源列表，包括资源ID、类型、版本等信息。

### 5.3 如何获取服务器支持的所有提示模板

要获取MCP服务器支持的所有提示模板，可以发送以下请求：

```json
{
  "jsonrpc": "2.0",
  "method": "mcp.server.list_prompts",
  "params": {
    "category": "all"  // 可选，按类别筛选
  },
  "id": "prompts_query_001"
}
```

响应将包含服务器支持的所有提示模板列表，以及每个模板的详细信息，如名称、描述、参数等。

### 5.4 获取这些信息的请求示例

**stdio方式获取工具列表**：
```bash
# 通过echo和管道发送请求
echo '{"jsonrpc":"2.0","method":"mcp.server.list_tools","id":1}' | path/to/mcp-server
```

**HTTP方式获取资源列表**：
```bash
# 使用curl发送HTTP请求
curl -X POST http://localhost:8080/mcp \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: session-123456" \
  -H "MCP-Protocol-Version: 2.0" \
  -d '{"jsonrpc":"2.0","method":"mcp.server.list_resources","id":1}'
```

**获取特定提示模板详情**：
```json
{
  "jsonrpc": "2.0",
  "method": "mcp.server.get_prompt",
  "params": {
    "promptId": "customer_service_greeting"
  },
  "id": "prompt_detail_001"
}
```

## 6. 项目代码结构

### 6.1 MCP项目的主要目录结构

MCP项目采用模块化的设计，主要目录结构如下：

```
modelcontextprotocol/
├── .github/           # GitHub配置文件
│   ├── CODEOWNERS     # 代码所有者配置
│   └── workflows/     # GitHub Actions工作流
├── blog/              # 项目博客源码
├── docs/              # 项目文档
│   ├── about/         # 关于项目的信息
│   ├── community/     # 社区相关文档
│   ├── development/   # 开发指南
│   ├── docs/          # 详细文档
│   ├── images/        # 文档图片资源
│   ├── quickstart/    # 快速入门指南
│   └── specification/ # 协议规范文档
├── schema/            # MCP协议Schema定义
│   ├── 2023-09-18/    # 历史版本Schema
│   ├── 2024-11-05/    # 当前版本Schema
│   ├── 2025-03-26/    # 未来版本Schema
│   └── draft/         # 草稿版本Schema
├── package.json       # NPM包配置
└── tsconfig.json      # TypeScript配置
```

### 6.2 每个目录的作用

- **.github/**：包含GitHub相关的配置文件，如代码所有者、CI/CD工作流等
- **blog/**：项目博客的源码，用于发布项目动态、教程和文章
- **docs/**：项目的主要文档，包括用户指南、开发文档、API参考等
- **schema/**：包含MCP协议的Schema定义，按版本组织，确保协议的一致性和兼容性

### 6.3 核心文件及其功能

- **package.json**：定义项目的依赖、脚本和元数据
- **tsconfig.json**：TypeScript编译器配置
- **schema/[version]/schema.json**：各版本MCP协议的JSON Schema定义
- **schema/[version]/schema.ts**：各版本MCP协议的TypeScript类型定义
- **docs/docs.json**：文档结构配置文件

### 6.4 不同版本规范的组织方式

MCP采用时间戳版本号的方式来组织不同版本的协议规范，具体如下：

1. **版本命名规则**：使用"YYYY-MM-DD"格式的时间戳作为版本号
2. **版本目录结构**：每个版本的Schema定义存放在schema/[version]/目录下
3. **版本兼容性**：
   - 新版本通常向下兼容旧版本
   - 重大变更会在版本说明中明确指出
4. **草稿版本**：正在开发中的功能会先放在draft/目录下
5. **版本迁移指南**：在specification/versioning.mdx文件中提供版本迁移的详细指南

通过这种方式，MCP能够在不断演进的同时，确保不同版本之间的兼容性和可迁移性，为用户提供稳定可靠的协议体验。