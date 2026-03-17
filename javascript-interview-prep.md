# JavaScript Core Interview Questions & Answers

## 1. Execution Context & Call Stack

**Q: Can you explain the execution context and call stack in JavaScript?**

A: The execution context is the environment where JavaScript code is evaluated and executed. It contains information about variables, functions, and the scope chain. There are three types: global, function, and eval contexts.

The call stack is a LIFO (Last In, First Out) data structure that tracks function execution. When a function is called, a new execution context is created and pushed onto the stack. When the function completes, its context is popped off. This mechanism helps JavaScript keep track of where it is in the code execution and manage function calls properly.

---

## 2. Hoisting (var vs let/const, TDZ)

**Q: What is hoisting and how does it differ between var, let, and const?**

A: Hoisting is JavaScript's behavior of moving declarations to the top of their scope during compilation. However, the behavior differs:

- `var` declarations are hoisted and initialized with `undefined`, so you can access them before declaration (though it returns undefined).
- `let` and `const` are hoisted but not initialized, creating a Temporal Dead Zone (TDZ) from the start of the block until the declaration is reached. Accessing them in the TDZ throws a ReferenceError.

This makes `let` and `const` safer as they prevent accidental usage before initialization.

---

## 3. Closures & Lexical Scope

**Q: What are closures and how do they relate to lexical scope?**

A: A closure is a function that retains access to variables from its outer (enclosing) scope, even after the outer function has finished executing. This is possible because of lexical scoping, where functions are executed using the scope chain that was in effect when they were defined, not when they're called.

Closures are powerful for data privacy, creating factory functions, and maintaining state in asynchronous operations. For example, a counter function can keep its count private while exposing only increment/decrement methods.

---

## 4. Scope Chain & Shadowing

**Q: Explain the scope chain and variable shadowing.**

A: The scope chain is the hierarchy of scopes that JavaScript traverses when looking up a variable. It starts from the current scope and moves outward to parent scopes until it reaches the global scope.

Variable shadowing occurs when a variable in an inner scope has the same name as one in an outer scope. The inner variable "shadows" the outer one, making the outer variable inaccessible within that inner scope. This can be useful for encapsulation but can also lead to bugs if not handled carefully.

---

## 5. Event Loop

**Q: How does the JavaScript event loop work?**

A: The event loop is the mechanism that handles asynchronous operations in JavaScript's single-threaded environment. It continuously checks if the call stack is empty. When it is, the event loop takes the first task from the callback queue (or microtask queue) and pushes it onto the call stack for execution.

The process follows this order: execute synchronous code → process microtasks (Promises, queueMicrotask) → process macrotasks (setTimeout, setInterval, I/O). This allows JavaScript to handle non-blocking operations efficiently despite being single-threaded.

---

## 6. Microtask Queue vs Macrotask Queue

**Q: What's the difference between microtask and macrotask queues?**

A: Both queues handle asynchronous operations, but with different priorities:

**Microtask Queue** (higher priority): Contains Promise callbacks, queueMicrotask, and MutationObserver callbacks. All microtasks are processed before any macrotask.

**Macrotask Queue** (lower priority): Contains setTimeout, setInterval, setImmediate, I/O operations, and UI rendering tasks.

After each macrotask, the event loop processes all available microtasks before moving to the next macrotask. This is why Promise.then() executes before setTimeout with 0 delay.

---

## 7. Promises, async/await, Promise.all/allSettled/race/any

**Q: Explain Promises and the different Promise methods.**

A: A Promise represents an eventual completion or failure of an asynchronous operation. It has three states: pending, fulfilled, or rejected.

`async/await` is syntactic sugar over Promises, making asynchronous code look synchronous and easier to read.

**Promise methods:**
- `Promise.all()`: Waits for all promises to resolve, or rejects if any fails. Returns an array of results.
- `Promise.allSettled()`: Waits for all promises to settle (resolve or reject), returns status and value/reason for each.
- `Promise.race()`: Returns the first promise to settle (resolve or reject).
- `Promise.any()`: Returns the first promise to fulfill, ignores rejections unless all reject.

---

