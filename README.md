# JavaScript Fundamentals Assignment

## A1. What is the Difference Between `var`, `let`, and `const` in JavaScript?

### Definition

In JavaScript, `var`, `let`, and `const` are keywords used to declare variables. They differ in scope, hoisting behavior, re-declaration rules, and re-assignment capabilities.

### Explanation

#### 1. Scope

Scope determines where a variable can be accessed.

- `var` is function-scoped.
- `let` is block-scoped.
- `const` is also block-scoped.

#### Example

```javascript
if (true) {
    var a = 10;
    let b = 20;
    const c = 30;
}

console.log(a); // 10
// console.log(b); // Error
// console.log(c); // Error
```

#### 2. Hoisting

All three declarations are hoisted by JavaScript.

- `var` is hoisted and initialized with `undefined`.
- `let` and `const` are hoisted but remain in the Temporal Dead Zone (TDZ).

#### Example

```javascript
console.log(x); // undefined
var x = 5;
```

```javascript
console.log(y); // ReferenceError
let y = 10;
```

#### 3. Temporal Dead Zone (TDZ)

The Temporal Dead Zone is the period between entering a scope and declaring a variable where `let` and `const` cannot be accessed.

#### Example

```javascript
{
    console.log(age); // ReferenceError
    let age = 20;
}
```

#### 4. Re-declaration and Re-assignment

- `var` allows both re-declaration and re-assignment.
- `let` allows re-assignment but not re-declaration.
- `const` allows neither re-declaration nor re-assignment.

#### Example

```javascript
var a = 1;
var a = 2; // Allowed

let b = 1;
b = 2; // Allowed

const c = 1;
// c = 2; // Error
```

### Comparison

| Feature | var | let | const |
|----------|----------|----------|----------|
| Scope | Function | Block | Block |
| Hoisted | Yes | Yes | Yes |
| TDZ | No | Yes | Yes |
| Re-declare | Yes | No | No |
| Re-assign | Yes | Yes | No |

### Conclusion

In modern JavaScript, `const` should be used by default because it prevents accidental changes. Use `let` when a variable's value needs to change. Avoid `var` because its function scope and hoisting behavior can lead to unexpected bugs.

---

## A2. What is the V8 Engine? What Does It Mean That JavaScript Is Single-Threaded?

### Definition

V8 is Google's high-performance JavaScript engine used in Google Chrome and Node.js. It executes JavaScript code and converts it into machine code for faster execution.

### Explanation

#### 1. What is V8?

V8 is responsible for reading, compiling, and executing JavaScript code.

It is used in:

- Google Chrome
- Node.js

#### 2. What is JIT (Just-In-Time) Compilation?

JIT Compilation is a technique where JavaScript code is converted into machine code while the program is running.

##### Benefits

- Faster execution
- Better performance
- Optimized code generation

#### 3. What Does Single-Threaded Mean?

JavaScript executes one task at a time using a single call stack.

#### Example

```javascript
console.log("First");
console.log("Second");
console.log("Third");
```

#### Output

```text
First
Second
Third
```

#### 4. How Does JavaScript Handle Asynchronous Tasks?

Although JavaScript is single-threaded, it can handle asynchronous operations using:

- Call Stack
- Web APIs
- Callback Queue
- Event Loop

#### Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer Finished");
}, 1000);

console.log("End");
```

#### Output

```text
Start
End
Timer Finished
```

#### 5. Event Loop

The Event Loop continuously checks whether the Call Stack is empty.

If the Call Stack is empty, it moves tasks from the Callback Queue to the Call Stack for execution.

### Comparison

| Concept | Description |
|----------|-------------|
| Call Stack | Executes JavaScript code |
| Web APIs | Handle asynchronous operations |
| Callback Queue | Stores completed async callbacks |
| Event Loop | Moves callbacks to the Call Stack |

### Conclusion

V8 is the JavaScript engine that executes JavaScript code efficiently using JIT compilation. JavaScript is single-threaded because it executes one task at a time, but asynchronous operations are managed through Web APIs and the Event Loop, allowing applications to remain responsive and efficient.

---

## A3. Explain the 8 JavaScript Data Types. What is Type Coercion (Implicit vs Explicit)?

### Definition

JavaScript data types define the kind of value stored in a variable. Type coercion is the automatic or manual conversion of one data type into another.

### Explanation

#### 1. JavaScript Data Types

JavaScript has 8 data types:

##### Primitive Types

- String
- Number
- Boolean
- Undefined
- Null
- Symbol
- BigInt

##### Non-Primitive Type

- Object

#### 2. Famous `typeof null` Bug

Although `null` is a primitive data type, JavaScript returns:

```javascript
console.log(typeof null);
```

Output:

```text
object
```

This is a historical bug from JavaScript's first version and is kept for backward compatibility.

#### 3. Implicit Type Coercion

JavaScript automatically converts one type into another.

##### Example 1

```javascript
console.log("5" + 2);
```

Output:

```text
52
```

##### Example 2

```javascript
console.log("10" - 5);
```

Output:

```text
5
```

#### 4. Explicit Type Coercion

The programmer manually converts data types.

##### Number()

```javascript
console.log(Number("123"));
```

##### String()

```javascript
console.log(String(123));
```

##### Boolean()

```javascript
console.log(Boolean(1));
```

### Comparison

| Feature | Implicit Coercion | Explicit Coercion |
|----------|----------|----------|
| Performed By | JavaScript | Developer |
| Control | Less | More |
| Readability | Lower | Better |
| Recommended | No | Yes |

### Conclusion

JavaScript has 7 primitive types and 1 non-primitive type (Object). Implicit coercion happens automatically and can cause unexpected results, while explicit coercion is safer and easier to understand.

---

## A4. What is the Difference Between Primitive and Non-Primitive Data Types in JavaScript? How Are They Stored in Memory?

### Definition

JavaScript data types are divided into Primitive and Non-Primitive types. They differ in memory storage and copying behavior.

### Explanation

#### Primitive Data Types

Primitive values are stored directly in Stack memory.

Types:

- String
- Number
- Boolean
- Undefined
- Null
- Symbol
- BigInt

#### Non-Primitive Data Types

Non-primitive values are stored in Heap memory.

Types:

- Object
- Array
- Function

#### Copying Primitive Values

When a primitive value is copied, an independent copy is created.

#### Example

```javascript
let a = 10;
let b = a;

