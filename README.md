# progan-room

> 一个轻量级的多人在线房间服务，提供房间创建、成员管理、权限控制与实时消息广播能力，可作为聊天室、游戏房间、协作白板等场景的后端基础。

> 🚧 **首版说明**：本页基于仓库名推测，将项目定位为「多人在线房间服务」。功能列表、技术选型与运行命令均为建议值，请按实际项目情况修正；确认后我会同步更新线上版本。

## 目录

- [项目背景](#项目背景)
- [核心特性](#核心特性)
- [技术架构](#技术架构)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
- [使用示例](#使用示例)
- [配置](#配置)
- [项目结构](#项目结构)
- [路线图](#路线图)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 项目背景

实时协作类应用（聊天室、多人游戏、在线白板、语音房）背后都需要一套通用的「房间」抽象：谁可以创建房间、谁可以加入、成员之间如何同步状态、房间何时销毁。`progan-room` 把这些共性能力抽离成一个独立服务，让业务方专注于上层场景，而不必重复实现连接管理与状态同步。

设计目标：

- **轻量**：单机即可运行，不依赖外部中间件即可启动。
- **易用**：提供清晰的协议与 WebSocket 接口，几分钟内接入。
- **可替换**：存储与传输层可插拔，便于按需接入 Redis / PostgreSQL。

## 核心特性

- **房间生命周期**：创建、加入、退出、解散，支持房间容量上限与过期回收。
- **成员与权限**：房主 / 管理员 / 普通成员三级角色，区分踢人、禁言、转让等权限。
- **实时消息**：基于 WebSocket 的房间广播、私聊与系统通知。
- **状态同步**：房间状态快照 + 增量更新，断线重连后可快速恢复上下文。
- **事件钩子**：房间创建、成员变动等事件可通过回调接入业务逻辑。
- **可观测性**：结构化日志与基础运行指标输出。

## 技术架构

```
客户端 A ─┐
客户端 B ─┼─ WebSocket ─> 连接网关 ─> 房间管理器 ─> 状态存储
客户端 C ─┘                    │            │
                               └─ 鉴权中间件   └─ 事件总线
```

- **连接网关**：负责 WebSocket 握手、心跳检测与连接映射。
- **房间管理器**：房间与成员的核心状态机，处理加入/退出/广播等指令。
- **状态存储**：默认内存实现，可替换为 Redis 等持久化后端。
- **事件总线**：向业务层广播房间内发生的关键事件。

## 技术栈

- **语言 / 运行时**：TypeScript 5.x + Node.js 18+
- **实时通信**：WebSocket（`ws`）
- **配置与校验**：`dotenv` + `zod`
- **测试**：Vitest
- **容器化**：Docker（可选）

## 快速开始

### 前置要求

- Node.js >= 18
- npm >= 9（或 pnpm / yarn）
- Docker（可选，用于容器化部署）

### 安装

```bash
git clone https://github.com/promacgan/progan-room.git
cd progan-room

npm install
cp .env.example .env    # 按需修改配置
```

### 运行

```bash
# 开发模式（热重载）
npm run dev

# 生产模式
npm run build
npm start
```

服务默认监听 `ws://localhost:3000`，健康检查地址为 `GET http://localhost:3000/health`。

## 使用示例

客户端通过 WebSocket 连接后发送 JSON 指令：

```js
const ws = new WebSocket('ws://localhost:3000');

ws.onopen = () => {
  // 创建房间
  ws.send(JSON.stringify({ type: 'room:create', payload: { name: 'demo' } }));
};

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log(message);
};
```

加入房间：

```json
{ "type": "room:join", "payload": { "roomId": "<room-id>", "nickname": "alice" } }
```

广播消息：

```json
{ "type": "message:send", "payload": { "roomId": "<room-id>", "text": "hello" } }
```

服务端响应统一为 `{ type, payload, timestamp }` 结构，错误以 `type: "error"` 返回。

## 配置

通过 `.env` 文件进行配置，参考 `.env.example`：

```env
PORT=3000
HOST=0.0.0.0
MAX_ROOM_SIZE=50
ROOM_TTL_MINUTES=120
HEARTBEAT_INTERVAL_MS=30000
LOG_LEVEL=info
```

> 注意：请勿将真实密钥提交到版本库。

## 项目结构

```
.
├── src/
│   ├── gateway/       # WebSocket 连接网关
│   ├── room/          # 房间与成员状态机
│   ├── auth/          # 鉴权中间件
│   ├── events/        # 事件总线
│   └── index.ts       # 服务入口
├── tests/             # 单元测试与集成测试
├── docs/              # 设计文档与协议说明
├── .env.example       # 配置示例
└── README.md
```

## 路线图

- [ ] 房间状态持久化（Redis / PostgreSQL）
- [ ] 水平扩展与跨节点房间同步
- [ ] 鉴权接入（JWT / OAuth）
- [ ] REST 管理接口与 OpenAPI 文档
- [ ] 客户端 SDK（TypeScript / Python）

## 常见问题

**Q: 需要数据库吗？**  
A: 不需要。默认使用内存存储，重启后房间数据清空；如需持久化可接入 Redis。

**Q: 支持多少人同时在线？**  
A: 单实例可支撑数百个并发连接，具体取决于消息频率；更高并发建议多实例部署并接入共享存储。

**Q: 如何扩展自定义指令？**  
A: 在 `src/gateway` 中注册新的消息类型处理器，并通过事件总线接入业务逻辑。

## 贡献

欢迎提交 Issue 和 Pull Request。提交前请确保 `npm test` 通过，并遵循现有的代码风格。

## 许可证

本项目采用 [MIT](LICENSE) 许可证。
