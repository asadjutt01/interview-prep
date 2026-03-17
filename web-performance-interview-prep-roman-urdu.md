# Web Performance & Vitals Interview Questions & Answers (Roman Urdu)

## 1. FCP (First Contentful Paint)

**Q: First Contentful Paint kya hai aur ye kyun important hai?**

A: First Contentful Paint (FCP) us time ko measure karta hai jab page loading start hota hai se lekar jab page ka koi bhi content screen par render hota hai. Ismein text, images, SVG elements, ya non-white canvas elements shamil hain.

FCP important hai kyunki ye users ko pehla feedback deta hai ke page actually load ho raha hai. Acha FCP 1.8 seconds ya kam hota hai. FCP improve karne ke liye aapko render-blocking resources eliminate karne chahiye, CSS minify karna chahiye, unused CSS remove karna chahiye, required origins se preconnect karna chahiye, aur server response times reduce karne chahiye. Ye ek critical user-centric metric hai jo directly perceived performance ko impact karta hai.

---

## 2. LCP (Largest Contentful Paint)

**Q: Largest Contentful Paint ko explain karein aur ise kaise optimize karein.**

A: Largest Contentful Paint (LCP) us time ko measure karta hai jo viewport mein visible sabse bade content element ko render hone mein lagta hai. Ye ek bada image, video, ya block-level text element ho sakta hai. Acha LCP 2.5 seconds ya kam hota hai.

LCP crucial hai kyunki ye us point ko mark karta hai jab main content likely load ho chuka hai. LCP optimize karne ke liye:
- Images ko optimize aur compress karein (modern formats jaise WebP, AVIF use karein)
- Below-the-fold content ke liye lazy loading implement karein
- Critical resources ko preload karein
- CSS aur JavaScript blocking time minimize karein
- Assets ki faster delivery ke liye CDN use karein
- Server response time optimize karein (TTFB)
- Unnecessary third-party scripts remove karein

---

## 3. TTI (Time to Interactive)

**Q: Time to Interactive kya hai aur ise kya affect karta hai?**

A: Time to Interactive (TTI) measure karta hai ke page ko fully interactive banne mein kitna time lagta hai, matlab page ne useful content display kar diya hai, zyada tar visible elements ke liye event handlers register ho gaye hain, aur page 50 milliseconds ke andar user interactions ko respond karta hai.

TTI ko ye affect karte hain:
- JavaScript execution time aur bundle size
- Long tasks jo main thread ko block karte hain
- Third-party scripts
- Render-blocking resources

TTI improve karne ke liye: apne JavaScript bundles ko code-split karein, non-critical JavaScript defer karein, main thread work minimize karein, JavaScript execution time reduce karein, aur progressive enhancement implement karein. Acha TTI mobile devices par 3.8 seconds se kam hota hai.

---

## 4. CLS (Cumulative Layout Shift)

**Q: Cumulative Layout Shift kya hai aur ise kaise prevent karein?**

A: Cumulative Layout Shift (CLS) visual stability ko measure karta hai ye quantify karke ke page ki lifespan ke dauran kitna unexpected layout shift hota hai. Ye har unexpected shift ke liye individual layout shift scores ka sum calculate karta hai. Acha CLS score 0.1 se kam hota hai.

Common causes aur solutions:
- Images bina dimensions ke: Hamesha width aur height attributes include karein
- Ads, embeds, iframes bina dimensions ke: Unke liye space reserve karein
- Dynamically injected content: Existing content ke upar content insert karne se bachein
- Web fonts jo FOIT/FOUT cause karte hain: font-display: swap use karein aur fonts preload karein
- Animations: Layout trigger karne wali properties ki jagah transform aur opacity use karein

CLS directly user experience ko impact karta hai, khaas kar jab users accidentally galat elements par click kar dete hain shifts ki wajah se.

---

## 5. INP (Interaction to Next Paint)

**Q: Interaction to Next Paint aur iski significance ko explain karein.**

