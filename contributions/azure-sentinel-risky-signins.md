---
layout: default
title: "Fixing the risky sign-in hunts in Microsoft Sentinel"
description: "How a one-line time check in a Sentinel hunting query turned into an 18-commit, two-month PR across four queries and a solution release."
permalink: /contributions/azure-sentinel-risky-signins/
---

<a class="back" href="{{ '/contributions/' | relative_url }}#azure-azure-sentinel">&larr; Open source</a>
<header class="article-head">
  <h1>{{ page.title }}</h1>
  <div class="article-meta">
    <span>Oct &ndash; Dec 2026</span>
    <a href="https://github.com/Azure/Azure-Sentinel/pull/15290" target="_blank" rel="noopener">Azure/Azure-Sentinel#15290 &nearr;</a>
    <span class="tag">kql</span>
    <span class="tag">microsoft-sentinel</span>
    <span class="tag">defender-xdr</span>
    <span class="tag">hunting</span>
  </div>
</header>

<article class="prose" markdown="1">

## TL;DR

A few Microsoft Sentinel hunting queries look for a **risky sign-in followed shortly by something persistent**, like a new MFA method or a newly registered device. That's a classic account-takeover pattern. The "shortly after" check was broken, and so was the join. I fixed both across four queries. It took 18 commits, two months of review and a solution release, and it got merged on December 2, 2026.

## What I spotted

The queries joined risky sign-ins to MFA and device-registration events per user. Then they kept a pair only if the second event happened within 6 hours:

```kql
| join riskySignins on AccountObjectId
| where MfaAddedTimestamp - SignInTimestamp < 6h
```

Looks fine at first glance, but two things were off:

1. **There was no lower bound.** If the MFA method was added *before* the risky sign-in, the difference is negative, and a negative number is always `< 6h`. So events from days or weeks earlier still matched, which is noise in a hunt that's supposed to say "this happened right after".
2. **The join kind was the default.** KQL's default join is `innerunique`, which dedupes the left side on the key. One user ended up with one row, so if an attacker registered two devices or added several MFA methods, you'd only ever see one of them. That's exactly the case you *want* to see.

## The fix

The fix is small. It's an explicit inner join, and the delta becomes a proper window that can't go negative:

```kql
| join kind=inner riskySignins on AccountObjectId
| extend TimeDelta = MfaAddedTimestamp - SignInTimestamp
| where TimeDelta between (0min .. timeDelta)
```

I also pulled the hardcoded `6h` into a `timeDelta` variable and added a `lookback` on the sign-in side (`ago(lookback + timeDelta)`). That way a sign-in just before the hunt window still pairs with an MFA change inside it.

## Where it got interesting

The code change was the easy part. Most of the work was in review:

- **Metadata.** The reviewer asked for the things a proper Sentinel hunting query carries: `version`, MITRE `relevantTechniques` (I mapped T1078.004 and T1098.005), `entityMappings` and metadata. Fair enough, so I added them.
- **Risk levels are numbers in one table and words in another.** The reviewer pointed out that `SigninLogs` documents risk as `none/low/medium/high`, not `"50"/"100"`. Turns out the Defender query reads `EntraIdSignInEvents`, which really does use an integer scale. The old filter compared that integer column to *strings*, so I changed it to `in (50, 100)` and backed it up with the Microsoft Learn docs.
- **The same bug was in more places.** Once I knew the pattern, I found it in the Defender device-registration hunt and in the **Business Email Compromise – Financial Fraud** solution too. The maintainers wanted it all fixed in one PR, so the scope grew from one query to four.
- **Validation failed for reasons that weren't mine.** The BEC query failed the local KQL validation both before *and* after my change, because the validator's test schema was missing `IdentityInfo` columns. Rather than work around it, I opened a separate PR ([#15418](https://github.com/Azure/Azure-Sentinel/pull/15418)) to fix the schema. That merged first, and then everything passed.
- **Shipping a solution means packaging it.** Since a solution query changed, the solution needed a version bump, release notes and a new package. After a couple of rounds of merge conflicts with `master`, the BEC solution went out as **3.2.4**.

## What I took from it

- **Duration math in KQL needs both bounds.** `a - b < x` is almost never the check you want; `between (0min .. x)` is.
- **Know your join kind.** `innerunique` quietly drops rows, and in a hunt those dropped rows can be the attack.
- **Be honest about what you could test.** I validated with dummy data in Azure Data Explorer and the repo's KQL validation, and I said in the PR that I had no live Sentinel/Defender tenant to test against.
- **Fix the blocker, don't bypass it.** The schema PR was a detour, but it means the next person editing those queries won't hit the same wall.

Big thanks to the Microsoft reviewers for the thorough feedback and for doing the final solution repackaging.

[See the full PR on GitHub ↗](https://github.com/Azure/Azure-Sentinel/pull/15290)

</article>
