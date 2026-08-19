## `tsekIPixelFormat`

### Summary
A struct specifying information about how pixel data is stored.

### Definition

```c
typedef struct {
  uint16_t r_bits;
  uint16_t g_bits;
  uint16_t b_bits;
  uint16_t a_bits;
  uint16_t depth_bits;
  uint16_t stencil_bits;
  uint8_t samples;
} tsekIPixelFormat;
```

### Description
This structure represents a format for storing pixel data. It constitutes part of the [tsekIWindowInfo](tsekIWindowInfo) struct, and specifies the requested format to create the window with for graphics purposes. Note that data "suggested" in this way is not set, but is instead used to rank available pixel formats and choose the best.

### Members

| Field | Type | Description | Default Value |
|-------|------|-------------|-|
| `r_bits` | `uint16_t` | The number of bits used to store the red channel of each pixel. | 8 |
| `g_bits` | `uint16_t` | The number of bits used to store the green channel of each pixel. | 8 |
| `b_bits` | `uint16_t` | The number of bits used to store the blue channel of each pixel. | 8 |
| `a_bits` | `uint16_t` | The number of bits used to store the alpha channel of each pixel. | 8 |
| `depth_bits` | `uint16_t` | The number of bits per pixel used to store the depth buffer. | 24 |
| `stencil_bits` | `uint16_t` | The number of bits per pixel used to store the stencil buffer. | 8 |
| `samples` | `uint8_t` | The number of samples per pixel | 4 |

### Lifetime
Initialised and filled manually by user - can safely fall out of scope after window initialisation.

### Initialisation

Example:

```c
tsekIPixelFormat format = {
    .r_bits = 8,
    .g_bits = 8,
    ...
};

tsekIWindowInfo info = {
    ... ,
    .pixelFormat = format,
}

tsekIWindow window;

tsekI_create_window(&context, &window, &info);
```

### Notes
- "Default Value" in the members table is used when [`tsekIWindowInfo*`](tsekIWindowInfo) is unspecified in [tsekI_quickstart()](tsekI_quickstart).

### Related
- [`tsekI_quickstart()`](tsekI_quickstart)
- [`tsekIWindowInfo`](tsekIWindowInfo)