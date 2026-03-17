# Debugging & DevTools Interview Questions & Answers (Roman Urdu)

## 1. Chrome DevTools — Elements Tab

**Q: Elements tab ki key features kya hain aur debugging ke liye kaise use karte hain?**

A: Elements tab aapko DOM aur CSS ko real-time mein inspect aur modify karne deta hai. Key features:

- **DOM Tree Inspection**: HTML structure view aur navigate karein, nodes expand/collapse karein, aur live DOM dekhein (sirf source HTML nahi)
- **CSS Inspection**: Saari applied styles, computed values, inherited properties, aur specificity dekhein
- **Live Editing**: HTML attributes modify karein, text content edit karein, elements add/remove karein, aur CSS properties change karke instantly test karein
- **Box Model Visualization**: Margins, borders, padding, aur content dimensions samjhein
- **Event Listeners**: Elements par attached saare event listeners dekhein
- **Accessibility Tree**: ARIA attributes aur accessibility properties check karein

Use cases: layout issues debug karna, CSS changes test karna, dynamic content inspect karna, style inheritance samajhna, aur ye identify karna ke kaunsi styles override ho rahi hain.

---

## 2. Chrome DevTools — Console (methods, debugging)

**Q: Console tab aur iski debugging methods ko explain karein.**

A: Console JavaScript debugging ke liye essential hai aur basic `console.log()` se zyada methods provide karta hai:

**Logging Methods:**
- `console.log()`: General output
- `console.warn()`: Warning messages (yellow)
- `console.error()`: Error messages (red)
- `console.info()`: Informational messages
- `console.table()`: Arrays/objects ko tables ke taur par display karein
- `console.group()` / `console.groupEnd()`: Related logs ko group karein
- `console.time()` / `console.timeEnd()`: Execution time measure karein
- `console.trace()`: Stack trace show karein
- `console.assert()`: Sirf tab log karein jab condition false ho
- `console.count()`: Kitni baar call hua count karein
- `console.clear()`: Console clear karein

**Advanced Features:**
- Last evaluated expression ko `$_` se access karein
- Elements ko `$()` (querySelector) aur `$$()` (querySelectorAll) se select karein
- Function calls ko `monitor(functionName)` se monitor karein
- Objects ko clipboard mein `copy(object)` se copy karein
- Real-time monitoring ke liye live expressions

---

## 3. Chrome DevTools — Network Tab (waterfall, throttling, mock responses)

**Q: Performance analysis aur debugging ke liye Network tab kaise use karte hain?**

A: Network tab page ke saare network requests show karta hai, API calls aur performance issues debug karne ke liye crucial hai.

**Key Features:**

**Waterfall Chart**: Visual timeline jo ye show karta hai:
- Request queuing aur stalled time
- DNS lookup, initial connection, SSL negotiation
- Request sent aur waiting (TTFB)
- Content download
- Slow requests aur bottlenecks identify karne mein madad karta hai

**Network Throttling**: Different network conditions simulate karein:
- Fast 3G, Slow 3G, Offline
- Testing ke liye custom profiles
- Slower connections par testing ke liye essential

**Request Inspection**:
- Headers (request/response)
- Preview aur Response tabs
- Timing breakdown
- Initiator chain (request ko kya trigger kiya)

**Mock Responses**: Local overrides use karke:
- Testing ke liye API responses replace karein
- Error scenarios test karein
- Backend dependencies ke bina develop karein

**Filtering**: Type (XHR, JS, CSS, images), domain, ya custom filters se filter karein.

---

## 4. Chrome DevTools — Performance Tab (flame charts, long tasks)

**Q: Performance bottlenecks identify karne ke liye Performance tab kaise use karte hain?**

A: Performance tab runtime performance record aur analyze karta hai, ye identify karne mein madad karta hai ke aapki application ko kya slow kar raha hai.

**Recording Process:**
1. Record click karein, page ke saath interact karein, recording stop karein
2. Timeline aur flame charts analyze karein

**Flame Charts**: Visual representation jo ye show karta hai:
- JavaScript execution (yellow)
- Rendering/painting (purple)
- Layout calculations (purple)
- System activity (gray)
- Idle time (white)

