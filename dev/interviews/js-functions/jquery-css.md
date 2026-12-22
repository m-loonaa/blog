# jQuery.css

## Examples

```js
$("button")
  .css("color", "red")
  .css("backgroundColor", "tomato")
  .css("fontSize", "16px")

// <button style="color: red">Submit</button>
$("button").css("color") // 'red'
```

## Solution

```ts
interface JQuery {
  css: (
    prop: string,
    value?: boolean | string | number,
  ) => JQuery | string | undefined
}

export default function $(selector: string): JQuery {
  const ele = document.querySelector<HTMLElement>(selector)

  return {
    css: function (prop, value) {
      if (value === undefined) {
        return ele?.style[prop as any] || undefined
      } else if (ele !== null) {
        ele.style[prop as any] = String(value)
      }
      return this
    },
  }
}
```
