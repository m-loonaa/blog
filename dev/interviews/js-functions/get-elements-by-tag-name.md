# getElementsByTagName

## Examples

```js
const doc = new DOMParser().parseFromString(
  `<div id="foo">
    <span>Span</span>
    <p>Paragraph</p>
    <div id="bar">Div</div>
  </div>`,
  "text/html",
)

getElementsByTagName(doc.body, "div")
// [div#foo, div#bar] <-- This is an array of elements.
```

## Solution

```ts
export default function getElementsByTagName(
  el: Element,
  tagName: string,
): Array<Element> {
  const result = []

  for (const child of el.children) {
    if (child.tagName === tagName.toUpperCase()) {
      result.push(child)
    }
    result.push(...getElementsByTagName(child, tagName))
  }

  return result
}
```
