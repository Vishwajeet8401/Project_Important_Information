# Search Engine Optimization (SEO) Audit & Documentation

This document provides a comprehensive review of the SEO architecture, implementations, and strategies established across both the Angular frontend (`doctor_ui`) and Spring Boot backend (`doctor_svc`) of the project.

---

## 1. Executive Summary

The project is equipped with a modern, highly search-engine-friendly structure. Rather than relying on client-side SPA rendering (which search crawlers sometimes struggle to index accurately), the application is built on **Angular Server-Side Rendering (SSR)**.

### Core Strengths:
*   **Dynamic Metadata Ingestion:** A robust, reusable metadata service controls individual pages' HTML title, keywords, descriptions, and Open Graph attributes.
*   **Structured Schemas (JSON-LD):** Implements dynamic semantic graphs for blog posts (`BlogPosting` and `BreadcrumbList` schemas) that help search engines render rich results.
*   **Decoupled Dynamic Sitemaps & robots.txt:** The Express SSR layer transparently proxies XML sitemap and crawler instructions to the backend, enabling real-time generation of fresh URLs, including new blog posts.
*   **Semantic HTML and Clean URL Routing:** Utilizes descriptive slugs instead of database IDs for pages and implements clean HTML layouts.

---

## 2. SEO File Mapping & Architecture

Below is the mapping of all files contributing to the project's SEO strategy, along with their roles:

### Frontend (`doctor_ui`)

| File Name | Rel Path | Key SEO Responsibility |
| :--- | :--- | :--- |
| [index.html](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/index.html) | `src/index.html` | Defines the baseline meta elements (charset, viewport, default title/description, Google search console verification, and default OG/Twitter tags). |
| [seo.service.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/services/seo.service.ts) | `src/app/services/seo.service.ts` | The core service containing helper methods for setting document titles, standard meta-tags, Article metadata, dynamic canonical URLs, and injection/clearing of JSON-LD schemas. |
| [app.config.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/app.config.ts) | `src/app/app.config.ts` | Configures client hydration (`provideClientHydration()`) and sets up a global `APP_INITIALIZER` that listens to `NavigationEnd` events to dynamically update the `<link rel="canonical">` tag on every navigation event. |
| [app.routes.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/app.routes.ts) | `src/app/app.routes.ts` | Separates public pages from private admin pages, uses a custom matcher for slugs (`blogSlugMatcher`) to clean up URLs, and attaches data resolvers. |
| [server.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/server.ts) | `server.ts` | The Node/Express server that runs the Angular SSR engine (`CommonEngine`). It also acts as an SEO proxy for `/sitemap.xml` and `/robots.txt` from the Spring Boot backend. |
| [blog-prerender.resolver.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/resolvers/blog-prerender.resolver.ts) | `src/app/resolvers/blog-prerender.resolver.ts` | Resolves blog details during routing. Contains an unused build-time resolver designed for pre-rendering blog slugs statically. |
| [landing-page.component.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/components/landing-page/landing-page.component.ts) | `src/app/components/landing-page/landing-page.component.ts` | Sets homepage-specific keywords, description, title, and Open Graph tags. |
| [blog-list.component.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/components/blog-list/blog-list.component.ts) | `src/app/components/blog-list/blog-list.component.ts` | Sets blog listing metadata tags. |
| [blog-detail.component.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/components/blog-detail/blog-detail.component.ts) | `src/app/components/blog-detail/blog-detail.component.ts` | Dynamically parses active blog details to generate standard keywords/metadata, article-specific meta tags, and structured JSON-LD schemas. |
| [insta-post-list.component.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/components/insta-post-list/insta-post-list.component.ts) | `src/app/components/insta-post-list/insta-post-list.component.ts` | Sets social feed metadata tags. |

### Backend (`doctor_svc`)

