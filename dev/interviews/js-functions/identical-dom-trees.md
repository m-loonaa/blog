# Identical DOM Trees

- nodeType

- tagName

- attributes

- textContent

## Solution

```ts
export default function identicalDOMTrees(nodeA: Node, nodeB: Node): boolean {
  if (nodeA.nodeType !== nodeB.nodeType) {
    return false
  }

  if (nodeA.nodeType === Node.TEXT_NODE) {
    return nodeA.textContent === nodeB.textContent
  }

  const eleA = nodeA as Element
  const eleB = nodeB as Element

  if (eleA.tagName !== eleB.tagName) {
    return false
  }

  if (eleA.childNodes.length !== eleB.childNodes.length) {
    return false
  }

  if (eleA.attributes.length !== eleB.attributes.length) {
    return false
  }

  const sameAttributes = eleA
    .getAttributeNames()
    .every((name) => eleA.getAttribute(name) === eleB.getAttribute(name))

  if (!sameAttributes) {
    return false
  }

  // return Array.prototype.every.call(eleA.childNodes, (child, index) =>
  return [...eleA.childNodes].every((child, index) =>
    identicalDOMTrees(child, eleB.childNodes[index]),
  )
}
```
