# Sample tweak

A tweak changes how JobTread looks or behaves in your browser, without
touching your data. This one asks "Is this ready for the customer?" before
any Send button runs.

`confirm-before-send.tweak.json` uses the Tweak Engine's format: a list of
**actions** (11 allowed verbs: `hide`, `show`, `addClass`, `removeClass`,
`setStyle`, `setText`, `moveBefore`, `moveAfter`, `sortChildren`, `onEvent`,
`confirmBeforeAction`) plus optional CSS that's scoped so it can't leak
outside the tweak. No scripts, no network calls: a tweak can only rearrange
and restyle what's already on the page.

**It catches every button whose text contains "Send"**, including job
messages and "Resend". That's deliberate for a first tweak; narrow the
`match` text (for example "Send to customer") if it gets in the way.

**Selectors are the fragile part.** JobTread's page changes over time. The
`button` + `match: "Send"` pair here finds buttons by their text, which
survives redesigns better than class names. To pick an element on the page
yourself, use the Tweak Builder's picker.

It passes the Tweak Engine's validator (checked Dec 2026). Try it on a test
job before you share it.

## Running it

Tweaks run in the JT Power Tools extension (Pro plan and up). Import the file
in the extension's Tweaks tab, or ask your AI to propose it with `jt_tweaks`
so an admin can push it to the whole team.
