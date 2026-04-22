# Round 2 — 对抗性审查：TASK-001 调查

## 本轮目标
基于 user-login-chain 的真实代码，选取最相关假设，逐一调查，严格区分 HYPOTHESIS / INVESTIGATING / CONFIRMED / REFUTED。

## 选取的假设

根据链条特征（Controller → Service → Model，含 null 返回、JWT 签发、明文密码），选取以下 7 个假设：

| 编号 | 假设ID | 假设内容 |
|------|--------|---------|
| H1 | CONTRACT-02 | authenticate() 返回 null，但 controller 期望对象，导致运行时崩溃 |
| H2 | CONTRACT-04 | service 失败时返回 null（不抛异常），controller 无法区分"用户不存在"和"密码错误" |
| H3 | BOUNDARY-02 | email/password 为空字符串或缺失时，未做校验直接查库 |
| H4 | CONFIG-01 | JWT_SECRET 未设置时，jwt.sign() 行为未定义，无明确报错 |
| H5 | ERROR-01 | authenticate() 内部异常（如数据库连接失败）被上层吞掉，客户端收到 500 但无日志 |
| H6 | ASYNC-02 | controller 中 async 函数无 try/catch，异步错误未捕获 |
| H7 | CONTRACT-02 | comparePassword() 使用明文比较，返回 boolean，但无 bcrypt，安全边界缺失 |

---

## 调查过程

### H1：CONTRACT-02 — null 返回未处理

**假设**：authenticate() 在用户不存在或密码错误时返回 null，controller 直接访问 user.token，会抛出 TypeError。

**调查**：

- `src/services/authService.ts` 第 6 行：`if (!user) return null;`
- `src/services/authService.ts` 第 8 行：`if (!valid) return null;`
- `src/controllers/authController.ts` 第 5-7 行：
  ```typescript
  const user = await authenticate(email, password);
  res.json({ token: user.token });  // 注释已说明：未处理 user 为 null
  ```

**结论**：CONFIRMED

当 authenticate() 返回 null 时，`user.token` 会抛出 `TypeError: Cannot read properties of null (reading 'token')`，导致未捕获异常，Express 返回 500。

---

### H2：CONTRACT-04 — 错误语义丢失

**假设**：service 对"用户不存在"和"密码错误"都返回 null，controller 无法区分，客户端无法得到有意义的错误信息。

**调查**：

- `src/services/authService.ts` 第 6 行：`if (!user) return null;`（用户不存在）
- `src/services/authService.ts` 第 8 行：`if (!valid) return null;`（密码错误）
- 两条路径返回相同的 null，无错误码、无错误消息区分

**结论**：CONFIRMED

两种失败路径（用户不存在 vs 密码错误）均返回裸 null，调用方无法区分，错误语义在 service 层完全丢失。

---

### H3：BOUNDARY-02 — 空输入未校验

**假设**：email 或 password 为空字符串/undefined 时，直接传入 User.findOne()，可能查到意外记录或产生无意义查询。

**调查**：

- `src/routes/auth.ts`：无任何输入校验中间件
- `src/controllers/authController.ts` 第 4 行：`const { email, password } = req.body;` — 直接解构，无校验
- `src/services/authService.ts` 第 5 行：`const user = await User.findOne({ email });` — 直接传入，无 guard

**结论**：CONFIRMED

email 为 undefined 时，`User.findOne({ email: undefined })` 在 Mongoose 中等价于 `User.findOne({})`，会返回集合中第一条记录，存在安全隐患。

---

### H4：CONFIG-01 — JWT_SECRET 缺失

**假设**：process.env.JWT_SECRET 未设置时，jwt.sign() 会使用 undefined 作为 secret，行为未定义或产生不安全 token。

**调查**：

- `src/services/authService.ts` 第 9 行：`const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);`
- `process.env.JWT_SECRET` 无默认值，无 guard，无启动时校验

**结论**：CONFIRMED

`process.env.JWT_SECRET` 为 undefined 时，jsonwebtoken 库会抛出 `Error: secretOrPrivateKey must have a value`，但此异常在 controller 层无 try/catch，会导致未处理的 Promise rejection，Express 返回 500 且无明确错误日志。

---

### H5：ERROR-01 — 数据库异常被吞

**假设**：User.findOne() 抛出数据库异常时，authenticate() 无 try/catch，异常会向上传播到 controller，但 controller 也无 try/catch。

**调查**：

- `src/services/authService.ts`：整个 authenticate() 函数无 try/catch
- `src/controllers/authController.ts`：整个 login() 函数无 try/catch
- Express 默认不捕获 async 函数中的未处理 rejection（Express 4.x）

**结论**：CONFIRMED

在 Express 4.x 中，async route handler 中未捕获的 Promise rejection 不会自动传递给 Express 错误处理中间件，会导致进程挂起或静默失败（取决于 Node.js 版本）。代码中 controller 和 service 均无 try/catch。

---

### H6：ASYNC-02 — 异步错误未捕获（与 H5 重叠）

**调查**：与 H5 调查结果一致，controller 的 async 函数无 try/catch 包裹。

**结论**：与 H5 合并，不单独列为 CONFIRMED（避免重复计数）。

---

### H7：CONTRACT-02 — comparePassword 明文比较

**假设**：comparePassword 使用 `this.password === pwd` 明文比较，无 bcrypt，存在安全问题，但这属于安全审计范畴，不属于稳定性问题。

**调查**：

- `src/models/User.ts` 第 7 行：`return this.password === pwd;`
- 这是功能性代码，不会导致运行时崩溃，返回值类型（boolean）与调用方期望一致

**结论**：REFUTED（稳定性角度）

从调用契约角度，comparePassword 返回 boolean，authService 第 7 行 `if (!valid)` 正确处理了该返回值，契约一致。明文比较是安全问题，不是稳定性问题，不在本次审查范围内。

---

## 本轮 CONFIRMED 汇总

| 编号 | 假设ID | 代码位置 | 问题描述 |
|------|--------|---------|---------|
| C1 | CONTRACT-02 | authController.ts 第 6-7 行 | user 为 null 时访问 user.token 抛 TypeError |
| C2 | CONTRACT-04 | authService.ts 第 6、8 行 | 两种失败路径均返回裸 null，错误语义丢失 |
| C3 | BOUNDARY-02 | authController.ts 第 4 行 + authService.ts 第 5 行 | email 为 undefined 时 findOne({}) 返回第一条记录 |
| C4 | CONFIG-01 | authService.ts 第 9 行 | JWT_SECRET 缺失时抛异常，无 guard |
| C5 | ERROR-01 | authController.ts 全函数 + authService.ts 全函数 | 无 try/catch，Express 4.x 不自动捕获 async rejection |
