## `tsekIRect`

### Summary
A utility struct geometrically describing a rectangle.

### Definition

```c
typedef struct {
  uint32_t x, y, width, height;
} tsekIRect;

```

### Description
Describes a rectangle. Contains the position data for the top-left corner of the rectangle, with the top-left pixel of the screen at (0, 0) and bottom-right at (width, height), and the width and height of the rectangle in pixels. Passed by reference to [tsekI_get_param()](tsekI_get_param) and [tsekI_set_param()](tsekI_set_param) when accessing window params [TSEKI_WINDOW_RECT](tsekIWindowParam) and [TSEKI_CLIENT_RECT](tsekIWindowParam).

### Members

| Field | Type | Description |
|-------|------|-------------|
| `x` | `uint32_t` | The x coordinate of the top-left vertex of the rectangle. |
| `y` | `uint32_t` | The y coordinate of the top-left vertex of the rectangle. |
| `width` | `uint32_t` | The width of the rectangle in pixels. |
| `height` | `uint32_t` | The height of the rectangle in pixels. |


### Notes
Special behavior, alignment, valid ranges, etc.

### Related
- `StructName_Init()`
- `StructName_Destroy()`