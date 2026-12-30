# Early labs beyond accounts payable

**Status:** Idea

Lab 0 is now about word puzzles. Labs 1 to 4 all use Summit Ridge's accounts payable data. Labs 5 to 9 now have a second track in customer service (returns and refunds), and the Tuesday examples move through other departments. The early labs could vary too, keeping the company and changing the department.

In order of cost:

1. **Lab 1 on the customer service inbox.** Sort incoming customer emails into queues (returns, shipping, warranty, wholesale, other) instead of triaging invoices. The method is the same: write the test set first, score every prompt change. Needs a new set of seed cases and a reworded page.
2. **Lab 2 on merchandising exports.** A weekly "what sold" note from web orders, store sales and returns, instead of a vendor-spend report. Needs a new data generator and a new trial run with Codex.
3. **Lab 3 on a returns API.** The same practice (spec, tests first, diff review) on a different small app. The most work, because the lab depends on the details of the app it ships with.

Worth deciding after the first walk-through of Labs 2 to 4 as drafted.