b = 20;

console.log(a);
console.log(b);
```

Output:

```text
10
20
```

#### Copying Non-Primitive Values

When an object or array is copied, only the reference is copied.

#### Example

```javascript
let person1 = {
    name: "Sara"
};

let person2 = person1;

person2.name = "Ali";

console.log(person1.name);
console.log(person2.name);
```

Output:

```text
Ali
Ali
```

### Comparison

| Feature | Primitive | Non-Primitive |
|----------|----------|----------|
| Storage | Stack | Heap |
| Copy Behavior | Value Copy | Reference Copy |
| Mutable | No | Yes |
| Examples | Number, String | Object, Array |

### Conclusion

Primitive data types are stored in Stack memory and copied by value. Non-primitive data types are stored in Heap memory and copied by reference, so changes made through one reference can affect the original object.

---

## A5. What Is Pass by Value vs Pass by Reference? Is JavaScript Truly Pass by Reference?

### Definition

Pass by Value means a copy of a value is passed to a function. Any changes made inside the function do not affect the original value.

Pass by Reference means a reference to the original data is passed, so changes can affect the original object.

In JavaScript, primitives are passed by value, while objects are passed using a copied reference (often called "reference by value").

### Explanation

#### Pass by Value with Primitive Data Types

Primitive values such as Number, String, Boolean, Undefined, Null, Symbol, and BigInt are copied when passed to a function.

#### Example

```javascript
function updateValue(num) {
    num = 100;
}

let number = 50;

updateValue(number);

console.log(number);
```

##### Output

```text
50
```

The original variable remains unchanged because only a copy was passed.

#### Objects and References

Objects are stored in heap memory, and JavaScript passes a copy of the object's reference.

#### Example

```javascript
function updateUser(user) {
    user.name = "Ali";
}

const person = {
    name: "Sara"
};

updateUser(person);

console.log(person.name);
```

##### Output

```text
Ali
```

The original object changes because both variables point to the same object in memory.

#### Reassigning an Object Does Not Affect the Original

```javascript
function changeUser(user) {
    user = {
        name: "Ahmed"
    };
}

const person = {
    name: "Sara"
};

changeUser(person);

console.log(person.name);
```

##### Output

```text
Sara
```

The original object remains unchanged because the parameter now points to a completely new object.

### Comparison

| Feature | Pass by Value | Pass by Reference |
|----------|----------|----------|
| What is Passed? | Copy of Value | Reference to Data |
| Affects Original? | No | Yes |
| Used By | Primitive Types | Objects and Arrays |
| Memory Behavior | Independent Copy | Shared Reference |

### Conclusion

JavaScript is not truly pass-by-reference. Primitive values are passed by value, while objects are passed using a copy of their reference. This is why modifying object properties affects the original object, but reassigning the object does not.

--- 

## A6. What Is a Function in JavaScript? Explain Function Declaration, Syntax, Hoisting, Return Values, and Parameters.

### Definition

A function is a reusable block of code designed to perform a specific task. Functions help reduce code duplication, improve readability, and make applications easier to maintain.

### Explanation

#### Function Declaration Syntax

A function declaration uses the `function` keyword followed by a name, parameters, and a code block.

#### Example

```javascript
function greet(name) {
    return `Hello ${name}`;
}
```

#### Parameters and Arguments

A parameter is a variable listed in the function definition.

An argument is the actual value passed when calling the function.

#### Example

```javascript
function greet(name) {
    return `Hello ${name}`;
}

greet("Sara");
```

Here:

- `name` is a parameter.
- `"Sara"` is an argument.

#### Return Values

The `return` statement sends a value back from the function.

#### Example

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(5, 3));
```

##### Output

```text
8
```

#### What Happens Without Return?

If no return statement is written, JavaScript automatically returns `undefined`.

#### Example

```javascript
function test() {
    console.log("Hello");
}

console.log(test());
```

##### Output

```text
Hello
undefined
```

#### Function Hoisting

Function declarations are fully hoisted, which means they can be called before they are defined.

#### Example

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

##### Output

```text
Hello
```

#### Real-World Example

A function can be used to validate a user's age.

```javascript
function canVote(age) {
    return age >= 18;
}

console.log(canVote(20));
console.log(canVote(15));
```

##### Output

```text
true
false
```

### Comparison

| Concept | Description |
|----------|----------|
| Function | Reusable block of code |
| Parameter | Variable in function definition |
| Argument | Actual value passed to function |
| Return Value | Value returned from function |
| Hoisting | Function declaration can be used before definition |

### Conclusion

Functions are one of the most important features of JavaScript. They allow developers to write reusable and organized code. Function declarations support hoisting, parameters receive input values, and return statements provide output from the function.

---
