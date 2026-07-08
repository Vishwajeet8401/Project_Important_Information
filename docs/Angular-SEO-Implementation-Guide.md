# Angular SEO Implementation Guide (SSR & Dynamic Metadata)

This guide documents the search engine optimization (SEO) architecture implemented in the Kaushik Khanna site. Use this guide as a step-by-step blueprint to port this exact same SEO strategy into any other Angular application.

---

## 🏗️ Core Pillars of the SEO Architecture

To achieve excellent SEO in a Single Page Application (SPA), the following architecture is required:
1. **Server-Side Rendering (SSR) & Hydration**: Crawlers (Google, Bing, social platforms) must receive fully-formed HTML directly from the server.
2. **Dynamic `SeoService`**: A centralized service to update page titles, meta tags (OpenGraph, Twitter Cards, Keywords, Authors), and article details.
3. **Structured Schema Data (JSON-LD)**: Structured microdata injected into the `<head>` dynamically so crawlers understand the page type (e.g., `BlogPosting`, `BreadcrumbList`).
4. **Dynamic Route Resolvers**: Resolving API data *before* the component initializes. This ensures the server renders the final HTML with correct dynamic tags.
5. **Automatic Canonical Tag Safety Net**: Automatically updating the canonical URL on every page navigation to prevent duplicate content penalties.
6. **SEO-Friendly Clean URL Routing**: Implementing slug matchers to keep URLs readable (e.g., `/blogs/health-tips` instead of `/blogs?id=42`).
7. **Sitemap & Robots.txt Proxying**: Dynamic XML sitemaps and crawler guides handled on the backend but routed transparently via the SSR Express server.

---

## 🛠️ Step-by-Step Implementation Guide

### Step 1: Enable SSR and Client Hydration

Angular requires Server-Side Rendering (SSR) to serve pre-rendered HTML to search engines. 

1. Add Angular SSR if not already installed:
   ```bash
   ng add @angular/ssr
   ```
2. Configure **Client Hydration** and high-performance Fetch in your `app.config.ts` (located at `src/app/app.config.ts`):
   ```typescript
   import { provideClientHydration } from '@angular/platform-browser';
   import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
   
   export const appConfig: ApplicationConfig = {
     providers: [
       provideClientHydration(), // Reuses server-rendered DOM on client-side
       provideHttpClient(
         withFetch()             // Native Fetch API runs faster during SSR
       )
     ]
   };
   ```

---

### Step 2: Create the `SeoService`

Create a unified service to handle metadata updates, Structured Data (JSON-LD), and Canonical tags.

File location: `src/app/services/seo.service.ts`

