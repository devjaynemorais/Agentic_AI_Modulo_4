# Reflection Report

## Agent Workflow and Architecture

The system uses four agents in total, respecting the five-agent limit: one `orchestrator_agent` (a smolagents `CodeAgent`) and three worker agents (`ToolCallingAgent`s) it manages — `inventory_agent`, `quoting_agent`, and `ordering_agent`. The full architecture, including which helper function backs each tool, is in `workflow.png`.

I split responsibilities this way because the three business functions the project requires — checking/restocking inventory, pricing a quote, and finalizing a sale — need different tools and different decision rules, and keeping them in separate agents keeps each agent's instructions short and unambiguous instead of one agent trying to juggle all of it:

- **`inventory_agent`** owns stock questions and restocking. Its tools wrap `get_all_inventory`, `get_stock_level`, `get_supplier_delivery_date` (for restock lead time), and `create_transaction` (as `restock_item`, logging `stock_orders`). It only restocks when stock is at or below the item's `min_stock_level`.
- **`quoting_agent`** owns pricing. It wraps `search_quote_history` (as `get_quote_history`) plus two deterministic helper tools, `get_item_price` (catalog lookup) and `calculate_bulk_discount` (tiered volume discount), so pricing math never depends on the LLM doing arithmetic correctly.
- **`ordering_agent`** owns feasibility and finalization. It wraps `get_supplier_delivery_date` (as `check_delivery_feasibility`), `get_cash_balance` and `generate_financial_report` (used only as internal sanity checks, never surfaced to the customer), and `create_transaction` (as `finalize_sale`, logging `sales`).
- **`orchestrator_agent`** never touches the database directly. It receives the raw customer request plus its date, asks `inventory_agent` which requested items are actually available in time, splits the order into an "available now" subset and an "unavailable" subset, gets a quote and finalizes the sale for the available subset only, and explains the unavailable subset to the customer with a reason — instead of an all-or-nothing accept/reject.

## Evaluation Results

The system processed all 20 rows of `quote_requests_sample.csv`; the run is recorded in `test_results.csv`.

- **13 of the 20 requests changed the cash balance** (well above the required minimum of 3) — most of these are the cost of restock orders the `inventory_agent` placed proactively for out-of-stock items, even on requests that were ultimately rejected.
- **3 requests resulted in a genuine, non-zero paid sale**: April 1st (10,000 sheets of A4 paper, $450.00), April 5th (300 sheets of cardstock, $44.10 after a 2% volume discount), and April 15th (500 sheets of glossy paper at $95.00 plus two cardstock line items totaling $84.08). This meets the "at least three fulfilled" requirement.
- **The remaining requests were rejected or partially rejected**, almost always because the request asked for quantities (often 5,000–10,000 sheets) far beyond what the simulated inventory holds (only 40% of the catalog is stocked, at 200–800 units each), or because the requested delivery date was tighter than the supplier's lead-time table allows. In every rejection the response states the specific missing item(s) and the reason (out of stock, insufficient quantity, or delivery date past the requirement).

**A real bug found and fixed during evaluation.** The first evaluation run produced a request where the cash balance jumped by +$42,594 in a single step. Reading the execution trace, the `ordering_agent` had just called `check_cash_balance` (which returned `42519.45`) and, in the very next tool call, passed that same number as the `total_price` argument to `finalize_sale` — the LLM confused an unrelated tool observation with the price of the item. This was possible because the original `finalize_sale` tool accepted `total_price` as a free-form argument the LLM filled in itself. The fix removes that argument entirely: `finalize_sale` now always computes the price internally from `get_item_price` and `calculate_bulk_discount`, so no LLM-supplied number can reach the transaction log. Re-running the evaluation after the fix produced only realistic, catalog-consistent prices.

**A related limitation the fix surfaced.** Because the price lookup matches `item_name` against the catalog by exact (case-insensitive) string, 9 of the 15 sale line items were recorded at **$0.00** — not because the item was free, but because the name the LLM extracted from free text (e.g. `"Glossy A4 paper"`, `"decorative washi tape"`, `"table napkins"`) didn't exactly match the catalog's name (`"Glossy paper"`, `"Decorative adhesive tape (washi tape)"`, `"Paper napkins"`). The transaction still recorded correctly for auditing purposes, just at zero revenue. This is discussed as a future improvement below.

Final state after all 20 requests: cash balance $37,564.88, inventory value $4,795.30.

## Strengths

- Clear separation of concerns: inventory, pricing, and sale finalization are independent agents with non-overlapping tools, which made the bug above easy to isolate to a single tool call in a single agent.
- The orchestrator explains rejections to the customer with a specific, honest reason (missing item, quantity shortfall, or delivery date) instead of a generic refusal, and never surfaces cash balance, profit margins, or internal error messages.
- Partial fulfillment: the system will sell the items that are available and in-time even when other items on the same request are not, instead of rejecting the whole order over one missing item.
- Pricing is deterministic and reproducible (catalog price × tiered discount), which is what let the $42k pricing bug be caught and fixed in the first place — the wrong number stood out immediately against a rule-based expected value.

## Future Improvements

1. **Catalog name normalization before pricing/inventory lookups.** As shown above, 9 of 15 recorded sales were priced at $0 purely because of exact-string mismatches between the customer's wording and `paper_supplies`. Adding a normalization step — e.g., fuzzy matching (`difflib.get_close_matches`) against the catalog, or a small canonicalization tool the `inventory_agent` calls before quoting/finalizing — would let these same requests generate real revenue instead of silently recording $0 transactions.
2. **A business advisor agent**, as suggested in the project brief, that runs after `run_test_scenarios()` and reads `test_results.csv` plus `generate_financial_report` to summarize which rejected requests were closest to fulfillable (e.g., only 1 item short, or delivery only a day late) and recommend specific catalog items to stock more heavily given the observed demand pattern in `quote_requests_sample.csv`.
