# ONM Hosting & Operational-Relationship Policy (DRAFT)

## 0. Why this is a separate document from the sponsorship policy

The sponsorship policy governs one kind of exchange: money or in-kind contribution in return for recognition — a logo, a badge, a line in a report. That exchange is well-understood and ONM has a clean existing answer for it.

This document governs a different and larger category: any relationship in which a project, person, or organization becomes operationally entangled with ONM rather than simply recognized by it. That includes hosting a project's code as an ONM asset, acting as fiscal sponsor for a project, lending the ONM name to a project's releases or public materials, or funding a project on an ongoing basis rather than a one-time or project-bounded basis. None of this requires money to change hands to create exposure, and all of it is harder to reverse than a sponsorship listing, because it puts a second party inside ONM's own operational and reputational surface rather than beside it.

**Test for which document governs a given request:** does satisfying it give the other party anything beyond a listing, credit, or line item? If no, the sponsorship policy governs it. If yes — including a request for ongoing financial support, infrastructure, or use of the ONM name — this policy governs it instead, regardless of how the request is phrased or how small it initially sounds.

---

## 1. Default architecture: hosted projects keep their own repository and identity

**1.1.** ONM's default relationship to a project is **not** to hold that project's code inside ONM's own GitHub organization. A hosted project keeps its own repository, under its own account or organization, with its own name and its own README stating its own governance. What ONM offers instead is a defined set of **management services** — infrastructure support, CI resources, visibility, and administrative assistance — delivered to a repository ONM does not own.

**1.2.** This is a structural choice, not a stylistic one. A relationship that lives inside ONM's own GitHub org is much easier to describe, by the project itself or by others, as "an ONM project" — by accident, by habit, or by a shift in how the project talks about itself over time, with no single moment at which anyone decided that. A relationship that visibly lives in someone else's repository, under someone else's name, makes that kind of drift much harder to produce by accident, because the fact of ownership is checkable by anyone, at any time, by looking at a URL. This is the primary mechanism by which this policy prevents affiliation ambiguity from forming — not a rule people must remember to apply, but a fact built into the architecture of the relationship.

**1.3.** Where a project genuinely needs to exist inside ONM's own organization (a true ONM-owned project, not a hosted third party), that is a different and explicit category, decided through the same strategic-decision process as any other major commitment (majority approval of the Core Leadership Team), and it is not the default outcome of a hosting request. A request to be hosted is presumed to mean "give us management services for our own repository" unless a specific, written decision says otherwise.

## 2. Default position: hosting and ongoing support carry zero governance weight

**2.1.** No tier, category, or funding arrangement under this policy — including one-time project support, ongoing financial support, or management-services hosting — grants the receiving party any of the following, regardless of funding level, duration of the relationship, or any individual leader's personal relationship with the party:
- A seat, vote, or consultative role in ONM governance (Core Leadership Team, voting members, working groups)
- Priority or veto input into ONM's benchmarking, content taxonomy, editorial standards, or peer-review criteria
- The right to describe itself, or be described by ONM, as an "ONM project," "ONM partner," "research partner," or any term implying shared governance or mutual strategic direction, except where a specific written agreement under §4 says otherwise
- Any claim on ONM's community metrics, reach, or audience as its own; such claims require ONM's explicit, case-by-case approval and are never inherited automatically from a hosting, funding, or linking relationship

**2.2.** This is published, not just practiced. ONM's public hosting and support pages state plainly that these relationships carry no governance weight at any level, so the absence of influence is visible to anyone considering a relationship with ONM before they ask for one — not only something ONM points to afterward if a dispute arises.

## 3. Funding categories, including ongoing support

**3.1.** ONM has encountered requests to provide **ongoing financial support** to a project in the field — support that is not a one-time grant, not a sponsorship-for-recognition exchange, and not tied to a single deliverable, but an open-ended commitment to a project's continued operation. This is a real and distinct category from both sponsorship (§0) and one-time project funding, and it carries the most exposure of anything this policy covers, because an open-ended commitment is the easiest kind of relationship to let drift into something resembling a standing partnership without anyone deciding that it should.

**3.2.** Any ongoing-support arrangement must state, in writing, before funding begins:
- The specific, bounded purpose the funding supports (infrastructure costs, a defined body of work, maintenance of a specific component) — not "general support for the project's mission," which cannot be checked against later
- A fixed review interval (no longer than annual) at which the arrangement is affirmatively renewed or allowed to lapse, rather than continuing by default
- An explicit statement, matching §2.1, that the funding grants no governance role regardless of its duration or size

**3.3.** A goal of any hosted or ongoing-support relationship is for the project to become fully independent of ONM's support — financially, infrastructurally, and in its public identity — within a stated horizon. Hosting and ongoing support are a bridge a project is helped across, not a permanent home it settles into. Where a relationship is renewed repeatedly without progress toward that independence, the review in §3.2 is the moment to ask why, rather than treating continuation as the default.

