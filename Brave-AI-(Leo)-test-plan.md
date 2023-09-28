# Brave Leo AI Chat test plan

## Out-of-scope:
1. quality of suggested questions (the ones following `Summarize this page`)
1. quality of responses
1. quality of page-content summarizations
1. performance (specific metrics)

## In-scope:
1. `brave://settings/leo-assistant`
   * default prefs
   * custom prefs
1. `Dark` and `Light` mode support
1. sidebar integration
   * (input) focus
   * retains tab selection
   * retains content
   * retains viewport/scroll position
1. onboarding/opt-in process
1. responds appropriately to specific question types:
   * initial answers
   * follow-up responses
      * no so-called "hallucinations"
1. error conditions
   * rate-limited
   * network disconnected
   * Leo-service endpoint unreachable
1. per-tab conversation context (not shared)
1. `Erase conversation history`
1. `Disconnect`/`Start new conversation`
1. feedback form
   * ping team to ensure data was sent
1. various Premium-upsell dialogs (be sure to list/check all instances)
1. general performance ("feels snappy")
   * user-text input
   * response chunking
   * tab switching
1. accessibility
   * tooltips/titletips
   * keyboard navigation
     * `spacebar`
     * `tab`
     * `return/enter`
1. usability
1. stability
   * Brave should not hang or crash when using Leo (or when it's enabled, post opt-in flow, but not "active")
1. P3A?
1. make sure privacy is well-explained
1. license in `brave://credits/`
1. do a branding sweep/ask for Design review
1. all `QA/Yes` issues with the relevant milestone


---

## Standard features:
* has rate limiting
* single LLM llama engine
* Premium-upsell entrypoints
   * URL bar
   * rate-limit hit condition

## Premium features:
* higher rate limiting
* LLM engine choice (open-source llama or Claude, from Anthropic)
* feedback form
   * upsell to Premium

## `account.bravesoftware.com` integration
* Purchase Leo AI Chat subscription
* Cancel Leo AI Chat subscription
* Refund Leo AI Chat subscription
* Renew Leo AI Chat subscription
