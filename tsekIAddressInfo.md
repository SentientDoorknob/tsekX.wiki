## `tsekIAddressInfo`

### Summary
Holds platform-specific information about a host.

### Definition

```c
typedef struct {
  void* inner;
} tsekIAddressInfo;
```

### Description
The member `inner` stores a pointer a platform specific implementation, containing information about a host (port and IP address among other metadata) retrieved by DNS in [tsekI_get_address_info()](tsekI_get_address_info). Port and IP information can be extracted with [tsekI_unpack_address_info()](tsekI_unpack_address_info).

### Members

| Field | Type | Description |
|-------|------|-------------|
| `inner` | `void*` | A pointer to platform-specific implementation. |

### Lifetime
Declared by user, allocated by [tsekI_get_address_info()](tsekI_get_address_info), freed by [tsekI_destroy_address_info()](tsekI_destroy_address_info).

### Initialisation
Should be declared and passed by reference to [tsekI_get_address_info()](tsekI_get_address_info()].

```c
tsekIAddressInfo info;
tsekI_get_address_info("google.com", 25565, &info);

...

tsekI_destroy_address_info(&info);
```

### Related
- [`tsekI_get_address_info()`](tsekI_get_address_info()]
- [`tsekI_destroy_address_info()`](tsekI_destroy_address_info)
- [`tsekI_unpack_address_info()`](tsekI_unpack_address_info).