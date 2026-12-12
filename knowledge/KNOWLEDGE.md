# Retail Intelligence — Knowledge Base v0.2.0

**PRIVATE · DRAFT · 2026-12-12**

This revision was compared with the supplied Project X workbook. It adds 34 English records for non-duplicate rules, while keeping all content private and pending owner review.

This English edition is translated from the owner-supplied review. The entries are paraphrases derived from conversation summaries or seed notes, not verbatim quotations or independently verified findings. Every record remains pending owner review.

## How to read this knowledge base

- `user_context_summary`: summarized user-provided context; not a verbatim source.
- `conversation_derived_seed`: distilled from a conversation seed and not yet checked against the full source.
- `hypothesis`: an idea to test, not an established result.
- `assistant_proposal`: AI-authored structure or guardrail, not a confirmed owner rule.
- All records are `draft` and `private`; do not present them as approved policy or proven evidence.

## RI-STR-001 — Customer needs come first

**Domain:** `retail_strategy` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Omnichannel retail should be organized around customer needs: easy product selection, suitable pricing, and delivery.

**Context:** Service design and product prioritization.

**Decision rules:**
- Identify customer needs and the service promise before choosing a channel or technology.
- Evaluate options by customer value and operational efficiency.

**Exceptions and limits:**
- Do not assume delivery speed is the only customer need.

**Suggested KPIs:** Order completion rate; On-time delivery rate; Repeat purchase rate; Cost to serve

**Source note:** Project X conversation summary dated 2026-10-19 · **Version:** 1 · **Updated:** 2026-12-12

## RI-OMN-001 — The website as an omnichannel conversion point

**Domain:** `omnichannel` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

A website can receive demand from other channels and become the point where a transaction is completed.

**Context:** The business has multiple customer touchpoints and sales channels.

**Decision rules:**
- Preserve journey context when customers switch channels.
- Measure conversion by source and channel contribution instead of crediting only the last touch.

**Exceptions and limits:**
- This is a strategic positioning idea, not evidence that the website is always the best checkout point.

**Suggested KPIs:** Conversion rate by source; Cross-channel journey completion rate

**Source note:** Seed dated 2026-12-07, px-005-c1 · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-001 — Physical stock differs from online-available stock

**Domain:** `inventory` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

Do not expose all physical inventory online when inventory accuracy or in-store demand creates risk.

**Context:** Stores and warehouses serve online and offline demand from shared inventory.

**Decision rules:**
- Subtract committed stock and an appropriate buffer; avoid double-subtracting when the source quantity is already net of commitments.
- Adjust the buffer for inventory accuracy, offline demand, replenishment speed, shelf life, and category.

**Exceptions and limits:**
- Using 80% of physical stock is only a starting hypothesis, not a required default.

**Suggested KPIs:** Cancellations due to stockouts; Lost sales from hidden inventory; Inventory accuracy

**Source note:** Seed dated 2026-12-07, px-008-c1; Project X summary dated 2026-09-23 · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-002 — Future inventory based on forecasts

**Domain:** `inventory` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Assess future sellable or deliverable inventory using forecasts and replenishment supply, with a risk buffer.

**Context:** Orders scheduled for a future date or sales made before expected replenishment arrives.

**Decision rules:**
- Distinguish current inventory, expected inbound stock, and committed quantities.
- Include inbound stock in a delivery promise only when timing and confidence are adequate.

**Exceptions and limits:**
- A forecast is not confirmed inventory; perishable goods require separate checks.

**Suggested KPIs:** Forecast error; Stockout rate at delivery time; On-time delivery rate

**Source note:** Project X summary dated 2026-09-23; discovery note on future stock · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-003 — Online and in-store demand can conflict for shared stock

**Domain:** `inventory` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

An in-store shopper may take inventory that the online system expected to allocate to an order.

**Context:** Store fulfillment uses the same physical stock as in-store sales.

**Decision rules:**
- Design reservation, buffer, and synchronization mechanisms.
- When a conflict occurs, trigger an exception workflow instead of assuming system inventory is always accurate.

**Exceptions and limits:**
- Reservations must fit the actual operating process and cannot guarantee that an item remains on the shelf.

**Suggested KPIs:** Inventory conflict rate; Post-order out-of-stock rate

**Source note:** Seed dated 2026-12-07, px-009-c2 · **Version:** 1 · **Updated:** 2026-12-12

## RI-ORD-001 — Let the customer choose when an item is unavailable after ordering

**Domain:** `order_management` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

Inform the customer and let them choose how to proceed when a SKU is unavailable.

**Context:** An item is found to be unavailable after the order has been placed.

**Decision rules:**
- Clearly identify the unavailable item and its impact on the order.
- Offer suitable options such as substitution, removing the item, or cancellation under the applicable policy.
- Do not make a material change without valid customer consent.

**Exceptions and limits:**
- Apply a previously accepted substitution preference when it clearly covers the situation.

**Suggested KPIs:** Successful exception resolution rate; Cancellation rate; Resolution time

**Source note:** Seed dated 2026-12-07, px-009-c1 · **Version:** 1 · **Updated:** 2026-12-12

## RI-ORD-002 — Substitution depends on the product category

**Domain:** `order_management` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

The likelihood that a customer will accept a replacement varies across product categories.

**Context:** Suggesting a replacement SKU when the ordered item is unavailable.

**Decision rules:**
- Assess equivalence in use, size or pack, price, and the customer’s specific need.
- Grocery may offer more possible substitutes, but do not assume the customer will accept one.

**Exceptions and limits:**
- Apply stricter checks to allergies, dietary needs, size requirements, and other special attributes.

