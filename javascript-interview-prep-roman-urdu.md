# JavaScript Core Interview Questions & Answers (Roman Urdu)

## 1. Execution Context & Call Stack

**Q: Execution context aur call stack ko explain kar sakte hain?**

A: Execution context wo environment hai jahan JavaScript code evaluate aur execute hota hai. Ismein variables, functions, aur scope chain ki information hoti hai. Teen types hain: global, function, aur eval contexts.

Call stack ek LIFO (Last In, First Out) data structure hai jo function execution ko track karta hai. Jab function call hota hai, ek naya execution context create hota hai aur stack par push hota hai. Jab function complete hota hai, uska context pop ho jata hai. Ye mechanism JavaScript ko code execution mein apni position track karne aur function calls ko properly manage karne mein madad karta hai.

---

## 2. Hoisting (var vs let/const, TDZ)

**Q: Hoisting kya hai aur var, let, aur const mein kya difference hai?**

A: Hoisting JavaScript ka behavior hai jismein declarations ko compilation ke dauran unke scope ke top par move kar diya jata hai. Lekin behavior different hai:

- `var` declarations hoist hoti hain aur `undefined` se initialize hoti hain, toh aap declaration se pehle access kar sakte hain (though undefined return karega).
- `let` aur `const` hoist hoti hain lekin initialize nahi hoti, jo Temporal Dead Zone (TDZ) create karta hai block ke start se declaration tak. TDZ mein access karne par ReferenceError throw hota hai.

Ye `let` aur `const` ko zyada safe banata hai kyunki ye initialization se pehle accidental usage ko prevent karte hain.

---

## 3. Closures & Lexical Scope

**Q: Closures kya hain aur lexical scope se kaise related hain?**

A: Closure ek aisa function hai jo apne outer (enclosing) scope ke variables ko access kar sakta hai, chahe outer function execute ho chuka ho. Ye lexical scoping ki wajah se possible hai, jahan functions us scope chain ke saath execute hote hain jo unke define hone ke time effective thi, na ke jab wo call hote hain.

Closures data privacy, factory functions create karne, aur asynchronous operations mein state maintain karne ke liye powerful hain. Misal ke taur par, ek counter function apna count private rakh sakta hai jabke sirf increment/decrement methods expose karta hai.

---

## 4. Scope Chain & Shadowing

**Q: Scope chain aur variable shadowing ko explain karein.**

A: Scope chain scopes ki hierarchy hai jise JavaScript variable lookup ke waqt traverse karta hai. Ye current scope se start hota hai aur parent scopes ki taraf move karta hai jab tak global scope tak nahi pahunch jata.

Variable shadowing tab hoti hai jab inner scope mein ek variable ka naam outer scope ke variable ke naam se match karta hai. Inner variable outer wale ko "shadow" karta hai, jisse outer variable us inner scope ke andar inaccessible ho jata hai. Ye encapsulation ke liye useful ho sakta hai lekin agar carefully handle na kiya jaye toh bugs bhi la sakta hai.

---

## 5. Event Loop

**Q: JavaScript event loop kaise kaam karta hai?**

A: Event loop wo mechanism hai jo JavaScript ke single-threaded environment mein asynchronous operations ko handle karta hai. Ye continuously check karta hai ke call stack empty hai ya nahi. Jab empty hota hai, event loop callback queue (ya microtask queue) se pehla task leta hai aur call stack par execution ke liye push karta hai.

Process ye order follow karta hai: synchronous code execute karo → microtasks process karo (Promises, queueMicrotask) → macrotasks process karo (setTimeout, setInterval, I/O). Ye JavaScript ko single-threaded hone ke bawajood non-blocking operations efficiently handle karne deta hai.

---

## 6. Microtask Queue vs Macrotask Queue

**Q: Microtask aur macrotask queues mein kya difference hai?**

A: Dono queues asynchronous operations handle karte hain, lekin different priorities ke saath:

**Microtask Queue** (higher priority): Promise callbacks, queueMicrotask, aur MutationObserver callbacks contain karta hai. Saare microtasks kisi bhi macrotask se pehle process hote hain.

**Macrotask Queue** (lower priority): setTimeout, setInterval, setImmediate, I/O operations, aur UI rendering tasks contain karta hai.

Har macrotask ke baad, event loop agli macrotask par jane se pehle saare available microtasks process karta hai. Isliye Promise.then() setTimeout(0) se pehle execute hota hai.

---

## 7. Promises, async/await, Promise.all/allSettled/race/any

**Q: Promises aur different Promise methods ko explain karein.**

A: Promise ek asynchronous operation ke eventual completion ya failure ko represent karta hai. Iske teen states hain: pending, fulfilled, ya rejected.

`async/await` Promises par syntactic sugar hai, jo asynchronous code ko synchronous jaisa aur padhne mein aasan banata hai.

