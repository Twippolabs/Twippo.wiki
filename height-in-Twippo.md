## `height` in Twippo
### General
- `height` can be styled in HTML by writing class `w` for the element.
- Fomulas: `w` + `-` + `[sizes]`
- Sizes:

| keyword | Actual size |
|---------|-------------|
| none    | 0           |
| max     | max-content |
| min     | min-content |
| fit     | fit-content |
| full    | 100%        |
| half    | 50%         |
| 48      | 48px        |
| 52      | 52px        |
| 56      | 56px        |
| 60      | 60px        |
| 64      | 64px        |
| 72      | 72px        |
| 80      | 80px        |
| 96      | 96px        |

```html
<div class="h-fit">Goodbye World</div>
<span class="h-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    height: fit-content;
}
span {
    height: 96px;
}
```

## `max-height` in Twippo
### General
- `max-height` can be styled in HTML by writing class `max-w` for the element.
- Fomulas: `max-w` + `-` + `[sizes]
- Sizes:

| keyword | Actual size |
|---------|-------------|
| none    | 0           |
| max     | max-content |
| min     | min-content |
| fit     | fit-content |
| full    | 100%        |
| half    | 50%         |
| 48      | 48px        |
| 52      | 52px        |
| 56      | 56px        |
| 60      | 60px        |
| 64      | 64px        |
| 72      | 72px        |
| 80      | 80px        |
| 96      | 96px        |

```html
<div class="max-h-fit">Goodbye World</div>
<span class="max-h-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    max-height: fit-content;
}
span {
    max-height: 96px;
}
```

## `min-height` in Twippo
### General
- `min-height` can be styled in HTML by writing class `min-w` for the element.
- Fomulas: `min-w` + `-` + `[sizes]
- Sizes:

| keyword | Actual size |
|---------|-------------|
| none    | 0           |
| max     | max-content |
| min     | min-content |
| fit     | fit-content |
| full    | 100%        |
| half    | 50%         |
| 48      | 48px        |
| 52      | 52px        |
| 56      | 56px        |
| 60      | 60px        |
| 64      | 64px        |
| 72      | 72px        |
| 80      | 80px        |
| 96      | 96px        |

```html
<div class="min-h-fit">Goodbye World</div>
<span class="min-h-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    min-height: fit-content;
}
span {
    min-height: 96px;
}
```