| File Name | Rel Path | Key SEO Responsibility |
| :--- | :--- | :--- |
| [RobotsController.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/controller/RobotsController.java) | `controller/RobotsController.java` | Generates a dynamic `robots.txt` payload, identifying allowed public routes, excluding private doctor panels, and referencing the host-aware sitemap URL. |
| [SitemapController.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/controller/SitemapController.java) | `controller/SitemapController.java` | Exposes the dynamic sitemap XML. |
| [SitemapServiceImpl.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/serviceImpl/SitemapServiceImpl.java) | `serviceImpl/SitemapServiceImpl.java` | Builds the XML sitemap. Includes the main entry points (home, blogs list, and social list) and queries active database blogs to construct dynamic URLs with proper lastmod dates and priorities. |
| [BlogPost.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/model/BlogPost.java) | `model/BlogPost.java` | The database model holding the unique SEO `slug`, `title`, `summary`, `publishedAt`, and lifecycle timestamps (`lastModifiedDate`) that feed the SEO generator. |

---

## 3. SEO Audit & Detailed Breakdown

Here is a detailed audit of the primary mechanisms you have built:

### A. Core Meta Tag Ingestion (`seo.service.ts` & Component Usage)
You have established a unified class `SeoService` to inject headers.
*   **What was done:**
    *   Standard meta elements (`title`, `description`, `keywords`, `author`) are updated dynamically.
    *   Open Graph tags are fully mapped to enable visual embeds when content is shared on Facebook, WhatsApp, LinkedIn, etc.
    *   Twitter-specific cards (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:url`) are fully configured.
    *   Dynamic article extensions (`article:published_time`, `article:modified_time`, `article:author`, `article:section`, `article:tag`) are added when parsing blog details, alerting search engines to the nature of the page.
*   **Validation:** 
    *   `LandingPageComponent` overrides baseline settings with customized tags.
    *   `BlogListComponent` updates listing meta tags.
    *   `BlogDetailComponent` strips HTML formatting from rich content summaries and slices it down to 300 characters, creating a clean description.

### B. Dynamic Canonical Tag Management
Search engines penalize websites for duplicate content (e.g., when the same page is reachable via `https://www.kaushikkhanna.com`, `https://kaushikkhanna.com`, or query parameter variations).
*   **What was done:**
    *   In `app.config.ts`, you created a global safety net: a custom `canonicalInitializer` factory runs on Angular startup and subscribes to the router's `NavigationEnd` events.
    *   It grabs the redirected path, strips away query parameters (`?`) or hashes (`#`), and sets the canonical `<link rel="canonical" href="https://kaushikkhanna.com/path">`.
    *   Individual components can override this via `seoService.setCanonicalURL(url)`.

### C. Rich JSON-LD Schemas (Structured Data)
Structured data helps Google understand context and display rich snippets (like search result card previews).
*   **What was done:**
    *   `BlogDetailComponent` injects a detailed **`BlogPosting`** JSON-LD schema when a blog loads, containing article title, image thumbnail, dates, author, and publisher context.
    *   It also injects a **`BreadcrumbList`** JSON-LD schema representing:
        `Home (1.0)` -> `Blogs (0.9)` -> `[Current Blog Title] (0.8)`
    *   The schema script is cleanly cleaned up on component destruction (`ngOnDestroy`) to prevent script pollution when navigating to other views.

### D. Routing & SEO URL Slugs
*   **What was done:**
    *   Traditional IDs (`/blogs-Details/45`) have been replaced with descriptive slugs (`/blogs/42-tips-for-healthy-eating`) which incorporate indexable keywords.
    *   A custom URL matcher `blogSlugMatcher` in `app.routes.ts` matches `/blogs/:slug` for arbitrary paths but filters out reserved admin endpoints like `/blogs/manage`, `/blogs/add`, or `/blogs/categories`.
    *   Maintains backward compatibility: redirects `/blogs-Details/:id` to `/blogs/:id`, which resolves by fetching matching database rows.

### E. Server-Side Rendering (SSR) Integration
*   **What was done:**
    *   Configured `@angular/ssr` in `angular.json`.
    *   Express serves standard assets dynamically but routes user paths through `CommonEngine` inside `server.ts`. This sends full HTML trees to search engine crawlers instead of a blank single-page-app template.

### F. Dynamic Sitemap & Robots.txt Proxying
*   **What was done:**
    *   Instead of maintaining static sitemaps, which drift out of sync when new blogs are published, `server.ts` proxies `/sitemap.xml` and `/robots.txt` directly to the Spring Boot backend.
    *   The Spring Boot application automatically resolves the calling host and protocol dynamically, writing a valid XML schema containing static routes and active blog posts.
    *   The backend's `RobotsController` provides clear instructions that disallow crawling on 15 private admin endpoints (e.g. `/dashboard`, `/faqs/edit/`, `/testimonials/create`, etc.) to focus crawler budgets on indexable public pages.

---

## 4. Identified Gaps & Recommendations

While the current setup is highly optimized, there are a few areas of improvement you can address:

### 1. Unused `blogPrerenderResolver` (Build-time Static Generation)
*   **Current State:** You have a `blogPrerenderResolver` in `blog-prerender.resolver.ts` that fetches all active blog slugs. However, it is never registered in your routing configuration.
*   **Implication:** Blog pages are not pre-rendered into static HTML files at build time (SSG). Instead, they rely on request-time Server-Side Rendering (SSR).
*   **Recommendation:** SSR is perfectly fine and ensures pages are always fresh. However, if you want build-time static generation (SSG) to reduce database queries at runtime, you can configure the prerendering targets in Angular 18 using `app.routes.server.ts` or by writing the slugs to a `routes.txt` file at build time.

### 2. Missing `<h1>` Heading on the Instagram/Social Posts Listing Page
*   **Current State:** In `insta-post-list.component.html`, the main page title is defined as:
    ```html
    <h2 class="page-title">Social Media Posts</h2>
    ```
*   **Implication:** Search crawlers look for exactly one `<h1>` tag per page to understand the main topic. Currently, this page has no `<h1>` tags at all.
*   **Recommendation:** Change the heading element in `insta-post-list.component.html` (line 4) to an `<h1>` element:
    ```html
    <h1 class="page-title">Social Media Posts</h1>
    ```

### 3. Missing Homepage Structured Schema
*   **Current State:** While individual blog posts have rich structured schema data, the main landing page has none.
*   **Recommendation:** Set a `LocalBusiness` or `Person` JSON-LD schema on the homepage inside `landing-page.component.ts`. This allows Google to show professional credentials, reviews, and links. Example:
    ```typescript
    this.seoService.setJsonLd('homepage-schema', {
      '@context': 'https://schema.org',
      '@type': 'Physician', // Or 'LocalBusiness' or 'Person'
      'name': 'Mr. Kaushik Khanna',
      'jobTitle': 'Certified Therapist and Nutritionist',
      'url': 'https://kaushikkhanna.com',
      'image': 'https://kaushikkhanna.com/assets/homephoto.png',
      'description': 'Certified therapist and nutritionist specializing in holistic health and wellness.'
    });
    ```

### 4. Directing Wildcards to Homepage (Status Codes)
*   **Current State:** Unmatched routes redirect back to the home page:
    ```typescript
    { path: '**', redirectTo: '' }
    ```
*   **Implication:** If a page is deleted, crawlers hitting the old link will get redirected to the homepage. In SEO, a soft 404 (redirecting pages to the home page instead of returning a proper 404 status code) can sometimes confuse crawlers.
*   **Recommendation:** While this redirection is user-friendly, creating a custom "404 Page Not Found" component and returning it without a direct redirect helps search engines drop dead links from search results faster.

---

## 5. Summary Table of SEO Parameters

Here is a summary of the meta tags active across your main pages:

| Route Path | Page Title | Meta Description | Target Canonical URL |
| :--- | :--- | :--- | :--- |
| `/` | `Mr. Kaushik Khanna : Certified Therapist and Nutritionist | Home` | `Welcome to the official website of Mr. Kaushik Khanna, a certified therapist...` | `https://kaushikkhanna.com/` |
| `/blogs` | `Health & Wellness Blogs | Kaushik Khanna` | `Explore the latest articles on nutrition, mental wellness, holistic health...` | `https://kaushikkhanna.com/blogs` |
| `/blogs/:slug` | `[Blog Title] | Kaushik Khanna` | `[Summary of Blog Post] (first 300 chars, stripped of HTML tags)` | `https://kaushikkhanna.com/blogs/:slug` |
| `/insta-posts` | `Latest Health Updates & Tips | Kaushik Khanna` | `Stay updated with the latest health insights, wellness tips, and updates...` | `https://kaushikkhanna.com/insta-posts` |

---

## 6. Technical Interview Q&A on Project's SEO Architecture

Use this section to prepare for technical interviews or systems design reviews where you need to explain, defend, and walk through the search engine optimization design choices of this application.

### Q1: Explain the SEO benefits of Server-Side Rendering (SSR) in Angular 18 versus standard Client-Side Rendering (CSR). How does this project implement it?
**Answer:**
*   **The Problem with CSR:** In standard CSR, the server sends a nearly empty HTML shell (`<app-root></app-root>`) and a bundle of JavaScript files. The client browser runs the JS to fetch data and construct the DOM. Although search engine crawlers (like Googlebot) *can* execute JavaScript, doing so is computationally expensive and delayed. They put CSR pages in a secondary rendering queue, which delays indexing, or they might fail to fetch API dependencies on time, causing indexing of empty/broken pages.
*   **The SSR Solution:** With SSR, the server pre-executes the Angular application for every incoming request, fetches required data, renders the complete HTML tree, and sends a fully populated index file to the client. Search engines instantly index the text, links, and metadata without needing to execute JavaScript.
*   **Implementation in this Project:** 
    *   `angular.json` uses the unified `@angular-devkit/build-angular:application` builder with `"ssr": { "entry": "server.ts" }` and `"prerender": true`.
    *   [server.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/server.ts) hosts an Express server that uses `CommonEngine.render()` to render components on-demand.
    *   [main.server.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/main.server.ts) bootstraps the server configuration dynamically.

---

### Q2: How does this project address duplicate content penalties dynamically across routes?
**Answer:**
*   **The Threat:** Search engine algorithms penalize sites that make identical content accessible under multiple URLs (e.g., protocol variants, www vs. non-www, trailing slashes, or query-parameter links like `?fbclid=123`).
*   **The Solution:** Canonical tags (`<link rel="canonical" href="...">`) tell search engines which URL is the "authoritative source."
*   **Implementation in this Project:**
    *   In [app.config.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/app.config.ts), we configured a global `canonicalInitializer` factory using `APP_INITIALIZER` that hooks into router navigation events:
        ```typescript
        router.events.pipe(
          filter((event): event is NavigationEnd => event instanceof NavigationEnd)
        ).subscribe((event: NavigationEnd) => {
          const path = event.urlAfterRedirects.split('?')[0].split('#')[0];
          seoService.setCanonicalURL(SITE_BASE_URL + path);
        });
        ```
    *   This automatically updates the canonical URL element in the HTML `<head>` on every navigation step, stripping query parameters and hash fragments.
    *   Individual components can manually overwrite this using the [seo.service.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/services/seo.service.ts) `setCanonicalURL()` method for advanced customization.

---

### Q3: How does the dynamic `robots.txt` and `sitemap.xml` implementation work in this project, and why are they proxied to the Spring Boot backend?
**Answer:**
*   **The Problem with Static Sitemaps:** If sitemaps are static text files in the frontend public directory, they must be manually updated or rebuilt every time a doctor publishes a new blog post. Otherwise, search engines won't discover the new URLs.
*   **The Solution:** Serve sitemaps and crawl rules dynamically from the backend database where the blog data lives.
*   **Implementation in this Project:**
    *   The Node/Express server ([server.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/server.ts)) intercepts requests to `/sitemap.xml` and `/robots.txt` and proxies them to the Spring Boot backend using a `fetch` utility:
        ```typescript
        server.get('/sitemap.xml', async (req, res, next) => {
          proxyTextFromBackend(req, res, next, '/sitemap.xml', 'application/xml');
        });
        ```
    *   On the backend, [SitemapController.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/controller/SitemapController.java) triggers [SitemapServiceImpl.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/serviceImpl/SitemapServiceImpl.java).
    *   The service queries the `BlogPostRepository` for active blog posts (`ActiveInd = A`), builds the XML structure in real-time, escapes special characters, and sets correct priority weights (e.g. Home = `1.0`, Blogs List = `0.9`, individual blogs = `0.8`).
    *   [RobotsController.java](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_svc/src/main/java/com/infinitiosoftware/doctor/controller/RobotsController.java) dynamically generates crawler rules containing `Disallow` directives for private administrative views (like `/dashboard`, `/faqs/edit/`) while appending the clean dynamic `Sitemap` path.

---

### Q4: How are dynamic, parameterized routes (like `/blogs/:slug`) resolved server-side without crashing or colliding with admin segments (like `/blogs/manage`)?
**Answer:**
*   **The Problem:** In many routing frameworks, a wildcard parameter route like `/blogs/:slug` will intercept static paths that share the same prefix (e.g., if a user tries to load `/blogs/manage` or `/blogs/add`, the router treats "manage" or "add" as the slug parameter, leading to API failures or rendering crashes).
*   **The Solution:** Use custom URL segment matchers.
*   **Implementation in this Project:**
    *   In [app.routes.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/app.routes.ts), we defined a set of reserved segments:
        ```typescript
        const ADMIN_BLOG_SEGMENTS = new Set(['manage', 'add', 'edit', 'categories']);
        ```
    *   We wrote a custom segment matcher `blogSlugMatcher`:
        ```typescript
        export function blogSlugMatcher(segments: any[]): any {
          if (segments.length === 2 && segments[0].path === 'blogs') {
            const slug = segments[1].path;
            if (ADMIN_BLOG_SEGMENTS.has(slug)) return null; // Fall through
            return { consumed: segments, posParams: { slug: segments[1] } };
          }
          return null;
        }
        ```
    *   If a request hits `/blogs/add`, the matcher returns `null`, letting the router fall through to match the admin dashboard layout. If a request hits `/blogs/healthy-eating`, it is successfully matched, and parameters are forwarded to `BlogDetailComponent`.
    *   We then attach the [blogDetailResolver](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/resolvers/blog-prerender.resolver.ts) which runs on the server at request-time to load the correct blog details from Spring Boot before rendering.

---

### Q5: How does the application manage Structured Data (JSON-LD) dynamically, and how is DOM pollution avoided?
**Answer:**
*   **Structured Data Benefit:** Structured metadata formatted in JSON-LD helps search engines parse page structures. For example, injecting a `BlogPosting` schema helps Google render rich snippets, cards, or carousels.
*   **The Dom Pollution Risk:** When navigating between pages in a client-side routing environment (SPA), appending scripts to the DOM manually can create duplicate, stale, or conflicting schemas if not cleaned up.
*   **Implementation in this Project:**
    *   The `SeoService` provides `setJsonLd(id, schema)` which checks for an existing `<script>` tag by ID, removes it if it exists (using `removeJsonLd(id)`), and appends a fresh script element to the HTML `<head>`.
    *   In [blog-detail.component.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/components/blog-detail/blog-detail.component.ts), we inject the `BlogPosting` and `BreadcrumbList` schemas during component initialization:
        ```typescript
        this.seoService.setJsonLd('blog-posting-schema', { ... });
        this.seoService.setJsonLd('blog-breadcrumb-schema', { ... });
        ```
    *   To prevent script pollution, we implement Angular's `OnDestroy` lifecycle hook and call `clearBlogStructuredData()`:
        ```typescript
        ngOnDestroy(): void {
          this.seoService.clearBlogStructuredData();
        }
        ```

---

### Q6: What is Client Hydration (`provideClientHydration()`) and how does it impact SEO metrics like Core Web Vitals?
**Answer:**
*   **What is Hydration:** Client-side hydration is a process where the client browser loads the pre-rendered HTML sent by the SSR engine, matches it with the client-side JavaScript bundle, attaches event handlers, and boots up Angular's reactive state engine.
*   **The Old Way (Re-rendering):** Historically, Angular SSR sent HTML to the client, but as soon as the client JavaScript loaded, it would wipe the screen and re-render the entire DOM from scratch. This caused a noticeable visual flash (flickering), ruined user experience, and degraded Core Web Vitals.
*   **SEO & Core Web Vitals Impact:** Wiping and re-rendering is heavily penalized in modern search engine rankings:
    *   **FID (First Input Delay) / INP (Interaction to Next Paint):** Delayed while the main thread is busy rebuilding the page.
    *   **CLS (Cumulative Layout Shift):** Wiping and rendering causes massive layout shifts.
    *   **LCP (Largest Contentful Paint):** Delayed because the main visual elements are destroyed and recreated.
*   **In our project:** We register `provideClientHydration()` in [app.config.ts](file:///c:/Users/Vishwajeet%20Kalokhe/Desktop/doctor/doctor_ui/src/app/app.config.ts), allowing Angular to bind to the existing DOM nodes smoothly without destructive rebuilding.

---

### Q7: If you publish a new blog post on the backend, how soon will search engine crawlers find it? Trace the flow.
**Answer:**
Crawlers find it **immediately** on their next pass. The architecture facilitates this via the following end-to-end trace:

```mermaid
sequenceDiagram
    autonumber
    actor Crawler as Search Crawler
    participant SSR as Angular SSR (server.ts)
    participant Spring as Spring Boot (SitemapController)
    participant DB as Database (BlogPost Table)

    Crawler->>SSR: GET /sitemap.xml
    activate SSR
    SSR->>Spring: Proxy Fetch: GET /sitemap.xml
    activate Spring
    Spring->>DB: Query BlogPost where activeInd = 'A'
    activate DB
    DB-->>Spring: Return active blog rows (including the new post)
    deactivate DB
    Spring-->>Spring: Build fresh sitemap XML with slugs & lastmod
    Spring-->>SSR: Return sitemap XML response
    deactivate Spring
    SSR-->>Crawler: Return Dynamic XML Response
    deactivate SSR

    Note over Crawler: Crawler reads new blog URL:<br/>/blogs/my-new-healthy-diet-slug
    
    Crawler->>SSR: GET /blogs/my-new-healthy-diet-slug
    activate SSR
    SSR->>Spring: Fetch blog data by slug (Resolver)
    Spring->>DB: Query post details
    DB-->>Spring: Return details
    Spring-->>SSR: Return blog JSON
    SSR-->>SSR: Render HTML page with title, meta tags, and JSON-LD Schema
    SSR-->>Crawler: Return complete, pre-rendered HTML
    deactivate SSR
```
1. The search crawler requests `/sitemap.xml`.
2. The Express server proxies this request to Spring Boot.
3. The Spring Boot sitemap service queries the database for all active rows. Because the new blog post is active, it is immediately included as a `<url>` node.
4. The crawler parses the XML and finds the new URL `/blogs/my-new-healthy-diet-slug`.
5. The crawler requests `/blogs/my-new-healthy-diet-slug`.
6. Express catches the request, runs the route resolver to query the new blog details, populates the metadata/schemas on the server, and serves the finalized HTML, allowing instant indexing.