```typescript
import { Injectable, Inject, PLATFORM_ID } from '@angular/core';
import { Title, Meta } from '@angular/platform-browser';
import { DOCUMENT, isPlatformBrowser } from '@angular/common';
import { Router } from '@angular/router';

export interface SeoMetaData {
    title?: string;
    description?: string;
    keywords?: string;
    image?: string;
    url?: string;
    type?: string;
    author?: string;
    publishedTime?: string;
    modifiedTime?: string;
    section?: string;
    tags?: string[];
}

/** Base domain for fallback canonical URLs */
const SITE_BASE_URL = 'https://kaushikkhanna.com'; // Replace with your target domain

@Injectable({
    providedIn: 'root'
})
export class SeoService {
    private readonly isBrowser: boolean;

    constructor(
        private titleService: Title,
        private metaService: Meta,
        private router: Router,
        @Inject(DOCUMENT) private document: Document,
        @Inject(PLATFORM_ID) platformId: Object
    ) {
        this.isBrowser = isPlatformBrowser(platformId);
    }

    /** Update window / browser tab title */
    updateTitle(title: string) {
        this.titleService.setTitle(title);
    }

    /** Update meta tags (OpenGraph, Twitter Cards, Standard Metadata) */
    updateMetaTags(metaData: SeoMetaData) {
        if (metaData.title) {
            this.updateTitle(metaData.title);
            this.metaService.updateTag({ property: 'og:title', content: metaData.title });
            this.metaService.updateTag({ name: 'twitter:title', content: metaData.title });
        }

        if (metaData.description) {
            this.metaService.updateTag({ name: 'description', content: metaData.description });
            this.metaService.updateTag({ property: 'og:description', content: metaData.description });
            this.metaService.updateTag({ name: 'twitter:description', content: metaData.description });
        }

        if (metaData.keywords) {
            this.metaService.updateTag({ name: 'keywords', content: metaData.keywords });
        }

        if (metaData.image) {
            this.metaService.updateTag({ property: 'og:image', content: metaData.image });
            this.metaService.updateTag({ name: 'twitter:image', content: metaData.image });
        }

        if (metaData.url) {
            this.metaService.updateTag({ property: 'og:url', content: metaData.url });
            this.metaService.updateTag({ name: 'twitter:url', content: metaData.url });
        }

        if (metaData.type) {
            this.metaService.updateTag({ property: 'og:type', content: metaData.type });
        }

        if (metaData.author) {
            this.metaService.updateTag({ name: 'author', content: metaData.author });
        }

        this.updateArticleMetaTags(metaData);
        this.setCanonicalURL(metaData.url);
    }

    /** Dynamically inject Open Graph Article properties */
    updateArticleMetaTags(metaData: SeoMetaData) {
        this.clearArticleMetaTags();

        if (metaData.publishedTime) {
            this.metaService.addTag({ property: 'article:published_time', content: metaData.publishedTime });
        }

        if (metaData.modifiedTime) {
            this.metaService.addTag({ property: 'article:modified_time', content: metaData.modifiedTime });
        }

        if (metaData.author) {
            this.metaService.addTag({ property: 'article:author', content: metaData.author });
        }

        if (metaData.section) {
            this.metaService.addTag({ property: 'article:section', content: metaData.section });
        }

        for (const tag of metaData.tags || []) {
            if (tag) {
                this.metaService.addTag({ property: 'article:tag', content: tag });
            }
        }
    }

    /** Remove article-specific tags (prevents tag leakage when moving to other routes) */
    clearArticleMetaTags() {
        const articleMetaTags = Array.from(this.document.head.querySelectorAll('meta'))
            .filter(tag => tag.getAttribute('property')?.startsWith('article:'));

        articleMetaTags.forEach(tag => tag.parentNode?.removeChild(tag));
    }

    /** Inject Structured Schema JSON-LD */
    setJsonLd(id: string, schema: Record<string, unknown>) {
        this.removeJsonLd(id);

        const script = this.document.createElement('script');
        script.type = 'application/ld+json';
        script.id = id;
        script.text = JSON.stringify(schema);
        this.document.head.appendChild(script);
    }

    /** Remove Structured Schema */
    removeJsonLd(id: string) {
        const existing = this.document.getElementById(id);
        if (existing?.parentNode) {
            existing.parentNode.removeChild(existing);
        }
    }

    /** Clean up blog schema data when leaving the page */
    clearBlogStructuredData() {
        this.removeJsonLd('blog-posting-schema');
        this.removeJsonLd('blog-breadcrumb-schema');
        this.clearArticleMetaTags();
    }

    /** Set canonical URL in head. Auto-derives if no url is specified */
    setCanonicalURL(url?: string) {
        const canonical = url || (SITE_BASE_URL + this.router.url);

        let link: HTMLLinkElement | null = this.document.querySelector("link[rel='canonical']");
        if (!link) {
            link = this.document.createElement('link');
            link.setAttribute('rel', 'canonical');
            this.document.head.appendChild(link);
        }
        link.setAttribute('href', canonical);
    }
}
```

---

### Step 3: Implement Automated Canonical Safety Net

Instead of manually invoking the canonical URL setter in every single component, configure an `APP_INITIALIZER` in `app.config.ts`. This dynamically calculates and injects the canonical URL on every page change.

