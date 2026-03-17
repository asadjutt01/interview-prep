# Web Performance & Vitals Interview Questions & Answers

## 1. FCP (First Contentful Paint)

**Q: What is First Contentful Paint and why is it important?**

A: First Contentful Paint (FCP) measures the time from when the page starts loading to when any part of the page's content is rendered on the screen. This includes text, images, SVG elements, or non-white canvas elements.

FCP is important because it provides the first feedback to users that the page is actually loading. A good FCP is 1.8 seconds or less. To improve FCP, you should eliminate render-blocking resources, minify CSS, remove unused CSS, preconnect to required origins, and reduce server response times. It's a critical user-centric metric that directly impacts perceived performance.

---

## 2. LCP (Largest Contentful Paint)

**Q: Explain Largest Contentful Paint and how to optimize it.**

A: Largest Contentful Paint (LCP) measures the time it takes for the largest content element visible in the viewport to render. This could be a large image, video, or block-level text element. A good LCP is 2.5 seconds or less.

LCP is crucial because it marks the point when the main content has likely loaded. To optimize LCP:
- Optimize and compress images (use modern formats like WebP, AVIF)
- Implement lazy loading for below-the-fold content
- Preload critical resources
- Minimize CSS and JavaScript blocking time
- Use a CDN for faster asset delivery
- Optimize server response time (TTFB)
- Remove unnecessary third-party scripts

---

## 3. TTI (Time to Interactive)

**Q: What is Time to Interactive and what affects it?**

A: Time to Interactive (TTI) measures how long it takes for a page to become fully interactive, meaning the page has displayed useful content, event handlers are registered for most visible elements, and the page responds to user interactions within 50 milliseconds.

TTI is affected by:
- JavaScript execution time and bundle size
- Long tasks that block the main thread
- Third-party scripts
- Render-blocking resources

To improve TTI: code-split your JavaScript bundles, defer non-critical JavaScript, minimize main thread work, reduce JavaScript execution time, and implement progressive enhancement. A good TTI is under 3.8 seconds on mobile devices.

---

## 4. CLS (Cumulative Layout Shift)

**Q: What is Cumulative Layout Shift and how do you prevent it?**

A: Cumulative Layout Shift (CLS) measures visual stability by quantifying how much unexpected layout shift occurs during the page's lifespan. It calculates the sum of all individual layout shift scores for every unexpected shift that occurs. A good CLS score is less than 0.1.

Common causes and solutions:
- Images without dimensions: Always include width and height attributes
- Ads, embeds, iframes without dimensions: Reserve space for them
- Dynamically injected content: Avoid inserting content above existing content
- Web fonts causing FOIT/FOUT: Use font-display: swap and preload fonts
- Animations: Use transform and opacity instead of properties that trigger layout

CLS directly impacts user experience, especially when users accidentally click wrong elements due to shifts.

---

## 5. INP (Interaction to Next Paint)

**Q: Explain Interaction to Next Paint and its significance.**

A: Interaction to Next Paint (INP) is a Core Web Vital that assesses responsiveness by measuring the latency of all user interactions throughout the page's lifespan. It represents the longest interaction latency observed. A good INP is 200 milliseconds or less.

INP captures the full duration from when a user initiates an interaction until the next frame is painted with visual feedback. Unlike FID (First Input Delay), which only measures the first interaction, INP considers all interactions.

To improve INP:
- Break up long tasks into smaller chunks
- Optimize event handlers to execute quickly
- Avoid layout thrashing
- Use web workers for heavy computations
- Implement debouncing and throttling for frequent events
- Minimize JavaScript execution time

---

## 6. TTFB (Time to First Byte)

**Q: What is Time to First Byte and how can you optimize it?**

A: Time to First Byte (TTFB) measures the time between the browser requesting a page and receiving the first byte of information from the server. It includes DNS lookup, connection time, SSL negotiation, and server processing time. A good TTFB is under 800 milliseconds.

TTFB optimization strategies:
- Use a CDN to serve content closer to users
- Implement server-side caching (Redis, Memcached)
- Optimize database queries and use connection pooling
- Enable HTTP/2 or HTTP/3
- Use edge computing and serverless functions
- Minimize server processing time
- Implement proper caching headers
- Reduce redirects

TTFB is foundational—if it's slow, everything else will be delayed.

---

## 7. Lighthouse Auditing & CI Integration

