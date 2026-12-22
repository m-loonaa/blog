# Unique Array

## Examples

```js
uniqueArray([1, 2, 3]) // [1, 2, 3]
uniqueArray([1, 1, 2]) // [1, 2]
uniqueArray([2, 1, 2]) // [2, 1]
```

## Solution

```ts
export default function uniqueArray<T extends ReadonlyArray<unknown>>(
  array: T,
): Array<T[number]> {
  return Array.from(new Set(array))
  // return array.reduce<Array<T[number]>>(
  //   (acc, cur) => acc.includes(cur) ? acc : [...acc, cur],
  //   [],
  // )
}
```