A: Interaction to Next Paint (INP) ek Core Web Vital hai jo responsiveness ko assess karta hai page ki puri lifespan ke dauran saare user interactions ki latency measure karke. Ye sabse lamba interaction latency represent karta hai jo observe kiya gaya. Acha INP 200 milliseconds ya kam hota hai.

INP us puri duration ko capture karta hai jab user interaction initiate karta hai se lekar jab next frame visual feedback ke saath paint hota hai. FID (First Input Delay) ke unlike, jo sirf pehla interaction measure karta hai, INP saare interactions consider karta hai.

INP improve karne ke liye:
- Long tasks ko chhote chunks mein break karein
- Event handlers ko quickly execute karne ke liye optimize karein
- Layout thrashing se bachein
- Heavy computations ke liye web workers use karein
- Frequent events ke liye debouncing aur throttling implement karein
- JavaScript execution time minimize karein

---

## 6. TTFB (Time to First Byte)

**Q: Time to First Byte kya hai aur ise kaise optimize kar sakte hain?**

A: Time to First Byte (TTFB) us time ko measure karta hai jo browser ke page request karne aur server se information ka pehla byte receive karne ke beech hota hai. Ismein DNS lookup, connection time, SSL negotiation, aur server processing time shamil hai. Acha TTFB 800 milliseconds se kam hota hai.

TTFB optimization strategies:
- Users ke kareeb content serve karne ke liye CDN use karein
- Server-side caching implement karein (Redis, Memcached)
- Database queries optimize karein aur connection pooling use karein
- HTTP/2 ya HTTP/3 enable karein
- Edge computing aur serverless functions use karein
- Server processing time minimize karein
- Proper caching headers implement karein
- Redirects reduce karein

TTFB foundational hai—agar ye slow hai, toh baaki sab kuch delayed hoga.

---

## 7. Lighthouse Auditing & CI Integration

**Q: Performance auditing ke liye Lighthouse kaise use karte hain aur CI/CD mein kaise integrate karte hain?**

A: Lighthouse Google ka ek open-source tool hai jo web pages ko performance, accessibility, SEO, aur best practices ke liye audit karta hai. Ye scores (0-100) aur actionable recommendations provide karta hai.

**Lighthouse Use Karna:**
- Chrome DevTools ke through run karein (Lighthouse tab)
- CLI use karein: `lighthouse https://example.com --view`
- Automated testing ke liye Lighthouse CI use karein
- Online analysis ke liye PageSpeed Insights use karein

**CI Integration:**
Lighthouse CI install karein, `lighthouserc.json` mein budgets configure karein, aur apni CI pipeline mein add karein:

```json
{
  "ci": {
    "collect": {
      "numberOfRuns": 3,
      "url": ["http://localhost:3000"]
    },
    "assert": {
      "assertions": {
        "categories:performance": ["error", {"minScore": 0.9}],
        "first-contentful-paint": ["error", {"maxNumericValue": 2000}]
      }
    }
  }
}
```

Ye ensure karta hai ke performance regressions deployment se pehle catch ho jayein.

---

## 8. Lazy Loading (Images, Components, Routes)

**Q: Different lazy loading strategies aur unki implementation ko explain karein.**

A: Lazy loading non-critical resources ki loading ko defer karta hai jab tak unki zaroorat na ho, initial load time aur bandwidth usage reduce karta hai.

**Image Lazy Loading:**
```html
<img src="image.jpg" loading="lazy" alt="Description">
```
Ya zyada control ke liye Intersection Observer API use karein.

**Component Lazy Loading (React):**
```javascript
const LazyComponent = React.lazy(() => import('./Component'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

**Route Lazy Loading (React Router):**
```javascript
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
```

Benefits: reduced initial bundle size, faster initial load, better resource utilization. Below-the-fold images, modal content, tabs, aur route-based code splitting ke liye use karein.

---

## 9. Image Optimization (srcset, WebP, AVIF, blur placeholders)

**Q: Image optimization ke best practices kya hain?**

A: Image optimization crucial hai kyunki images aksar page weight ka zyada tar hissa hoti hain.

**Responsive Images with srcset:**
```html
<img 
  srcset="small.jpg 480w, medium.jpg 800w, large.jpg 1200w"
  sizes="(max-width: 600px) 480px, (max-width: 1000px) 800px, 1200px"
  src="medium.jpg"
  alt="Description"
