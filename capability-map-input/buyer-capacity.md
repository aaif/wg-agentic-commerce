# Agentic Commerce Capability Map: Buyer Capacity, and Age-Restricted Goods Sold at a Distance (Proposed Input)

**Status:** Input for the Capability Map and the Gap Analysis, from the discussion on issue #8 (September to December 2026). It is not part of either deliverable until the chairs integrate it, and it names no implementation.

**Author:** Sean McDermott. The wording was agreed with Marc Molas on #8.

## The step

When an agent buys, no one is at checkout, so the merchant can't see the buyer's age the way it can at a counter. Capacity is an attribute of the principal: the merchant needs it proved about the principal behind the agent and bound to that delegation. A capacity value the agent asserts about itself isn't evidence. For most goods that is a question of contract capacity (BC4). For age-restricted goods the law of the place of delivery also decides whether the sale can happen at a distance at all, the rule the buyer has to meet, and what else is checked and when (BC1 to BC3). The rows follow that order, so no proof is asked for where the sale can't happen.

## Capability rows (fields as in #5)

**BC1. Sale at a distance into the place of delivery.** Checkout, before any proof is asked for.
Whether the goods can be sold at a distance into that place at all, for this kind of seller. Some places bar it outright: New York bars shipping cigarettes and nicotine vapor products to consumers ([PHL 1399-ll](https://www.nysenate.gov/legislation/laws/PBH/1399-LL)); Korea bars tobacco retailers from selling by post or electronic transaction ([Tobacco Business Act](https://www.law.go.kr/LSW/lsInfoP.do?lsId=000583) Art. 12(4)); in the EU, each Member State may prohibit cross-border distance sales of tobacco ([Tobacco Products Directive Art. 18](https://eur-lex.europa.eu/eli/dir/2014/40/oj/eng#art_18)). Where the sale is barred, no proof opens it.
Signals: the goods; the place of delivery; the kind of seller, where the bar depends on it (a licensed maker, a retailer); the provision.
Open: who keeps the current answer for each place and kind of goods, and how a merchant cites it.

**BC2. The rule the request names, and the proof that answers it.** Checkout.
The request names the rule, which the goods and the place of delivery set, and the jurisdiction it comes from ([15 U.S.C. 376a(b)(4)](https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap10A-sec376a.htm): the minimum age "as determined by the applicable law at the place of delivery"). The proof answers that rule rather than disclosing a birth date or an identity. A rule is not always a number, and a proof of one rule does not answer another: a minimum age is a birth-date cutoff that moves with the date of the check, while from 1 January 2027 the UK bars tobacco sales to anyone born on or after 1 January 2009, a cutoff that does not move ([Tobacco and Vapes Act 2026 s. 1](https://www.legislation.gov.uk/ukpga/2026/18/section/1)); Korea counts the age by calendar year ([Youth Protection Act](https://www.law.go.kr/LSW/lsInfoP.do?lsId=000815)).
Signals: the rule (a minimum age and how it is counted, or a fixed birth-date cutoff); the jurisdiction and provision; the date of the check; the proof's answer to that rule; the assurance level, as in C1 of #12.
Open: one way of writing the rule, so a request can name it and a proof can say which rule it answers.

**BC3. What else is checked, and when.** At order, at the door, or both.
For some goods the proof at checkout is only part of the check. The row says what else is checked and when, and names the check. At order: for delivery sales of cigarettes, smokeless tobacco and vapes, US federal law has the seller verify the buyer's full name, birth date and residential address against a commercially available database before accepting the order ([15 U.S.C. 376a(b)(4)](https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap10A-sec376a.htm)), and California asks for a database check of name, address and birth date for tobacco delivery sales ([B&P 22963](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=22963)). At the door: the same federal section has whoever signs for the package show government-issued photo ID, California asks for the signature of someone 21 or older at delivery, for tobacco ([B&P 22963](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=22963)) and for direct-shipped wine ([B&P 23661.3](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=23661.3)), and in the UK, knowingly delivering alcohol to someone under 18 is an offense of its own ([Licensing Act 2003 s. 151](https://www.legislation.gov.uk/ukpga/2003/17/section/151)). Where the law asks for a birth date and an address at order, a threshold proof alone does not meet it.
Signals: the stage (at order, at the door); the check (a database match, an adult signature, photo ID); who performs it (the seller, the carrier); the provision.
Open: how the outcome of a door check, made by the carrier, reaches the merchant's record of the check (C5 of #12).

**BC4. Contract capacity.** Delegation and checkout.
Whether the principal can be bound by the purchase at all. A minor's contract, and so a minor's delegation to buy, is void or voidable depending on the jurisdiction, for any goods, not only restricted ones. It is a row of its own next to BC2: a proof that the principal has reached the age of majority and a proof that answers a goods rule answer different rules, even where both are ages.
Signals: the law that governs the contract; whether the principal can contract under it, proved about the principal and bound to the delegation as in BC2.
Open: the rules by jurisdiction (the age of majority, and what a minor can still contract for); what a merchant can rely on when the proof was made under one law and the contract is governed by another.

**BC5. Which party keeps which record.** Checkout, used after purchase.
The party that asks for the capacity proof keeps its own record of that check; for the merchant, that is C5 of #12. The party that verified the person keeps the identification file. How long each record is kept is left to the provisions that bind that party, cited by the members who keep those records. Restricted goods add provisions of their own for the seller, for example: sellers in US delivery sales of cigarettes, smokeless tobacco and vapes keep a record of each sale until the end of the 4th full calendar year after it ([15 U.S.C. 376a(c)](https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap10A-sec376a.htm)), and New York direct shippers keep theirs for three years ([ABC Law 79-c](https://www.nysenate.gov/legislation/laws/ABC/79-C)).
Signals: the holder of each record (the capacity check, the identification file); the provision that sets each period.
Open: the periods, row by row, from the members who keep each record.

## With principal verification at checkout (#12)

BC2's proof is a claim about the principal that the principal verification step can carry: an accountable principal at a stated assurance level (C1), plus an answer to the rule the request names, bound to the same request (C2). The merchant's record of the capacity check is the record C5 describes, with the rule it was checked against added to what the check was bound to. The identification file stays with the party that verified the person, as in BC5, and the merchant's record carries no identifier of the principal. If the chairs prefer, BC2 can fold into C1 and BC5 into C5.

## Values

The values behind the examples, for tobacco and nicotine and for alcohol in eight jurisdictions (US federal, California, New York, the EU, Germany, the UK, Japan and South Korea), each chosen to show a different case, are in the table on #8 (comment of 3 December 2026), with links to each provision's official text.

## Gap Analysis input

A candidate gap for the protocol mapping: whether any catalogued checkout or payment protocol lets a request name a capacity rule and the jurisdiction it comes from, and carries a proof that answers that rule without disclosing a birth date. It sits next to the gap #12 proposes for principal verification.
