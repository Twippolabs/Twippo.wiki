## `width` in Twippo
### General
- `width` can be styled in HTML by writing class `w` for the element.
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
<div class="w-fit">Goodbye World</div>
<span class="w-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    width: fit-content;
}
span {
    width: 96px;
}
```

## `max-width` in Twippo
### General
- `max-width` can be styled in HTML by writing class `max-w` for the element.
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
<div class="max-w-fit">Goodbye World</div>
<span class="max-w-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    max-width: fit-content;
}
span {
    max-width: 96px;
}
```

## `min-width` in Twippo
### General
- `min-width` can be styled in HTML by writing class `min-w` for the element.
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
<div class="min-w-fit">Goodbye World</div>
<span class="min-w-96">Goodbye World</span>
```
will have CSS codes:
```css
div {
    min-width: fit-content;
}
span {
    min-width: 96px;
}
```