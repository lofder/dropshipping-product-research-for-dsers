---
name: product-sourcing
description: "Finds products and suppliers for a dropshipping seller with live DSers supplier data across the supplier platforms connected to DSers, such as AliExpress, 1688, Alibaba, and the DSers Verified Agent Network: product ideas from curated collections and featured TikTok ads, search by keyword or image link with filters like ship-from country, delivery time, and price, supplier comparison on cost, stock, shipping cost and time to the seller's market, ratings, and landed cost and margin, then adding the chosen products to the DSers Import List. Use when the user asks what to sell or what is trending on TikTok, wants a supplier for a product or an image, wants to compare suppliers or shipping options, or wants products imported into DSers. Not for replacing the supplier of a product already in the store or editing imported products."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: DSers
  version: "0.1.10"
---

# Product sourcing

From "what should I sell?" to a shortlist of suppliers with real costs, and the winners saved to the Import List.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, stock level, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- Reading changes nothing, so make the reads a task needs without asking. Then ask for every decision the user has to make in one reply, with the options you found and the one you recommend. If a preview has open points, show it with those points marked instead of waiting for answers.
- Send each change once. If the outcome is unclear, read the current state again instead of resending.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. Make a call only when the reply needs its result, read the whole result before calling again, and answer as soon as you have real products with their costs. Checks that only matter for the product the user picks wait until they pick.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again; change its inputs only where a step below says how. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, no DSers tool will answer until the plan changes, so make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Ideas | `DSers:list_featured_product_collections` | Curated themes when the user has no product in mind |
| TikTok ads | `DSers:search_tiktok_ads` | Featured TikTok ads by keyword, country, or industry, with links, descriptions, and engagement |
| Filters | `DSers:list_supplier_search_filters` | Values the search cannot take as plain input: a category, a carrier, one supplier platform |
| Search | `DSers:search_supplier_products` | Supplier products by keyword or public image link |
| Detail | `DSers:get_supplier_product`, `DSers:batch_get_supplier_products` | Variants, stock, prices, availability for a destination; the batch tool reads up to 10 products from one supplier platform |
| Shipping | `DSers:list_supplier_product_shipping_methods_and_cost`, `DSers:batch_quote_supplier_freight` | Shipping methods, cost, and time to a country; the batch tool quotes up to 10 products for one destination |
| Detail and shipping | `DSers:get_supplier_product_with_freight` | One product's detail and freight quotes to a destination in one call |
| Countries | `DSers:list_supported_countries`, `DSers:list_platform_shipping_methods` | Country codes; carriers a supplier platform offers to a country |
| Import | `DSers:create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `DSers:list_stores` | The store's country, connected supplier platforms and accounts |

## Before searching

Ask only for what changes the results, and use defaults for the rest:

- **Market**: the country most customers are in. Use the one the user named. If they named none and already sell (they mention their store, orders, or listings), take the store's country from `DSers:list_stores`. For someone still exploring, use the United States, which is what the search does by default, and say so in the answer so they can ask for another country.
- **Product**: keywords, or a public image link. An image pasted into the chat cannot be sent to DSers; ask for a link to it, or describe it and search by keywords.
- **Limits**: target cost or selling price, delivery time, ship-from country, if the user has them.

## Workflows

### "What should I sell?"

1. Start from one source, the one the question points to. A niche, an audience, or a product type the user named is already a direction: take it to step 3, or to step 2 when they ask what is trending or advertised. With no direction at all, `DSers:list_featured_product_collections` gives curated themes; they are not a sales ranking, so present them that way.
2. For what is being advertised on TikTok, one `DSers:search_tiktok_ads` call by keyword, country, or industry, on its default likes range. Show the ads as research evidence: link, description, likes and other engagement DSers returned. They are not sales figures and not supplier listings. Ask for a higher range only when the user wants the most-liked ads. Ranges can depend on the user's DSers plan: when DSers returns a plan limit, its reason names the range that is closed, so move to the next range down, ending at the default range, report the message, and say which range the ads come from.
3. A list of themes or ads alone does not answer the question; end with real products. Search suppliers for the one or two directions that look strongest (next workflow) and show what the products cost to land. The user can ask for more directions after seeing these.

### Find and compare suppliers

1. `DSers:search_supplier_products` with the product, the market, and the limits the tool takes as plain input, such as a price range, free shipping, a delivery-time preset, ship-from countries, or a sort order. Call `DSers:list_supplier_search_filters` first only when a value has to come from it: a category, a carrier, or a search on one supplier platform.
2. Read the whole result before the next call. One search covers every connected supplier platform, and each candidate comes with its price, its link, and, where the platform returns them, shipping cost to the market, orders, and rating. That is enough to choose a shortlist. Results echo which filters took effect; say which ones did not apply. If one supplier platform fails and others answer, show what came back and name the gap. Search again only when nothing in the result matches the product, with different keywords.
3. Pick 3 to 5 candidates that match the product and limits, and quote their shipping to the market in one `DSers:batch_quote_supplier_freight` call (up to 10 products, one destination): method, cost, delivery time, tracking. An empty quote list means DSers returned no quote, not free shipping.
4. With the quotes in hand, write the full comparison as the reply, following [references/comparing-suppliers.md](references/comparing-suppliers.md): the candidates, one recommendation, one backup. Variants and stock have not been read yet: mark them as not checked, and offer to check them for the product the user picks.
5. When the user picks a product, or the question was about variants or stock from the start, read it for the market country: `DSers:get_supplier_product_with_freight` returns one product's variants, stock per variant, prices, and freight in one call; `DSers:batch_get_supplier_products` reads up to 10 products from one supplier platform, and `DSers:list_supplier_product_shipping_methods_and_cost` lists every shipping method for one product.
6. Offer to add the chosen products to the Import List (next workflow).

### Add products to the Import List

The Import List is where products wait in DSers to be edited and priced before they are published to a store.

1. Show the products to add, with supplier and price. Mention the language and destination country DSers will use for them: adding a language other than English changes the account's import languages, and each language counts toward the plan's language limit.
2. After agreement, call `DSers:create_pre_publish_products` with up to 10 products.
3. Report each product as added or failed, with the reason. A product that already has an Import List record fails; that is not an error to retry.
4. Next steps: clean up titles and variants in the Import List, then publish to a store, where the store's pricing rule can apply. Offer to continue with the DSers tools.

## Guardrails

- Compare only values DSers returned, in one currency. Mark missing values as unknown; do not fill them from memory or the web.
- A supplier quote does not include shipping. Never present it as landed cost.
- A TikTok ad shows what is being advertised and how people reacted to it, not what sells or what a supplier charges. Search suppliers before recommending a product from an ad.
- Stock of zero on a variant means that variant is out of stock, not that the product is gone. "Not available" for a country means it cannot ship there; try another destination before ruling it out.
- Point out products that need extra care before selling: children's products, batteries, liquids, powders, magnets, and branded goods; see [references/rules.md](references/rules.md).

## References

- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, duties on US parcels, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
