# user-login-chain

## 描述
处理用户登录请求：从 HTTP 入口接收凭证，经 controller 调用 service 验证，查询数据库比对密码，签发 JWT 并返回给客户端。

## 链边界

| 边界 | 内容 |
|------|------|
| 起点 | `POST /login` 接收 HTTP 请求（src/routes/auth.ts） |
| 终点 | `res.json({ token })` 返回响应（src/controllers/authController.ts） |
| 副作用边界 | 读取 User 记录（只读，无写入）；签发 JWT token |

**不属于本链的节点：**
- JWT 验证中间件（只保护受保护路由，不参与登录链本身）
- 数据库连接初始化（前置依赖，不是业务节点）

## 节点列表

| 序号 | 文件 | 函数 | 输入 | 输出 | 备注 |
|-----|------|------|------|------|------|
| 1 | src/routes/auth.ts | POST /login 路由 | HTTP req | 转发给 login controller | 入口，无参数校验 |
| 2 | src/controllers/authController.ts | login() | req.body: {email, password} | res.json({token}) | 未处理 user 为 null |
| 3 | src/services/authService.ts | authenticate() | (email: string, password: string) | {token} \| null | 失败返回 null，不抛异常 |
| 4 | src/models/User.ts | User.findOne() | {email} | User \| null | Mongoose 查询 |
| 5 | src/models/User.ts | comparePassword() | pwd: string | boolean | 明文比较，无 bcrypt |

## 已知契约问题

| 编号 | 节点 | 问题 | 证据文件 |
|------|------|------|---------|
| C1 | authController.ts 第 6-7 行 | authenticate() 返回 null 时访问 user.token 抛 TypeError | evidence/TASK-001.md |
| C2 | authService.ts 第 6、8 行 | 两种失败路径均返回裸 null，错误语义丢失 | evidence/TASK-001.md |
| C3 | authController.ts 第 4 行 + authService.ts 第 5 行 | email 为 undefined 时 findOne({}) 返回第一条记录 | evidence/TASK-001.md |
| C4 | authService.ts 第 9 行 | JWT_SECRET 缺失时无 guard，jwt.sign() 抛异常 | evidence/TASK-001.md |
| C5 | authController.ts + authService.ts 全函数 | 无 try/catch，Express 4.x 不自动捕获 async rejection | evidence/TASK-001.md |
