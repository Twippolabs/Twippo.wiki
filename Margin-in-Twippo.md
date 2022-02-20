## `margin` in Twippo
### General
- `margin` can be styled in HTML by writing class `m` for the element.
- Fomulas: `m` + `-` + `[size]`, example: `m-xl`.
- `m` has 5 types: `m`, `m-top`, `m-bottom`, `m-left`, `m-right`.
- Size:

| keyword | Actual size |
|---------|-------------|
| none    | 0           |
| xs      | 2px         |
| s       | 5px         |
| m       | 10px        |
| l       | 15px        |
| xl      | 20px        |

```html
<div class="m-top-xl m-bottom-m m-left-xs m-right-none">Twippo</div>
```
will have CSS codes:
```css
div {
    margin-top: 20px;
    margin-bottom: 10px;
    margin-left: 2px;
    margin-right: 0;
}
```