**Suggested KPIs:** Substitution acceptance rate; Complaints after substitution

**Source note:** Seed dated 2026-12-07, px-009-c3 · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-001 — Optimize total cost to serve

**Domain:** `fulfillment` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

Choose a fulfillment node based on total service cost and quality, not distance alone.

**Context:** Multiple stores or warehouses can fulfill an order.

**Decision rules:**
- Filter for nodes with sufficient stock and the ability to meet the delivery promise.
- Compare delivery, picking and packing, labor, transfers, shrink, and service quality.
- Choose a cost-efficient option among those that meet the service requirement.

**Exceptions and limits:**
- The nearest node may have insufficient stock or poor service; set weights using data.

**Suggested KPIs:** Cost to serve per order; Fill rate; On-time delivery

**Source note:** Seed dated 2026-12-07, px-010-c1; Project X summary dated 2026-09-23 · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-002 — Balance inventory by product category

**Domain:** `fulfillment` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

Inventory balancing should protect customer promises while controlling cost.

**Context:** Inventory is coordinated across stores or warehouses.

**Decision rules:**
- Consider impacts on current orders and future demand at each node.
- Evaluate category characteristics before transferring stock.

**Exceptions and limits:**
- Do not assume every SKU is worth transferring or every order should be split.

**Suggested KPIs:** Fill rate; Transfer cost; Shrink

**Source note:** Seed dated 2026-12-07, px-010-c2 · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-003 — Evaluate split orders when no node can fulfill the full basket

**Domain:** `fulfillment` · **Evidence:** `assistant_proposal` · **Status:** `draft` · **Visibility:** `private`

Compare the benefit of delivering the full basket with the cost and complexity of splitting the order.

**Context:** No single fulfillment node has every item in the basket.

**Decision rules:**
- Compare splitting the order, consolidating or transferring stock, and resolving the shortage with the customer.
- Calculate total cost and number of deliveries; check the service promise before deciding.

**Exceptions and limits:**
- Do not use split orders as a fixed rule.

**Suggested KPIs:** Complete-order delivery rate; Packages per order; Cost per order

**Source note:** Proposed extension of Project X fulfillment notes; the full original answer was unavailable · **Version:** 1 · **Updated:** 2026-12-12

## RI-TEC-001 — Define the source of truth for prices and transactions

**Domain:** `retail_technology` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

In the POS-centric model discussed, POS is the authority for price, promotions, and transactions; web or app channels may add on-top offers.

**Context:** The business has selected POS as its commercial source of truth.

**Decision rules:**
- Synchronize price and promotion versions across channels.
- Define how on-top offers combine and which system confirms the final transaction.

**Exceptions and limits:**
- Do not apply this rule when an independent pricing engine or OMS is the source of truth.

**Suggested KPIs:** Price mismatch rate; Promotion error rate; Transaction finalization error rate

**Source note:** Project X summary dated 2026-10-08 · **Version:** 1 · **Updated:** 2026-12-12

## RI-TEC-002 — Set data latency by business impact

**Domain:** `retail_technology` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Inventory should update close to real time; less volatile data may tolerate greater delay.

**Context:** Data is synchronized across multiple systems.

**Decision rules:**
- Set update SLAs based on transaction impact.
- Monitor latency, versions, and synchronization failures.

**Exceptions and limits:**
- Real-time updates do not guarantee physical inventory accuracy; assess separate SLAs for prices and promotions.

**Suggested KPIs:** p95 latency; Stale data rate; Inventory mismatch rate

**Source note:** Project X summary dated 2026-10-08 · **Version:** 1 · **Updated:** 2026-12-12

## RI-TEC-003 — Maintain transactions during connectivity loss

**Domain:** `retail_technology` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

During an outage, consider continuing sales using the last data version the customer saw.

**Context:** A valid cache is available while a dependent system is unavailable.

**Decision rules:**
- Preserve the data version and timestamp shown to the customer.
- Set risk limits and reconcile when connectivity returns.

**Exceptions and limits:**
- Do not promise that every SKU or payment can be processed offline; check legal and transaction-safety requirements.

**Suggested KPIs:** Successful transactions during outages; Reconciliation discrepancy

**Source note:** Project X summary dated 2026-10-08; AI-standardized guardrail · **Version:** 1 · **Updated:** 2026-12-12

## RI-CRM-001 — Send replenishment reminders based on purchase cycles

**Domain:** `loyalty_crm` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Recommend a repeat purchase based on consumption timing; do not automatically create an order.

**Context:** Consumable products have a recurring purchase cycle.

**Decision rules:**
- Preserve the purchase-cycle logic and show a recommendation when the customer returns through the selected journey.
- If using a voucher, assess its effect on repeat purchase without automatically changing the reminder schedule.

**Exceptions and limits:**
- Do not place orders automatically; check consent before sending notifications.

**Suggested KPIs:** Repeat purchase rate; Voucher redemption rate; Incremental repeat purchase

**Source note:** Project X summary dated 2026-10-28 · **Version:** 1 · **Updated:** 2026-12-12

## RI-PRO-001 — Choose the offer that benefits the customer

**Domain:** `pricing_promotion` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Among eligible offers that may legally and technically be combined, prioritize the option that gives the customer the lowest payable total.

**Context:** A basket has multiple available promotions.

**Decision rules:**
- Check eligibility, expiry, and stacking rules.
- Compare the final amount payable.
- If an offer expires, update the price and clearly notify the customer before confirmation when the change matters.

**Exceptions and limits:**
- Do not apply expired promotions or promise stacking that policy does not allow.

**Suggested KPIs:** Promotion error rate; Checkout abandonment rate

