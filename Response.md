## Interface `Response`

```typescript
import { Response } from 'awi'
```

The extendable interface for every response.

---

* [`body: any`](#body-any)
* [`status: Status`](#status-status)
* [`headers: { [key: string]: string }`](#headers--key-string-string-)

---

#### `body: any`

The response body. This is an 'any' type by default as the response can be anything but developers are encouraged to extend this interface and type their own responses.

---
#### `status: Status`

The response status.

---

#### `headers: { [key: string]: string }`

The response headers.

---