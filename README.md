# Track the cost of each storefront caption

A content shop can turn one product note into a card caption, but it helps to keep the spend tied to that exact request. This small script sends a single caption request through Infrai's OpenAI-compatible `base_url`, prints the caption with the returned cost, and appends the same record to a local JSONL file.

The practical part is that the OpenAI client still looks familiar, while a single `INFRAI_API_KEY` covers the call. Each line in `caption_call_costs.jsonl` is easy to read later from a dashboard, an editor, or a spreadsheet import, without having to guess which prompt caused the charge.

## Run a product-card pass

Set the key in your shell and install the one dependency:

```bash
export INFRAI_API_KEY="your-key"
python3 -m pip install -r requirements.txt
python3 catalog_caption_cost.py
```

The script starts with a lighting preset pack since that's the kind of item a creator tool often needs to describe fast. Replace the two arguments in `create_product_caption()` with the product name and notes from your own catalog.

A successful console run looks like this:

```text
Warm editorial lighting looks for short videos and product photos, ready for a consistent creator feed.
Cost (USD): 0.0000
Served by: example-vendor
```

## Keep the receipt with the caption

`with_raw_response` exposes the response headers before the normal OpenAI completion is parsed. The script stores the caption, UTC timestamp, returned cost, and serving vendor together in `caption_call_costs.jsonl`; it writes one JSON object for each completed caption call.

When the service asks you to slow down, the retry loop respects `Retry-After` and otherwise backs off a little more between attempts. That keeps a batch of editorial updates from getting noisy while still preserving the same one-call record once the request finishes.

## The one real gotcha

Do not log the full request object next to a caption. Product notes often contain draft copy meant only for the editorial team, so this example writes just the product label and the final caption you need to trace the call.

## License

MIT

## Before you deploy: Storefront Caption Call Costs

That's the minimal version. Before you run this in production, the details below apply to Storefront Caption Call Costs.

**Account & key**

**Storefront Caption Call Costs:** Get a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing and account docs: https://docs.infrai.cc.

**Storefront Caption Call Costs: AI calls & cost**
- **Storefront Caption Call Costs:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need that behavior locked down.
- **Storefront Caption Call Costs:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still does the job and monitor `GET /v1/account/usage`.