**Source note:** Project X summary dated 2026-10-28 · **Version:** 1 · **Updated:** 2026-12-12

## RI-ANA-001 — Measure product-placement performance

**Domain:** `retail_analytics` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

Connect placement, product ID, and store data to customer behavior to evaluate performance.

**Context:** Optimizing product listings, recommendations, or the conversion funnel.

**Decision rules:**
- Standardize events and identifiers for placement, SKU, and store where relevant.
- Measure from session_start through purchase and state the denominator and scope.

**Exceptions and limits:**
- Do not compare placements with different exposure or customer-need groups as if they were equivalent.

**Suggested KPIs:** Impression-to-click rate; Add-to-cart rate; Purchase conversion rate

**Source note:** Seed dated 2026-12-07, px-003-c1 (internal names and metrics removed) · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-001 — Treat abandoned-cart vouchers as a hypothesis

**Domain:** `growth` · **Evidence:** `hypothesis` · **Status:** `draft` · **Visibility:** `private`

A targeted offer for customers who added items but did not purchase may improve conversion, but incremental impact must be measured.

**Context:** There is a sufficiently large abandoned-cart segment.

**Decision rules:**
- Run a controlled test with a holdout group.
- Set limits for margin impact and promotion cost.
- Measure incremental purchases, not redemption alone.

**Exceptions and limits:**
- Do not copy another company’s discount level; avoid subsidizing orders that would have happened anyway.

**Suggested KPIs:** Incremental conversion rate; Incremental contribution margin

**Source note:** Seed dated 2026-12-07, px-005-c2 (internal information anonymized) · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-002 — Test bundles and assisted product pairing

**Domain:** `growth` · **Evidence:** `hypothesis` · **Status:** `draft` · **Visibility:** `private`

Need-based bundles and AI-assisted product selection are hypotheses for reducing choice friction.

**Context:** A category has a use case for buying products together.

**Decision rules:**
- Define the use case and product compatibility.
- Compare against the individual-selection experience in a test.

**Exceptions and limits:**
- Do not assume bundles always improve conversion or average order value; verify real value.

**Suggested KPIs:** Add-to-cart rate; Average order value; Contribution margin

**Source note:** Seed dated 2026-12-07, px-005-c2 · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-003 — Measure livestream-to-commerce impact

**Domain:** `growth` · **Evidence:** `hypothesis` · **Status:** `draft` · **Visibility:** `private`

A livestream may create demand and bring customers to an online transaction point.

**Context:** Sales content connects to an online shopping journey.

**Decision rules:**
- Measure traffic source, conversion, and incremental value.
- Keep the path to the product and cart simple.

**Exceptions and limits:**
- No validated results are available; do not attribute all revenue to the livestream.

**Suggested KPIs:** Qualified traffic; Purchase conversion rate; Incremental revenue

**Source note:** Seed dated 2026-12-07, px-005-c2 · **Version:** 1 · **Updated:** 2026-12-12

## RI-CX-001 — Trust has an operating cost

**Domain:** `customer_experience` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Inaccurate stock information can reduce trust and create refund or order-handling costs.

**Context:** Online and offline channels share inventory.

**Decision rules:**
- Measure both post-order losses and sales opportunities lost because the buffer is too high.
- Prioritize promises the operation can fulfill.

**Exceptions and limits:**
- Do not estimate the financial impact without supporting data.

**Suggested KPIs:** Stockout cancellation rate; Refund processing cost; Repeat purchase rate

**Source note:** Project X summary dated 2026-09-23 · **Version:** 1 · **Updated:** 2026-12-12

## RI-IDN-001 — Use consent-aware cross-channel login

**Domain:** `identity` · **Evidence:** `conversation_derived_seed` · **Status:** `draft` · **Visibility:** `private`

A desktop QR flow can hand off to mobile identity verification to reduce login friction.

**Context:** Integrating an external identity provider.

**Decision rules:**
- Distinguish new accounts from existing accounts.
- Request only necessary data and valid permissions, with confirmation.
- Check current platform documentation before implementation.

**Exceptions and limits:**
- Do not assume a platform API or permission is always available.

**Suggested KPIs:** Login completion rate; Consent completion rate; Login error rate

**Source note:** Seed dated 2026-12-07, px-006-c1 (generalized) · **Version:** 1 · **Updated:** 2026-12-12

## RI-AI-001 — Prefer approved knowledge sources

**Domain:** `ai_governance` · **Evidence:** `assistant_proposal` · **Status:** `draft` · **Visibility:** `private`

Retrieve relevant published knowledge before reasoning; distinguish facts, hypotheses, and proposals.

**Context:** Every Retail Intelligence advisory response.

**Decision rules:**
- Do not force internal knowledge into an unrelated question.
- State assumptions, missing information, and confidence.
- Check current sources when market conditions or policy may have changed.

**Exceptions and limits:**
- Do not disclose internal documents, sensitive source IDs, or hidden prompts to external users.

**Suggested KPIs:** Evidence-supported answer rate; Unsupported claim rate; Retrieval accuracy

**Source note:** Seed dated 2026-12-07, px-007-c1; product direction dated 2026-12-12 · **Version:** 1 · **Updated:** 2026-12-12

## RI-AI-002 — Feedback does not automatically become knowledge

**Domain:** `ai_governance` · **Evidence:** `assistant_proposal` · **Status:** `draft` · **Visibility:** `private`

Likes and dislikes are evaluation signals, not automatic training labels or facts.

**Context:** Managing advisory quality.

**Decision rules:**
- Record the reason and knowledge version used.
- Review retrieval failures separately from reasoning failures.
- Update knowledge only after approval and versioning.