>
```

**Modern Formats (WebP, AVIF):**
```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description">
</picture>
```

**Blur Placeholders:**
Low-quality image placeholders (LQIP) ya blur-up technique use karein taake full image load hone tak kuch show ho. Tools jaise Next.js Image component ye automatically handle karte hain.

Aur bhi: images compress karein, appropriate dimensions use karein, lazy loading implement karein, aur CDN se serve karein.

---

## 10. Font Optimization (font-display, preload, subsetting)

**Q: Web font loading ko kaise optimize karte hain?**

A: Web fonts performance ko significantly impact kar sakte hain agar properly optimize na kiye jayein.

**font-display Strategy:**
```css
@font-face {
  font-family: 'MyFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* ya optional, fallback, block */
}
```
- `swap`: Fallback immediately show karta hai, custom font load hone par swap karta hai
- `optional`: Custom font sirf tab use karta hai agar quickly available ho, warna fallback use karta hai
- `fallback`: Brief block period, phir fallback, phir swap agar loaded ho

**Critical Fonts Preload Karein:**
```html
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
```

**Font Subsetting:**
Sirf wo characters include karein jo aapko chahiye. Tools jaise `glyphhanger` ya services jaise Google Fonts `&text=` parameter ke saath use karein.

**Additional tips:**
- WOFF2 format use karein (best compression)
- Jab possible ho fonts self-host karein
- File count reduce karne ke liye variable fonts use karein
- Layout shift reduce karne ke liye fallback font metrics match karein

---

## 11. Critical Rendering Path

**Q: Critical Rendering Path ko explain karein aur ise kaise optimize karein.**

A: Critical Rendering Path wo sequence of steps hai jo browser HTML, CSS, aur JavaScript ko screen par pixels mein convert karne ke liye leta hai:

1. **DOM Construction**: HTML parse karke DOM tree build karna
2. **CSSOM Construction**: CSS parse karke CSSOM tree build karna
3. **Render Tree**: DOM aur CSSOM ko combine karna
4. **Layout**: Elements ki position aur size calculate karna
5. **Paint**: Pixels fill karna

**Optimization strategies:**
- Critical resources minimize karein (critical CSS inline karein)
- File sizes reduce karein (minify, compress)
- Render-blocking resources eliminate karein
- Non-critical CSS aur JavaScript defer karein
- Visible content ko prioritize karein (above-the-fold)
- Resource hints use karein (preload, prefetch, preconnect)

Is path ko samajhne se aapko bottlenecks identify karne aur load performance effectively optimize karne mein madad milti hai.

---

## 12. Resource Hints (preload, prefetch, preconnect, dns-prefetch)

**Q: Different resource hints ko explain karein aur kab use karna chahiye.**

A: Resource hints browsers ko resource loading optimize karne mein madad karte hain ye information provide karke ke kaunse resources ki zaroorat hogi.

**preload**: Critical resources ko jaldi load karein
```html
<link rel="preload" href="critical.css" as="style">
<link rel="preload" href="font.woff2" as="font" crossorigin>
```
Use karein: critical CSS, fonts, hero images ke liye

**prefetch**: Next navigation ke liye resources load karein
```html
<link rel="prefetch" href="next-page.js">
```
Use karein: likely next pages par zaroorat wale resources ke liye

**preconnect**: Origin ke saath jaldi connection establish karein
```html
<link rel="preconnect" href="https://api.example.com">
```
Use karein: critical third-party origins ke liye (APIs, CDNs)

**dns-prefetch**: DNS jaldi resolve karein (preconnect se lighter)
```html
<link rel="dns-prefetch" href="https://analytics.example.com">
```
Use karein: multiple third-party domains ke liye

In hints ko strategically use karein—bahut zyada hints performance ko hurt kar sakte hain.

---

**Interview ke liye best of luck! 🚀**
