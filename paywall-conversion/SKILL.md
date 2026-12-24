---
name: paywall-conversion
description: Design, write, build, review and test subscription paywalls and free-trial offers for apps, using the psychology of the purchase decision (value, price, risk, friction). Use this whenever a task touches a paywall, upgrade or pricing screen, plan picker, free-trial offer, subscription onboarding, trial-to-paid conversion, or a paywall A/B test. That includes coding the screen, writing its copy, critiquing a screenshot or mockup, deciding when in the flow to show the offer, and choosing the metric to judge it by, even when the user only says "make the upgrade screen", "add a trial" or "why aren't people subscribing".
---

# Paywall conversion

A paywall is a decision point, not a pricing screen. Someone who installed the app is interested, but interest is not willingness to pay. The paywall is the moment a hoped-for outcome has to justify a real charge.

The aim is durable paid conversion with the price, renewal and cancellation terms stated plainly. It is not to maximise trial starts. Much of this skill exists because those two can move in opposite directions.

## The model

Treat the decision as a comparison: **U = V − (P + R + F)**

| Lever | What it is | How the screen moves it |
|---|---|---|
| **V** value | What the person expects to get | Show one concrete outcome |
| **P** price | What it costs | Explain the plan costs so they compare easily |
| **R** risk | Fear of a bad or surprise charge | Make the trial, billing date and renewal clear |
| **F** friction | Work needed to decide | Simplify the choice |

This is a way to organise thinking, not a measured formula. Two things follow from it:

- A polished screen cannot make up for a product people don't value. If the evidence says the product isn't delivering, say that instead of polishing the paywall.
- A small gain in comprehension can make an already valuable product easier to buy. Clarity is usually the cheapest lever.

People settle three questions in order: does this app address my problem, will it work for me, and is the offer worth the cost. Onboarding and first use answer the first two. The paywall mostly answers the third. A paywall that has to answer the first from scratch is being shown too early, or after an onboarding that didn't do its job.

## Diagnose before designing

The most useful change starts from knowing which question is still unanswered. Look for:

- **Funnel numbers:** installs, how many reach the paywall, trial starts, paid conversions, refunds.
- **What people say:** reviews, support tickets, cancellation reasons. The cheapest research is interviewing five recently churned trial users and sorting their reasons into value, price, risk and effort.
- **The current screen** and where in the flow it appears.

Then match the problem to one intervention:

| What you observe | Try | Keep constant | Judge by |
|---|---|---|---|
| People don't see the value | Outcome-led onboarding and offer instead of a feature list | Product and price | Paid conversion, revenue per new install |
| Trial anxiety, billing complaints | A billing timeline with explicit dates and price | The offer itself | Trial-to-paid, cancellations before billing, refunds, billing support tickets |
| Price objections | A transparent yearly vs monthly comparison | Both plans available, price matching checkout | Net revenue per eligible install, plan mix, refunds, renewals |
| Few people ever see the offer | Earlier paywall vs one after a real activation moment | A free path where the product has one | Paywall reach, install-to-paid, day-7 retention, net revenue per install |
| Choice feels complicated | Simpler copy and comparison, without hiding plans | Price, plans, billing terms | Paid conversion, understanding of renewal terms, complaints |
| High refunds | Audit whether people understood the trial and renewal | — | Refund rate, complaints |

If there is no data, say which assumption you are designing on, handle all four levers on the screen, and recommend the churn interviews.

Collect the facts the screen has to state: plans, exact prices, billing periods, trial length and which plans carry it, how cancelling works, what paying unlocks, what the person told the app in onboarding, and whether the app can really send a reminder. Ask for anything missing. If you must proceed without it, use an obvious placeholder such as `[YEARLY PRICE]`. A realistic-looking invented price can ship by accident.

## Build the screen

### Order of information

1. One concrete outcome
2. Evidence and two or three benefits
3. Comparable plan options
4. Explicit billing terms
5. The action button
6. Restore purchases, Terms, Privacy

This follows the order in which the person's questions arise, so each part answers the doubt the previous one leaves.

### Value: lead with the outcome

The strongest promise is a concrete change in the person's life. Someone buying a language app is buying the ability to talk to people, not a catalogue of lessons. A feature list makes them do the work of connecting features to that result.