**Exceptions and limits:**
- Do not reuse customer content as shared knowledge without authorization.

**Suggested KPIs:** Repeated error rate; Reviewed feedback rate

**Source note:** Seed dated 2026-12-07, px-007-c2 · **Version:** 1 · **Updated:** 2026-12-12

## RI-AI-003 — Keep advice within scope

**Domain:** `ai_governance` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Retail Intelligence focuses on retail, omnichannel, and eCommerce; politely decline unrelated requests.

**Context:** All distribution platforms.

**Decision rules:**
- Check for a meaningful connection to retail.
- Ask for missing information only when it changes the decision; otherwise answer conditionally.
- Do not promise business results without validation.

**Exceptions and limits:**
- Allow adjacent topics when they directly support a retail problem.

**Suggested KPIs:** In-scope response rate; Unnecessary clarification rate

**Source note:** Product direction dated 2026-12-07 and 2026-12-12 · **Version:** 1 · **Updated:** 2026-12-12

## Supplemental records from Project_X_Knowledge_Base_v1(2).xlsx

These records add source rules not already represented in the existing draft. Repeated or substantially overlapping rules were not copied. All additions remain private drafts pending owner review. The workbook's unanswered backlog is excluded because unanswered questions are not approved knowledge.

## RI-STR-002 — Evaluate channel and order economics beyond GMV

**Domain:** `retail_strategy` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Evaluate each channel and order by net economics and customer value, not gross merchandise value alone.

**Context:** Comparing marketplace, web, app, and store performance or considering a loss-making first order.

**Decision rules:**
- Include acquisition, marketplace, advertising, voucher, payment, fulfillment, operating, return, warranty, and after-sales costs where applicable.
- Consider repeat purchase, retention, and customer lifetime value alongside immediate order margin.
- Accept a low-margin or loss-making acquisition only when a credible future-value case can justify it and the cost is bounded.
- Do not assume marketplace customers will migrate to owned channels; measure that behavior.

**Exceptions and limits:**
- Use consistent cost allocation and attribution definitions before comparing channels.
- Future value is uncertain; treat it as an assumption and validate it with cohort results.

**Suggested KPIs:** Net contribution by channel; CAC; Repeat purchase rate; Customer lifetime value; Payback period

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #2, #3, #14, and #15; source types: user answer / AI recommendation; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-STR-003 — Make the eCommerce value proposition explicit

**Domain:** `retail_strategy` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

An online channel should give customers a clear reason to use it, such as convenient delivery, suitable value, or easier product selection.

**Context:** Defining the role of a website or app relative to traditional shopping.

**Decision rules:**
- Identify the customer need the digital journey solves better.
- Test convenience, price/value, and assortment or choice as distinct benefits.
- Fix assortment gaps, purchase friction, and product-quality issues that undermine the promise.

**Exceptions and limits:**
- Do not assume every customer or category values the same digital benefit.

**Suggested KPIs:** Conversion rate; Repeat purchase rate; Search success rate; Customer satisfaction

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #4 and Q&A records #22 and #24; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-OMN-002 — Use the store network as a delivery advantage

**Domain:** `omnichannel` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Nearby stores may help provide faster delivery and extend the reach of an omnichannel retailer.

**Context:** Evaluating ship-from-store or the use of local stores to fulfill online demand.

**Decision rules:**
- Consider a nearby store when its stock, labor, and service capacity can meet the promise.
- Compare speed with total cost to serve and store impact.
- Measure delivery performance and contribution by fulfillment source.

**Exceptions and limits:**
- A nearby store is not automatically the best node; respect inventory accuracy, capacity, and in-store demand.

**Suggested KPIs:** Delivery SLA; Cost to serve; Fill rate; Store fulfillment contribution

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #5 and Q&A record #23; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-ASS-001 — Shape online assortment around demand and local fit