## 4. What any hosting or ongoing-support relationship requires in writing, before it begins

Before ONM hosts a project under §1, provides ongoing support under §3, or otherwise lends its name or infrastructure to a project's operations, the following is answered in writing and kept on record by the Operations Chair, consistent with that role's responsibility for ONM's records:

1. **IP and funding:** who holds the project's IP, and who receives and controls any external funding directed at it? The default and strongly preferred answer is that the project holds its own IP and funding independently of ONM (see §1). If ONM is to hold either instead, that is a distinct and heavier decision requiring majority approval of the Core Leadership Team, not an outcome arrived at by default or by drift.
2. **Governance:** does the project have its own leadership or steering process, independent of ONM? If ONM is involved in selecting or approving the project's leadership, that involvement happens through a public process that voting members can see, not informally.
3. **Attribution:** what, specifically, may the project say about its relationship to ONM, in what channels, using what language? Terms implying ownership or publication by ONM (for example, listing ONM as the project's publisher) are not available to an independently-governed project under any framing.
4. **Authorization:** which specific, written decision authorizes this relationship, and who made it? A claim that a project "is ONM-hosted," made by the project or by anyone representing ONM, is not valid unless it can point to this record. This is the central check this policy exists to enforce: **a hosting or affiliation claim without a corresponding written authorization is treated as incorrect and corrected, regardless of how it arose or how long it has stood unchallenged.** This includes claims that were never formally approved but also never formally challenged — silence is not authorization, and a relationship is not grandfathered in merely because it has existed for some time without anyone objecting to it.
5. **Exit:** what happens to the project's code, name, and any public ONM-affiliation claims if the relationship ends, and what does progress toward the independence goal in §3.3 look like concretely? This is answered before the relationship begins, not negotiated under pressure once a disagreement has already started.

**4.1.** None of this is relaxed because the people involved are already trusted or already close to ONM's leadership. The pattern this policy is built against — an affiliation becoming assumed through ordinary closeness and repeated contact, with no single decision anyone can point to — happens between trusted parties more easily than between strangers, precisely because trust is what makes people comfortable skipping the written step. Trust is a reason to be more careful about documenting a relationship properly, not less.

## 5. Live-conversation discipline

Exploratory conversations with external parties about potential collaboration can move, within a single conversation and without anyone intending it, from simple reciprocal recognition (linking to each other, cross-promotion) toward something that implies hosting, ongoing funding, or shared strategic direction. This is a normal feature of a friendly, exploratory conversation, not a sign of bad faith on anyone's part — but it is exactly the gap this policy exists to catch before it hardens into an assumed relationship.

**5.1.** Anyone representing ONM in this kind of conversation treats the following as a standing checklist, independent of how well they already know or trust the other party:
- Is the conversation still about mutual recognition (linking, cross-promotion, a listing)? That is outside this policy's scope and can be discussed and agreed informally.
- Has it moved toward "we would host something of theirs," "they would fund us on an ongoing basis," "we would be described as partners," or "they would have input into what we work on"? That is this policy's territory, and the accurate answer in the moment is that ONM is open to exploring it, nothing is agreed, and anything at this level requires the written process in §4 before it is real — not a refusal, but an honest description of where the conversation actually stands.
- A prospective partner's reluctance to agree to clearly bounded terms, where ONM has offered them, is itself useful information rather than an obstacle to negotiate around. A party that wants the relationship because it is useful on its own bounded terms will generally find bounded terms easy to accept.

## 6. Remediation for existing relationships

This policy also applies to relationships that already exist. Where a current relationship shows the pattern in §4(4) — an affiliation claim, public or internal, with no corresponding written authorization — the correction is not treated as a negotiation between two parties with competing accounts of the relationship. It proceeds as follows:

1. ONM states its own understanding of the relationship in writing and publicly, including whatever governing decision already exists (even an informal one, such as an agreement that a project would remain independently governed), since restating an existing decision is not the same as making a new one.
2. Any ONM-branded language inconsistent with that statement is corrected at the source: on ONM's own public materials first, since ONM controls those directly, and by direct request to the other party for anything on their side.
3. Where no governing decision was ever actually made — including cases where a project's affiliation claim passed through during a busy or difficult period without anyone discussing it, rather than being approved by anyone — the absence of a decision is treated as absence of authorization under §4(4), and corrected on that basis, not treated as a historical approval that now needs to be revisited.

---

**Open questions for discussion before ratification:**
- Should the management-services offering in §1.1 be formalized as a defined, published service tier (what infrastructure and support ONM will provide to an externally-owned repository, and at what level), so prospective partners know what to expect before asking?
- Should §4's written record live in the communications repo under `docs/policies/` alongside the sponsorship policy, or in a dedicated directory, given it will accumulate one record per relationship over time?
- §3.3 states independence as a goal without a default timeline. Should a default horizon (e.g., reviewed at each annual renewal, expected to trend toward zero ONM support by a stated point) be specified, or left case-by-case?