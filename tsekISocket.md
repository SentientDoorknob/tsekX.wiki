## `tsekISocket`

### Summary
A struct containing a handle to a socket.

### Definition

```c
typedef struct {
  uint32_t handle;
} tsekISocket;
```

### Description
Encapsulates the `uint32_t` handle to a socket directly used by Berkley Socket Functions. Passed by reference to all relevant [tsekI](tsekI) socket functions.

### Members

| Field | Type | Description |
|-------|------|-------------|
| `handle` | `uint32_t` | A handle to a socket. |

### Lifetime
Locally stack-allocated. Can safely go out of scope after being closed.

### Initialisation
Declared locally and passed by reference to [tsekI_socket_create()](tsekI_socket_create).

Example:

```c
tsekISocket socket;

...

tsekI_socket_create(&socket);
```

### Related
- [`tsekI_socket_create()`](tsekI_socket_create)