Open `src/app/app.config.ts`:

```typescript
import { APP_INITIALIZER } from '@angular/core';
import { Router, NavigationEnd } from '@angular/router';
import { filter } from 'rxjs/operators';
import { SeoService } from './services/seo.service';

const SITE_BASE_URL = 'https://kaushikkhanna.com'; // Replace with target domain

/** Global canonical setter factory */
function canonicalInitializer(router: Router, seoService: SeoService) {
  return () => {
    router.events.pipe(
      filter((event): event is NavigationEnd => event instanceof NavigationEnd)
    ).subscribe((event: NavigationEnd) => {
      // Strip query parameters and fragments (canonical tags must be clean URLs)
      const path = event.urlAfterRedirects.split('?')[0].split('#')[0];
      seoService.setCanonicalURL(SITE_BASE_URL + path);
    });
  };
}

export const appConfig: ApplicationConfig = {
  providers: [
    // ...other providers
    
    // Safety Net: Sets canonical URLs automatically on every routing event
    {
      provide: APP_INITIALIZER,
      useFactory: canonicalInitializer,
      deps: [Router, SeoService],
      multi: true,
    },
  ],
};
```

---

### Step 4: Setup Route Resolvers for Dynamic Pages

If a page fetches its main data from an API, standard rendering fetches data *after* the components load on the client. With SSR, the server must wait for this API request, render the HTML with the metadata, and then send it to the client.

To do this, use an Angular **Route Resolver** (`ResolveFn`).

Create `src/app/resolvers/blog-prerender.resolver.ts`:

```typescript
import { ResolveFn } from '@angular/router';
import { inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';
import { environment } from '../environments/environment';

export const blogDetailResolver: ResolveFn<any> = async (route) => {
  const http = inject(HttpClient);
  const slug = route.paramMap.get('slug') || '';

  if (!slug) return null;

  try {
    const apiUrl = `${environment.apiUrl}/blogs`;
    
    // Numeric-only fallback (redirect support)
    if (/^\d+$/.test(slug)) {
      const response = await firstValueFrom(
        http.get<any>(`${apiUrl}/${slug}`)
      );
      return response?.success ? response.data : null;
    }
    
    // Fetch directly via URL slug for SEO
    const response = await firstValueFrom(
      http.get<any>(`${apiUrl}/by-slug/${slug}`)
    );
    return response?.success ? response.data : null;
  } catch (err) {
    console.warn(`[BlogDetailResolver] Failed to fetch blog for slug: ${slug}`, err);
    return null;
  }
};
```

---

### Step 5: Configure Routing and URL Matcher

When serving user-friendly clean URLs (like `/blogs/10-ways-to-stay-healthy`), standard Angular routing matchers can swallow static routes. Use a custom router matcher to intercept clean blog slugs while letting admin routes (like `/blogs/manage` or `/blogs/add`) slip through properly.

Open `src/app/app.routes.ts`:

```typescript
import { Routes } from '@angular/router';
import { blogDetailResolver } from './resolvers/blog-prerender.resolver';
import { BlogDetailComponent } from './components/blog-detail/blog-detail.component';
import { BlogManagementAdminComponent } from './components/blog-management-admin/blog-management-admin.component';

// Define routing exclusions
const ADMIN_BLOG_SEGMENTS = new Set(['manage', 'add', 'edit', 'categories']);

export function blogSlugMatcher(segments: any[]): any {
  if (segments.length === 2 && segments[0].path === 'blogs') {
    const slug = segments[1].path;
    // Reject admin URLs so they fall through to subsequent rules
    if (ADMIN_BLOG_SEGMENTS.has(slug)) return null;
    return { consumed: segments, posParams: { slug: segments[1] } };
  }
  return null;
}

export const routes: Routes = [
  // Public Dynamic SEO Route
  {
    path: '',
    children: [
      {
        matcher: blogSlugMatcher,
        component: BlogDetailComponent,
        resolve: {
          blog: blogDetailResolver, // resolved before HTML is served
        }
      }
    ]
  },
  
  // Admin Route (fails the public matcher, falls through to dashboard)
  {
    path: '',
    children: [
      { path: 'blogs/manage', component: BlogManagementAdminComponent }
    ]
  }
];
```

