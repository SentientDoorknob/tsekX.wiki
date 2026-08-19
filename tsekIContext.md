## `tsekIContext`

### Summary
A struct encapsulating a windowing context.

### Definition

```c
typedef struct {
  void* inner;
} tsekIContext;

```

### Description
This struct encapsulates a windowing context, although contains no intelligible data to be accessed by the user. Instead, it contains a pointer to a platform-specific struct defined in [tsekW](tsekW) or [tsekL](tsekL), used to store information necessary for what the specific kernel requires. None of this information should ever need accessing. Each window keeps a pointer to the context it was created under, so the context only needs passing to non-window-specific functions such as [tsekI_get_time()](tsekI_get_time). Networking functions do not require a context.

### Members

| Field | Type | Description |
|-|-|-|
| `inner` | `void*` | A pointer to platform-specific context data. |

### Lifetime
The struct itself is user-owned, however the data it points to is allocated during initialisation, and is freed with the function [tsekI_destroy_context()](tsekI_destroy_context). 

### Initialisation
The struct should be declared and passed by pointer to either [tsekI_quickstart()](tsekI_quickstart) or [tsekI_fill_context()](tsekI_fill_context)

Example:

```c
tsekIContext context;
...
tsekI_quickstart(&context, &window, NULL, L"Window Title");
```

### Related
- [`tsekI_quickstart()`](tsekI_quickstart)
- [`tsekI_fill_context()`](tsekI_fill_context)
- [`tsekI_destroy_context()`](tsekI_destroy_context)