**Q: How do you use Lighthouse for performance auditing and integrate it into CI/CD?**

A: Lighthouse is an open-source tool from Google that audits web pages for performance, accessibility, SEO, and best practices. It provides scores (0-100) and actionable recommendations.

**Using Lighthouse:**
- Run via Chrome DevTools (Lighthouse tab)
- Use CLI: `lighthouse https://example.com --view`
- Use Lighthouse CI for automated testing
- Use PageSpeed Insights for online analysis

**CI Integration:**
Install Lighthouse CI, configure budgets in `lighthouserc.json`, and add to your CI pipeline:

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

This ensures performance regressions are caught before deployment.

---

## 8. Lazy Loading (Images, Components, Routes)

**Q: Explain different lazy loading strategies and their implementation.**

A: Lazy loading defers loading of non-critical resources until they're needed, reducing initial load time and bandwidth usage.

**Image Lazy Loading:**
```html
<img src="image.jpg" loading="lazy" alt="Description">
```
Or use Intersection Observer API for more control.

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

Benefits: reduced initial bundle size, faster initial load, better resource utilization. Use for below-the-fold images, modal content, tabs, and route-based code splitting.

---

## 9. Image Optimization (srcset, WebP, AVIF, blur placeholders)

**Q: What are the best practices for image optimization?**

A: Image optimization is crucial since images often account for most page weight.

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
Use low-quality image placeholders (LQIP) or blur-up technique to show something while the full image loads. Tools like Next.js Image component handle this automatically.

Also: compress images, use appropriate dimensions, implement lazy loading, and serve from CDN.

---

## 10. Font Optimization (font-display, preload, subsetting)

**Q: How do you optimize web font loading?**

A: Web fonts can significantly impact performance if not optimized properly.

**font-display Strategy:**
```css
@font-face {
  font-family: 'MyFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* or optional, fallback, block */
}
```
- `swap`: Shows fallback immediately, swaps when custom font loads
- `optional`: Uses custom font only if available quickly, otherwise uses fallback
- `fallback`: Brief block period, then fallback, then swap if loaded

**Preload Critical Fonts:**
```html
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
```

**Font Subsetting:**
Include only the characters you need. Use tools like `glyphhanger` or services like Google Fonts with `&text=` parameter.

**Additional tips:**
- Use WOFF2 format (best compression)
- Self-host fonts when possible
- Use variable fonts to reduce file count
- Match fallback font metrics to reduce layout shift

---

## 11. Critical Rendering Path

**Q: Explain the Critical Rendering Path and how to optimize it.**

A: The Critical Rendering Path is the sequence of steps the browser takes to convert HTML, CSS, and JavaScript into pixels on the screen:

1. **DOM Construction**: Parse HTML to build DOM tree
2. **CSSOM Construction**: Parse CSS to build CSSOM tree
3. **Render Tree**: Combine DOM and CSSOM
4. **Layout**: Calculate position and size of elements
5. **Paint**: Fill in pixels

**Optimization strategies:**
- Minimize critical resources (inline critical CSS)
- Reduce file sizes (minify, compress)
- Eliminate render-blocking resources
- Defer non-critical CSS and JavaScript
- Prioritize visible content (above-the-fold)
- Use resource hints (preload, prefetch, preconnect)

Understanding this path helps you identify bottlenecks and optimize load performance effectively.

---

## 12. Resource Hints (preload, prefetch, preconnect, dns-prefetch)

**Q: Explain different resource hints and when to use them.**

A: Resource hints help browsers optimize resource loading by providing information about what resources will be needed.

**preload**: Load critical resources early
```html
<link rel="preload" href="critical.css" as="style">
<link rel="preload" href="font.woff2" as="font" crossorigin>
```
Use for: critical CSS, fonts, hero images

**prefetch**: Load resources for next navigation
```html
<link rel="prefetch" href="next-page.js">
```
Use for: resources needed on likely next pages

**preconnect**: Establish early connection to origin
```html
<link rel="preconnect" href="https://api.example.com">
```
Use for: critical third-party origins (APIs, CDNs)

**dns-prefetch**: Resolve DNS early (lighter than preconnect)
```html
<link rel="dns-prefetch" href="https://analytics.example.com">
```
Use for: multiple third-party domains

Use these strategically—too many hints can hurt performance.

---

**Good luck with your interview! 🚀**
