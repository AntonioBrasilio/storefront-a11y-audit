# storefront-a11y-audit

One command to get an accessibility (WCAG 2.2 AA) and mobile speed snapshot of an online store's key pages, as a shareable HTML report.

Built on [Playwright](https://playwright.dev) and [axe-core](https://github.com/dequelabs/axe-core).

```bash
npm install
npx playwright install chromium
node audit.mjs https://your-store.com --pages /,/collections/all,/products/some-product,/cart
open report.html
```

What you get per page:

- Failing WCAG rules, sorted by impact, with links to how to fix them
- Number of affected elements
- Load time and lab LCP on a mobile viewport

## Limits

Automated tools catch only a part of accessibility barriers. Keyboard and screen reader testing by a person is still required for a real audit. Lab timings are not field Core Web Vitals.

## Need a full audit or the fixes?

Fixed-price Storefront Snapshot ($390, 72 h) and full WCAG 2.2 AA audits:
**[brasiliolabs.com/storefront-audit](https://brasiliolabs.com/storefront-audit)**

MIT licensed.
