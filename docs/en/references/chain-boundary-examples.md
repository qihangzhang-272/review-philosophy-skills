# Chain Boundary Examples

## Three Boundaries

| Boundary | Meaning | Example |
|---|---|---|
| Start | The first entry point | `POST /login` receives a request |
| End | The final output | `res.json({ token })` |
| Side-effect boundary | All writes, messages, cache updates, or other effects inside the chain | writing a user record, issuing a token |

## Example 1: Login Chain vs Protected Request Chain

### Login Chain

- Start: `POST /login`
- End: return `{ token }`
- Nodes: routes -> controller -> authService -> User.findOne -> comparePassword
- Excludes: JWT verification middleware, because it does not run during login.

### Protected Request Chain

- Start: a request to any protected route
- End: business response
- Nodes: JWT middleware -> controller -> service -> ...
- Excludes: login-chain nodes.

Reason: the JWT middleware does not execute during the login request.

## Example 2: Data Write Chain vs Cache Sync Chain

### Data Write Chain

- Start: `POST /orders`
- End: database write succeeds and `{ orderId }` is returned
- Side effect: write to the orders table

### Cache Sync Chain

- Start: orders-table write event or message queue consumption
- End: cache update completes
- Excludes: data-write-chain nodes, even when the two happen close together in time.

Reason: the trigger mechanisms are different.

## Example 3: Initialization Dependencies Are Not Chain Nodes

Wrong:

```text
node1: app.ts -> connectDB()
node2: routes/orders.ts -> POST /orders
node3: controllers/orderController.ts -> create()
```

Correct:

```text
node1: routes/orders.ts -> POST /orders
node2: controllers/orderController.ts -> create()
node3: services/orderService.ts -> createOrder()
node4: models/Order.ts -> save()
note: depends on database connection initialized at startup
```

Reason: the business chain starts at the first node that handles the current request.

