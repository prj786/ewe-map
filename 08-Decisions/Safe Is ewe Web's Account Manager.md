---
tags:
  - ewe-map
  - decisions
title: Safe Is ewe Web's Account Manager
up: "[[Decision Index]]"
---

# Safe is ewe Web's account manager (106)

**Decided 2026-12-29** (owner: "now its not really working as password manager, like 1password for
me. i mean imagine you have auth with google for some page. 1password asks me use it. we have no
that. i think safe has lack of web integration … we can make safe work in ewe web. as primary
account manager. you can go as far as we can"). **Released 2026-12-29**: ewe Safe **0.7.0-beta**
(ewe-safe#29, merge `3ee1d91`) and ewe Web **0.3.0-beta** (ewe-web#6, merge `f4808af`);
`[ewe]` publish run 52496086785.

## What was decided

1. **A login can go through another account.** The new item field `sign_in_with` (Google, Apple,
   Microsoft, GitHub, …) names the provider, next to the username of the account; the password may
   be empty. It is a field **added** to the protocol, nothing renamed ([[Contracts and Public API]]).
2. **ewe Web offers it and notices it.** Signing in through a provider asks "Remember that you sign
   in with Google?"; the next time Safe's list has "Sign in with Google · you@…". Picking it presses
   **the site's own button**, and in Google's or Microsoft's account chooser that account. ewe Web
   reads no provider's password and presses nothing the person did not pick.
3. **Passkeys are Safe's to offer, Firefox's to keep doing.** `navigator.credentials` asks Safe
   first on a secure page that is not inside another site's; "Another device", a security key and
   any site Safe has nothing for go to Firefox's own WebAuthn, unchanged.
4. **The browser holds no secret it does not need.** The sidebar's panel copies through Safe's own
   `copy` (past the clipboard history, cleared later). A card is filled only on https and after
   Safe's own confirmation.
5. **The guards stay** ([[Safe in the Browser — guards, not a page click]]): the origin comes from
   the frame's principal, never from the page; a click counts after half a second and a move of the
   pointer; only the page in view can ask.

## What it does not do

- **Not tried on the real Google, Apple or Microsoft pages** (it needs somebody's account). Their
  account choosers may change; then the person picks the account by hand.
- The 1Password import reads "sign in with" when the export carries it; that shape is undocumented
  and was not checked against a real export.
- No passkey made in Firefox or on a phone moves into Safe.

## Related

- [[ewe-safe]] · [[ewe-web]] · [[RFC-008 — ewe Safe]] · [[Browser Passwords — Safe only]]