## 8. Prototypes & Prototypal Inheritance

**Q: How does prototypal inheritance work in JavaScript?**

A: JavaScript uses prototypal inheritance where objects inherit properties and methods from other objects through the prototype chain. Every object has an internal `[[Prototype]]` property (accessible via `__proto__` or `Object.getPrototypeOf()`).

When you access a property on an object, JavaScript first looks on the object itself. If not found, it traverses up the prototype chain until it finds the property or reaches `null`. This allows objects to share methods and properties efficiently without duplication, and enables inheritance patterns like constructor functions and ES6 classes.

---

## 9. this keyword (Default, Implicit, Explicit, Arrow)

**Q: How does the 'this' keyword work in different contexts?**

A: The value of `this` depends on how a function is called:

**Default binding**: In non-strict mode, `this` refers to the global object; in strict mode, it's `undefined`.

**Implicit binding**: When called as a method, `this` refers to the object before the dot.

**Explicit binding**: Using `call()`, `apply()`, or `bind()` explicitly sets `this`.

**Arrow functions**: Don't have their own `this`; they inherit it from the enclosing lexical context. This makes them ideal for callbacks where you want to preserve the outer `this`.

---

## 10. call, apply, bind

**Q: What's the difference between call, apply, and bind?**

A: All three methods allow you to explicitly set the `this` value for a function:

**call()**: Invokes the function immediately with a specified `this` value and arguments passed individually: `func.call(thisArg, arg1, arg2)`.

**apply()**: Similar to call but accepts arguments as an array: `func.apply(thisArg, [arg1, arg2])`.

**bind()**: Returns a new function with `this` permanently bound to the specified value, without invoking it immediately: `const boundFunc = func.bind(thisArg)`. Useful for event handlers and callbacks.

---

## 11. Debouncing & Throttling

**Q: Explain debouncing and throttling with use cases.**

A: Both techniques control how often a function executes:

**Debouncing**: Delays function execution until after a specified time has passed since the last invocation. If called again before the delay expires, the timer resets. Use case: search input that triggers API calls—wait until the user stops typing.

**Throttling**: Ensures a function executes at most once in a specified time period, regardless of how many times it's triggered. Use case: scroll or resize event handlers where you want regular updates but not on every single event.

Both improve performance by reducing unnecessary function calls.

---

## 12. Currying & Partial Application

**Q: What is currying and how does it differ from partial application?**

A: **Currying** transforms a function with multiple arguments into a sequence of functions, each taking a single argument: `f(a, b, c)` becomes `f(a)(b)(c)`. This enables function composition and reusability.

**Partial application** fixes some arguments of a function, returning a new function that takes the remaining arguments: `f(a, b, c)` with `a` fixed becomes `g(b, c)`.

The key difference: currying always returns unary functions (one argument), while partial application can fix any number of arguments and return a function accepting the rest. Both are useful for creating specialized functions from general ones.

---

## 13. Deep Copy vs Shallow Copy

**Q: What's the difference between deep and shallow copy?**

A: **Shallow copy** creates a new object but copies only the first level of properties. Nested objects are still referenced, not duplicated. Methods: `Object.assign()`, spread operator `{...obj}`, `Array.slice()`.

**Deep copy** recursively copies all levels, creating completely independent objects with no shared references. Methods: `JSON.parse(JSON.stringify(obj))` (limited—loses functions, dates, undefined), `structuredClone()` (modern), or custom recursive functions.

Use shallow copy for simple objects without nesting; use deep copy when you need complete independence, especially with nested structures.

---

## 14. Event Delegation, Bubbling & Capturing

**Q: Explain event delegation and the event propagation phases.**

A: **Event propagation** has three phases:
1. **Capturing** (trickling down): Event travels from window to target element
2. **Target**: Event reaches the target element
3. **Bubbling** (bubbling up): Event travels back up to window

**Event delegation** leverages bubbling by attaching a single event listener to a parent element instead of multiple listeners on children. The listener checks `event.target` to determine which child triggered the event. This is efficient for dynamic content and reduces memory usage, especially with many similar elements like list items.

---

## 15. Generators & Iterators

