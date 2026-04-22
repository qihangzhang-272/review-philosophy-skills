# Round 1 — 宏观审查：映射 user-login-chain

## 本轮目标
建立 user-login-chain 的链边界，映射节点，派发 TASK-001。

## 执行内容

1. 读取 macro-chain-review SKILL.md，确认工作流程
2. 确定链边界：
   - 起点：POST /login（src/routes/auth.ts）
   - 终点：res.json({token})（src/controllers/authController.ts）
   - 副作用：读取 User 记录 + 签发 JWT
   - 排除：JWT 验证中间件（不属于登录链）
3. 映射 5 个节点，写入 chains/user-login-chain.md
4. 创建 QUEUE.md，派发 TASK-001
5. 创建 STATE.md，状态设为 TASK_QUEUED

## 关键发现（初步，待 TASK-001 验证）

- authController.ts 第 6 行：`const user = await authenticate(email, password)` 后直接访问 `user.token`，未检查 null
- authService.ts 第 6 行：`if (!user) return null` — 返回 null 而非抛出异常
- 上下游契约不一致：service 返回 null，controller 未处理

## 状态迁移
UNSELECTED → SELECTED → MAPPED → TASK_QUEUED
