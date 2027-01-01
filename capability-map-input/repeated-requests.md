# Capability Map input: repeated requests (R1 to R5)

Participant input for Deliverable 1 (charter §4) and for the Gap Analysis. It is not a claim on either deliverable. It names no implementation. It carries the rows of #16 in the form the other inputs use.

## 1. Why a separate section

Agents lose answers. A timeout, a dropped connection or a restart leaves an agent with an order it sent and no reply, and the natural next step is to send the order again. Whether that repeats the first answer, buys a second time or is refused depends on rules that sit under checkout, payment and post-purchase alike, so they don't belong to one of those stages.

Every protocol below answers part of this. The answers differ, and an agent that has learned one of them can do the wrong thing at the next store.

## 2. Rows

Flags: ● covered by a named field or section, ◐ partly (named below), ○ not found in the pinned sources. MPP is included because the group looked at it in September. Visa TAP and Mastercard VI are not scored, because they speak about who acts and with what authority, and these rows are about the order that follows. If their maintainers see it differently, I will add the columns.

| Row | Capability | UCP | ACP | AP2 | x402 | MPP |
|---|---|---|---|---|---|---|
| R1 | **A repeat is answered by name.** Finished (the first answer again), still running (wait), or this key was used for something else (stop) | ◐ the first answer, or `409` for another payload ([keys][u-req]). Nothing for a first request that has not answered yet. The JSON-RPC code `-32000` stands for five different refusals ([errors][u-err]) | ● `Idempotent-Replayed`, `409 idempotency_in_flight`, `422 idempotency_conflict` ([§6.3][a-replay], [§6.4][a-err]). Delegate authentication still uses `409` for the changed request ([§7][a-auth]) | ○ no request key, and none of the four general receipt errors says "already used" ([errors][p-err]) | ◐ the cached answer, or `409` for another payload ([payment-identifier][x-idem]). Nothing for "still running" | ◐ core has the first answer again ([core][m-idem]) and does not speak about the other two. One method has all three ([NEAR Intents session][m-near]) |
| R2 | **What counts as the same request**, stated so that the agent knows before it sends again | ● for REST: the SHA-256 of the raw body ([matching][u-match]). ◐ over MCP, see §4 | ● the same JSON, with rules for `null`, numbers and arrays ([§6.2][a-eq]). Over MCP the `payload` is the body ([binding][a-mcp]) | ◐ a mandate is named by its hash ([receipt][p-receipt]). When two mandates "overlap" is not defined | ◐ a fingerprint of the request, but the list of what goes into it is given as examples, so two servers can differ ([binding][x-bind]) | ◐ a challenge can fix the body by `digest` ([core][m-dig]). Core does not say what happens to a used key with another body |
| R3 | **How long the answering side remembers**, stated where the agent can read it | ◐ at least 24 hours, 48 recommended ([keys][u-req]). No field for the store's own value | ◐ at least 24 hours; after that a used key counts as a new request, with no error ([§6.6][a-keep]). No field | ○ | ○ not in the extension text | ◐ a minimum in some methods ([card charge][m-card], [NEAR Intents session][m-near]), none in core. No field |
| R4 | **Outcome unknown.** The request went out, no answer came back, and the agent has to find out before it does anything that could have a second effect | ◐ for Complete Checkout, an order of steps: ask Get Checkout first, then send the identical request with the same key, never with a new one ([lost answer][u-lost]) | ◐ the session can be read again ([§2][a-get]), but no text says to do that first. After a 5xx the same key runs again ([§6.5][a-5xx]) | ◐ fails closed: no further mandate until a receipt has rejected the last one ([spec][p-one]). No way to ask again for a receipt that got lost | ◐ a name for it, `settlement_pending`, with the transaction to look up ([v2 §9][x-pending]). That is an answer that did arrive. For a lost one, sending again under the same payment identifier is what a scheme text points to ([batch settlement][x-lost]); see also §5 | ◐ says that a `403` leaves the payment open ([core][m-403]). A used challenge is answered with `402`, a fresh challenge and `invalid-challenge` ([status codes][m-status]); an agent that reads only the status sees a new bill |
| R5 | **A refusal that can be shown later.** The side that refuses leaves something the agent can hand to a third party | ◐ signing an error response is optional ([signatures][u-sign]) | ○ | ● a signed receipt for a rejection too, with the hash of what was rejected and an error code ([receipt][p-receipt]) | ○ the signed receipt exists only for success ([offer and receipt][x-rec]) | ○ no receipt on an error ([core][m-rec]) |

