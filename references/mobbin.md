# Mobbin

**Website:** https://mobbin.com/

Mobbin is a reference library for shipped mobile and web product interfaces. It includes app and website screens, user flows, and UI elements, making it useful for studying how established products handle specific tasks.

## What to use it for

- Finding comparable screens for a specific user goal.
- Studying complete flows rather than isolated screens.
- Comparing interaction and layout conventions across products.
- Finding web references as well as mobile app references.
- Exploring UI elements and product patterns across industries.

## How agents should search

1. Convert the request into one focused intent: for example, a checkout screen, account recovery flow, or dashboard empty state.
2. Select the matching platform where possible (web or ios).
3. Search with concrete language describing the screen and app category when relevant. Avoid vague style-only terms.
4. Open the strongest results and inspect the actual screen images. For flows, inspect the sequence and understand how each step connects.
5. Compare several products instead of treating the first result as the default answer.
6. Save the canonical Mobbin URL for each reference used.

## Mobbin MCP

If a Mobbin MCP integration is available in the agent's environment, use its screen-search capability for reference discovery. For example, a tool equivalent to search_screens can search by natural-language intent and platform. Use deeper/semantic search for nuanced requests when supported.

When using an MCP search:
- Include the app category in the query when it helps disambiguate the screen.
- Search one screen or intent per call.
- Inspect returned image previews before describing a result; do not infer screen contents from metadata alone.
- Use each result's canonical Mobbin page URL when citing it.
- If the user asks to place or save reference images into another artifact, use the source's supported high-resolution export/download workflow and respect its access rules.

If the MCP is not connected or its search tool is unavailable, open Mobbin in the available browser and search there. If Mobbin itself is inaccessible, continue with Screen Gallery and report the limitation. Never pretend that an MCP tool or account entitlement is available.

## Search query examples

- banking app transfer confirmation screen
- web SaaS analytics dashboard empty state
- ecommerce product listing filters
- subscription cancellation flow
- ios fitness activity detail screen
- web app invite team members flow

## Limitations and cautions

- Access to some content or MCP functionality may depend on the user's Mobbin plan and connection.
- Search results are evidence for design exploration, not proof of usability or business impact.
- Do not clone a product or copy its distinctive branding. Extract the underlying interaction pattern and adapt it to the active product.
- Respect Mobbin's terms and content restrictions. Link to source pages rather than redistributing its library.
