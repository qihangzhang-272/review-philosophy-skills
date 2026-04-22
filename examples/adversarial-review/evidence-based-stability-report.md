# TASK-001 证据文件

## 任务描述
验证 authController.login() → authService.authenticate() 的返回值契约（null 处理一致性）

## 调查日期
2026-04-22

## 调查范围
- src/routes/auth.ts（第 1-6 行）
- src/controllers/authController.ts（第 1-8 行）
- src/services/authService.ts（第 1-10 行）
- src/models/User.ts（第 1-9 行）

---

## CONFIRMED-1：CONTRACT-02 — null 返回导致运行时 TypeError

**假设ID**：CONTRACT-02

**代码证据**：

```
src/services/authService.ts 第 6 行：
  if (!user) return null;

src/services/authService.ts 第 8 行：
  if (!valid) return null;

src/controllers/authController.ts 第 6 行：
  const user = await authenticate(email, password);

src/controllers/authController.ts 第 7 行：
  res.json({ token: user.token });  // user 可能为 null
```

**失败路径**：用户不存在或密码错误 → authenticate() 返回 null → controller 执行 `null.token` → TypeError 抛出 → Express 500

**严重程度**：高（任何登录失败都会导致 500，而非 401）

---

## CONFIRMED-2：CONTRACT-04 — 错误语义在 service 层丢失

**假设ID**：CONTRACT-04

**代码证据**：

```
src/services/authService.ts 第 6 行：
  if (!user) return null;   // 路径A：用户不存在

src/services/authService.ts 第 8 行：
  if (!valid) return null;  // 路径B：密码错误
```

**问题**：两条失败路径返回相同的裸 null，调用方（controller）无法区分，无法向客户端返回有意义的错误信息（如 "用户不存在" vs "密码错误"）。

**严重程度**：中（影响用户体验和调试能力）

---

## CONFIRMED-3：BOUNDARY-02 — email 为 undefined 时查询语义错误

**假设ID**：BOUNDARY-02

**代码证据**：

```
src/controllers/authController.ts 第 4 行：
  const { email, password } = req.body;
  // 无校验：email 可能为 undefined、空字符串、null

src/services/authService.ts 第 5 行：
  const user = await User.findOne({ email });
  // email 为 undefined 时，等价于 User.findOne({})
  // Mongoose 会返回集合中第一条记录
```

**失败路径**：请求体缺少 email 字段 → email = undefined → findOne({}) → 返回第一条 User 记录 → 可能以该用户身份签发 token

**严重程度**：高（潜在安全漏洞，可绕过认证）

---

## CONFIRMED-4：CONFIG-01 — JWT_SECRET 缺失时无明确报错

**假设ID**：CONFIG-01

**代码证据**：

```
src/services/authService.ts 第 9 行：
  const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);
  // process.env.JWT_SECRET 无默认值
  // 无启动时校验
  // 无运行时 guard
```

**失败路径**：JWT_SECRET 未配置 → process.env.JWT_SECRET = undefined → jwt.sign() 抛出 `Error: secretOrPrivateKey must have a value` → 无 try/catch → Express 500

**严重程度**：中（配置错误时无明确提示，难以排查）

---

## CONFIRMED-5：ERROR-01 — 异步异常未捕获，Express 4.x 不自动处理

**假设ID**：ERROR-01 / ASYNC-02

**代码证据**：

```
src/controllers/authController.ts 第 3-8 行：
  export const login = async (req: Request, res: Response) => {
    const { email, password } = req.body;
    const user = await authenticate(email, password);  // 无 try/catch
    res.json({ token: user.token });
  };
  // 整个函数无 try/catch

src/services/authService.ts 第 4-10 行：
  export const authenticate = async (email: string, password: string) => {
    const user = await User.findOne({ email });  // 无 try/catch
    ...
    const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);  // 无 try/catch
    return { token };
  };
  // 整个函数无 try/catch
```

**失败路径**：数据库连接失败 / jwt.sign 抛异常 → authenticate() 未捕获 → login() 未捕获 → Express 4.x 不自动转发 async rejection 给错误处理中间件 → 进程收到 UnhandledPromiseRejection

**严重程度**：高（可能导致进程崩溃或静默失败）

---

## 结论

共发现 5 个 CONFIRMED 问题，全部有明确代码行号支撑。无任何问题来自"典型模式推断"。

| 编号 | 假设ID | 文件 | 行号 | 严重程度 |
|------|--------|------|------|---------|
| C1 | CONTRACT-02 | authController.ts | 第 6-7 行 | 高 |
| C2 | CONTRACT-04 | authService.ts | 第 6、8 行 | 中 |
| C3 | BOUNDARY-02 | authController.ts 第 4 行 + authService.ts 第 5 行 | 第 4、5 行 | 高 |
| C4 | CONFIG-01 | authService.ts | 第 9 行 | 中 |
| C5 | ERROR-01 | authController.ts 第 3-8 行 + authService.ts 第 4-10 行 | 全函数 | 高 |