**Promise methods:**
- `Promise.all()`: Saare promises ke resolve hone ka wait karta hai, ya koi fail ho toh reject karta hai. Results ka array return karta hai.
- `Promise.allSettled()`: Saare promises ke settle hone ka wait karta hai (resolve ya reject), har ek ke liye status aur value/reason return karta hai.
- `Promise.race()`: Pehle settle hone wale promise ko return karta hai (resolve ya reject).
- `Promise.any()`: Pehle fulfill hone wale promise ko return karta hai, rejections ko ignore karta hai jab tak saare reject na ho jayein.

---

## 8. Prototypes & Prototypal Inheritance

**Q: JavaScript mein prototypal inheritance kaise kaam karta hai?**

A: JavaScript prototypal inheritance use karta hai jahan objects dusre objects se properties aur methods inherit karte hain prototype chain ke through. Har object ka ek internal `[[Prototype]]` property hota hai (accessible via `__proto__` ya `Object.getPrototypeOf()`).

Jab aap object par koi property access karte hain, JavaScript pehle object par hi dekhta hai. Agar nahi mila, toh prototype chain ko traverse karta hai jab tak property mil jaye ya `null` tak pahunch jaye. Ye objects ko methods aur properties efficiently share karne deta hai bina duplication ke, aur inheritance patterns jaise constructor functions aur ES6 classes ko enable karta hai.

---

## 9. this keyword (Default, Implicit, Explicit, Arrow)

**Q: 'this' keyword different contexts mein kaise kaam karta hai?**

A: `this` ki value depend karti hai ke function kaise call hua:

**Default binding**: Non-strict mode mein, `this` global object ko refer karta hai; strict mode mein, ye `undefined` hota hai.

**Implicit binding**: Jab method ke taur par call ho, `this` dot se pehle wale object ko refer karta hai.

**Explicit binding**: `call()`, `apply()`, ya `bind()` use karke explicitly `this` set karte hain.

**Arrow functions**: Apna khud ka `this` nahi rakhte; ye enclosing lexical context se inherit karte hain. Ye callbacks ke liye ideal hain jahan aap outer `this` preserve karna chahte hain.

---

## 10. call, apply, bind

**Q: call, apply, aur bind mein kya difference hai?**

A: Teeno methods aapko function ke liye `this` value explicitly set karne dete hain:

**call()**: Function ko immediately invoke karta hai specified `this` value aur arguments individually pass karke: `func.call(thisArg, arg1, arg2)`.

**apply()**: call jaisa hai lekin arguments array ke taur par accept karta hai: `func.apply(thisArg, [arg1, arg2])`.

**bind()**: Ek naya function return karta hai jismein `this` permanently specified value se bound hota hai, bina immediately invoke kiye: `const boundFunc = func.bind(thisArg)`. Event handlers aur callbacks ke liye useful hai.

---

## 11. Debouncing & Throttling

**Q: Debouncing aur throttling ko use cases ke saath explain karein.**

A: Dono techniques control karti hain ke function kitni baar execute ho:

**Debouncing**: Function execution ko delay karta hai jab tak last invocation ke baad specified time pass na ho jaye. Agar delay expire hone se pehle dobara call ho, toh timer reset ho jata hai. Use case: search input jo API calls trigger karta hai—wait karo jab tak user typing band na kare.

**Throttling**: Ensure karta hai ke function specified time period mein maximum ek baar execute ho, chahe kitni baar trigger ho. Use case: scroll ya resize event handlers jahan aap regular updates chahte hain lekin har single event par nahi.

Dono performance improve karte hain unnecessary function calls ko reduce karke.

---

## 12. Currying & Partial Application

**Q: Currying kya hai aur partial application se kaise different hai?**

A: **Currying** ek function ko multiple arguments ke saath functions ki sequence mein transform karta hai, har ek single argument leta hai: `f(a, b, c)` ban jata hai `f(a)(b)(c)`. Ye function composition aur reusability enable karta hai.

**Partial application** function ke kuch arguments fix kar deta hai, ek naya function return karta hai jo remaining arguments leta hai: `f(a, b, c)` mein `a` fixed hai toh `g(b, c)` ban jata hai.

Key difference: currying hamesha unary functions return karta hai (ek argument), jabke partial application koi bhi number of arguments fix kar sakta hai aur baki ko accept karne wala function return karta hai. Dono general functions se specialized functions create karne ke liye useful hain.

---

## 13. Deep Copy vs Shallow Copy

**Q: Deep aur shallow copy mein kya difference hai?**

A: **Shallow copy** ek naya object create karta hai lekin sirf pehle level ki properties copy karta hai. Nested objects abhi bhi referenced hain, duplicate nahi. Methods: `Object.assign()`, spread operator `{...obj}`, `Array.slice()`.

**Deep copy** recursively saare levels copy karta hai, completely independent objects create karta hai bina shared references ke. Methods: `JSON.parse(JSON.stringify(obj))` (limited—functions, dates, undefined lose ho jate hain), `structuredClone()` (modern), ya custom recursive functions.

Simple objects ke liye bina nesting ke shallow copy use karein; deep copy tab use karein jab complete independence chahiye, khaas kar nested structures ke saath.

---

## 14. Event Delegation, Bubbling & Capturing

**Q: Event delegation aur event propagation phases ko explain karein.**

