# reactions-views: missing test coverage

Tracked gaps identified during code review. Work through these one by one.

---

## ~~1. `sendReaction` silently ignores unknown shortnames~~ ✓ Done

**Source:** `utils.js:69–71`

`sendReaction` now calls `log.error` when shortname conversion fails. Test added: "logs an error and sends nothing when given an unknown shortname".

---

## 2. Tooltip with 3+ reactors — "N others" branch never exercised

**Source:** `utils.js:163–168`

`getReactorNames` formats as `"Alice, Bob and 3 others"` when there are more than 2 reactors. All existing tooltip tests use exactly 1 or 2 reactors. Needs a test with 3+ reactors in both 1:1 and MUC contexts asserting the formatted string and correct remainder count.

---

## 3. Restricted reactions (`allowed_reactions`) — picker filtering untested

**Source:** `utils.js:176–211`, `templates/reaction-picker.js:10–14`

`registerRestrictedReactionsHandler` populates `chatbox.allowed_reactions` from an incoming disco#info IQ stanza. The template then filters `popular_reactions` down to the allowed set. Neither the handler nor the resulting picker filtering has any test. Should verify:

- Incoming disco#info IQ with `#restricted` and `<allow>` entries sets `chatbox.allowed_reactions` correctly.
- The picker only renders the allowed buttons, not the full popular list.

---

## 4. The `reacted` CSS class on reaction buttons is never asserted

**Source:** `reactions.js:63`

The button gets `class="chat-msg__reaction reacted"` when the logged-in user has reacted. No test asserts the `reacted` class is present after reacting, nor that it is absent before. This is the primary visual affordance for "you already reacted".

---

## 5. Incoming reaction referencing an unknown message ID

No test covers what happens when a reaction stanza's `id` attribute does not match any message in the collection. Should confirm the stanza is silently ignored: no error thrown, no phantom message created, model state unchanged.

---

## 6. MUC: receiving an empty reaction stanza (retraction) is untested

The 1:1 suite tests receiving an empty `<reactions/>` element to remove all reactions. The MUC suite has no equivalent. Since MUC uses full JIDs as keys (`room/nick`) rather than bare JIDs, this code path needs an explicit test confirming that a MUC participant's empty `<reactions/>` removes only their entry without touching other participants' reactions.

---

## 7. Reaction picker closes on outside click

**Source:** `reaction-picker.js:39–46`

A `document` click listener calls `close()` when the click target is outside the element. No test opens the picker and then simulates a click elsewhere to verify it closes. The `close()` no-op guard (`if (!this.opened) return`) is also untested.

---

## 8. MUC: clicking own reaction button removes it (via rendered button)

The 1:1 suite has "clicking your own reaction button removes it" (line 185). The MUC suite has no equivalent — all MUC removal goes through the picker or incoming stanzas. Since `i_reacted` detection uses the full `room/nick` JID in a MUC, the click-to-remove path in a MUC context is a distinct untested code path.
