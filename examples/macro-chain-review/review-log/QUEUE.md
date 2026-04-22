# 任务队列

## 调查中
（无）

## 待调查
（无）

## 待复查
- [ ] TASK-005：复查 TASK-002/003/004 修复方案，验证 C1-C5 全部覆盖，无新引入问题

## 已完成
- [x] TASK-000：映射 user-login-chain 的完整节点列表和链边界
- [x] TASK-001：对抗性审查，发现 5 个 CONFIRMED 问题，证据写入 evidence/TASK-001.md
- [x] TASK-002：修复 authController.login() 的 null 处理（C1/C2/C5）
- [x] TASK-003：修复 email 空值校验（C3）
- [x] TASK-004：修复 JWT_SECRET 缺失 guard（C4）
