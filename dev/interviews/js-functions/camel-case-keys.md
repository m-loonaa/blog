# Camel Case Keys

Examples

```ts
camelCaseKeys({ foo_bar: true })
// { fooBar: true }

camelCaseKeys({ foo_bar: true, bar_baz: { baz_qux: "1" } })
// { fooBar: true, barBaz: { bazQux: '1' } }

camelCaseKeys([{ baz_qux: true }, { foo: true, bar: [{ foo_bar: "hello" }] }])
// [{ bazQux: true }, { foo: true, bar: [{ fooBar: 'hello' }] }]
```

```ts
const toCamelCase = (str: string) =>
  str
    .toLowerCase()
    .replace(/(_)([a-z])/g, (_match, _p1, p2) => p2.toUpperCase())

export default function camelCaseKeys(object: unknown): unknown {
  if (Array.isArray(object)) {
    return object.map((item) => camelCaseKeys(item))
  }

  if (typeof object !== "object" || object === null) {
    return object
  }

  return Object.fromEntries(
    Object.entries(object).map(([key, value]) => [
      toCamelCase(key),
      typeof value === "object" ? camelCaseKeys(value) : value,
    ]),
  )
}
```
