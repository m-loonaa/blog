# Array.prototype.map

- When undefined or nothing is returned, the resulting array contains undefined.

- The indices of empty slots are still empty in the returned array, and the callback function won't be called on them.

```ts
interface Array<T> {
  myMap<U>(
    callbackFn: (value: T, index: number, array: Array<T>) => U,
    thisArg?: any,
  ): Array<U>
}

Array.prototype.myMap = function (callbackFn, thisArg) {
  const len = this.length
  const array = new Array(len)

  for (let i = 0; i < len; i++) {
    if (i in this) {
      array[i] = callbackFn.call(thisArg, this[i], i, this)
    }
  }

  return array
}
```
