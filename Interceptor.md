## Type `Interceptor`

```typescript
import { Interceptor } from 'awi'
```

This is the type used for all interceptor functions.

---

#### `type Interceptor = (request: Request) => Promise<any>`

The heart of Awi - the interceptor type used in every `.use` call. It takes the current state of the request and the user's callback edits the contents.

**Parameters**

* `request: Request` - The request object to intercept

**Returns**

`Promise<any>` - A promise, note that the return value is disregarded

---