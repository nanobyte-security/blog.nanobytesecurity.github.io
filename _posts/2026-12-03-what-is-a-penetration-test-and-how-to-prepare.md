---
layout: post
title: What Is a Penetration Test? (And How to Prepare for One)
tags: [penetration testing, security testing, small business, cyber insurance, compliance]
author: Alex Dalzell
---

Maybe your insurer asked for one. Maybe an auditor, a customer questionnaire, or a partner contract did. Either way, someone told you that you need a penetration test, and now you're trying to figure out what that actually means.

Here's the short answer: a penetration test is an authorized, simulated attack. A security professional tries to break into your systems the way a real attacker would, then shows you exactly how they got in. A great penetration test also delivers remediations to close these gaps.

## What a penetration test is (and isn't)

A pentest isn't a scan. A scanner produces a list of things that might be wrong. A pentester takes those weaknesses and tries to use them by gaining access, moving between systems, escalating privileges, and seeing how far the compromise goes.

The result is proof, not speculation. Instead of "this server is missing a patch," you get "this missing patch let me reach your server, which held your customer records."

## The most common types:

• External. Your internet-facing footprint, including firewalls, VPNs, email, and anything exposed to the outside world.
• Internal. What happens once someone is already inside, whether from a phished employee, a compromised laptop, or a rogue device on the network.
• Web application. Your customer portal, your login pages, your APIs.
• Cloud. Your AWS, Azure, or Microsoft 365 configuration and who can reach what.

## What happens during one

Every engagement follows roughly the same arc:

1. Scoping. We agree on what's being tested, what's off-limits, and when.
2. Reconnaissance. Mapping your environment the way an attacker would, starting with what's exposed and what's running.
3. Exploitation. Actually attempting to get in.
4. Post-exploitation. Seeing what that access leads to.
5. Reporting. A written breakdown of every finding, how it was exploited, what it impacts, and how to fix it.

No surprises, no mystery. You know when it starts, when it ends, and who to call in between.

## How to prepare for a penetration test

A little prep goes a long way. Here's the checklist I recommend:

1. Know why you're testing.
Insurance, PCI DSS, HIPAA, SOC 2, or just peace of mind. The reason drives the scope. If a framework or carrier has specific requirements, have them on hand before the scoping call.

2. Define the scope.
List the IP ranges, domains, applications, and cloud accounts in play. Just as important, list what's not in scope. Anything fragile, anything owned by a third party. Just remember, attackers don't play by the same rules.

3. Get written authorization.
A pentest without written permission is just an attack. You'll sign a rules-of-engagement document. If you use hosted services or a managed provider, check their policies too, since you may need their sign-off.

4. Pick a testing window and emergency contacts.
Decide when testing happens and name someone on your side who can be reached if something unexpected comes up.

5. Loop in your IT provider.
If an MSP, SOC, or MDR service watches your network, decide up front: do you want them to know, or do you want to see if they notice? Both are valid.

6. Prepare access.
For internal or authenticated testing, have VPN access, test accounts, or credentials ready before day one. Waiting on accounts burns testing time you're paying for.

7. Don't clean house the night before.
It's tempting to patch everything right before the test. Don't. You want an honest picture of your environment as it really runs, not a staged version that drifts back next month.

8. Plan for the fix.
The report is the starting line. Set aside time and budget for remediation, and confirm whether retesting is included so you can prove the fixes worked.

## Quick answers

### How long does it take?

It depends on scope. A focused small-business engagement often wraps in a week or two, report included.

### Will it break anything?

Testing is done carefully and within agreed limits. Anything with real risk of disruption gets discussed before it's attempted. Attacks are non-destructive, and we stay away from Denial of Service (unless you ask for it).

### How often should we test?

At least once a year, and any time something significant changes. A new network, a new application, a migration to the cloud.

## The bottom line

A penetration test answers one question: if someone came after you today, how far would they get? The prep work makes sure you get a real answer instead of a rushed one.

If you're scoping your first test, or your insurer just put one on your renewal checklist, let's talk. The scoping call is free, and there's no sales pitch.
