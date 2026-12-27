# Capability Map input: booked services (S1-S6)

Participant input for Deliverable 1 (charter §4) and for the Gap Analysis. It is not a claim on either deliverable. It names no implementation.

## 1. Why a separate section

Much of what people buy from local businesses is not a parcel. It is a person's time at a place: a haircut, a plumber's visit, a cleaning, a lesson, a table, a clinic slot. It shows up in nearly every trade. A booked service has three things a parcel doesn't. Something is reserved before anyone pays, the price often splits into a deposit and a balance, and the sale can still change after checkout (the buyer withdraws, the time moves, someone doesn't show up).

The rows below are the capabilities a protocol needs so that an agent can buy one of these without the business having to fix things afterwards by hand.

## 2. Rows

Flags: ● covered by a named field or section, ◐ partly (named below), ○ not found in the pinned sources. Columns are the three commerce protocols on the map so far, plus Wix's Universal Scheduling Protocol (USP), which is not on the map yet. USP is an open protocol written specifically for booked services, and it has a UCP-native deployment mode. x402, Visa TAP and Mastercard VI are not scored, because they authorize a payment and these rows sit above that. Their maintainers may see it differently.

| Row | Capability | UCP | ACP | AP2 | USP |
|---|---|---|---|---|---|
| S1 | **Hold.** A slot is reserved for a stated time before payment, and is released or converted (exclusive-hold properties below) | ◐ lodging only: a "temporary soft hold" MAY last until the session's `expires_at` | ○ | ○ (`cart_expiry` bounds the signed cart, not a reserved slot) | ● §4.2 Hold, §4.2.1 Hold Conversion; vectors 101, 102 |
| S2 | **Deposit now, balance later.** Two charges at two times under one sale | ● payment terms: `schedules[]` with `due_at` ("Deposit + balance at check-in") | ○ the delegated allowance is `reason: one_time` only, and multi-use tokens are out of scope (rfc.delegate_payment) | ○ | ● §8.5.7; vectors 106, 107 |
| S3 | **Withdrawal or cooling-off as an instant.** The deadline the buyer can still cancel by, computed under the law of the contract | ◐ a withdrawal rule can be sent as a `policy` (open type), with no deadline field | ○ | ◐ `refund_period` is a number of days from an unstated start, not an instant | ◐ the waiver for an early start is a booking question (`bq-flow-withdrawal-waiver-acknowledgement`); no deadline field |
| S4 | **Reschedule.** The time moves and the sale stays the same sale | ○ | ○ | ○ | ● §5.3.6 Reschedule Booking |
| S5 | **No-show and late-cancellation terms.** A fee or forfeit, the grace period, and who records attendance | ◐ lodging: `refundability` class and a cancellation policy; no fee or no-show state | ○ (order states are goods-shaped: `shipped`, then `completed`, which "means all items have been delivered/received") | ○ | ● `no_show` policy (`fee`, `fee_percentage`, `grace_period`), `no_show` state |
| S6 | **Earliest finality.** The instant after which nothing about the sale can change, so money can settle for good | ○ | ○ | ○ | ○ |

### S1: exclusive hold

