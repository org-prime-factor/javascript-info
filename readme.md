# Javascript

### Variables

- let, const, var are the ways we can create variables in JS

### Var

- Function scoped, meaning scoped by `{}`
- variables can be redeclared and re assigned

```js
var a = 10;
var a = 10; // allowed
```

- var variables are **hoisted** and initialized with `undefined`

```js
// Hoisting behavior
console.log(c); // undefined
// Here c is never declared, even then we can log an un declared variable only with var.
var c = 10;
```

### Let

- **let variables are hoisted but not initialized**
- let variables are block scoped
- let variables cannot be re declared

### const

- Block scope.
- Must be initialized when declared.
- Value cannot be re assigned.
- With respect to objects, **const means reference cannot change, values of an object can still change**.

## How memory works internally?

- So, when JS runs it creates execution context
- This execution context has two phases,
  - **Memory creation phase**
    - JS scans code first and allocates memory
    - For var, Memory is created and initialized with undefined.
    - For let and const, Memory is created but NOT initialized.
    - They stay in something called: Temporal Dead Zone
    - They exist in memory, but you cannot access them yet.
  - **Code execution phase**
    - Now JS executes line by line
    - Memory is updated with with values.
    - TDZ exists To prevent accidental bugs like this
    ```js
    console.log(x); // with TDZ: Reference Error, without TDZ: undefined
    let x = 5;
    ```
- So what is execution context
  - Execution contexts has two main context
    - **_Global execution context_**
    - **_Function execution context_**
    - var attaches to global object (window in browser)
    - let and const do NOT attach to window
    - **var lives inside function memory**
    - **let lives only inside block memory**
    - Internally JS creates:
    - Function Memory: x: 5
    - Block Memory: y: 6
    - **Once block ends → y is destroyed.**
    ```js
    function test() {
      if (true) {
        var x = 5;
        let y = 6;
      }
      console.log(x); // 5 as var is function scoped
      console.log(y); // Error as let is block scoped
    }
    ```

### Garbage collection

- JS used mark and sweep algorithm to perform garbage collection
- The idea is start from root, every that is not reachable is marked as garbage.

### Number type

- JavaScript has only one numeric type.
- Everything is a 64-bit floating point number (IEEE 754).
- JavaScript also has: Special Numeric Values
- Infinity , -Infinity, NaN
- `typeof NaN; // "number"`
- `Number.isNaN(value)`

```js
console.log(1 / 0); // Infinity
console.log(0 / 0); // NaN
```

### String type

- Strings represent text.
- Represented using Double quotes, Single quotes, Template literals
- Strings are Immutable, You cannot change a character directly.
- Strings are primitive values and immutable.
- When you modify a string, JS creates a new string.

```js
"5" + 2; // "52" Plus triggers string concatenation.
"5" - 2; // 3. Minus triggers numeric conversion.
```

- to amend string we can use , slice, replace, array join, methods etc...

```js
let s = "hello";
s = "H" + s.slice(1);
console.log(s); // "Hello"
```

- s.slice(1) creates a new string "ello"

```js
let s = "hello";
s = s.replace("h", "H");
```

- Again, replace does NOT modify original. It returns a new string.
- The original space for "hello" is NOT overwritten.
- It becomes eligible for garbage collection if nothing else references it.

### Boolean type

- True || False
- Falsy values are: 0, -0, false, undefined, null, "", NaN
- Rest all are truthy values

### Null & Undefined

- **Undefined**
  - A variable exists but has no value assigned.
  - ```js
    let a;
    console.log(a); // undefined

    function f() {}
    f(); // returns undefined

    let obj = {};
    console.log(obj.x); // undefined
    ```

- **NULL**
  - Intentional absence of value.
  - Null is an "object" in JS
  - Historical bug in JavaScript. **It was never fixed for backward compatibility.**
  - **null and undefined are considered equal to each other and to nothing else as both represent "absence of value".**
  - `````js
            let a = null; // "I am deliberately empty."
            typeof undefined; // "undefined"
            typeof null;      // "object"
            null == undefined   // true, because == does type coercion
            // null and undefined are considered equal to each other and to nothing else.
            null === undefined  // false because === checks type and value strictly

            ```
        ````
    `````

### All these four types (Number, String Boolean, Null, Undefined) are primitive

- meaning that, these values are stored directly, Compared by value and are Immutable

## Scope

- There are 4 types of scopes in JS
- Global scope, Function scope, Block scope, Lexical scope.
- Global scope: Variables declared outside any function or block.
- Function scope: Variables declared inside a function are only accessible inside that function.
- Block scope: A block means { }. let and const respect block scope.
- Lexical scope: JavaScript is lexically scoped.
  - **Scope is determined by where functions are written, not where they are called.**

```js
let x = 10;

function outer() {
  let y = 20;

  function inner() {
    console.log(x, y);
  }

  inner();
}

outer();
// o/p: 10 20
```

- Scope Chain
  - Check current scope
  - If not found → check outer scope
  - Continue until global
  - **_If not found → ReferenceError_**
- Shadowing: Inner scope can redefine same variable name.

```js
let x = 10;

function f() {
  let x = 20;
  console.log(x);
}

f(); // 20
```

- Temporal Dead Zone (TDZ)

```js
{
  console.log(a); // ReferenceError
  let a = 5;
}
```

- **Interview Gold Question**

```js
let x = 1;

function f() {
  console.log(x);
  let x = 2;
}

f();
// output: Reference error.
```
