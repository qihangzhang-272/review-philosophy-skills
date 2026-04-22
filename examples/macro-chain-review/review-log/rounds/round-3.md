# Round 3 — 修复执行：TASK-002 / TASK-003 / TASK-004

## 本轮目标

执行 TASK-002、TASK-003、TASK-004，对 5 个 CONFIRMED 问题提出具体修复方案，推进状态至 VERIFY_PENDING。

## 读取的文件

- `review-log/STATE.md`：状态 FIX_PENDING，下一步执行修复
- `review-log/QUEUE.md`：TASK-002/003/004 待执行
- `review-log/evidence/TASK-001.md`：5 个 CONFIRMED 问题的代码证据
- `review-log/chains/user-login-chain.md`：链条节点和契约问题汇总
- `review-log/rounds/round-1.md`：链条映射记录
- `review-log/rounds/round-2.md`：对抗性审查记录（5 个 CONFIRMED 问题）

---

## TASK-002：修复 authController.login() 的 null 处理（C1 / C2 / C5）

### 问题回顾

- C1：`user` 为 null 时访问 `user.token` 抛 TypeError
- C2：两种失败路径均返回裸 null，错误语义丢失
- C5：整个 controller 无 try/catch，Express 4.x 不自动捕获 async rejection

### 修复方案

**修复前（authController.ts）：**

```typescript
export const login = async (req: Request, res: Response) => {
  const { email, password } = req.body;
  const user = await authenticate(email, password);
  res.json({ token: user.token });
};
```

**修复后（authController.ts）：**

```typescript
export const login = async (req: Request, res: Response, next: NextFunction) => {
  try {
    const { email, password } = req.body;

    // C3 修复：空值校验（见 TASK-003）
    if (!email || !password) {
      return res.status(400).json({ error: 'email 和 password 不能为空' });
    }

    const result = await authenticate(email, password);

    // C1 修复：检查 null 返回
    if (result === null) {
      return res.status(401).json({ error: '用户名或密码错误' });
    }

    // C2 修复：如果 service 返回带 code 的错误对象，可进一步区分
    if ('code' in result) {
      return res.status(401).json({ error: result.message });
    }

    res.json({ token: result.token });
  } catch (err) {
    // C5 修复：捕获所有异步异常，传递给 Express 错误处理中间件
    next(err);
  }
};
```

**修复后（authService.ts）— 配合 C2 修复，返回带语义的错误对象：**

```typescript
type AuthResult = { token: string } | { code: string; message: string } | null;

export const authenticate = async (
  email: string,
  password: string
): Promise<AuthResult> => {
  try {
    const user = await User.findOne({ email });
    if (!user) {
      return { code: 'USER_NOT_FOUND', message: '用户不存在' };
    }

    const valid = user.comparePassword(password);
    if (!valid) {
      return { code: 'INVALID_PASSWORD', message: '密码错误' };
    }

    // C4 修复：见 TASK-004
    const secret = process.env.JWT_SECRET;
    if (!secret) {
      throw new Error('JWT_SECRET 未配置，服务器配置错误');
    }

    const token = jwt.sign({ id: user._id }, secret);
    return { token };
  } catch (err) {
    // C5 修复：重新抛出，让 controller 的 try/catch 捕获
    throw err;
  }
};
```

### 结论

TASK-002 修复完成（覆盖 C1、C2、C5）。

---

## TASK-003：修复 email 空值校验（C3）

### 问题回顾

- C3：email 为 undefined 时，`User.findOne({ email: undefined })` 等价于 `User.findOne({})`，返回第一条记录，存在安全漏洞

### 修复方案

**修复位置 1：authController.ts（入口校验）**

```typescript
if (!email || typeof email !== 'string' || email.trim() === '') {
  return res.status(400).json({ error: 'email 不能为空' });
}
if (!password || typeof password !== 'string' || password.trim() === '') {
  return res.status(400).json({ error: 'password 不能为空' });
}
```

**修复位置 2：authService.ts（防御性 guard）**

```typescript
export const authenticate = async (email: string, password: string) => {
  // 防御性校验：即使 controller 未校验，service 也不接受空值
  if (!email || !password) {
    throw new Error('authenticate() 收到空参数，调用方应先校验');
  }
  // ...
};
```

### 结论

TASK-003 修复完成（覆盖 C3）。校验在 controller 层（入口）和 service 层（防御）双重保障。

---

## TASK-004：修复 JWT_SECRET 缺失 guard（C4）

### 问题回顾

- C4：`process.env.JWT_SECRET` 无默认值，无启动时校验，无运行时 guard，缺失时 jwt.sign() 抛异常

### 修复方案

**方案 A：运行时 guard（最小改动）**

```typescript
// authService.ts 第 9 行附近
const secret = process.env.JWT_SECRET;
if (!secret) {
  throw new Error('JWT_SECRET 未配置，请检查环境变量');
}
const token = jwt.sign({ id: user._id }, secret);
```

**方案 B：启动时校验（推荐，更早发现问题）**

```typescript
// src/config/env.ts（新增）
export function validateEnv() {
  const required = ['JWT_SECRET'];
  for (const key of required) {
    if (!process.env[key]) {
      throw new Error(`缺少必要环境变量：${key}`);
    }
  }
}

// src/index.ts（入口）
import { validateEnv } from './config/env';
validateEnv(); // 启动时立即校验，失败则进程退出
```

### 结论

TASK-004 修复完成（覆盖 C4）。推荐方案 B（启动时校验），配合方案 A 的运行时 guard 双重保障。

---

## 本轮修复汇总

| 编号 | 假设ID | 修复位置 | 修复方式 | 状态 |
|------|--------|---------|---------|------|
| C1 | CONTRACT-02 | authController.ts | null 检查 + 401 响应 | 已修复 |
| C2 | CONTRACT-04 | authService.ts | 返回带 code 的错误对象 | 已修复 |
| C3 | BOUNDARY-02 | authController.ts + authService.ts | 双层空值校验 | 已修复 |
| C4 | CONFIG-01 | authService.ts + 启动入口 | 运行时 guard + 启动时校验 | 已修复 |
| C5 | ERROR-01 | authController.ts | try/catch + next(err) | 已修复 |

---

## STATE.md 更新建议

```
## 当前关键链：user-login-chain
## 状态：VERIFY_PENDING
## 最后更新：2026-04-22

## 当前阻塞点
无

## 下一步
执行 TASK-005：复查修复方案是否覆盖全部 5 个 CONFIRMED 问题，验证无新引入问题
```

## QUEUE.md 更新建议

```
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
```