A: **Event propagation** ke teen phases hain:
1. **Capturing** (trickling down): Event window se target element tak travel karta hai
2. **Target**: Event target element tak pahunchta hai
3. **Bubbling** (bubbling up): Event wapas window tak travel karta hai

**Event delegation** bubbling ko leverage karta hai ek single event listener parent element par attach karke bajaye children par multiple listeners ke. Listener `event.target` check karta hai ye determine karne ke liye ke kis child ne event trigger kiya. Ye dynamic content ke liye efficient hai aur memory usage reduce karta hai, khaas kar bahut saare similar elements jaise list items ke saath.

---

## 15. Generators & Iterators

**Q: JavaScript mein generators aur iterators kya hain?**

A: **Iterators** wo objects hain jo iterator protocol implement karte hain `next()` method ke saath jo `{value, done}` return karta hai. Ye custom iteration behavior enable karte hain.

**Generators** special functions hain (`function*` se declare kiye jate hain) jo `yield` use karke execution pause kar sakte hain aur baad mein resume kar sakte hain. Ye automatically ek iterator return karte hain. Har `yield` ek value produce karta hai aur pause karta hai; `next()` call karne se execution resume hota hai.

Use cases: lazy evaluation, infinite sequences, async flow control, aur custom iterables implement karna. Generators iterators create karna aasan banate hain bina manually state manage kiye.

---

## 16. WeakMap, WeakSet, WeakRef

**Q: WeakMap, WeakSet, aur WeakRef kis liye use hote hain?**

A: Ye specialized collections hain objects ke weak references ke saath:

**WeakMap**: Key-value pairs jahan keys objects honi chahiye aur weakly referenced hain. Agar key ke koi aur references nahi hain, toh wo garbage collect ho sakti hai. Private data ya metadata ke liye use karein bina cleanup prevent kiye.

**WeakSet**: Objects ka collection weak references ke saath. Objects garbage collect ho sakte hain jab koi aur references nahi hain. Object presence track karne ke liye use karein bina cleanup prevent kiye.

**WeakRef**: Object ka weak reference hold karta hai bina garbage collection prevent kiye. `FinalizationRegistry` ke saath cleanup callbacks ke liye use karein. Caches ke liye useful hai jo memory cleanup prevent nahi karni chahiye.

---

## 17. Symbol & its use cases

**Q: Symbol kya hai aur kab use karenge?**

A: Symbol ek primitive data type hai jo unique, immutable identifiers create karta hai. Har Symbol unique hota hai, chahe same description ho: `Symbol('id') !== Symbol('id')`.

**Use cases:**
- Private object properties create karna jo dusri properties ke saath conflict nahi karenge
- Well-known symbols define karna object behavior customize karne ke liye (Symbol.iterator, Symbol.toStringTag)
- Shared objects ya libraries mein property name collisions prevent karna
- Enum-jaisi constants create karna jo guaranteed unique hain

Symbols `for...in` ya `Object.keys()` mein enumerable nahi hain, property privacy ka ek form provide karte hain.

---

## 18. Proxy & Reflect

**Q: Proxy aur Reflect APIs ko explain karein.**

A: **Proxy** ek object ke around wrapper create karta hai, fundamental operations jaise property access, assignment, deletion, function invocation, etc. ko intercept aur customize karta hai. Aap in operations ke liye "traps" (handler methods) define karte hain.

**Reflect** ek built-in object hai jo interceptable JavaScript operations ke liye methods provide karta hai, Proxy trap names se match karte hue. Ye Proxy handlers ke andar default behavior perform karne ke liye useful hai.

**Use cases:**
- Validation: Property assignments ko intercept karke values validate karna
- Logging: Debugging ke liye property access track karna
- Data binding: Data change hone par UI updates trigger karna
- Virtual properties: On-the-fly values compute karna
- API wrappers: External objects mein behavior add karna

---

## 19. Nullish Coalescing (??) vs Optional Chaining (?.)

**Q: ?? aur ?. operators mein kya difference hai?**

A: **Nullish Coalescing (`??`)**: Right operand return karta hai jab left `null` ya `undefined` ho, warna left operand return karta hai. `||` ke unlike, ye `0`, `''`, ya `false` ko falsy nahi treat karta: `0 ?? 10` returns `0`.

**Optional Chaining (`?.`)**: Nested properties ko safely access karta hai bina errors throw kiye agar intermediate values `null` ya `undefined` hain. Ye short-circuit karta hai aur `undefined` return karta hai: `obj?.prop?.nested` error nahi karega agar `obj` ya `prop` nullish hai.

Dono code safety aur readability improve karte hain potentially missing values ke saath deal karte waqt, verbose null checks ki zaroorat reduce karte hain.

---

## 20. Polyfills (map, filter, reduce, bind, Promise.all)

**Q: Array.map() ke liye polyfill implement kar sakte hain?**

A: Bilkul! Yahan `Array.prototype.map()` ke liye basic polyfill hai:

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

Ye null/undefined check karta hai, callback validate karta hai, array ko iterate karta hai, proper context ke saath callback apply karta hai, aur transformed values ke saath naya array return karta hai.

---

**Interview ke liye best of luck! 🚀**
