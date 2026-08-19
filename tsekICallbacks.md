## `tsekICallbacks`

### Summary
Contains function pointers to be called upon certain window events.

### Definition

```c
typedef struct {
  void (*key_down)(tsekIWindow*, tsekIKeyCode);
  void (*key_type)(tsekIWindow*, tsekIKeyCode);
  void (*key_up)(tsekIWindow*, tsekIKeyCode);

  void (*mb_down)(tsekIWindow*, tsekIKeyCode);
  void (*mb_up)(tsekIWindow*, tsekIKeyCode);

  void (*tsekG_size)(tsekIWindow*, uint32_t width, uint32_t height);
  void (*size)(tsekIWindow*, uint32_t width, uint32_t height);

  void (*window_state_change)(tsekIWindow*, tsekIWindowState);
} tsekICallbacks;

```

### Description
Each window contains an instance of this struct, which can be set by [tsekI_set_param()](tsekI_set_param) and a copy of which can be retrieved by [tsekI_get_param()](tsekI_get_param) using window parameter [TSEKI_CALLBACKS](tsekIWindowParam). Each callback passes a reference to the window which called it, along with additional relevant information. All are void. To change an individual callback, the entire must be retrieved, edited, and reset.

### Members

| Field | Signature | Description
|-------|------|-------------|
| `key_down` | `void foo(tsekIWindow* window, tsekIKeyCode key)` | Called when a key is pressed. Passes the key as a [tsekIKeyCode](tsekIKeyCode). |
| `key_up` | `void foo(tsekIWindow* window, tsekIKeyCode key)` | Called when a key is released. Passes the key as a [tsekIKeyCode](tsekIKeyCode). |
| `key_type` | `void foo(tsekIWindow* window, tsekIKeyCode key)` | Called repeatedly when a key is held down. Passes the key as a [tsekIKeyCode](tsekIKeyCode). |
| `mb_down` | `void foo(tsekIWindow* window, tsekIKeyCode button)` | Called when a mouse button is pressed. Passes the button as a [tsekIKeyCode](tsekIKeyCode). |
| `mb_up` | `void foo(tsekIWindow* window, tsekIKeyCode button)` | Called when a mouse button is released. Passes the button as a [tsekIKeyCode](tsekIKeyCode). |
| `size` | `void foo(tsekIWindow* window, uint32_t width, uint32_t height)` | Called when the window is resized. Passes new width and height. |
| `tsekG_size` | `void foo(tsekIWindow* window, uint32_t width, uint32_t height)` | Called when the window is resized, reserved for graphics APIs. Passes new width and height. |
| `window_state_change` | `void foo(tsekIWindow* window, tsekIWindowState state)` | Called when the window's state changes. Passes the new window state as [tsekIWindowState](tsekIWindowState). |

### Lifetime
Owned by the [tsekIWindow](tsekIWindow) it represents, and is automatically allocated and freed alongside the rest of the window.

### Initialization
When registering callbacks, declare an instance of the struct, and pass by reference to [tsekI_get_param()](tsekI_get_param) and [tsekI_set_param()](tsekI_set_param). It can then safely fall out of scope.

Example:

```c
tsekICallbacks callbacks;
tsekI_get_param(&window, TSEKI_CALLBACKS, &callbacks);

callbacks.key_down = OnKeyDown;
...
tsekI_set_param(&window, TSEKI_CALLBACKS, &callbacks);
```

### Notes
Special behavior, alignment, valid ranges, etc.

### Related
- `[tsekI_get_param()](tsekI_get_param)`
- `[tsekI_set_param()](tsekI_set_param)`