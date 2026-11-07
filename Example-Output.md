# Example output: a real module, cold

This page is the **unedited, real output** of MageWiki-AI scanning
[`Ordo_Automation`](https://github.com/michalper/ordo) — a large,
actively-developed third-party Magento 2 module (marketing automation + B2B,
~1,500 classes, ~70 database tables) that MageWiki-AI had never seen before
this scan. Nothing below was hand-written or edited; it's the AI-synthesized
`README` tab exactly as the tool produced it, trimmed only where noted (the
real page shows everything, grouped and collapsible — see the screenshots in
the main [README](https://github.com/michalper/magewiki#readme)).

Every fact below — class names, event names, config paths, dependency names —
came from parsing the module's own `composer.json`, `di.xml`, `events.xml`,
`webapi.xml`, `system.xml`, and PHP source, **not** from the AI. The AI only
writes the prose around those facts and decides what's worth flagging as a
risk. See `CLAUDE.md`'s "AI analysis and the README-in-the-database model"
for why that split exists.

## Overview

> Ordo_Automation is a large marketing-automation and B2B module for Magento
> Open Source. It combines a configurable campaign engine with multi-channel
> messaging (email, SMS, WhatsApp, push, webhooks) and B2B workflows such as
> credit limits, order approval and offers.

## Features (12 of 40 generated)

Every feature below cites the exact class that implements it — generated,
not looked up by a human:

- **Campaign dispatch engine**: Matches triggers to enabled, website-scoped campaigns, evaluates AND/OR conditions, runs ordered actions, and supports A/B splits and delayed steps persisted for cron resumption. _(source: `Ordo\Automation\Model\CampaignDispatcher`)_
- **Asynchronous campaign dispatch queue**: Observers publish trigger events to a message queue. A consumer runs the dispatch and writes failed messages to a dead-letter table. _(source: `Ordo\Automation\Model\Queue\CampaignDispatchConsumer`)_
- **SMS campaign action**: Sends SMS through a swappable provider (Twilio by default) with consent and opt-out handling and a message log. _(source: `Ordo\Automation\Model\Campaign\Action\SendSms`)_
- **Web Push notifications**: Sends VAPID-signed, encrypted Web Push messages to each customer subscription, with SSRF-protected endpoints and per-subscription retry. _(source: `Ordo\Automation\Model\Campaign\Action\SendPush`)_
- **Inbound webhook receiver**: Verifies the X-Ordo-Signature HMAC and queues the payload for the `webhook_received` campaign trigger. _(source: `Ordo\Automation\Controller\Webhook\Receive`)_
- **Order approval hold**: Holds orders above a customer's spend limit in a pending-approval status and emails approve/reject links. _(source: `Ordo\Automation\Observer\HoldOrderForApproval`)_
- **Token-based approval decisions**: Approves or rejects held orders via a single-use token, with rate limiting and atomic claim. Available to email links and REST. _(source: `Ordo\Automation\Model\OrderApprovalManagement`)_
- **Credit limit enforcement**: A before-plugin on `placeOrder` blocks checkout for logged-in customers at or above 100% of their credit limit, when enabled. _(source: `Ordo\Automation\Plugin\Quote\BlockOverLimitCheckout`)_
- **RFM and CLV analytics**: Computes RFM percentiles and projected CLV, precomputed nightly for use in conditions, segments and reports. _(source: `Ordo\Automation\Model\Rfm\RfmCalculator`)_
- **Consent management**: Per-channel and per-topic consent registry with an audit log. Promotional topics default to opt-in required. _(source: `Ordo\Automation\Model\ConsentManager`)_
- **GDPR erase and export**: Admin tools to export or hard-delete a customer's module data across the customer_id-keyed tables. _(source: `Ordo\Automation\Model\Gdpr\CustomerDataEraser`)_
- **AI agent quote API**: An anonymous REST endpoint prices a SKU basket via a transient quote. An API-key plugin handles authentication and rate limiting. _(source: `Ordo\Automation\Model\AiAgent\AiAgentQuoteManagement`)_

...and 28 more (reorder-cycle detection, free gifts, referrals, ad audience
sync, product feeds, anomaly alerts, A/B testing, retry queues, and more) in
the live page.

## Integrations (all 11)

- **Twilio**: SMS sending via the Twilio SDK with a Restricted API Key. Delivery-status and reply webhooks are verified with X-Twilio-Signature.
- **Meta WhatsApp Cloud API**: Template submission, status polling and template message sending through the Graph API, plus signed inbound webhooks.
- **SendGrid Event Webhook**: Verifies ECDSA signatures and maps delivery, bounce, open, click and unsubscribe events to the message log and consent.
- **Web Push services**: Sends VAPID-authenticated encrypted push messages to browser push endpoints such as FCM.
- **Google Ads Customer Match**: Uploads hashed emails via the Google Ads REST API with OAuth refresh-token exchange.
- **Meta Custom Audiences**: Creates and replaces custom audience members via the Marketing API.
- **Ollama (self-hosted LLM)**: Generates campaign content through a configurable Ollama base URL.
- **ERP/CRM/PIM systems**: Receives HMAC-signed outbound webhooks and sends signed inbound webhooks that trigger campaigns.
- **Google Merchant Center and Meta Catalog feeds**: Public cached product feeds consumed by Google Merchant Center and Meta Commerce Manager.
- **External RSS feeds**: Fetches admin-configured RSS feeds into a cache, with SSRF protection.
- **AI shopping agents**: Exposes a `/.well-known/ai-plugin.json` manifest and an AI product feed for external AI agents.

## Tags

`checkout` `customer` `marketing` `b2b` `cron` `api` `admin-tools` `analytics` `security` `catalog`

## Configuration (90 fields, parsed from `system.xml`)

Not guessed — every path and label below is parsed directly from the
module's real `system.xml`, grouped by section → group (the live page
renders this as collapsible pill groups, not a flat list):

- **`ordo_automation`**: reorder, abandoned_cart, browse_abandonment, referral, price_watch, review_request, offer, free_gift, lifecycle, anomaly_alerts
- **`ordo_b2b`**: credit_limit, order_approval, sales_rep, lead_routing
- **`ordo_scoring`**: lead_scoring, clv, attribution, ab_test
- **`ordo_channels`**: email, sms, whatsapp, push, webhook, quiet_hours, frequency_cap, message_log
- **`ordo_tracking`**: tracking, ai
- **`ordo_integrations`**: ad_audience_sync, shopping_feed, meta_catalog_feed, ai_agent

Example of one actual leaf, verbatim: `ordo_channels/sms/twilio_api_key_secret` —
"Twilio API Key Secret".

## Risks (all 14, AI-written, anti-hallucination rules applied)

> No results means "not found" — if the parsed facts don't support a claim,
> the model is instructed to say so rather than guess. "Enabled state and
> setup version are unknown" below is a real example of that, not an error.

- **HIGH** The order approve/reject REST endpoints and email links are anonymous and authorized only by a possession token in the URL, with token+IP rate limiting as the sole brute-force defense. The same token appears in decision links.
- **HIGH** The free-gift cart endpoints skip the ownership check for anonymous callers, so any guest can read or modify a cart by integer cartId. The ACL is 'self', and the code comments call this intentional for guest checkout. Gift items are added at zero price, so slot or eligibility bugs give away products.
- **HIGH** The anonymous AI-agent quote endpoint relies entirely on a before-plugin for API-key authentication and rate limiting. If the plugin is not registered for the webapi_rest area, the endpoint is open. Rate limiting is cache-based and non-atomic.
- **MEDIUM** Several public, unauthenticated endpoints disable CSRF validation or rely on signature or ownership checks only (tracking events, poll, survey response, notification dismiss, SMS/WhatsApp/email webhooks, inbound webhook). Visitor IDs are client-supplied, so ownership checks are the only access control for visitor-targeted data.
- **MEDIUM** The module stores or handles many secrets (Twilio, WhatsApp, Google Ads, Meta, SendGrid, webhook HMAC secrets, VAPID private key). The generate-VAPID command and the API-key generate command print live credentials to stdout.
- **MEDIUM** Web Push crypto (RFC 8291/8188, DER/ECDSA handling) is hand-rolled rather than using a vetted library, and the unit tests shadow global openssl functions. SSRF defenses (endpoint validation, DNS pinning) are also security-critical, and correctness cannot be verified from the facts given.
- **MEDIUM** The Flow canvas template and block emit admin-authored JSON into an inline script with @noEscape. They rely on JSON_HEX flags to avoid script-injection. Content block snippets are output unescaped by design, so lower-privileged editors would create stored XSS.
- **MEDIUM** Promotional consent defaults to not consented while channel-level and account-update consent default to consented. Any send path that bypasses ConsentManager, or an operator misunderstanding of this split, creates GDPR/ePrivacy exposure. Some cron sends use a missing-consent default of true.
- **MEDIUM** The GDPR table list is maintained by hand and has gone stale before. A table with a customer_id column that is missing from CustomerDataTableProvider is silently skipped by export and erase. Erase is an irreversible hard delete with no transaction.
- **MEDIUM** Claim-before-send patterns for reminders and several crons use MySQL GET_LOCK and claim rows. A crash between claim and send can suppress a message, and the locking is MySQL-specific. Several non-atomic read-then-write paths (self-extension count, referral code uniqueness) could race.
- **MEDIUM** The cheapest-item-free discount action is noted in its own file as not verified against a live checkout, and it identifies items by SKU, which could misidentify lines sharing a SKU.
- **LOW** Several state-changing admin actions are GET-accessible: ReorderCycle RecalculateNow, ProductFeed RefreshNow, and the draft NewAction that saves a draft. Feed refresh and recalculation run synchronously in the admin request and can be slow on large stores.
- **LOW** Admin controllers show raw exception messages in error messages, and the RefreshRss and TestConnection controllers make live outbound calls from the admin request. Catch-all error swallowing (for example in EvaluateCustomerScoreRules on every customer save) hides failures.
- **LOW** The module requires PHP 8.3 or later (typed class constants). It has a very large surface (about 70 tables, many crons, queues and observers on core events such as sales_order_place_after and customer_save_after), so install, upgrade and performance impact are significant. Enabled state and setup version are unknown.

## For PMs

> Ordo Automation is an all-in-one marketing automation and B2B toolkit for a
> Magento store. Merchants build campaigns that react to customer behavior
> such as registering, ordering, abandoning a cart, browsing, price drops or
> restocks. Campaigns reach customers by email, SMS, WhatsApp, browser push,
> on-site popups and notifications, or by signaling other business systems.
>
> B2B teams get reorder reminders, offers with expiry dates that customers
> can extend themselves, credit limit warnings with an optional checkout
> block, spend-limit order approval with email decisions and escalation,
> lead scoring, sales rep assignment and a weekly rep digest. Several
> features send messages through third-party providers (Twilio, Meta
> WhatsApp, SendGrid, push services, Google Ads, Meta Ads), so provider
> accounts, consent compliance and credential handling need attention.
> Whether it is currently enabled is not known.

No class names, no file paths — same facts, written for a reader who doesn't
touch code. This is the `audience=pm` mode; `audience=dev` (used everywhere
else on this page) adds classes, events, and config paths back in.

## For developers

> Ordo_Automation (`michalper/ordo`) declares a module sequence of
> Magento_Sales, Magento_Quote, Magento_Customer, Magento_Email and
> Magento_SalesRule. It requires PHP 8.3 or later and the `twilio/sdk`
> package.
>
> Core flow: observers publish to the `ordo.automation.campaign.dispatch`
> queue through `CampaignDispatchPublisher`. `CampaignDispatchConsumer`
> calls `CampaignDispatcher::dispatch()`, which loads cached, website-scoped
> campaigns, evaluates `ConditionPool` conditions through
> `ConditionGroupEvaluator`, and runs `ActionPool` actions. Split
> pseudo-actions and `delay_minutes` steps are handled in the dispatcher;
> delayed steps are stored in `ordo_campaign_scheduled_action` and resumed
> by the `RunScheduledCampaignActions` cron.
>
> REST (`webapi.xml`) covers CRUD for campaigns, triggers, conditions,
> actions, offers and free-gift offers/tiers/products. Anonymous routes are
> `POST /V1/ordo/order-approvals/:token/approve` and `/reject`, and
> `POST /V1/ordo/ai-agent/quote`.

## Plugins (3 of 3) and Observers (3 of 19)

Parsed straight from `di.xml`/`events.xml` — never AI-guessed:

| Plugin | Intercepts | Class |
|---|---|---|
| `ordo_automation_email_message_id` | `Magento\Framework\Mail\EmailMessageInterfaceFactory` | `Ordo\Automation\Plugin\Email\EmailMessageMessageIdPlugin` |
| `ordo_automation_snapshot_email_template_version` | `Magento\Email\Model\ResourceModel\Template` | `Ordo\Automation\Plugin\Email\SnapshotEmailTemplateVersion` |
| `ordo_automation_block_over_limit_checkout` | `Magento\Quote\Api\CartManagementInterface` | `Ordo\Automation\Plugin\Quote\BlockOverLimitCheckout` |

| Observer | Listens for | Class |
|---|---|---|
| `ordo_automation_hold_order_for_approval` | `sales_order_place_after` | `Ordo\Automation\Observer\HoldOrderForApproval` |
| `ordo_automation_evaluate_customer_score_rules` | `customer_save_after` | `Ordo\Automation\Observer\EvaluateCustomerScoreRules` |
| `ordo_automation_trim_excess_free_gifts` | `sales_quote_collect_totals_after` | `Ordo\Automation\Observer\TrimExcessFreeGifts` |

## Quality findings (parser-only — zero AI involved)

Separate from everything above: PHPStan/PHPMD/phpcs/php-compat run against
the real code via a dedicated `php-analyzer` sidecar, plus CVE and
hardcoded-secret scanners. No LLM call, no cost, same every run:

| Check | Count |
|---|---|
| PHPStan errors | 911 |
| PHPMD issues | 129 |
| PHP-compat issues | 15 |
| Known CVEs (dependencies) | 4 |
| Hardcoded secrets | 3 |
| Outdated dependencies | 2 |

---
_Generated by `anthropic/claude-sonnet-5-5` · prompt `module_synthesis_v1` ·
last analyzed 2026-11-07. See it live by running the project yourself — the
[README](https://github.com/michalper/magewiki#readme)'s Quickstart gets you
from `git clone` to this exact page in four commands._