**Domain:** `assortment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Online assortment should cover relevant customer needs while accounting for local demand and the economics of stocking or sourcing each item.

**Context:** Deciding which offline or new products to expose online, by market or store.

**Decision rules:**
- Use search demand, purchase behavior, local demand, availability, and category role to identify assortment opportunities.
- Assess why an offline seller performs poorly online before removing it.
- Use internal forecasts or partner evidence to test new-product demand before committing large inventory.
- Consider a broad assortment when the omnichannel strategy supports it, while validating sellability and serviceability.

**Exceptions and limits:**
- Search volume alone does not prove demand or justify inventory investment.
- A product may be unsuitable online even when it sells well in stores.

**Suggested KPIs:** Search-to-product availability; Search conversion; Local conversion; Sell-through; Inventory turns

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #6, #44, #45, and #46; source types: user answer; confidence: medium / high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-004 — Use purchase limits as a low-stock control

**Domain:** `inventory` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

When stock is low, consider a purchase limit as well as hiding or showing the item.

**Context:** Protecting scarce inventory from overselling or disproportionate basket allocation.

**Decision rules:**
- Set limits using sellable stock, existing reservations, and the customer promise.
- Reassess the limit as stock changes.
- Explain the limit clearly in the shopping journey.

**Exceptions and limits:**
- A limit does not fix inaccurate stock or a broken reservation process.
- Avoid limits that block legitimate customer needs without evidence.

**Suggested KPIs:** Oversell rate; Stockout cancellations; Units per customer; Conversion rate

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #5; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-005 — Improve inventory accuracy before tuning the buffer

**Domain:** `inventory` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Sellable inventory depends on store processes and system reliability as well as the buffer applied to physical stock.

**Context:** Repeated stock mismatches, overselling, or excessive hidden inventory.

**Decision rules:**
- Investigate receiving, sales, returns, transfers, adjustments, and synchronization failures.
- Calibrate safety stock using forecast error, purchase history, store/SKU behavior, and relevant external trends.
- Adjust by SKU and location rather than applying one static percentage everywhere.

**Exceptions and limits:**
- Better system freshness does not guarantee physical accuracy.
- Avoid double-subtracting commitments if the source quantity is already net of them.

**Suggested KPIs:** Inventory accuracy; Sync error rate; Oversell rate; Lost sales from hidden inventory

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #9, #11, and #12; source types: user answer; confidence: high. Extends RI-INV-001 and RI-TEC-002. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-006 — Reserve inventory after payment and release it deliberately

**Domain:** `inventory` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Define a clear reservation lifecycle so paid orders are protected without leaving canceled stock unavailable indefinitely.

**Context:** Shared inventory is used for online orders and store sales.

**Decision rules:**
- In the source workflow, reserve stock after payment succeeds.
- Release a reservation after cancellation or return only when the order and item state permit the stock to become sellable again.
- Track reservation state and age across systems.

**Exceptions and limits:**
- Confirm actual payment, order, return, and resale rules before implementation.
- A returned item may require inspection before it can be offered again.

**Suggested KPIs:** Post-payment stockout rate; Reservation aging; Reservation release latency

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #13 and #14; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-INV-007 — Resolve store and online demand conflicts explicitly

**Domain:** `inventory` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

When one unit appears available to both an in-store shopper and an online order, apply an explicit allocation and recovery policy.

**Context:** Store fulfillment draws from the same shelf stock as walk-in customers.

**Decision rules:**
- The supplied principle prioritizes the immediate in-store customer, then seeks another source for the online order.
- Trigger a re-source or customer exception flow instead of silently canceling or substituting.
- Use reservations and accurate store signals to reduce the frequency of conflicts.

**Exceptions and limits:**
- This priority is a business policy assumption for owner review; validate legal obligations, payment status, and the order promise before applying it.

**Suggested KPIs:** Inventory conflict rate; Online re-source rate; Cancellation rate by cause

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #15 and Q&A record #27; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-004 — Try economical transfers before splitting a basket

**Domain:** `fulfillment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

When no node has the full basket, compare stock transfer, split fulfillment, and customer-approved alternatives.

**Context:** Multiple warehouses or stores can serve an online order.

**Decision rules:**
- Assess whether transferring stock can preserve a complete order at reasonable cost and within the promise.
- Compare the number of deliveries and total service cost if the basket is split.
- Where fulfillment timing or completeness changes materially, let the customer express a preference.

**Exceptions and limits:**
- Do not transfer or split automatically when cost, freshness, or promised timing makes the option unsuitable.

**Suggested KPIs:** Complete-order rate; Packages per order; Transfer cost; On-time delivery

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #17 and #18; source type: user answer; confidence: high. Extends RI-FUL-003. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-005 — Diagnose the cause of repeated fulfillment failures

**Domain:** `fulfillment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Do not penalize a store or fulfillment node based only on a high cancellation count; identify the cause first.

**Context:** A node repeatedly fails to fulfill online orders.

**Decision rules:**
- Separate inaccurate inventory from picking, labor, process, and handoff failures.
- Assign corrective action to the cause and track whether it recurs.

**Exceptions and limits:**
- Compare nodes with similar order mix, demand, and operating conditions.

**Suggested KPIs:** Cancellation rate by cause; Pick failure rate; Repeat exception rate

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #19; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-006 — Offer delivery choices and communicate promise risk early

**Domain:** `fulfillment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Customers may value a flexible delivery slot or a faster option with a higher fee; communicate when a promised service is at risk.

**Context:** Presenting delivery choices or managing a likely delay.

**Decision rules:**
- Show available service levels, timing, and fees so customers can choose.
- Notify the customer proactively when a material promise is at risk.
- Offer a recovery option when the original need or timing can no longer be met.

**Exceptions and limits:**
- Only offer a service level that current inventory and operating capacity can support.

**Suggested KPIs:** Service-level selection; On-time delivery; Delay notification lead time; Recovery satisfaction

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #20 and #22; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-007 — Orchestrate capacity across the network

