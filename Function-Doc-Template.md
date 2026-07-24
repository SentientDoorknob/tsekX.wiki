## `function_name()`

### Summary
A one-sentence description of what the function does.

### Syntax
```c
ReturnType function_name(Type1 param1, Type2 param2);
```

### Description
Explain:
- What the function does.
- When it should be used.
- Any important implementation details or side effects.

### Parameters

| Name | Type | Description |
|------|------|-------------|
| `param1` | `Type1` | Description of parameter. |
| `param2` | `Type2` | Description of parameter. |

### Return Value

| Value | Meaning |
|-------|---------|
| Success value | Description |
| Error value | Description |

### Errors
List possible error codes or conditions.

| Error | Description |
|------|-------------|
| `ERR_INVALID_ARG` | Parameter is invalid. |
| `ERR_TIMEOUT` | Operation timed out. |

### Preconditions
- Any required state before calling.
- Required initialization.

### Postconditions
- State after successful execution.

### Thread Safety
Whether the function is thread-safe.

### Complexity (Optional)
- Time: **O(n)**
- Space: **O(1)**

### Example

```c
Result result = foo_open(device);
if (result == RESULT_OK) {
    ...
}
```

### Related
- `foo_close()`
- `foo_init()`