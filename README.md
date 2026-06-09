# Abra Pre-Calculated Prices — Liquid Snippets

Drop-in Liquid snippets that render Abra's **server-side pre-calculated prices**
directly from a variant's storefront metafield, with a graceful fallback to
Shopify's default variant pricing when no discount has been pre-calculated.

These snippets render the **same discounted prices Abra would render
client-side**, but **without waiting for JavaScript to load**. That means:

- Correct discounted prices on first paint — no flash of the original price.
- Server-rendered HTML that Google can crawl and index.
- Works even if `abra-lit-web-components.js` is blocked, slow, or disabled.

---

## Table of contents

1. [The flow at a glance](#the-flow-at-a-glance)
2. [The pre-calculated price metafield](#the-pre-calculated-price-metafield)
3. [The fallback chain](#the-fallback-chain)
4. [Installation](#installation)
5. [Usage](#usage)
   - [Render a variant price](#render-a-variant-price)
   - [Render a selling plan (subscription) price](#render-a-selling-plan-subscription-price)
   - [Use the resolver snippets directly](#use-the-resolver-snippets-directly)
6. [Selling plans: how the discount is applied](#selling-plans-how-the-discount-is-applied)
7. [Snippet reference](#snippet-reference)
8. [FAQ](#faq)

---

## The flow at a glance

```
                                  +-----------------------------+
  Merchant creates promotion      |  Abra embedded-app          |
  in the Abra admin               |  (Next.js dashboard)        |
                +---------------> |                             |
                                  |  pre-calculated-price       |
                                  |  module                     |
                                  +--------------+--------------+
                                                 |
                       bulk query: fetch every    |
                       eligible variant w/ context|
                       pricing per market         v
                                  +-----------------------------+
                                  |  Shopify Bulk Operation     |
                                  |  (variants + markets)       |
                                  +--------------+--------------+
                                                 |
                       apply discount %, build    |
                       { byCountry, byCurrency }  v
                                  +-----------------------------+
                                  |  Shopify Bulk Mutation      |
                                  |  metafieldsSet on each      |
                                  |  variant                    |
                                  +--------------+--------------+
                                                 |
                                                 v
                          variant.metafields['app--1795063809--abra-pre-calculated-price']
                                       .PUBLIC.value
                                                 |
                                                 v
                                  +-----------------------------+
                                  |  Storefront Liquid          |
                                  |  → this repo's snippets     |
                                  +-----------------------------+
```

The Abra embedded-app pre-computes a discounted price (and compare-at price)
for every variant that is entitled to an active public promotion, writes the
result to a storefront-readable metafield, and the storefront reads that
metafield directly in Liquid — no JavaScript required.

---

## The pre-calculated price metafield

| Property      | Value                                  |
| ------------- | -------------------------------------- |
| Namespace     | `app--1795063809--abra-pre-calculated-price`       |
| Key           | `PUBLIC`                               |
| Owner type    | `ProductVariant`                       |
| Type          | `json`                                 |
| Storefront    | `PUBLIC_READ`                          |

The JSON value has two parallel shapes — one keyed by **ISO country code**
(precise, for merchants using Shopify Markets) and one keyed by **currency
code** (a wider net for shops without market-level pricing):

```json
{
  "byCountry": {
    "US": { "currency": "USD", "price": 9000, "compare_at_price": 10000 },
    "CA": { "currency": "CAD", "price": 12150, "compare_at_price": 13500 },
    "GB": { "currency": "GBP", "price": 7200, "compare_at_price": 8000 }
  },
  "USD": { "price": 9000, "compare_at_price": 10000 },
  "CAD": { "price": 12150, "compare_at_price": 13500 },
  "GBP": { "price": 7200, "compare_at_price": 8000 }
}
```

**All prices are stored in the smallest currency unit (cents).** That matches
Shopify's `variant.price` and works directly with the `money` filter.

The `price` field is **already discounted**. The `compare_at_price` field is
the merchant's original price — render it as the strike-through.

---

## The fallback chain

The snippets resolve a price by walking this chain in order:

| Step | Check                                                                              | Source                          |
| ---- | ---------------------------------------------------------------------------------- | ------------------------------- |
| 1    | `byCountry[localization.country.iso_code]` exists                                  | Pre-calculated, market-specific |
| 2    | `[cart.currency.iso_code]` (or `[shop.currency]`) exists                           | Pre-calculated, currency-only   |
| 3    | _(price field)_ no metafield → `variant.price`                                     | Shopify default                 |
| 3    | _(compare-at field)_ no metafield → `variant.compare_at_price`                     | Shopify default                 |

This mirrors the resolution order Abra's own `apps/theme-extension/src/blocks/abra.liquid`
uses for Google Schema rich results, so the price you display on the page
matches the price Google sees.

---

## Installation

The repo ships three Liquid snippets:

```
snippets/
├── abra-price.liquid                          # display snippet (HTML)
├── abra-resolve-variant-price.liquid          # raw cents resolver (variant)
└── abra-resolve-selling-plan-price.liquid     # raw cents resolver (selling plan)
```

To install them in a Shopify theme:

1. Copy all three files into your theme's `snippets/` directory.
2. (Optional) Add CSS for `.abra-price--sale`, `.abra-price--compare-at`, and
   `.abra-price--regular` to match your theme. The display snippet sets these
   class names but does not ship any CSS — so the prices render unstyled by
   default (which means they inherit your theme's typography).

No JavaScript is required. The snippets work in every Shopify theme, including
Online Store 2.0 sections and blocks.

---

## Usage

### Render a variant price

The most common case — render the price on a product card or product page:

```liquid
{% render 'abra-price', variant: product.selected_or_first_available_variant %}
```

When a discount is active, this renders:

```html
<span class="abra-price abra-price--sale">$90.00</span>
<s class="abra-price abra-price--compare-at">$100.00</s>
```

When no discount is active (or no metafield is present), it falls back to:

```html
<span class="abra-price abra-price--regular">$100.00</span>
```

#### Customizing the markup

```liquid
{% render 'abra-price',
    variant: variant,
    show_compare_at: false,
    sale_class: 'price price--on-sale',
    regular_class: 'price',
    money_filter: 'money_with_currency' %}
```

| Parameter         | Type   | Default                          | Notes                                            |
| ----------------- | ------ | -------------------------------- | ------------------------------------------------ |
| `variant`         | object | _(required)_                     | A Shopify `ProductVariant`.                      |
| `selling_plan_allocation` | object | none                     | If present, renders subscription pricing.        |
| `show_compare_at` | bool   | `true`                           | Hide the strike-through with `false`.            |
| `money_filter`    | string | `money`                          | Use `money_with_currency` to append the ISO code.|
| `sale_class`      | string | `abra-price abra-price--sale`    | CSS class for the discounted price.              |
| `compare_class`   | string | `abra-price abra-price--compare-at` | CSS class for the strike-through.             |
| `regular_class`   | string | `abra-price abra-price--regular` | CSS class when no discount is active.            |

### Render a selling plan (subscription) price

Pass a `selling_plan_allocation` to render the subscription-adjusted price:

```liquid
{%- for allocation in variant.selling_plan_allocations -%}
  <label>
    <input type="radio" name="selling_plan" value="{{ allocation.selling_plan.id }}">
    {{ allocation.selling_plan.name }} —
    {% render 'abra-price',
        variant: variant,
        selling_plan_allocation: allocation %}
  </label>
{%- endfor -%}
```

See [Selling plans: how the discount is applied](#selling-plans-how-the-discount-is-applied)
below for the math.

### Use the resolver snippets directly

If you need the raw cents value (e.g. for a JSON-LD `<script>` tag, a data
attribute, or a custom layout), capture the resolver output:

```liquid
{%- capture sale_cents -%}
  {%- render 'abra-resolve-variant-price', variant: variant, field: 'price' -%}
{%- endcapture -%}
{%- capture compare_cents -%}
  {%- render 'abra-resolve-variant-price', variant: variant, field: 'compare_at_price' -%}
{%- endcapture -%}

{%- assign sale_cents = sale_cents | strip | plus: 0 -%}
{%- assign compare_cents = compare_cents | strip -%}

<div
  data-product-price="{{ sale_cents }}"
  {% if compare_cents != blank %}data-product-compare-at-price="{{ compare_cents | plus: 0 }}"{% endif %}>
  {{ sale_cents | money }}
</div>
```

The resolver snippets always output an **integer in the smallest currency unit**,
or an empty string for `compare_at_price` when none is available. Pipe through
`money` or `money_with_currency` for display.

#### Example — JSON-LD product offer

```liquid
{%- assign default_variant = product.selected_or_first_available_variant -%}
{%- capture default_sale_cents -%}
  {%- render 'abra-resolve-variant-price', variant: default_variant -%}
{%- endcapture -%}
{%- assign default_sale = default_sale_cents | strip | plus: 0 | divided_by: 100.0 -%}

<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": {{ product.title | json }},
  "offers": {
    "@type": "Offer",
    "price": "{{ default_sale }}",
    "priceCurrency": {{ cart.currency.iso_code | default: shop.currency | json }},
    "availability": "{% if default_variant.available %}https://schema.org/InStock{% else %}https://schema.org/OutOfStock{% endif %}"
  }
}
</script>
```

This is exactly the pattern `apps/theme-extension/src/blocks/abra.liquid` uses
to feed `AbraGoogleProductJsonLd` for rich-result eligibility.

---

## Selling plans: how the discount is applied

The Abra metafield only stores **variant-level** prices — it does not have a
per-selling-plan entry. To estimate the subscription-adjusted price, the
selling plan resolver derives the implied discount ratio from the variant
and applies it on top of the selling plan allocation's base price:

```
discounted_subscription_price =
    selling_plan_allocation.price × (pcp_entry.price / variant.price)
```

### Worked example

| Field                              | Value (cents) | Display ($) |
| ---------------------------------- | ------------- | ----------- |
| `variant.price`                    | 10000         | $100.00     |
| `pcp_entry.price` (Abra, 10% off)  | 9000          | $90.00      |
| `selling_plan_allocation.price` (Subscribe & Save 5%) | 9500 | $95.00 |
| **Resolved subscription price**    | **8550**      | **$85.50**  |

The resolver stacks the Abra discount on top of the subscription discount.
That's the same behavior Abra's client-side pricing engine uses by default —
the merchant's Abra promotion always applies to whatever the customer is
actually buying, subscription or not.

If you do **not** want stacking, override the snippet locally to short-circuit
when `selling_plan_allocation` is present, or render the allocation's price
as-is.

### Compare-at for selling plans

Shopify already exposes `selling_plan_allocation.compare_at_price` (typically
the variant's original price). The resolver returns it directly — Abra does
not override the subscription compare-at.

---

## Snippet reference

### `snippets/abra-price.liquid`

The display snippet. Renders HTML.

```liquid
{% render 'abra-price', variant: variant %}
```

### `snippets/abra-resolve-variant-price.liquid`

The raw resolver. Outputs an integer in the smallest currency unit (or empty
for `compare_at_price` when none is available). Designed to be captured.

```liquid
{%- capture cents -%}
  {%- render 'abra-resolve-variant-price', variant: variant, field: 'price' -%}
{%- endcapture -%}
```

| Parameter | Required | Description                                |
| --------- | -------- | ------------------------------------------ |
| `variant` | yes      | Shopify `ProductVariant` object.           |
| `field`   | no       | `"price"` (default) or `"compare_at_price"`. |

### `snippets/abra-resolve-selling-plan-price.liquid`

Like the variant resolver, but applies the variant's implied discount ratio
to a selling plan allocation.

```liquid
{%- capture sub_cents -%}
  {%- render 'abra-resolve-selling-plan-price',
      variant: variant,
      selling_plan_allocation: allocation -%}
{%- endcapture -%}
```

| Parameter                 | Required | Description                                |
| ------------------------- | -------- | ------------------------------------------ |
| `variant`                 | yes      | Shopify `ProductVariant` object.           |
| `selling_plan_allocation` | yes      | Shopify `SellingPlanAllocation` object.    |
| `field`                   | no       | `"price"` (default) or `"compare_at_price"`. |

---

## FAQ

**Does this replace the Abra Theme App Extension?**
No. The Abra Theme App Extension still renders banners, popups, the cart
notification, tiered banners, gift-with-purchase indicators, and the
client-side price overrides for promotions that are **not** pre-calculated
(promotions with prerequisites, customer-segment promotions, etc.). These
snippets are a complement — they render the pre-calculated prices on
**first paint**, before the JS engine has loaded.

**What if Abra has not pre-calculated a price for this variant?**
The metafield will be absent or empty, and the snippet falls back to
`variant.price` and `variant.compare_at_price`. The page renders exactly as
it would without the snippet.

**Which promotions get pre-calculated?**
The Abra `pre-calculated-price` module only writes the metafield for
promotions that are:

- `visibility = PUBLIC`
- `status != EXPIRED`
- `discountClass = PRODUCT`
- have no minimum-subtotal or minimum-quantity prerequisites
- are not customer-segment-gated, POS-exclusive, or Tapcart-exclusive
- use a percentage-off value (the eligible discount types are
  `DiscountPercentage`, `DiscountMultiValueProduct`, `DiscountMultiValueCollection`,
  the first tier of `TieredDiscount`/`VolumeDiscount`/`MultiEffectTiers`, and
  the entitled side of percentage-off `BXGY`)

Anything more dynamic (prerequisite-gated, customer-tagged, tier-2+, fixed
amount off, etc.) is still resolved client-side by the Abra theme extension.

**The page shows the wrong country's price — what's wrong?**
The snippets read `localization.country.iso_code`. Make sure the customer's
selected market is what you expect (the Shopify country selector is the
source of truth here).

**What happens during a theme editor preview?**
The metafield is read identically in design mode. The Abra admin updates
the metafield whenever a promotion changes — a fresh preview will pick up
the latest pre-calculated price within a few seconds of the update.

**Money formatting feels off (extra trailing zeros, etc.).**
By default the snippet uses Shopify's `money` filter. If your shop sets a
custom money format (e.g. removes trailing zeros) the snippet will follow
the shop's format. Pass `money_filter: 'money_with_currency'` to include
the ISO currency code in the output.