Width duration represent karta hai; deeper stacks call hierarchy show karte hain.

**Long Tasks**: >50ms wale tasks jo main thread ko block karte hain:
- Red triangles se identify hote hain
- Jank aur poor responsiveness cause karte hain
- Break up karne chahiye ya web workers mein move karne chahiye

**Key Metrics Analyze Karne Ke Liye:**
- FPS (frames per second) - 60fps hona chahiye
- Time ke saath CPU usage
- Network activity correlation
- Main thread activity
- Memory usage

**Optimization**: Expensive functions, unnecessary re-renders, forced synchronous layouts, aur excessive JavaScript execution identify karein.

---

## 5. Chrome DevTools — Debugger (breakpoints, conditional breakpoints, watch)

**Q: Sources/Debugger tab ko effectively kaise use karte hain?**

A: Debugger aapko code execution pause karne aur state inspect karne deta hai, complex logic debug karne ke liye invaluable hai.

**Breakpoints Ki Types:**

**Line Breakpoints**: Line number par click karke us line par execution pause karein

**Conditional Breakpoints**: Line number par right-click karke condition add karein
```javascript
// Sirf tab pause karo jab userId === 123
userId === 123
```

**Logpoints**: Code modify kiye bina log karein
```javascript
// Execution stop kiye bina value log karta hai
'User ID:', userId
```

**DOM Breakpoints**: Tab pause karein jab:
- Subtree modifications ho
- Attributes change ho
- Node remove ho

**Event Listener Breakpoints**: Specific events par pause karein (click, scroll, etc.)

**Exception Breakpoints**: Caught/uncaught exceptions par pause karein

**Watch Expressions**: Code ke through step karte waqt variable values monitor karein

**Call Stack**: Current point tak pahunchne wala execution path dekhein

**Scope Variables**: Local, closure, aur global variables inspect karein

**Step Controls**:
- Step over: Current line execute karke next par move karein
- Step into: Function calls mein enter karein
- Step out: Current function se exit karein
- Continue: Execution resume karein

---

## 6. Chrome DevTools — Application Tab (storage, cookies, service workers)

**Q: Application tab mein kya inspect aur debug kar sakte hain?**

A: Application tab saare client-side storage aur application resources tak access provide karta hai.

**Storage Options:**

**Local Storage**: Persistent key-value storage
- Entries view, edit, delete karein
- Koi expiration nahi
- ~5-10MB limit

**Session Storage**: localStorage jaisa lekin tab close hone par clear ho jata hai

**Cookies**: Cookies view aur manage karein
- Domain, path, expiration, size dekhein
- HttpOnly, Secure, SameSite flags
- Testing ke liye cookies edit ya delete karein

**IndexedDB**: Complex client-side databases inspect karein
- Object stores aur indexes view karein
- Data query aur modify karein

**Cache Storage**: Cache API se cached resources inspect karein

**Service Workers**:
- Registered service workers view karein
- Status dekhein (activated, waiting, redundant)
- Service workers unregister ya update karein
- Offline mode simulate karein
- Push notifications test karein
- Background sync events view karein

**Application Manifest**: PWA manifest file inspect karein

**Storage Usage**: Har origin kitna storage use kar raha hai dekhein

Use cases: authentication issues debug karna, offline functionality test karna, cache clear karna, PWA behavior inspect karna.

---

## 7. React DevTools & Profiler

**Q: Debugging aur performance optimization ke liye React DevTools kaise use karte hain?**

A: React DevTools ek browser extension hai jo React-specific debugging capabilities provide karta hai.

**Components Tab**:
- Component tree hierarchy view karein
- Props, state, hooks, aur context inspect karein
- Behavior test karne ke liye props/state real-time mein edit karein
- Dekhein ke kaunsa component kaunse DOM elements render kar raha hai
- Name ya type se components filter karein
- Updates highlight karke dekhein kya re-render ho raha hai

**Profiler Tab**: React apps ke liye performance analysis
- App ke saath interact karte waqt session record karein
- Component render times ka flame graph dekhein
- Unnecessary re-renders identify karein
- Har component kyun render hua view karein (props/state changes)
- Sabse slow components show karne wala ranked chart
- Har render cycle show karne wali commit timeline

