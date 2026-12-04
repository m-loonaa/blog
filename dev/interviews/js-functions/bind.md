# Function.prototype.bind

Examples

```js
const john = {
  age: 42,
  getAge: function () {
    return this.age
  },
}

const unboundGetAge = john.getAge
console.log(unboundGetAge()) // undefined

const boundGetAge = john.getAge.myBind(john)
console.log(boundGetAge()) // 42
```

```ts
interface Function {
  myBind(this: Function, thisArg: any, ...argArray: any[]): Function
}

Function.prototype.myBind = function (
  this: Function,
  thisArg: any,
  ...argArray: any[]
) {
  return (...params: any[]) => {
    return this.apply(thisArg, [...argArray, ...params])
    // return Reflect.apply(this, thisArg, [...argArray, ...params]);
  }
}
```

```ts
interface Function {
  myBind(this: Function, thisArg: any, ...argArray: any[]): Function
}

Function.prototype.myBind = function (
  this: Function,
  thisArg: any,
  ...argArray: any[]
) {
  const sym = Symbol()
  // Object();            // {}
  // Object(null);        // {}
  // Object(undefined);   // {}
  // Object(6)            // Number {12}
  // Object("str")        // String {'str'}
  const object = Object(thisArg)

  Object.defineProperty(object, sym, {
    value: this,
    enumerable: false,
  })

  return (...params: any[]) => object[sym](...argArray, ...params)
}
```
