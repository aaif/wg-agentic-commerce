# Agentic Commerce Capability Map: Principal Verification at Checkout, and the Record of the Check (Proposed Input)

**Status:** Input for the Capability Map and the Gap Analysis, revised 23 December 2026 after the discussion on the list and in this pull request. It is not part of either deliverable until the chairs integrate it, and it names no implementation.

**Author:** Marc Molas.

## The step

Principal verification is a checkout step of its own, between the agent's authorisation and the payment. The merchant learns that an accountable person or organisation stands behind the agent and has authorised this purchase, and does not learn who. Identity & Trust owns the primitives (charter §3); its Agent Identity Primitives draft (v0.1, §5) states the requirement: "A relying party must be able to verify that both exist, at a stated assurance level, without necessarily learning who they are."

## Capability rows (fields as in #5)

**C1. Accountable principal, without identification.** Checkout, before payment.
The merchant verifies, at a stated assurance level, that an accountable party stands behind the agent. Where the goods call for it, the request names the rule, which the goods and the place of delivery set, and the jurisdiction it comes from; the proof answers that rule rather than disclosing a birth date or an identity, and a proof of one rule does not answer another (Sean McDermott, #13).
Signals: the assurance level; the issuer; the credential's status at the check; where a rule applies, the rule (a minimum age and how it is counted, or a fixed birth-date cutoff), its jurisdiction and provision, the date of the check, and the proof's answer to that rule.
Open: a shared scale for comparing assurance levels across issuers (ISO/IEC 29115 and the eIDAS levels are candidates); one way of writing the rule, so a request can name it and a proof can say which rule it answers.

**C2. Bound to one request.** Checkout.
The evidence is fresh, short-lived and tied to this merchant, this request and the policy the merchant asked for, so it cannot be replayed elsewhere or later. It is never a bearer token.

**C3. Scope and spending limit.** Checkout.
The purchase falls inside the scope and the per-purchase limit the principal set.
Open: a limit that adds up across merchants cannot be enforced by any single merchant. It needs either a budget owner in the path of each purchase, which has to be reachable and sees the purchases, or a total split in advance into allowances that each merchant checks alone, where an unused share cannot serve another merchant. Which of the two, and how a merchant relies on it, is open.

**C4. Revocation with a declared bound.** Checkout and every later check.
Each way of revoking has a stated bound. The withdrawal takes effect at the end of that bound, not when it is triggered: until then the principal answers for what the agent does, and from then on every conforming check refuses. Revocation acts forward only and does not undo an order accepted before it.
Open: where an issuer publishes its bounds, so that merchants can read them before relying on them.

**C5. The merchant's record of the check (Francesco Marinoni Moretto).** Checkout, used after purchase.
One record per decision, accepted or refused: what the check was bound to, with the rule the request named where there is one (C1), the outcome and the rule that decided it, the time, and the status evidence it rested on with its age. Where the times of the status change and of the acceptance do not show which came first, and no ordering record exists, the record says that this is not known. Where it is known, the age shows on which side of the revocation bound the order fell. Nothing in it identifies the principal.
Kept at least as long as the order can still be disputed; the exact period is left to each merchant's own obligations.
Which party keeps which record (Sean McDermott, #13): the merchant keeps this one; the party that verified the person keeps the identification file. How long each is kept is left to the provisions that bind that party, and restricted goods add provisions of their own for the seller.
Open: the periods for each record, from the members who keep it.

**C6. The agent's record of the destination check (Inès Bedar).** Before payment, buyer side.
Same shape, kept by the agent's operator: the destination as named (payment address, site origin), the attestation cited and its status at that moment, the time. An attestation can show that an accountable party stands behind this destination and that the attestation stands at that moment; the record claims no more. With no attestation to cite, it cannot claim an accountable party.
Where the operator and the buyer are different parties, the operator keeps and signs the record and gives the buyer a digest of it before the payment. The digest shows later that the record was not changed. It does not show that the check happened as recorded.
Open: who may ask the operator for the record.

## One rule for both records

Kept by the party that decided, signed by it, and anchored to the evidence it cites, with the dispute step as a separate path.

- Anchored: each line cites evidence a reviewer can confirm without trusting the holder, from any public source; no particular kind of source is required.
- A signed record is evidence of the decision, not a proof of it: the reviewer still takes from the holder that the check happened as recorded.
- The record is the holder's own, is not published and carries no identifier of the principal. Getting from a disputed order to the accountable party is a separate recourse step: whoever holds the link resolves it on a legitimate request, under a stated process.

## Destination checks an attestation leaves open (the same where there is no attestation)

- D1. Real activity against declared activity: what a party declares about its business is not verified unless a business verification stands behind it.
- D2. Whether this sale is lawful for this buyer.
- D3. Lookalike sites. A lookalike can obtain an attestation for an origin of its own, but then needs an accountable principal of its own, and principals do not multiply at no cost the way domains do. The attestation still tells the agent that someone answers for the site, not that it is the merchant the buyer meant.

## With a shared evidence record

If the group adopts a shared evidence record for agent actions, such as the one Steven Mih presented to the group on 18 November 2026, C5 and C6 are the entries it would reference for delegated authority and for the destination. The minimisation carries over: the shared record can show that an accountable principal had authorised the purchase, against which status and when, without carrying who it is.

## Gap Analysis input

A candidate gap for the protocol mapping: whether any catalogued checkout or payment protocol defines principal verification as a step of its own and states a revocation bound for delegated authority. It sits next to two gaps in the September report (PR #9): MPP "deliberately excludes identity, delegated authority, and risk", and "no headless payment protocol examined so far carries the mandate or dispute evidence".