**Key Metrics**:
- Har component ke liye render duration
- Components kitni baar render hue
- Har render ko kya trigger kiya

**Optimization Strategies**:
- Bahut frequently render hone wale components identify karein
- Expensive components ke liye React.memo() use karein
- useEffect dependencies optimize karein
- Lists ke liye proper key props implement karein
- Unnecessary recalculations prevent karne ke liye useMemo/useCallback use karein

React DevTools aapko component behavior samajhne aur rendering performance optimize karne mein madad karta hai.

---

## 8. Memory Leaks Detection (heap snapshots, detached DOM)

**Q: JavaScript applications mein memory leaks kaise detect aur fix karte hain?**

A: Memory leaks tab hote hain jab memory jo ab zaroorat nahi hai release nahi hoti, jisse time ke saath performance degradation hota hai.

**Detection Methods:**

**Heap Snapshots** (Memory tab):
1. Action se pehle snapshot lein
2. Action perform karein (navigate, modal open, etc.)
3. Dusra snapshot lein
4. Snapshots compare karke dekhein kya garbage collect nahi hua

**Allocation Timeline**: Time ke saath memory allocations record karke patterns dekhein

**Allocation Sampling**: Kam overhead ke saath memory allocations profile karein

**Common Memory Leak Causes:**

**Detached DOM Nodes**: DOM elements jo page se remove ho gaye lekin JavaScript mein abhi bhi referenced hain
```javascript
// Leak: removal ke baad reference rakhna
let element = document.getElementById('myDiv');
element.remove(); // DOM se removed lekin memory mein abhi bhi hai
// Fix: kaam khatam hone par null set karein
element = null;
```

**Event Listeners**: Elements destroy hone par remove nahi kiye gaye
```javascript
// Leak
element.addEventListener('click', handler);
element.remove();

// Fix
element.removeEventListener('click', handler);
element.remove();
```

**Closures**: Unintentionally references rakhna
```javascript
// Leak: closure large data ko memory mein rakhta hai
function createClosure() {
  const largeData = new Array(1000000);
  return function() {
    console.log(largeData[0]);
  };
}
```

**Timers**: setInterval/setTimeout clear nahi kiye gaye
```javascript
// Leak
const intervalId = setInterval(() => {}, 1000);

// Fix
clearInterval(intervalId);
```

**Global Variables**: Accidentally globals create karna

**Detection Tips**: Increasing memory usage dekhein, heap snapshots mein "Detached" search karein, Chrome ki memory profiler use karein.

---

## 9. Lighthouse Performance Auditing

**Q: Comprehensive performance auditing ke liye Lighthouse kaise use karte hain?**

A: Lighthouse ek automated tool hai jo web pages ko performance, accessibility, SEO, aur best practices ke liye audit karta hai.

**Lighthouse Run Karna:**
- Chrome DevTools Lighthouse tab
- CLI: `lighthouse https://example.com`
- PageSpeed Insights (online)
- Lighthouse CI (automated testing)

**Performance Metrics Audited:**
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Total Blocking Time (TBT)
- Cumulative Layout Shift (CLS)
- Speed Index

**Categories Scored (0-100):**

**Performance**: Load speed aur runtime performance
- Opportunities: Estimated savings ke saath specific suggestions
- Diagnostics: Additional performance information

**Accessibility**: ARIA attributes, color contrast, keyboard navigation

**Best Practices**: HTTPS, console errors, deprecated APIs

**SEO**: Meta tags, mobile-friendliness, structured data

**PWA**: Service worker, manifest, offline capability

**Results Interpret Karna:**
- Green (90-100): Good
- Orange (50-89): Needs improvement
- Red (0-49): Poor

**Actionable Insights**: Har failed audit include karta hai:
- Issue ki description
- Ye kyun matter karta hai
- Ise kaise fix karein
- Estimated impact

**Best Practices**:
- Multiple times run karein (results vary karte hain)
- Mobile aur desktop par test karein
- Incognito mode use karein (no extensions)
- Throttled network par test karein
- CI/CD mein performance budgets set karein

Lighthouse ek comprehensive overview aur prioritized list of improvements provide karta hai.

---

**Interview ke liye best of luck! 🚀**
