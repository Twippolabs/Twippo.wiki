## `Reset.css`
`twippo.css` file contain a reset codes:
```css
*{padding: 0;margin: 0;box-sizing: border-box;}
html, body, div, span, applet, object, iframe, h1, h2, h3, h4, h5, h6,p, blockquote, pre,a, abbr, acronym, address, big, cite, code,del, dfn, em, img, ins, kbd, q, s, samp,small, strike, strong, sub, sup,tt, var, b, u, i, center, dl, dt, dd, ol, ul, li, fieldset, form, label, legend, table, caption, tbody, tfoot, thead, tr, th, td, article, aside, canvas, details, embed, figure, figcaption, footer, header, hgroup, menu, nav, output, ruby, section, summary, time, mark, audio, video {margin: 0;padding: 0;border: 0;font-size: 100%;font: inherit;vertical-align: baseline;}
article, aside, details, figcaption, figure, footer, header, hgroup, menu, nav, section {display: block;}
body {line-height: 1;}
ol, ul {list-style: none;}
blockquote, q {quotes: none;}
blockquote:before, blockquote:after, q:before, q:after {content: '';content: none;}
table {border-collapse: collapse;border-spacing: 0;}
h1, h2, h3, h4, h5, h6 {font-size: 15px;}
```
This will make:
- `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>` have `font-size: 15px;`
- **All** elements have `display: block;`, `margin: 0;`, `padding: 0;`, `border: 0;`, `vertical-align: baseline`, `font-size: 100%;` and `font: inherit;`
- `body` has `line-height: 1;`
- `ol`, `ul` has `list-style: none`
- `blockquote:before` and `blockquote:after` have `content: "";`
So if you have to work with these element, change style to have the best result