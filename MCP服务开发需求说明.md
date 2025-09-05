<!--
 * @Author: yumiao 3892438971@qq.com
 * @Date: 2025-09-04 11:43:14
 * @LastEditors: yumiao 3892438971@qq.com
 * @FilePath: /modelcontextprotocol/MCP服务开发需求说明.md
 * @Description: 
 * 
-->
# MCP服务开发需求说明

## 项目概述
开发一个遵循MCP（Model Context Protocol）规范的服务，用于对外提供本项目的MCP开发规范和相关信息数据。

## 技术栈
- **主要语言**：Node.js + TypeScript
- **框架**：遵循MCP规范，可使用@modelcontextprotocol/sdk
- **缓存**：本地缓存数据库（如LevelDB、SQLite等）
- **日志**：独立的日志系统（与业务数据隔离）

## 核心功能
### 1. 信息检索与转换
- 检索Workspace目录下关于MCP的各目录和文件信息
- 将检索到的信息转换为MCP规范的数据格式
- 响应接入的查询请求

### 2. 缓存机制
- 初次运行时检索并保存信息到本地缓存数据库
- 服务重启时检查文件更新并刷新缓存
- 支持手动重置更新缓存数据库

### 3. 连接方式支持
- 支持MCP HOST接入（方便大语言模型查询信息和规范）
- 支持Streamable HTTP连接
- 支持SSE（Server-Sent Events）连接
- 支持STDIO连接
- 支持MCP HOST连接

## 日志系统
- 记录服务运行状况和错误信息
- 日志系统需与主要业务信息完全隔离
- 使用单独的object保存和输出日志
- 避免日志影响业务信息的数据结构

## 设计原则
- **模块化**：业务逻辑模块化拆分
- **跨平台**：支持Windows、macOS和Linux
- **可移植**：易于部署和迁移
- **解耦**：各模块间低耦合高内聚

## MCP规范遵循
- 遵循MCP最新版本规范（2025-06-18）
- 实现标准的MCP服务器功能（工具调用、资源管理等）
- 使用标准的JSON-RPC消息格式进行通信
- 支持标准的MCP初始化流程

## 目录结构建议

/mcp-info-service
/src
/server        # MCP服务器实现
/cache         # 缓存管理
/search        # 文件检索功能
/transform     # 数据转换功能
/logging       # 日志系统
/config        # 配置管理
/utils         # 工具函数
/schema          # MCP协议类型定义
/tests           # 测试文件
package.json     # 项目依赖
tsconfig.json    # TypeScript配置
README.md        # 项目说明


## 实现要点
1. 使用@modelcontextprotocol/sdk创建MCP服务器实例
2. 实现多种连接方式的Transport
3. 设计高效的文件检索算法
4. 实现MCP规范的数据转换逻辑
5. 设计健壮的缓存更新机制
6. 实现与业务隔离的日志系统
7. 确保跨平台兼容性
8. 遵循模块化设计原则进行代码组织