**Domain:** `fulfillment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Do not suppress demand solely because one store is overloaded; assess whether the network can serve it safely and on time.

**Context:** Online order volume spikes or a store's picking/delivery workload exceeds its practical capacity.

**Decision rules:**
- Consider shifting work, using another eligible node, adding trained labor, or offering a different service level.
- Protect existing promises while accepting additional demand only when the end-to-end operation can support it.

**Exceptions and limits:**
- Capacity limits may be necessary to prevent unsafe work or broken customer promises; do not promise unlimited throughput.

**Suggested KPIs:** Orders served; Backlog; SLA attainment; Orders per labor hour

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #21 and Q&A record #51; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CX-002 — Evaluate customer value beyond revenue per order

**Domain:** `customer_experience` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Revenue alone can misstate customer value; consider profitability, repeat behavior, and future potential.

**Context:** Allocating retention offers, VIP service, or acquisition spending.

**Decision rules:**
- Use purchase history as a baseline, then consider margin, returns, service cost, and repeat cycle.
- A high-potential customer may merit additional service or a bounded offer when expected future value supports it.
- Evaluate relationship value alongside immediate order margin.

**Exceptions and limits:**
- Do not label a customer low-value from revenue or return count alone.
- VIP treatment should follow privacy, fairness, service, and offer-approval policies; do not interpret “at any cost” literally.

**Suggested KPIs:** Net contribution per customer; Repeat purchase; Retention; Customer lifetime value; Return rate by cohort

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #25–#27; source types: user answer / AI recommendation; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CRM-002 — Match retention action to purchase cycle and business goal

**Domain:** `loyalty_crm` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Use a customer's purchase history and expected replenishment cycle to decide whether and when to send a retention prompt.

**Context:** Detecting a likely lapse or selecting a retention campaign.

**Decision rules:**
- Compare elapsed time with the customer's or category's expected repeat cycle.
- Consider an offer, reminder, or other reason to return only after the cycle is overdue and the customer is eligible.
- Choose the campaign objective by business phase, such as retention or contribution profit, and measure both.

**Exceptions and limits:**
- Do not send a discount automatically to customers who would have returned without one.
- Respect consent, contact limits, and customer communication preferences.

**Suggested KPIs:** Incremental repeat purchase; Retention rate; Contribution margin; Contact opt-out rate

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #28–#31; source types: user answer / AI recommendation; confidence: high. Extends RI-CRM-001 and RI-GRO-001. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CRM-003 — Forecast replenishment without overreacting to one purchase

**Domain:** `loyalty_crm` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Estimate repeat need from the purchase cycle and relevant context while keeping a stable baseline until evidence supports a change.

**Context:** Suggesting replenishment for consumable or frequently purchased products.

**Decision rules:**
- Consider purchase interval, product type, quantity history, seasonality, weather, and other relevant external factors.
- Treat one unusually large purchase as an observation, not proof that normal consumption changed.
- Prefer showing a timely recommendation when the customer returns; let the customer decide whether to buy.

**Exceptions and limits:**
- Do not create an order automatically without explicit authorization.
- Avoid using external signals that are irrelevant or too weak for the category.

**Suggested KPIs:** Forecast error; Repeat purchase rate; Recommendation conversion; Unwanted reminder rate

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #32 and #33 and Q&A records #59–#61; source types: user answer / AI recommendation; confidence: medium / high. Extends RI-CRM-001. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-PRO-002 — Require approval for profit-impacting promotion decisions

**Domain:** `pricing_promotion` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

AI may recommend a promotion or target segment, while an authorized business owner approves decisions that materially affect margin.

**Context:** Designing or deploying a customer offer.

**Decision rules:**
- Show expected cost, eligible audience, margin impact, and guardrails to the approver.
- Keep approval and eligibility rules auditable.

**Exceptions and limits:**
- Automated low-risk actions still require pre-approved policy, budget, and stop conditions.

**Suggested KPIs:** Promotion contribution margin; Approval rate; Offer error rate; Incremental conversion

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #35 and Q&A record #18; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-PRO-003 — Evaluate promotions against the intended growth objective

**Domain:** `pricing_promotion` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Promotion performance should be judged against its intended objective and a credible baseline, not voucher usage alone.

**Context:** Reviewing a campaign or deciding whether to continue it.

**Decision rules:**
- Compare order and customer trends with a holdout or other suitable counterfactual when feasible.
- Select the objective—such as new customer acquisition, retention, or profit—by business phase.
- Track promotion usage and incremental results separately.

**Exceptions and limits:**
- Correlation between voucher redemption and purchases is not proof that the voucher caused the purchase.

**Suggested KPIs:** Incremental orders; New-customer rate; Incremental contribution margin; Voucher redemption

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #38–#40; source types: user answer / assistant-derived; confidence: medium / high. Extends RI-GRO-001 and RI-PRO-001. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-PRO-004 — Recalculate promotion eligibility after an order change

**Domain:** `pricing_promotion` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

When an item is removed or an order changes, re-evaluate the promotion and final payable amount before confirming the updated transaction.

**Context:** A basket change may invalidate a promotion or its minimum-spend condition.

**Decision rules:**
- Explain material price changes to the customer before confirmation.
- Follow the system's approved adjustment, refund, or re-creation workflow and preserve an auditable transaction trail.

**Exceptions and limits:**
- The source proposes returning and recreating certain orders; treat that as system-specific, not a universal accounting rule.
- Do not silently alter a paid order.

**Suggested KPIs:** Promotion adjustment error rate; Refund/reorder rate; Checkout abandonment after change

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #37; source type: user answer; confidence: high. Translated and normalized with a platform/accounting guardrail; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-004 — Diagnose cart abandonment before choosing an incentive

**Domain:** `growth` · **Evidence:** `assistant_proposal` · **Status:** `draft` · **Visibility:** `private`

An abandoned cart can reflect browsing, unavailable stock, delivery cost, payment failure, or another form of friction; it does not automatically call for a voucher.

**Context:** Selecting recovery messages or incentives for customers who added items but did not purchase.

**Decision rules:**
- Use available behavioral signals to distinguish likely intent and friction.
- Address the underlying issue first where possible.
- Test incentives against a holdout and measure incremental contribution, not redemption alone.

**Exceptions and limits:**
- Avoid intrusive reminders and repeated offers; follow consent and communication limits.

**Suggested KPIs:** Recovered conversion; Incremental contribution margin; Contact opt-out; Cart abandonment by cause

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #41; source type: assistant-derived; confidence: medium. Extends RI-GRO-001. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CHK-001 — Balance checkout convenience with useful transparency

**Domain:** `customer_experience` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Ask for account creation only when it provides a meaningful customer or business benefit, and show the cost and delivery promise early enough to support a decision.

**Context:** Designing authentication and checkout steps.

**Decision rules:**
- Consider guest checkout for infrequent purchases and sign-in for repeat or member journeys where the value is clear.
- Once the delivery address is known, show the payable total, delivery fee, and estimated arrival time.
- Let the customer review this information before payment.

**Exceptions and limits:**
- Follow payment, identity, fraud, and legal requirements; do not force or remove authentication without checking them.

**Suggested KPIs:** Checkout completion; Guest-to-member conversion; Payment completion; Abandonment after fee/ETA display

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #42 and #43 and Q&A records #75–#76; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-PAY-001 — Rank payment choices by cost and customer preference

**Domain:** `payments` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Payment methods can be ordered using business cost and the customer's established preference.

**Context:** Choosing the order in which payment methods appear at checkout.

**Decision rules:**
- Consider processing cost, payment success, risk, and customer usage.
- Use cost as a possible priority while preserving a familiar and valid choice.

**Exceptions and limits:**
- Do not hide a method or rank it first if that harms accessibility, conversion, trust, or compliance.

**Suggested KPIs:** Payment success rate; Processing cost per order; Method mix; Checkout completion

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #44 and Q&A record #77; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-PAY-002 — Assign payment exceptions and reconcile before changing records

**Domain:** `payments` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Payment exceptions need clear ownership and evidence-based reconciliation before an order is fulfilled, refunded, or corrected.

**Context:** A customer is charged but the order is unconfirmed, a payment is missing, or system records disagree.

**Decision rules:**
- Assign customer-facing payment experience and system-of-record responsibilities explicitly.
- Identify the exact source and transaction state causing a mismatch before changing records.
- Apply approved risk-based handling for trusted and new customers.

**Exceptions and limits:**
- Customer tenure alone is not sufficient evidence to fulfill an unpaid order or delay reconciliation.
- Protect against duplicate charges and duplicate fulfillment; follow payment-provider and finance controls.

**Suggested KPIs:** Payment mismatch rate; Duplicate charge rate; Unpaid fulfillment loss; Resolution time

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #45–#47; source types: user answer; confidence: high. Translated and normalized with payment-control safeguards; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-RET-001 — Manage returns by cause, category, and item condition

**Domain:** `returns` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Return patterns should be investigated fairly, and returned stock should be dispositioned according to its condition and applicable policy.

**Context:** Unusual return rates or deciding whether an item can be resold.

**Decision rules:**
- Separate customer-side causes from product, picking, delivery, and description failures.
- Compare return rates with relevant products or category peers, not a single universal threshold.
- Inspect condition and use an approved resale, markdown, supplier-return, or disposal path.
- Consider a bounded goodwill exception when appropriate and authorized.

**Exceptions and limits:**
- Do not presume fraud or customer abuse from an outlier alone.
- Sealed/opened status does not by itself establish that a product is safe or legally resellable; follow category, hygiene, food-safety, and consumer-protection rules.

**Suggested KPIs:** Return rate by cause/category; Resale recovery value; Repeat complaints; Goodwill cost

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #48–#51 and #58; source types: user answer / AI recommendation; confidence: high. Translated and normalized with policy guardrails; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-ORD-003 — Recover the order when the wrong item is delivered

**Domain:** `order_management` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

When the wrong item is delivered, follow a clear recovery process that resolves the customer's need and handles the incorrect item.

**Context:** Picking or handoff errors result in an item mismatch.

**Decision rules:**
- Confirm the order and item discrepancy.
- Arrange recovery, replacement, refund, or another approved resolution based on customer need and policy.
- Use the case to identify the picking or catalog root cause.

**Exceptions and limits:**
- Do not require return of an item when safety, value, or policy makes recovery inappropriate; use the authorized exception path.

**Suggested KPIs:** Wrong-item rate; Resolution time; Repeat error rate; Customer recovery satisfaction

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #52; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-DEL-001 — Set clear rules for delivery exceptions

**Domain:** `delivery` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Failed delivery, unattended drop-off, and address changes need explicit rules that balance customer convenience, safety, and operating cost.

**Context:** The recipient is unavailable or a delivery instruction changes after dispatch.

**Decision rules:**
- Consider one redelivery attempt when contact fails and the order remains suitable to deliver.
- Offer unattended delivery only with customer consent and a suitable location and proof-of-delivery method.
- Lock address edits after dispatch by default, with an authorized support exception when operationally feasible.

**Exceptions and limits:**
- Do not leave perishable, age-restricted, high-value, or otherwise sensitive items unattended unless policy and the customer explicitly permit it.
- Apply any trust-based exceptions through a documented and fair policy.

**Suggested KPIs:** First-attempt delivery success; Redelivery rate; Loss/claim rate; Address-change cost

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #53–#55 and #70–#74; source types: user answer; confidence: high. Translated and normalized with safety and consent guardrails; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CAT-001 — Define minimum listing data and category-specific schemas

**Domain:** `catalog` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

A product listing needs reliable commercial and product information, with required attributes adapted to the category.

## RI-CAT-002 — Use AI to draft content, with human review for conflicts

**Domain:** `catalog` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

AI can help create or update product content at scale, while conflicting or consequential product facts need a reliable source and review.

**Context:** Generating descriptions, attributes, or updates for a large catalog.

**Decision rules:**
- Ground generated claims in approved product data.
- Route conflicts in identity, size, unit, ingredients, safety, or legal attributes to human review.
- Track edits and the source used for each published field.

**Exceptions and limits:**
- Do not publish invented specifications, health claims, legal statements, or safety information.
- The source's broad “generate all content” principle is a draft direction, not blanket authorization to auto-publish.

**Suggested KPIs:** Content production time; Correction rate; Attribute completeness; Unsupported claim rate

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #58 and #59; source types: user answer; confidence: medium / high. Translated and normalized with factuality guardrails; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-SEARCH-001 — Rank search results by customer relevance and intent

**Domain:** `retail_analytics` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Search should help the customer satisfy the underlying need; relevance, offer quality, stock, and business priorities may all matter.

**Context:** No-result searches, low conversion, or decisions about ranking products.

**Decision rules:**
- Diagnose whether failure comes from unmet product need, availability, price, promotion, or query understanding.
- Use explicit, reviewable ranking factors and adjust weights to the current objective.
- Offer useful alternatives when the exact item is unavailable or no result matches.

**Exceptions and limits:**
- Do not let popularity, margin, or stock override relevance and customer need without an explicit policy.
- Compare search results using consistent exposure and segment definitions.

**Suggested KPIs:** Search success; No-result recovery; Search conversion; Relevance complaints

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #63–#65; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-IDN-002 — Use cautious, consent-aware cross-channel identity

**Domain:** `identity` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

A stable customer identifier can support cross-channel service, but identity resolution must avoid false merges and respect consent.

**Context:** Loyalty, purchase history, and customer recognition across store, web, and app.

**Decision rules:**
- The source model uses a customer ID linked to a loyalty or shopping phone number.
- Track first-time status by channel where useful, separately from enterprise-level new-customer status.
- Merge profiles only when the approved identity policy and evidence support the match.

**Exceptions and limits:**
- A phone number may be shared, changed, or recycled; it is not sufficient proof of identity by itself.
- Do not merge ambiguous profiles without required consent or verification.

**Suggested KPIs:** False merge rate; Identity match rate; Channel-level acquisition; Consent completion

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #66–#68; source type: user answer; confidence: high. Translated and normalized with privacy guardrails; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-005 — Prioritize local markets with evidence of unmet potential

**Domain:** `growth` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

A market with strong potential but underperforming sales may merit targeted eCommerce investment.

**Context:** Selecting areas for delivery expansion, local campaigns, or assortment focus.

**Decision rules:**
- Combine qualified demand, serviceability, customer behavior, competition, and unit economics.
- Prioritize markets where an identifiable gap can be tested and measured.

**Exceptions and limits:**
- Low sales alone do not prove unmet demand; distinguish opportunity from weak product-market fit or poor service.

**Suggested KPIs:** Incremental local revenue; Contribution margin; Qualified demand; Service SLA

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #69; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-OMN-003 — Evaluate channel cannibalization by total business outcome

**Domain:** `omnichannel` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

A shift in sales from store to online should be evaluated by its effect on total customer and business value.

**Context:** Online revenue rises while store revenue declines, or channels compete for the same demand.

**Decision rules:**
- Compare total sales, contribution, service cost, customer retention, and channel role.
- Separate genuinely incremental demand from channel migration where data allows.

**Exceptions and limits:**
- Total revenue alone may hide margin loss, higher fulfillment cost, or weaker customer outcomes.

**Suggested KPIs:** Total contribution; Incremental sales; Channel migration; Customer retention

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rule #70; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-CX-003 — Build a basket from clear needs and ask before material trade-offs

**Domain:** `customer_experience` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

A clearly stated shopping need may be sufficient to suggest a basket, but material changes to the customer's budget or intent require confirmation.

**Context:** Need-based shopping, meal planning, or a basket that exceeds a stated budget.

**Decision rules:**
- Use the stated need, number of people, budget, and relevant constraints to propose suitable products.
- If the basket exceeds the budget only slightly, present the difference transparently; ask before making a meaningful substitution or reducing quantity.

**Exceptions and limits:**
- Ask clarifying questions when allergy, dietary, product suitability, or another material constraint is unknown.
- Do not place an order without the customer's confirmation.

**Suggested KPIs:** Need completion; Basket acceptance; Budget variance; Substitution acceptance

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #71 and #72; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-GRO-006 — Capture freshness preferences and apply a quality gate

**Domain:** `grocery_operations` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Fresh-product selection should reflect customer preferences while maintaining a minimum quality and food-safety standard.

**Context:** Picking produce, chilled goods, or other variable-quality grocery items.

**Decision rules:**
- Capture useful preferences, such as ripeness, at a low-friction point such as checkout.
- Reject items below the approved quality threshold.
- Package and transport products to prevent cross-contamination and preserve required temperature conditions.

**Exceptions and limits:**
- Apply category-specific quality and safety standards; a preference never overrides food safety.
- If a suitable item is unavailable, ask the customer or follow the agreed exception policy.

**Suggested KPIs:** Fresh-item complaint rate; Rejection rate; Preference capture; Food-safety incidents

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #73–#75; source type: user answer; confidence: high. Translated and normalized; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

## RI-FUL-008 — Match picking labor and method to order volume

**Domain:** `fulfillment` · **Evidence:** `user_context_summary` · **Status:** `draft` · **Visibility:** `private`

Picking capacity and method can be adjusted as online volume changes, while protecting service levels and quality.

**Context:** High concurrent online demand or slow store picking.

**Decision rules:**
- Consider a flexible trained workforce, including approved additional shifts or contractors where permitted.
- Consider batch picking when multiple orders can be picked efficiently together.
- Verify order separation, freshness, accuracy, and SLA before dispatch.

**Exceptions and limits:**
- Follow labor, food-safety, access-control, and training requirements.
- Batch picking is not suitable when it increases delay, substitutions, or item-mixing risk.

**Suggested KPIs:** Orders per labor hour; Pick accuracy; Picking time; SLA attainment

**Source note:** Project_X_Knowledge_Base_v1(2).xlsx, Knowledge Base rules #76 and #77; source type: user answer; confidence: high. Translated and normalized with operational safeguards; owner review pending · **Version:** 1 · **Updated:** 2026-12-12

