# JotIt writing standard

JotIt notes are read by **humans who were not in the session**: a new
teammate, a reviewer, the user six months from now. Write for a smart reader
with zero context. If they need the chat history to understand a sentence,
the sentence is wrong.

## The rules

1. **Answer first.** The opening of every page answers the reader's first
   question. Background comes after.
2. **No session shorthand.** Never write "as discussed", "the approach above",
   "option B", "the new flow" or "per our conversation". Name the thing.
3. **Explain every term** the first time it appears, in plain words, or link
   it to the glossary. Spell out acronyms on first use.
4. **Concrete beats abstract.** Give an example with real-looking values:
   "a customer whose card fails on 3 March is retried on 4, 6 and 10 March",
   not "failed payments are retried with backoff".
5. **Short paragraphs, plain sentences.** One idea per paragraph. Prefer
   "we" or neutral voice over "the system shall".
6. **Say why.** A rule without its reason gets broken. One sentence of
   reasoning next to a rule is often enough; the full story goes in a
   decision record.
7. **Cite the source** of every non-obvious claim: a file path, a URL, an
   issue, or "stated by the user in the session on YYYY-MM-DD".
8. **Be honest about certainty.** Shipped and verified, or what the user explicitly stated as fact, goes in the body.
   Agreed but unverified goes under "Agreed, not yet confirmed". Unknown goes
   under "Open questions". Never upgrade a plan into a fact.
9. **Name the context.** The opening says what product, project or field
   this is about ("Pantry is a grocery-list app that…"). Readers often arrive
   from a link or a search, not from the index.
10. **Flag planned changes where they bite.** When an agreed-but-unbuilt
    change would alter a rule described in the body, add a short NOTE next to
    that rule pointing to "Agreed, not yet confirmed".
11. **Close the obvious follow-up questions.** After writing a rule, ask what
    a reader's next question would be ("what happens to the other edit?",
    "how do I tell which version they're on?") and answer it in a sentence.
12. **Don't pad.** No "This document describes…", no summaries of the
    summary, no restating the heading.

## Before and after

The same knowledge, written two ways.

**Agent style (don't):**

> Retry logic: max 3 attempts, exp backoff (1d/2d/4d). After final failure
> → sub status `past_due`, dunning email via `notify()`. Per discussion, no
> retry for hard declines. See option B.

**JotIt style (do):**

> When a customer's card payment fails, we try again up to three more times:
> one day later, then two days after that, then four days after that. If the
> last attempt also fails, the subscription is marked *past due* (the customer
> keeps access but sees a banner asking them to update their card) and they
> receive a reminder email.
>
> We do **not** retry *hard declines*: failures where the bank says the card
> is invalid or reported stolen, because retrying them never succeeds and
> banks penalise merchants who keep trying. See the decision record
> *Retry failed payments at most three times* (a link in a real note).

The second version is longer. That's fine. Every added word removes a
question a newcomer would otherwise have to ask someone.

## Self-check before preview

Read the draft as someone who missed the session and confirm they could answer:

1. **What applies today?**
2. **What is the key exception or limit?**
3. **Where would I verify it?**

If any answer needs the chat history, rewrite until it doesn't.
