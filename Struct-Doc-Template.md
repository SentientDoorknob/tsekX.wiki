## `StructName`

### Summary
One sentence describing the purpose of the structure.

### Definition

```c
typedef struct
{
    Type1 field1;
    Type2 field2;
} StructName;
```

### Description
Explain what the structure represents and how it is typically used.

### Members

| Field | Type | Description |
|-------|------|-------------|
| `field1` | `Type1` | Description |
| `field2` | `Type2` | Description |

### Lifetime
Who owns this structure?
Who allocates it?
Who frees it?

### Initialisation
Explain how the structure should be initialized.

Example:

```c
StructName obj = {
    .field1 = ...,
    .field2 = ...
};
```

or

```c
StructName obj;
StructName_Init(&obj);
```

### Notes
Special behavior, alignment, valid ranges, etc.

### Related
- `StructName_Init()`
- `StructName_Destroy()`