---

### Step 6: Update Meta Tags inside Components

#### A. Static Page (e.g., `landing-page.component.ts`)
For pages with static content, invoke the service directly on initialization:

```typescript
import { Component, OnInit } from '@angular/core';
import { SeoService } from '../../services/seo.service';

@Component({ ... })
export class LandingPageComponent implements OnInit {
  constructor(private seoService: SeoService) {}

  ngOnInit() {
    this.seoService.updateMetaTags({
      title: 'Home | Kaushik Khanna Certified Therapist',
      description: 'Welcome to the official website. Expert health & wellness plans.',
      keywords: 'Therapist, Nutritionist, Health, Kaushik Khanna',
      url: 'https://kaushikkhanna.com/',
      type: 'website'
    });
  }
}
```

#### B. Dynamic Page (e.g., `blog-detail.component.ts`)
Read resolved resolver data immediately to inject tags during SSR rendering. Add JSON-LD schemas for Rich Snippets search styling.

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { SeoService } from '../../services/seo.service';

@Component({ ... })
export class BlogDetailComponent implements OnInit, OnDestroy {
  blog: any = null;

  constructor(
    private route: ActivatedRoute,
    private seoService: SeoService
  ) {}

  ngOnInit(): void {
    // 1. Instantly read data resolved during server rendering
    const resolvedBlog = this.route.snapshot.data['blog'];
    if (resolvedBlog) {
      this.blog = resolvedBlog;
      this.applyMetaTags();
    }
  }

  ngOnDestroy(): void {
    // 2. Clear schemas & tags to avoid bleeding into subsequent routes
    this.seoService.clearBlogStructuredData();
  }

  private applyMetaTags() {
    if (!this.blog) return;

    const canonicalUrl = `https://kaushikkhanna.com/blogs/${this.blog.slug}`;
    const description = this.blog.summary || '';

    // Standard & Social Meta Tags
    this.seoService.updateMetaTags({
      title: `${this.blog.title} | Kaushik Khanna`,
      description: description.slice(0, 300),
      url: canonicalUrl,
      type: 'article',
      author: this.blog.authorName || 'Kaushik Khanna',
      image: this.blog.thumbnail || 'https://kaushikkhanna.com/assets/default.png',
      keywords: this.blog.tags?.join(', '),
      publishedTime: new Date(this.blog.publishedAt).toISOString(),
      modifiedTime: new Date(this.blog.modifiedAt || this.blog.publishedAt).toISOString()
    });

    // Google Rich Search Schema
    this.seoService.setJsonLd('blog-posting-schema', {
      '@context': 'https://schema.org',
      '@type': 'BlogPosting',
      headline: this.blog.title,
      description: description.slice(0, 300),
      image: [this.blog.thumbnail],
      datePublished: new Date(this.blog.publishedAt).toISOString(),
      author: {
        '@type': 'Person',
        name: this.blog.authorName || 'Kaushik Khanna'
      }
    });
  }
}
```

---

## 🔍 How to Verify SEO Implementation

Once deployed, verify your setup using these methods:

1. **Verify SSR HTML Generation (CURL)**:
   Run the following terminal command. Check if the returned HTML contains the expected title and meta tags. If it returns an empty `<body>` shell with no tags, SSR is failing.
   ```bash
   curl -A "Googlebot" https://yourdomain.com/blogs/some-slug
   ```
2. **Validate Rich Snippets / Structured Data**:
   Paste a dynamic page URL into the [Google Rich Results Test](https://search.google.com/test/rich-results) tool to verify schema formats (Breadcrumbs and BlogPosting).
3. **Verify Facebook / OpenGraph Cards**:
   Test how link sharing displays using the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).