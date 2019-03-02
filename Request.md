## Interface `Request`

```typescript
import { Request } from 'awi'
```

This is the object that is modified via the `Awi.use` method and then passed to executors.

---

#### `base: string` default `''`

The request base URL.

---
#### `path: string` default `''`

The request path.

---

#### `method: Method` default `Method.GET`

The request method.

---

#### `body: any` default `null`

The request body. This has to be an 'any' type by default as the user can send anything.

---

#### `query: { [key: string]: string }` default `{}`

The query added to the request.

---

#### `headers: { [key: string]: string }` default `{}`

The headers added to the request. Note that Awi has default interceptors that assign some basic headers based on the state of the request at its execution. These headers are `Accept` and `Content-Type`

---

#### `timeout: number` default `0`

The request timeout in milliseconds. The default value `0` means no timeout.

---

#### `authentication.username: string | null` default `null`

The username in the authentication object.

---

#### `authentication.password: string | null` default `null`

The password in the authentication object.

---

#### `response.type: ResponseType` default `ResponseType.JSON`

The response type in the response configuration object.

---

#### `response.encoding: string` default `'utf8'`

The response encoding in the response configuration object.

---

#### `executor: Optional<Executor>` default `new None()`

The request executor. It defaults to `None` but Awi has default interceptors that determine which executor to use before the request is executed.

---