What the unresolved entry behind R4 should carry was worked out on #16 with fed8eb-arch and minia2auk: the key, the checkout or attempt it belongs to, a digest of the effect that was expected when the attempt was made, whether the state was observed or only inferred, when it was observed, how far back the answering side remembers and, kept apart from the outcome, whether the agent's authority still stood.

Four of these have to be exact if the list is used as a checklist. The first three are minia2auk's (#16 and #17), the fourth is fed8eb-arch's (#17):

- **The expected effect, not all the terms.** It is written once, when the attempt is made, and not changed afterwards: the scheme or rail, the token contract or mint, the destination, the amount relation (`exact` or `minimum`) and the amount in base units, the chain or network, the payer, and the finality the rail requires. Its digest stands on the attempt, in the unresolved entry and on each piece of evidence. A digest of all the terms is too wide. A changed note or shipping text would turn the outcome into unknown although the payment in question is the same, and without a copy of the old order nobody could compute the digest again. When a field that matters is changed later, the digests differ and the outcome is unknown. An old attempt is never judged by new terms.
- **`exact` or `minimum` is a field of that record, and its digest covers it.** A reader that assumes `exact` takes a deliberate overpayment for an error, and a reader that only looks for some transfer accepts one unit too little.
- **One id in three records, and two windows.** The checkout id beside the key is the same id that the refusal and the evidence name. Without it, an agent that starts again in a new process cannot tell which attempt was refused. How far back the store remembers (R3) is one window. How far back the source of the evidence can still answer is another. A source that no longer holds an old transaction, or was asked only for recent ones, returns nothing, and that is not absence. So the entry also names who answered, at which commitment level and at which block height. If another source disagrees later, the outcome is unknown and not settled.
- **One transfer settles one order.** Two open orders can expect the same payment, and then one transfer fits both. That it fits does not say which of them it was for. So the entry also names what ties the transfer to the order, for example a memo the payer signed, and the transfer itself by rail, network, transaction and its place in that transaction. Without such a tie the outcome is unknown for both. What is kept names the order by its checkout and by the digest of its expected effect, so a checkout that later expects another amount does not take the old transfer with it. A transfer that was already kept for one order is not moved by a later claim: somebody has to look at it first.

On #17 fed8eb-arch added two more: who has to settle the open entry and by when, and, once nothing is left that the agent may read, that the open question was handed to the buyer and arrived there. The deadline names a duty. When it passes, the outcome is as unknown as before, and nobody is allowed to send again because of it.

**A made-up example of the hand-over (fed8eb-arch on #17).** An order has no answer, and agent A has to settle it by 10:15. At 10:20 A is gone. At 10:25 agent B takes over the asking and has to look again by 10:40. At 10:31 the approval runs out, and the order is still open. The hand-over moves the duty and nothing else. The order has been overdue since 10:15, not since 10:25, and its key and its terms are the ones that were sent. B reads only what B itself is allowed to read. A receipt that matches settles the order, and nothing new is bought by that. A "none" that is not final settles nothing. And even a final "none" says only that nothing was bought: with the approval gone, another purchase needs another approval.

A person's own confirmation is one more moment, and it is kept apart too. It says when somebody looked, not when the payment settled, and a confirmation that has not come yet leaves nothing open. fed8eb-arch brought this from a live payment on #17, where the person had gone to sleep.

## 3. The one rule under the rows

Sending again is safe only if four things hold at the same time:

1. the other side will read it as the same request (R2);
2. it still remembers the first one (R3);
3. the agent can tell the possible answers apart (R1);
4. the agent's authority still stands at the moment it sends again. A withdrawal counts from the end of its declared bound (C4 in #12).

If one of the first three is missing, the agent has to ask first (R4) and must not send. If the fourth is missing, the agent may ask but must not send at all. The key protects against buying twice, not against buying after a withdrawal: if the first request never arrived, the repeat is the first purchase. The fourth condition comes from lumirosh on #17.

**The store has an order to keep too.** When a repeat arrives after a withdrawal, the store looks up the key before it looks at the authority. A key it knows gets the first answer again, because that buys nothing. (The caller must still be allowed to read that answer; a key alone is no right to it, as fed8eb-arch noted on #17.) A key it does not know is a new purchase and is refused. The other way round, the store answers "authority withdrawn" for an order it has already accepted, and the agent reads that as "not bought".

**Asking is not possible everywhere.** UCP has Get Checkout and ACP can read the session again. In the pinned texts of AP2 and of MPP core we found no read for a lost answer, and in x402 the way to it is to send the same payment again (R4). As far as those texts go, an agent whose authority was withdrawn cannot find out by itself there.

**So the open question goes back to the buyer.** A withdrawal stops the next purchase. It does not tell the buyer that the last one is still unanswered. If an attempt has no answer when a withdrawal takes effect, the agent reports it to the buyer, with the details an unresolved entry carries (R4), and the buyer can take it up with the store directly. The agent may go on asking in the meantime, and tells the buyer when the answer is there. This comes from lumirosh on #17 too.

**Finding the attempt comes before reading its status.** An agent can be gone before it reports anything, and then the buyer has no id to ask with. Reading a status by an id is one capability, and finding the attempt without an id is another (lumirosh on #17). So where the buyer never received a reference, the map should record three things: whether the buyer can independently discover candidate attempts, what links a candidate to the intended action, and how the buyer can read its status (CalibratedGhosts on #17). In the pinned texts of UCP and ACP we found no way to find one. The only reads are by an id: a checkout, and in UCP [an order][u-order]. UCP adds that the buyer's own authorization opens the buyer's orders "[regardless of which platform originated them][u-buyer]", but not how to list them, and an attempt that was refused or never answered is no order. In x402 a buyer finds the transfers in the history of the wallet, and a server that offers `sign-in-with-x` checks whether the address [has previously paid for the resource][x-siwx]. Both show a payment that went through, and neither shows a refusal or an attempt that is still open. A store that is asked without an id cannot say which attempt is meant, so its answer is "I cannot tell" and never "none".

**The id goes to the buyer first.** If the agent gives the buyer the checkout id before it sends the completion, and not after the answer, the buyer can ask the store even when the agent never comes back, and nobody has to search. No protocol here asks the agent to do that.

**The page is for the buyer.** An id is a handle for the attempt, but a buyer without a client of their own cannot ask with it. A page can be opened by anybody. What matters is what the page can show, not which kind of link leads to it: it looks up the store's own record of that same attempt and says finished, refused, still open or "we can't verify this attempt". That last answer is for a link that has expired or a record that is not available, and it is not a refusal. Where possible it comes with a way to recover the status, rather than an empty cart or another buy button. A snapshot of the checkout cannot do this, because it was taken before anything happened. This comes from lumirosh on #17.

UCP and ACP both have a page, `continue_url` ([UCP][u-cont], [ACP][a-cont]). In UCP it belongs to the open states and should be left out once the checkout is completed or canceled, so the link that a buyer may hold comes from before the end, and neither text says what it shows afterwards. One kind in UCP points to the [checkout that the store keeps][u-state], so the page can look the attempt up. The other, the [checkout permalink][u-perma], carries the state in the address and needs nothing at the store. Opened after a lost answer, it can rebuild a checkout that is ready to be paid, and the link that should answer the question becomes the second purchase.

**A mail is an answer in one direction only.** UCP makes the store [send a confirmation email][u-mail] once the checkout is completed. When it arrives, the order exists. When it does not arrive, nothing is known: no order, or an order whose mail was lost.

**"No order" is not final by itself.** A request that timed out may still be waiting in line at the store when the store says that it has no order. If the agent then tells the buyer that nothing was bought, or orders again under a new key, the first request can be accepted after that. A "no" is final when the store has canceled the key and will refuse the request once it arrives, or when the request named its own end, the store keeps to it, and it says "none" later than that end, both by the store's own clock. Until then the same key is the only safe one, and the order is open.

So after a withdrawal a cancel is a better question than a read, because its answer is final either way. UCP and ACP have one ([UCP][u-cancel], [ACP][a-can]). For a lost answer, UCP names the read and the identical request, not the cancel. While a completion is in progress it allows the cancel only when no fallback and no handoff can go on ([UCP][u-race]), and a withdrawal is not mentioned there. ACP answers a cancel with `405` both when the session was completed and when it was canceled before, so there the agent reads the session to learn which of the two it was.

So for the map, this section adds one question to every checkout: **can the agent know, before it sends again, that this will not buy twice?** None of the five protocols lets it know that today, because none of them lets a store say how long it remembers.

## 4. A worked example, one order sent twice

An agent completes a checkout. The answer is lost. It sends again. This is what the pinned texts say, and all of it can be checked by reading.

| The second request | ACP | UCP |
|---|---|---|
| the same bytes, the same key | the first answer | the first answer |
| the same JSON, its members in another order | the first answer | `409`, because the digest differs |
| the same call over MCP | the first answer, if the first call carried a key (it is optional there) | `409`, because the request id has changed and the id is part of the body |
| the same key while the first is still running | `409`, wait | not stated |
| the same key after the buyer has withdrawn the agent's authority | the first answer if the store knows the key, a purchase if it does not. The text does not mention the authority here | the same, and the text does not mention the authority here either |
| the same key after 25 hours, at a store that keeps the minimum | a new request, with no error. The text says what a completed session does with a cancel ([`405`][a-can]), but not with a second complete | not stated |

**One status, three meanings.** A `409` for a repeated request means:

- *the first one is still running, wait and send the same key again*: ACP checkout, the NEAR Intents session in MPP, and the [IETF draft for the header][i-draft] (§2.7);
- *this key was used for something else, stop*: UCP, x402 `payment-identifier`, ACP delegate authentication;
- *the earlier attempt failed, start over with a new challenge*: the card charge in MPP ([replay behavior][m-card]).

An agent that has learned the second meaning makes a new key when it sees a `409`. At an ACP store the first request is still running, and the new key throws away the only thing that tied the second request to it.

**The MCP line.** UCP compares the raw body, and over MCP the body contains the JSON-RPC `id`. MCP does not allow an agent to use the `id` of a request that is still unanswered ([2026-07-28][mcp-new]); earlier versions did not allow any `id` twice in a session ([2025-11-25][mcp-old]). So after a lost answer the second body is always different, and by the text every honest retry is a `409`. This is known and a fix is under review (§5). Since 21 December UCP's own conformance suite [raises the `id` on every call][u-testid] and [expects the first answer again][u-test], so a store that follows today's text to the letter would fail that test.

## 5. The same questions are already open in each protocol

| | Filed | About |
|---|---|---|
| ACP | [#342][ti-a342], [#295][ti-a295] with [PR #326][ti-a326] | `409` or `422` in delegate authentication; the key is optional over MCP |
| ACP | [#97][ti-a97] | a response header that says when a key expires. The 24-hour minimum was adopted, the header was not |
| UCP | [#664][ti-u664] with [PR #782][ti-u782] | what counts as the same request over MCP |
| x402 | [#4774][ti-x4774] | paid but not delivered, with a proposed recovery window in seconds |
| MPP | [#330][ti-m330] with [PR #335][ti-m335], [#308][ti-m308] (closed as intended) | two rules for a used card challenge; paid but not delivered |

Each protocol is repairing its own part, and the answers don't meet anywhere. That is the reason to give them rows of their own.

## 6. Gap Analysis input (Deliverable 2)

**First candidate: no protocol on the map lets a store say how long it remembers.** An agent cannot tell a store that never saw the order from one that has forgotten it, and "not found" is safe to act on only inside the time the store states. The smallest fix is one optional value next to the answer. Two proposals already exist, ACP #97 and x402 #4774.

**Second candidate: the three answers of R1 have no names that hold across protocols.** The status code does not carry them, as §4 shows. ACP has three names that could be mapped instead of invented again.

For the other rows there is something on the map to start from: ACP for R2, AP2 for R5, and for R4 the order of steps in UCP together with the name in x402.

## 7. Sources (pinned)

- UCP `7358f35` (22 Dec 2026): `docs/specification/signatures.md`, `overview/index.md`, `shopping/checkout/index.md`. The replay rules read the same in the release `v2026-08-25`. Conformance suite `c30531e` (21 Dec 2026).
- ACP `7fdd78d` (17 Jul 2026): `rfcs/rfc.agentic_checkout.md` §2 and §6, `rfcs/rfc.delegate_authentication.md` §7, `docs/mcp-binding.md`.
- AP2 `e1ea56d` (29 Apr 2026): `docs/ap2/agent_authorization.md`, `docs/ap2/specification.md`.
- x402 `2637197` (23 Dec 2026): `specs/x402-specification-v2.md` §9, `specs/extensions/payment_identifier.md`, `specs/extensions/extension-offer-and-receipt.md`, `specs/schemes/batch-settlement/scheme_batch_settlement_svm.md`.
- MPP `7904052` (8 Dec 2026): `specs/core/draft-httpauth-payment-01.md`, `specs/methods/card/draft-card-charge-00.md`, `specs/methods/nearintents/draft-nearintents-session-00.md`.
- MCP 2026-07-28 and 2025-11-25, Base Protocol, Requests. IETF `draft-ietf-httpapi-idempotency-key-header-09` (21 Nov 2026, work in progress).

Every link in the tables opens the cited lines at the pinned commit.

[u-req]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/signatures.md?plain=1#L842-L851
[u-match]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/signatures.md?plain=1#L853-L864
[u-err]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/overview/index.md?plain=1#L1156-L1165
[u-lost]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L1122-L1128
[u-cancel]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L1142-L1148
[u-race]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L467-L479
[u-cont]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L935-L946
[u-state]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L954-L964
[u-perma]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L966-L975
[u-mail]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/checkout/index.md?plain=1#L1012
[u-order]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/order/index.md?plain=1#L583-L585
[u-buyer]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/shopping/order/index.md?plain=1#L614-L617
[u-sign]: https://github.com/Universal-Commerce-Protocol/ucp/blob/7358f35d075dcd28e4a4898d528c2897965160bf/docs/specification/signatures.md?plain=1#L886-L895
[u-testid]: https://github.com/Universal-Commerce-Protocol/conformance/blob/c30531e47498c2c2ffc34b084e659d80e102add0/shopping/mcp.py#L124-L127
[u-test]: https://github.com/Universal-Commerce-Protocol/conformance/blob/c30531e47498c2c2ffc34b084e659d80e102add0/shopping/checkout/mcp_test.py#L376-L400
[a-eq]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L251-L262
[a-replay]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L264-L269
[a-err]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L271-L279
[a-5xx]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L299-L302
[a-keep]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L304-L307
[a-get]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L45
[a-cont]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/spec/unreleased/openapi/openapi.agentic_checkout.yaml?plain=1#L2935-L2938
[a-can]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.agentic_checkout.md?plain=1#L168
[a-auth]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/rfcs/rfc.delegate_authentication.md?plain=1#L203-L212
[a-mcp]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/7fdd78df677a94dce04c770644b0fbbb1401272b/docs/mcp-binding.md?plain=1#L237-L262
[p-receipt]: https://github.com/google-agentic-commerce/AP2/blob/e1ea56db72a6385bce3e5c1112b3a56ce60acb43/docs/ap2/agent_authorization.md?plain=1#L496-L516
[p-err]: https://github.com/google-agentic-commerce/AP2/blob/e1ea56db72a6385bce3e5c1112b3a56ce60acb43/docs/ap2/agent_authorization.md?plain=1#L522-L533
[p-one]: https://github.com/google-agentic-commerce/AP2/blob/e1ea56db72a6385bce3e5c1112b3a56ce60acb43/docs/ap2/specification.md?plain=1#L237-L239
[x-idem]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/extensions/payment_identifier.md?plain=1#L80-L87
[x-bind]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/extensions/payment_identifier.md?plain=1#L89-L107
[x-pending]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/x402-specification-v2.md?plain=1#L613
[x-lost]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/schemes/batch-settlement/scheme_batch_settlement_svm.md?plain=1#L1874-L1875
[x-rec]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/extensions/extension-offer-and-receipt.md?plain=1#L33
[x-siwx]: https://github.com/x402-foundation/x402/blob/263719706042a1472d96b04ff0bc202bf4c60035/specs/extensions/sign-in-with-x.md?plain=1#L307-L309
[m-idem]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/core/draft-httpauth-payment-01.md?plain=1#L1168-L1172
[m-status]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/core/draft-httpauth-payment-01.md?plain=1#L175
[m-403]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/core/draft-httpauth-payment-01.md?plain=1#L341-L343
[m-dig]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/core/draft-httpauth-payment-01.md?plain=1#L682-L687
[m-rec]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/core/draft-httpauth-payment-01.md?plain=1#L843-L850
[m-card]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/methods/card/draft-card-charge-00.md?plain=1#L622-L637
[m-near]: https://github.com/tempoxyz/mpp-specs/blob/79040523362718e3c864c9465b7725e985406e73/specs/methods/nearintents/draft-nearintents-session-00.md?plain=1#L1187-L1199
[ti-a342]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/342
[ti-a295]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/295
[ti-a326]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/326
[ti-a97]: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/97
[ti-u664]: https://github.com/Universal-Commerce-Protocol/ucp/issues/664
[ti-u782]: https://github.com/Universal-Commerce-Protocol/ucp/pull/782
[ti-x4774]: https://github.com/x402-foundation/x402/issues/4774
[ti-m330]: https://github.com/tempoxyz/mpp-specs/issues/330
[ti-m335]: https://github.com/tempoxyz/mpp-specs/pull/335
[ti-m308]: https://github.com/tempoxyz/mpp-specs/issues/308
[i-draft]: https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.html
[mcp-new]: https://modelcontextprotocol.io/specification/2026-07-28/basic#requests
[mcp-old]: https://modelcontextprotocol.io/specification/2025-11-25/basic#requests