**Q: What are generators and iterators in JavaScript?**

A: **Iterators** are objects that implement the iterator protocol with a `next()` method returning `{value, done}`. They enable custom iteration behavior.

**Generators** are special functions (declared with `function*`) that can pause execution using `yield` and resume later. They automatically return an iterator. Each `yield` produces a value and pauses; calling `next()` resumes execution.

Use cases: lazy evaluation, infinite sequences, async flow control, and implementing custom iterables. Generators make it easy to create iterators without manually managing state.

---

## 16. WeakMap, WeakSet, WeakRef

**Q: What are WeakMap, WeakSet, and WeakRef used for?**

A: These are specialized collections with weak references to objects:

**WeakMap**: Key-value pairs where keys must be objects and are weakly referenced. If no other references to a key exist, it can be garbage collected. Use for private data or metadata without preventing cleanup.

**WeakSet**: Collection of objects with weak references. Objects can be garbage collected when no other references exist. Use for tracking object presence without preventing cleanup.

**WeakRef**: Holds a weak reference to an object without preventing garbage collection. Use with `FinalizationRegistry` for cleanup callbacks. Useful for caches that shouldn't prevent memory cleanup.

---

## 17. Symbol & its use cases

**Q: What is Symbol and when would you use it?**

A: Symbol is a primitive data type that creates unique, immutable identifiers. Each Symbol is guaranteed to be unique, even with the same description: `Symbol('id') !== Symbol('id')`.

**Use cases:**
- Creating private object properties that won't conflict with other properties
- Defining well-known symbols for customizing object behavior (Symbol.iterator, Symbol.toStringTag)
- Preventing property name collisions in shared objects or libraries
- Creating enum-like constants that are guaranteed unique

Symbols aren't enumerable in `for...in` or `Object.keys()`, providing a form of property privacy.

---

## 18. Proxy & Reflect

**Q: Explain Proxy and Reflect APIs.**

A: **Proxy** creates a wrapper around an object, intercepting and customizing fundamental operations like property access, assignment, deletion, function invocation, etc. You define "traps" (handler methods) for these operations.

**Reflect** is a built-in object providing methods for interceptable JavaScript operations, matching Proxy trap names. It's useful inside Proxy handlers to perform default behavior.

**Use cases:**
- Validation: Intercept property assignments to validate values
- Logging: Track property access for debugging
- Data binding: Trigger UI updates when data changes
- Virtual properties: Compute values on-the-fly
- API wrappers: Add behavior to external objects

---

## 19. Nullish Coalescing (??) vs Optional Chaining (?.)

**Q: What's the difference between ?? and ?. operators?**

A: **Nullish Coalescing (`??`)**: Returns the right operand when the left is `null` or `undefined`, otherwise returns the left operand. Unlike `||`, it doesn't treat `0`, `''`, or `false` as falsy: `0 ?? 10` returns `0`.

**Optional Chaining (`?.`)**: Safely accesses nested properties without throwing errors if intermediate values are `null` or `undefined`. It short-circuits and returns `undefined`: `obj?.prop?.nested` won't error if `obj` or `prop` is nullish.

Both improve code safety and readability when dealing with potentially missing values, reducing the need for verbose null checks.

---

## 20. Polyfills (map, filter, reduce, bind, Promise.all)

**Q: Can you implement a polyfill for Array.map()?**

A: Sure! Here's a basic polyfill for `Array.prototype.map()`:

```javascript
if (!Array.prototype.map) {
  Array.prototype.map = function(callback, thisArg) {
    if (this == null) {
      throw new TypeError('Array.prototype.map called on null or undefined');
    }
    if (typeof callback !== 'function') {
      throw new TypeError(callback + ' is not a function');
    }
    
    const result = [];
    const array = Object(this);
    const len = array.length >>> 0;
    
    for (let i = 0; i < len; i++) {
      if (i in array) {
        result[i] = callback.call(thisArg, array[i], i, array);
      }
    }
    
    return result;
  };
}
```

This checks for null/undefined, validates the callback, iterates through the array, applies the callback with proper context, and returns a new array with transformed values.

---

**Good luck with your interview! 🚀**
