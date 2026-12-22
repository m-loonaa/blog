# Text Search

## Examples

```js
textSearch("The Quick Brown Fox Jumps Over The Lazy Dog", "fox")
// 'The Quick Brown <b>Fox</b> Jumps Over The Lazy Dog'
textSearch("The hardworking Dog overtakes the lazy dog", "dog")
// 'The hardworking <b>Dog</b> overtakes the lazy <b>dog</b>'
```

## Solution

```ts
export default function textSearch(text: string, query: string): string {
  if (query === "" || text === "") return text
  let position = Array.from({ length: text.length }, () => 0)
  let highlight = ""

  for (let i = 0; i < text.length; ) {
    const end = i + query.length
    const str = text.slice(i, end)
    if (str.toLowerCase() === query.toLowerCase()) {
      position = position.fill(1, i, end)
      i = end
    } else {
      i++
    }
  }

  for (let i = 0; i < text.length; i++) {
    if (position[i] === 1 && position[i - 1] !== 1) {
      highlight += `<b>${text[i]}`
    } else if (position[i] === 1 && position[i + 1] !== 1) {
      highlight += `${text[i]}</b>`
    } else {
      highlight += text[i]
    }
  }

  return highlight
}
```

```ts
function escapeRegExp(str: string) {
  return str.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")
}

export default function textSearch(text: string, query: string): string {
  if (query === "") return text
  return text.replace(
    new RegExp(`(?:${escapeRegExp(query)})+`, "ig"),
    (match) => `<b>${match}</b>`,
  )
}
```
