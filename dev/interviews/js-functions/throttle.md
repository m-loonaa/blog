# Throttle

## Solution

```ts
type ThrottleFunction<T extends any[]> = (...args: T) => any

export default function throttle<T extends any[]>(
  func: ThrottleFunction<T>,
  wait: number,
): ThrottleFunction<T> {
  let pending = false

  return function (this: unknown, ...args: T) {
    if (pending) {
      return
    }
    pending = true
    setTimeout(() => {
      pending = false
    }, wait)

    func.call(this, ...args)
  }
}
```