The S1 flags above cover only the hold itself. The properties below are not scored. They come from the discussion in [#15](https://github.com/aaif/wg-agentic-commerce/issues/15) and say what has to hold when an agent retries or the system that grants holds fails over.

- **Exclusive hold.** One `operation_id` creates at most one hold, which ends as `committed`, `released` or `expired`. A missing or failed response is `unknown` on the caller's side, never a state in the grantor's log; the caller looks up the `operation_id` before sending a new one. A request may carry a "do not grant after" time. The grantor states how long it keeps finished `operation_id`s, and that period covers at least the request deadline plus its processing allowance, so a finished operation's record is not purged while a retry of it could still be granted. A retry after expiry returns `expired`.
- **Empty lookup.** No record does not prove that no hold will follow while the first request may still be in flight. The caller stays at `unknown`, may retry with the same `operation_id`, and should not send a new one until the first is resolved or its deadline has passed.
- **Evidence of allocation.** A record (`resource_id`, `operation_id`, `state_before`, `state_after`, `epoch`, `position`, `expires_at`) exists for every grant, including one whose response was lost, and is the answer to the lookup. Evidence is monotonic: once a caller has verified a hold or a commit, a later failed lookup does not downgrade it to `unknown`. A signed record shows what the grantor attested; exclusivity is checkable only against the complete ordered log.

## 3. The one rule under the rows

S1 to S5 all move the same instant. Call it F, the earliest time a booked sale can be final:

> F = max(end of the service window + the contest period, end of the withdrawal period)

A reschedule restates F. A withdrawal before F releases the sale. A no-show fee charged before F may have to be paid back. Whatever backs the payment (an authorization, a delegated allowance, a mandate) has to still be usable at F. So for the map, booked services add one question to every checkout: **does the protocol carry F, and does every other expiry in the flow outlast it?** None of the four protocols carries F today. USP carries most of what moves it (S1, S2, S4, S5).

## 4. A worked example, run against the published schemas

A kitchen fitter in the EU is booked online on Fri 18 Dec 2026 for Mon 11 Jan 2027, 08:00 to 12:00. There's a 20% deposit at booking and the balance after the job, and the buyer has 48 hours after the window to contest a no-show. One script (https://gist.github.com/saschawitaseck/527faad96ba1dd1677a936acd21b0a6b, offline, pinned commits) gives:

- **The withdrawal period ends at the end of Mon 4 Jan, not Fri 1 Jan.** 14 days from 18 Dec lands on New Year's Day. Under Reg. 1182/71 Art. 3(4) the period then runs to the end of the next working day. A field that holds "14 days", like AP2's `refund_period=14`, validates, and read from the booking date it gives Fri 1 Jan, three days early.
- **F = Wed 13 Jan 2027, 12:00 local time.** If the job moves two weeks, F moves to Wed 27 Jan.
- **UCP:** the deposit-plus-balance term validates against `payment_term.json`. Adding `withdrawal_deadline` and `final_not_before` also validates, but only because the schema is open. None of the 330 distinct property names in UCP's schemas is either one.
- **ACP:** a one-time allowance for the full price that expires at F validates. An allowance for two charges does not (`'deposit_and_balance' is not one of ['one_time']`), and neither does a second amount field (`additionalProperties: false`).
- **USP:** `usp_check vectors` passes on the pinned commit, deposits included. The spec has no finality field.

## 5. Gap Analysis input (Deliverable 2)

One candidate gap: **no protocol on the map carries the instant a booked sale becomes final, or checks that the payment instrument outlives it.** The smallest fix is one optional field, set by the business and restated whenever the time moves, plus one check that every other expiry in the flow (allowance, mandate, authorization) is at or after it. Where the fields for S1 to S5 should live is a separate question. USP already has them and could be mapped rather than re-invented.

## 6. Sources (pinned)

- UCP `72d6977` (7 Dec 2026): `source/schemas/common/types/payment_term.json`, `payment_schedule.json`, `policy.json`; `source/schemas/lodging/booking.json`, `policy_cancellation.json`; `docs/specification/lodging/booking/index.md` (Inventory Hold Strategies); `docs/specification/payment/extensions/terms.md`.
- ACP `7fdd78d` (18 Jul 2026), `spec/2026-04-17`: `openapi.delegate_payment.yaml` (`Allowance`), `schema.agentic_checkout.json`; `rfcs/rfc.delegate_payment.md` ("Out of scope: ... multi-use tokens beyond allowance").
- AP2 `e1ea56d` (29 Apr 2026): `code/sdk/python/ap2/models/payment_request.py` (`PaymentItem.refund_period`), `mandate.py` (`intent_expiry`, `cart_expiry`).
- USP `c941ac7` (10 Nov 2026): `specification.md` §4.2, §5.3.6, §8.5.7, §11.1.4, the `no_show` policy table; `tests/vectors/flow/`.
- EU withdrawal period: Directive 2011/83/EU Art. 9; Regulation (EEC, Euratom) No 1182/71 Art. 3.
- The F rule and its tests come from a public UCP Local Services discussion ([ucp#1198](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1198)) and [saschawitaseck/ucp-commitment-terms](https://github.com/saschawitaseck/ucp-commitment-terms).
