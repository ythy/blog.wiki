### vertical-align in table cells
When used in table cells, vertical-align does what most people expect it to, which is mimic the (old, deprecated) valign attribute. In a modern, standards-compliant browser, the following three code snippets do the same thing:
```
<td valign="middle"> <!-- but you shouldn't ever use valign --> </td>
<td style="vertical-align:middle"> ... </td>
<div style="display:table-cell; vertical-align:middle"> ... </div>
```
### vertical-align on inline elements
When `vertical-align` is **applied to inline elements**, however, it's a whole new ballgame. In this situation, it behaves like the (old, deprecated) align attribute did on `<img>` elements. In a modern, standards-compliant browser, the following three code snippets do the same thing:
```
<img align="middle" ...>
<img style="vertical-align:middle" ...>
<span style="display:inline-block; vertical-align:middle"> foo<br>bar </span>
```
### vertical-align on other elements
Technically, this CSS attribute doesn't go on any other kinds of elements. When the novice developer applies vertical-align to normal block elements (like a standard `<div>`) most browsers set the value to inherit to all inline children of that element.

### nowadays CSS3 makes vertical alignment really simple!

Just add to `#abc` the following css:
```
display:flex;
align-items:center;
```
