# Deep Clone

- Circular references

  ```js
  const a = { name: "a" }
  a.self = a
  // 1 -> ['name', 'a']
  // 2 -> ['self', a]

  const parent = { name: "parent", children: [] }
  const child = { name: "child", parent: parent }
  parent.children.push(child)
  ```

```ts
export default function deepClone<T>(
  value: T,
  cache = new WeakMap<object, unknown>(),
): T {
  if (typeof value !== "object" || value === null) {
    return value
  }

  if (cache.get(value)) {
    return cache.get(value) as T
  }

  const cloned = (Array.isArray(value) ? [] : {}) as Record<string, unknown>
  cache.set(value, cloned)

  Object.entries(value).forEach(([key, value]) => {
    cloned[key] = deepClone(value)
  })

  return cloned as T
}
```
