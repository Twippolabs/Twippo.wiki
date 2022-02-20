## `border` in Irepub
- `border` can be styled in HTML by writing class `b` to thee elements
- `border` is completed with `border-width`, `border-style` and `border-color`. those properties are complated width fomula: `b` + `-` + `[value]`.
- `border` has 5 types: `b`, `b-right`, `b-left`, `b-top`, `b-bottom`.
- `border-width` values:

| keywords | Actual size |
|----------|-------------|
| none     | 1px         |
| sthin    | 5px         |
| medium   | 10px        |
| thick    | 15px        |
| sthick   | 20px        |

- `border-style` values:
   - `hidden`
   - `dotted`
   - `dashed`
   - `solid`
   - `double`
   - `groove`
   - `ridge`
   - `inset`
   - `outset`
   - `initial`
   - `inderit`
- `border-color` has 5 value: red, purple, green, blue, black with 10 level, from 50 to 900. 50 is the most bland and 900 is the darkest.

```html
<div class="b-sthin b-solid b-red-200"></div>
<span class="b-medium b-dotted b-green-500"></div>