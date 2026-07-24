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
This struct represents a context, although contains no intelligible data to be accessed by the user. Instead, it contains a pointer to a platform-specific struct defined in [tsekW](tsekW) or [tsekL](tsekL), used to encapsulate information necessary for what the specific kernel requires. None of this information should ever need accessing.

### Members

| Field | Type | Description |
|-|-|-|
| `inner` | `void*` | A pointer to platform-specific context data. |

### Lifetime
The struct itself is user-owned, however the data it points to is allocated during initialisation, and is freed with the function [tsekI_destroy_context()](tsekI_destroy_context). 

### Initialisation
The struct should be declared and passed by pointer to either [tsekI_init()](tsekI_init) or [tsekI_fill_context()](tsekI_fill_context)

Example:

```c
tsekIContext context;
...
tsekI_init(&context, &window, NULL, L"Window Name", true, true);
```

### Related
- [`tsekI_init()`](tsekI_init)
- [`tsekI_fill_context()`](tsekI_fill_context)
- [`tsekI_destroy_context()`](tsekI_destroy_context)