- Ask one or two relevant questions in onboarding and reflect the answers in the first experience and in the offer.
- Make the future tangible with something real: a fitness app shows the first workout of the plan, a focus app shows the person's own study goal and the next session they can complete.
- Write one headline outcome and two or three supporting benefits. Each benefit should explain *how* the outcome happens, not restate the headline.

Reflecting an answer is different from manufacturing a result:

- Fine: "Finish your thesis chapter. Next session: 25 minutes, today." (their goal, a real next step)
- Not fine: "You'll be 3x more focused in 14 days." (an invented prediction shown as personal fact)

### Price: make the comparison honest and easy

People rarely judge a price alone. They compare it with the other option on screen, with past subscriptions and with alternatives.

- Show the actual charge, the billing period, and for a yearly plan the monthly equivalent. Nobody should have to do arithmetic.
- Make the amount that will actually be billed the most prominent price, with the monthly equivalent and the saving beside it and smaller. A yearly plan that shouts "$2.50/month" and whispers "$29.99/year" misleads people, and Apple requires the billed amount to be the most prominent pricing element in the purchase flow.
- State a saving only when both plans give comparable benefits and the monthly price is one people can really buy. Saving = 1 − yearly ÷ (12 × monthly), rounded down so the claim is never overstated. Example: $9.99 a month is $119.88 a year, so a $59.99 yearly plan saves 49.96%, shown as "Save 49%".
- Compute the equivalent and the saving from the real prices, and where the stack allows read prices from the store products at runtime, so the screen always matches checkout and local currency.
- Keep a monthly plan unless there is evidence against it. Yearly brings cash in sooner, but it shuts out people who can't pay a larger sum upfront and people with seasonal needs, such as students around exams. Treat the plan mix as something to test, not as "yearly subscribers are better".

### Risk: explain the trial in the order it happens

A free trial removes today's payment but not the worry. People fear forgetting to cancel, misreading the charge, or finding out too late the app isn't useful. Reducing that uncertainty is often a better bet than adding urgency.

Show the sequence the way the person will live it, separating access today from the billing date, with the real price that follows:

```
Today      Full access starts. Nothing is charged.
Day 5      We remind you that the trial is ending.
Day 7      Trial ends. $59.99/year begins unless you cancelled.
```

- Use the real date of the first payment when it can be computed.
- Say how cancelling works, on the paywall, so nobody leaves to look for it.
- Promise a reminder only if the app really delivers one, by a working notification or email, and respects permission settings. If the person denied notifications and there is no email, drop the reminder row. A promised reminder that never arrives is worse than none.
- The timeline shape depends on the trial. A 3-day trial and a 30-day trial need different steps.

### Friction and trust

- Remove clutter, inconsistent formatting and repeated claims. Each adds work.
- Fewer options help some people, but removing a plan someone needs hurts them. Simplify how plans are presented before removing plans.
- Put proof near the decision: a relevant review, a real rating, or a demonstrable product result. Use only truthful, representative proof. A new app with no proof should show none.

### The button

The label says what happens next. "Start 7-day free trial" and "Subscribe for $59.99/year" are different commitments, so use the one that is true for the selected plan, and change it when the selection changes whether a trial applies.

Keep the material terms next to the button, not in a distant paragraph: for example "7 days free, then $59.99/year. Cancel any time." App Store guideline 3.1.2 requires subscriptions to disclose clearly what the subscriber gets for the price, and Apple's subscription guidance asks a free-trial purchase flow to state how long the trial lasts and the price billed when it ends, so this is also a review requirement. Check the disclosure rules of every store the app ships on.

## When to show the offer

Too early, and people are asked to commit before they understand the value. Too late, and most new users never see the offer at all. Neither is right everywhere.

- The right moment depends on how fast the product can show a meaningful result. A meditation app can deliver a short session first. A tool with long setup may need a credible preview of the result instead.
- Timing and the offer work together. The same offer can perform differently after a lesson, after a tailored preview, or straight after install.
- When an existing user taps a premium feature, the need is already in front of them. Explain what unlocking that feature gives them, instead of a generic promotion.
- Keep the free path reachable where the product has one.

