# E-commerce Marketplace

## Architecture / high-level design

![](/images/e-commerce-marketplace-architecture.png)

- Server

- Controller

  Controls the flow of data within the application and makes network requests to the server.

- Client Store

- Pages
  - PLP

  - PDP

  - Cart

  - Checkout(结账)

### Rendering approach

SEO is important for public PLPs and PDPs, so SSR or pre-rendering is a strong default for those routes rather than a guarantee(保证) for every page.

### Navigation approach

Single-page application(SPA) and Multi-page application(MPA) are both viable(切实可行的); choose rendering per route based on crawlability(可爬取性), first-load performance, freshness(内容新鲜度), and interaction needs.

### Universal rendering approach: SSR + SPA

![](/images/page-type-rendering-strategy-across-the-storefront.png)

Concretely, this means the catalog surfaces (PLP, PDP) prioritize(优先考虑) SSR for SEO and first paint, while interactive transactional(交易的) surfaces (Cart, Checkout) lean(倚靠) more on the client after hydration.

## Data model

![](/images/core-e-commerce-entities-and-their-relationships.png)

Treat(把……视为) the server as the source of truth for cart totals and prices

## Optimizations and deep dive

### Performance

General performance tips

- Code split JavaScript by routes/pages.

- Split content into separate sections and prioritize(优先考虑) above-the-fold(首屏可视区) content while lazy loading below-the-fold content.

- Defer(推迟) loading of non-critical(非关键的) JavaScript (e.g. code needed to show modals, dialogs, etc.).

- Prefetch JavaScript and data needed for the next page upon(在……上) hovering over or focusing links/buttons.

- Optimize images with lazy loading and adaptive(适应的) loading.
