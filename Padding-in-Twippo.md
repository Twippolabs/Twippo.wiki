## `padding` in Twippo
### General
- `padding` can be styled in HTML by writing class `p` for the element.
- Fomulas: `p` + `-` + `[size]`, example: `p-xl`.
- `p` has 5 types: `p`, `p-top`, `p-bottom`, `p-left`, `p-right`.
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
<div class="p-top-xl p-bottom-m p-left-xs p-right-none">Twippo</div>
```
will have CSS codes:
```css
div {
    padding-top: 20px;
    padding-bottom: 10px;
    padding-left: 2px;
    padding-right: 0;
}
```