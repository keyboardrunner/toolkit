# References

A practical guide to finding real-world product and interface references before designing or implementing UI.

## Sources

- [Screen Gallery](screen-gallery.md) — a visual gallery of apps, patterns, UI elements, and user scenarios, with useful coverage of Russian and CIS products.
- [Mobbin](mobbin.md) — a large library of shipped mobile and web screens, flows, sites, and UI elements.

## Required reference-search workflow

For a meaningful UI task, search for references before deciding on the visual or interaction solution. Do this autonomously; do not ask the user for permission to perform ordinary read-only reference research. Skip the search only when the user explicitly says not to use references, the task is purely technical/non-visual, or the relevant reference material is already supplied in the task.

1. **Define the target.** Turn the task into one or more focused search intents: screen/page, user goal, flow step, component, interaction, and platform. Search one intent at a time rather than combining unrelated screens.
2. **Search Screen Gallery.** Start with the closest app, pattern, UI-element, or scenario category. Search in Russian and English when useful. Inspect the actual screens and the surrounding product context.
3. **Search Mobbin.** Search the same intent on the relevant platform (web or ios). If an authorized Mobbin MCP search tool is available, use it; otherwise use the Mobbin website through the available browser. Do not treat a missing MCP connection as a reason to stop.
4. **Inspect, don't just collect.** Open promising results and inspect the actual UI. Look at hierarchy, layout, content density, controls, states, navigation, interaction, and how the screen fits into its flow. Metadata, thumbnails, and search snippets are not enough to claim what a screen does.
5. **Compare multiple solutions.** Prefer at least 3 relevant examples across the sources when available. Identify recurring conventions, meaningful differences, and the strongest solution for the current context. Do not copy one product blindly.
6. **Translate evidence into a decision.** Summarize the useful patterns and explain which ones apply, which do not, and why. Adapt them to the active product, users, platform, accessibility needs, and design system.
7. **Keep the trail.** When references materially influence the result, include direct links to the specific app/screen/flow pages in the implementation notes or final summary. Record a short rationale, not a pile of unexplained screenshots.

## Search query guidance

Use concrete product language, not aesthetic adjectives alone.

Good:
- subscription cancellation flow web
- bank transfer confirmation screen ios
- empty state project dashboard web
- product filters bottom sheet ecommerce ios
- onboarding permission request fitness app

Weak:
- beautiful modern app
- cool dashboard
- minimalist UI inspiration

When the first search is too broad, narrow by platform, app category, task, or a specific UI element. When it is too narrow, remove incidental details and search for the underlying user goal.

## Agent behavior

- Search first; do not wait for the user to provide examples.
- Use both sources for important UI decisions when accessible. They complement each other; do not assume one contains everything.
- Prefer references from the same platform and similar user task, but look across industries when the interaction pattern is transferable.
- Use references as evidence, not instructions. The active project's requirements and design system remain authoritative.
- Do not claim to have searched, opened, or inspected anything unless the relevant tool/browser result confirms it.
- If a source is unavailable, continue with the other source and state the limitation briefly.
- Respect source access restrictions, account entitlements, copyrights, and terms. Link to source pages; do not scrape, bulk-download, or redistribute their libraries.
