## `tsekIWindow`

### Summary
Struct encapsulating a window.

### Definition

```c
typedef struct {
  void* inner;
} tsekIWindow;

```

### Description
This struct represents a window, although contains no intelligible data to be accessed by the user. Instead, it contains a pointer to a platform-specific struct defined in [tsekW](tsekW) or [tsekL](tsekL), used to encapsulate information necessary for what the specific kernel requires. To retrieve or set this information, use [tsekI_get_window_param()](tsekI_get_window_param) or [tsekI_set_window_param()](tsekI_set_window_param). 

### Members

| Field | Type | Description |
|-|-|-|
| `inner` | `void*` | A pointer to platform-specific window data. |

### Lifetime
The struct itself is user-owned, however the data it points to is allocated during initialisation, and is freed with the function [tsekI_destroy_window()](tsekI_destroy_window). 

### Initialisation
The struct should be declared and passed by pointer to either [tsekI_init()](tsekI_init) or [tsekI_create_window()](tsekI_create_window)

Example:

```c
tsekIWindow window;
tsekI_init(&context, &window, NULL, L"Window Name", true, true);
```

### Related
- [`tsekI_init()`](tsekI_init)
- [`tsekI_create_window()`](tsekI_create_window)
- [`tsekI_destroy_window()`](tsekI_destroy_window)