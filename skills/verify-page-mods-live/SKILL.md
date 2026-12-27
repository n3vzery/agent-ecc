---
name: verify-page-mods-live
description: Verify userscripts, filters, and injected CSS against the live DOM and the target tool syntax before delivering.
---


# Verify page mods live

Userscripts, adblock filters, and injected CSS fail silently against a DOM you remembered instead of sampled. The user is not the test loop.

## Sample the live page first

- Open the target page in the live browser before writing any selector, class name, or data field reference.
- Read the rendered DOM for the exact elements the mod must touch and copy their real attributes from that sample.
- Treat remembered class names, hashed utility classes, and guessed element ids as unusable until the live sample confirms them.
- Sample more than one shape of the target content, such as a plain post and a card-only post, because fields present in one shape may be absent in another.
- Ask the user for a DOM sample only after a live attempt fails to read the page, and say plainly which part could not be read.

## Confirm the syntax dialect

- Name the exact tool that will run the mod, such as uBlock Origin, AdGuard, or Tampermonkey, before writing a single rule.
- Check the current syntax for that tool from its own documentation, because dialects differ in ways that silently disable a rule. A style rule written in one dialect does nothing in another.
- Verify every filter operator, pseudo-class, and userscript metadata field against the target tool rather than a similar one.

## Build narrow

- Anchor each selector to the smallest stable element that contains the target, never to a page-wide container.
- Prefer stable attributes such as roles, test ids, and semantic tags over hashed or generated class names.
- Avoid overriding page-wide CSS variables on the root element, since one variable usually feeds several columns and fixing one side breaks the other.
- Give the mod a fallback path for content shapes that lack the primary field, and make the fallback do nothing rather than guess.
- In a virtualized feed, a cosmetic hide leaves an empty gap. Ship node removal plus coordinate and list-height compensation in the first version.

## Cover every surface the user named

- List each surface the order names, such as an old interface version beside the current one, a mobile layout beside desktop, or logged out beside logged in, before writing the mod.
- Sample the live DOM on each named surface separately, because an old version usually carries different containers and class names.
- Test the exact delivered text on each named surface and report the result per surface, never as one blanket compatibility claim.
- Say plainly which named surface could not be reached or tested, and label compatibility with it as unverified.

## Test before delivering

- Apply the exact text you are about to deliver to the live page yourself and observe the result before sending it.
- Check both directions: the wanted change happened, and neighbouring layout, links, and controls still behave normally.
- Reload the page once after applying the mod, because single-page apps re-render and can drop or duplicate injected changes.
- Fix and retest in the same session when the first attempt fails, instead of handing the user a new untested version to try.
- Deliver one tested version with the tool it targets named, keep the previous working version intact, and say how to revert.
- Prefer the site or tool native setting when one exists, and confirm in code or settings that it exists before writing a mod around it. If the setting does not exist, that is a feature request to file, not a reason to stop.
