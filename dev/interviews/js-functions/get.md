# Get

## Examples

```js
// Using the `john` and `jane` objects from above.
get(john, "profile.name.firstName") // => 'John'
get(john, "profile.gender") // => 'Male'
get(jane, "profile.name.firstName") // => undefined

// An example where `path` is provided as an array.
get({ a: { c: { foo: 2 } } }, ["a", "c"]) // => { foo: 2 }

// Arrays inside the object can also be accessed with indices.
get({ a: [{ b: { c: 3 } }] }, "a.0.b.c") // => 3

// Accessing through a non-object value stops the lookup.
get({ a: { b: true } }, "a.b.c") // => undefined

// Return the default value when the resolved value is `undefined`.
get({}, "a.b", "fallback") // => 'fallback'
```

## Solution

```ts
export default function get<T>(
  objectParam: Record<string, any>,
  pathParam: string | Array<string | number>,
  defaultValue?: T,
): T | undefined {
  const path = Array.isArray(pathParam) ? pathParam : pathParam.split(".")

  let index = 0
  let value: undefined | Record<string, any> = objectParam

  while (index < path.length && value != null) {
    value = value[path[index++]]
  }

  if (index === 0 || index !== path.length) {
    value = undefined
  }

  return value !== undefined ? (value as T) : defaultValue
}
```
