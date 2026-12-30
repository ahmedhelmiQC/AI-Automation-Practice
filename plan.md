# Plan

## Goal

Keep the Rahul Shetty Academy shop tests stable: login opens `/client` against the configured `baseURL`, and the shop suite stays readable and runnable.

## Login (`pages/login.page.ts`)

`LoginPage.open()` must land on the client login screen and wait for the **Log in** heading.

- Playwright already sets `use.baseURL` in `playwright.config.ts` (`BASE_URL` or `https://rahulshettyacademy.com`).
- Prefer a **relative** path: `this.page.goto('/client')`.
- Do **not** prefix with `baseURL` in the page object. `goto(\`${baseURL}/client\`)` becomes an absolute URL and can ignore or double-apply `baseURL`.
- After navigation, assert the heading is visible before filling the form.

## Shop tests (`tests/shop.spec.ts`)

The spec is the only place scenarios live. Actions stay in page objects via the `shop` fixture from `fixtures/test.ts` (`login`, `dashboard`, `cart`, `checkout`, `confirmation`, `data`, `credentials`). Tests should not open URLs or fill forms when a page object already does that.

### Helpers

- `signIn(shop)` — `login.open()` then `login.login(email, password)`
- `addBothProducts(shop)` — add `products.first` and `products.second`
- `reachCheckout(shop, productName)` — add product, open cart, checkout, `expectLoaded()`

Product names and payment fields come from `shop.data`. Credentials come from `shop.credentials` (env), never hardcoded.

### `shop scenarios` (`@smoke` `@valid`)

`beforeEach` signs in. Each test covers one area and must not depend on another test’s cart:

| Test | Tags | Asserts |
|---|---|---|
| sign in opens the dashboard | `@login` `@dashboard` | URL contains `dashboard` |
| dashboard shows the catalog products | `@dashboard` | visible products from data |
| adding the first product increases the cart by 1 | `@dashboard` | count + 1 |
| the cart lists the first product | `@cart` | line item present |
| checkout opens from the cart | `@checkout` | checkout loaded |
| adding a second product updates the cart count | `@dashboard` | count + 1 after second add |
| cart total equals the sum of the product prices | `@cart` | total vs line prices |
| every cart product is in stock | `@cart` | both products, all in stock |
| checkout accepts France | `@checkout` | payment defaults + country |
| place order shows the confirmation | `@confirmation` | thank-you / order id |

### `shop end to end` (`@regression` `@valid`)

Restore **one** test `place an order for two products` tagged `@dashboard` `@cart` `@checkout` `@confirmation`:

1. Catalog shows visible products
2. Add first product, check cart count and cart line
3. Checkout, return to dashboard, add second product, count + 1
4. Cart: both products, total matches, all in stock
5. Checkout: payment + country, place order
6. Confirmation: order placed

Do not split this path into extra tests that share cart state. Remove the extra regression cart test if it duplicates smoke.

Fix the unclosed / early-closed `test(` around `place an order for two products` so the file compiles.

### `invalid scenarios` (`@invalid`)

No `beforeEach` on this block: invalid login must not sign in first.

- Login with `invalidEmail` + real password → rejected, stay on login (`@login`)
- Missing product (`products.missing`) does not change cart count after sign-in (`@dashboard`)

## Config

- Single root `playwright.config.ts` with `testDir: tests`.
- Remove the extra `tests/playwright.config.ts` if it is no longer used.
- Finish or replace `.github/workflows/Untitled` so CI matches README (`playwright.yml`, secrets for `EMAIL` / `PASSWORD`).

## Verify

```bash
npx playwright test --grep @login
npx playwright test --grep @smoke
npx playwright test --grep @regression
```