## What not to invent

Do not add countdown timers, fake "ending soon" urgency, invented user counts, success rates, endorsements, testimonials, ratings or personalised predictions. These may lift taps, but they bring in people who did not understand what they agreed to, which shows up later as refunds, complaints and cancellations, and can fail store review. A trial started by a confused person is not the same as one started by an interested person, and mixing them makes results unreadable.

If the user asks for one of these, say why it is likely to backfire and offer the honest version: real proof, a real deadline if one exists, or the billing timeline.

## Judging results

**Trials are not revenue.** Paid conversion = trial-start rate × trial-to-paid rate, so a change can raise the first and lower the product:

| Per 1,000 installs | A | B |
|---|---|---|
| Trial starts | 100 | 150 |
| Trial-to-paid | 50% | 30% |
| Paid subscribers | 50 | 45 |

B has 50% more trials and 10% fewer subscribers.

- Choose the primary outcome before the test: net revenue per install over a defined window, counting both trial and direct purchases. Watch retained payers, refunds and complaints as guardrails. Trial-start rate is a diagnostic only.
- Count per install, not per paywall view. Conversion per view flatters a late paywall that only the most motivated people reach, and ignores everyone who left before it.
- Upfront revenue per install = (monthly buyers × monthly price + yearly buyers × yearly price) ÷ installs. This is not lifetime value. It leaves out renewals, refunds, store fees and taxes.
- Follow the whole trial cohort, including people who never pay.

## Running a test

1. Record the current funnel: paywall reach, trial starts, paid conversion, refunds.
2. Pick one bottleneck and write a hypothesis that could turn out false.
3. Assign eligible users to variants at random, before they first see anything that differs, and keep each person in the same variant.
4. Fix the primary outcome, the sample size target and the stopping rule in advance.
5. Wait for the full trial and the first payment window before deciding.

Change one thing per test and hold price, plans and billing terms constant unless they are the thing being tested, or the result cannot be attributed.

## What to hand back

Answer what was asked, at the length it deserves. This skill covers building, reviewing and testing, but a request usually needs only one of them, and adding the other two makes the answer longer without making it better.

- **Building or writing a paywall:** the screen itself, with every price, date and term either real or an obvious placeholder, then what you assumed and what you still need from the user. One line on how to judge it is enough; a measurement plan belongs in the answer only when they asked for one.
- **Reviewing a paywall:** a one or two sentence verdict, then the problems most serious first, each with its fix, including anything invented or undisclosed, and the first thing to test with its metric. Describe the screen only as it was shown or described to you. Where a detail is missing, ask or mark it as an assumption instead of stating it as fact.
- **Planning a test:** the diagnosis it rests on, the hypothesis, the variants, what stays constant, the primary outcome and guardrails, the assignment point and the waiting period.

Do not promise a lift. The figures below are what specific teams reported, not what a change will do elsewhere.

## Evidence and its limits

These principles come from "The Hidden Psychology of High-Converting Paywalls", an analytical synthesis for app founders, not a peer-reviewed study. Its case studies each changed several things at once, so no figure isolates a single element:

- **ASL Bloom** rebuilt onboarding around learners' motivations and goals and showed the skills gained instead of premium features: reported 15% more trial conversion and 12% higher revenue per user.
- **Blinkist** explained what happens during the trial and offered a reminder before billing: reported 23% more conversion.
- **Mimo** adopted a clearer trial explanation in the same spirit, and reports that more purchases shifted to full-price subscriptions instead of later discounts.
- **Zumba** originally showed the paywall after the first class, so only 40% of people who finished onboarding ever saw it. Moving it earlier was one part of a broader change.

Sources cited by the article: Tversky and Kahneman (1974) on reference points; Chernev, Böckenholt and Goodman (2015) on choice overload; RevenueCat case studies on ASL Bloom, Zumba, Mimo and paywall redesigns; J. Day (2021) on Blinkist in UX Planet; Apple App Review Guidelines section 3.1.2.

Not from the article: the rules that the billed amount is the most prominent price and that a trial states its length and the price after it come from Apple's App Store subscriptions guidance (developer.apple.com/app-store/subscriptions).
