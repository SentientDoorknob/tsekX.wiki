## `tsekIWindowInfo`

### Summary
A struct specifying parameters for window creation.

### Definition

```c
typedef struct {
  const wchar_t* title;
  uint32_t width, height;
  int32_t x, y;
  uint32_t borderWidth;
  uint32_t classId;
  tsekIPixelFormat pixelFormat;
} tsekIWindowInfo;
```

### Description
The structure specifies the parameters for [tsekIWindow](tsekIWindow) creation, including requested size, position and title. Some platforms do not support these, in which case they are disregarded.

### Members

| Field | Type | Description | Default Value |
|-------|------|-------------|-|
| `title` | `const wchar_t*` | The title of the created window. | N/A |
| `width` | `uint32_t` | The width of the window in pixels. | 500 |
| `height` | `uint32_t` | The height of the window in pixels. | 500 |
| `x` | `int32_t` | The x coordinate of the top-left of the window (top-left of screen is 0, 0) | 100 |
| `y` | `int32_t` | The y coordinate of the top-left of the window (top-left of screen is 0, 0) | 100 |
| `classId` | `uint32_t` | And ID used to group windows of similar properties and functions | 0 |
| `pixelFormat` | [`tsekIPixelFormat`](tsekIPixelFormat) | The requested pixel format of the window | See [tsekIPixelFormat](tsekIPixelFormat) |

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
    .title = L"Window Title",
    .width = 1960,
    ...
    .pixelFormat = format,
}

tsekIWindow window;

tsekI_create_window(&context, &window, &info);
```

### Notes
- "Default Value" in the members table is used when `tsekIWindowInfo*` is unspecified in [tsekI_quickstart()](tsekI_quickstart).
- On windows, the window class name is simply the classId as a string for simplicity.

### Related
- [`tsekI_quickstart()`](tsekI_quickstart)
- [`tsekI_create_window()`](tsekI_create_window)