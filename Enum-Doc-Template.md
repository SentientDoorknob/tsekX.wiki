## `EnumName`

### Summary
A one-sentence description of what this enumeration represents.

### Definition

```c
typedef enum
{
    ENUM_VALUE_A,
    ENUM_VALUE_B,
    ENUM_VALUE_C
} EnumName;
```

### Description
Explain:
- What the enum is used for.
- Where it is typically used.
- Whether new values may be added in future versions.

### Values

| Value | Description |
|-------|-------------|
| `ENUM_VALUE_A` | Description of this value. |
| `ENUM_VALUE_B` | Description of this value. |
| `ENUM_VALUE_C` | Description of this value. |

### Default Value
If applicable, state the default or recommended value.

### Notes
- Any ordering requirements.
- Whether the numeric values are fixed.
- Whether values can be combined (if not, say so).
- Compatibility considerations.

### Example

```c
DeviceMode mode = DEVICE_MODE_AUTO;

if (mode == DEVICE_MODE_AUTO)
{
    ...
}
```

### Related
- `StructName`
- `SomeFunction()`