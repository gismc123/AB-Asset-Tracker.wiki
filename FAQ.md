# FAQ

## General

**Does this change my Actual budget?**
No. The tracker only reads categories, transactions and the balances of
accounts you link. It never creates, changes or deletes anything in your
budget, and Actual's own files and container aren't modified.

**Is this an official Actual Budget project?**
No. It's a community add-on that works with Actual. Please report problems
with it [here](https://github.com/gismc123/AB-Asset-Tracker/issues), not
to the Actual project.

**Do I have to change any Actual settings?**
No. You just open Actual through the add-on's port (5007) instead of
Actual's own (5006).

**Can I still use Actual directly on port 5006?**
Yes, Actual keeps working there, just without the Loans section.

**Does it work in Actual's phone layout or the desktop app?**
No. It needs Actual's desktop web layout in a browser (the sidebar is where
it lives). On a narrow window or a phone, Actual switches to its mobile
layout and Loans is hidden. The Actual desktop app doesn't load pages
through the proxy, so it doesn't show Loans either.

**Does it work on a Raspberry Pi?**
Yes. It's developed and tested on one. The first build takes a few
minutes.

**Can I track more than one budget?**
One install reads one budget (one Sync ID). For a second budget, clone the
project into a second folder with a different name, give it its own `.env`
with a different `PROXY_PORT`, and start it there.

**Which countries does it work for?**
Amounts are shown in dollars with two decimals, and the PMI rules are U.S.
rules. The loan math itself (amortization, interest, fees, equity) works
for any fixed-rate loan with monthly payments in a two-decimal currency.
Following Actual's currency setting is on the [roadmap](Roadmap).

**Is it free?**
Yes, every feature. You can support it on
[Patreon](https://patreon.com/IvanS1123) if you like.

## Data, privacy and backups

**Where is my loan data stored?**
In `data/asset-tracker.sqlite` inside the install folder. Nothing is stored
in Actual.

**Is any of my data sent anywhere?**
No. The tracker talks only to your own Actual server. No analytics, no
other outside connections.

**Who can see my loans?**
Anyone who can log in to your Actual server through the proxy port. With
Actual's multi-user (OpenID) login, every user sees every loan. See
[Security and Privacy](Security-and-Privacy).

**How do I back up and restore?**
**Backup** at the end of the loan tabs. See
[Backup and Restore](Backup-and-Restore), including a nightly cron job.
Back up Actual separately (*Settings → Export data*).

**What are the `.backup-before-restore-...` and `.backup-v...` files in `data/`?**
Copies made before a restore and before an update changed the database
layout. Delete them once you're happy.

**Can I delete `data/actual-cache/`?**
Yes. It's the tracker's downloaded copy of your budget, fetched again on
the next start. Your loan data isn't in it.

## Loans

**Which kinds of loans can I track?**
Mortgages, auto loans, personal loans and student loans. Any other
fixed-rate loan with monthly payments (boat, RV, equipment) works as a
*personal loan*; add an asset to it if it bought something with a resale
value.

**I've been paying on my loan for years. Do I have to enter every payment?**
No. See [Loans Already Under Way](Loans-Already-Under-Way).

**My statement's payment is a cent different from the calculated one.**
Type the statement's exact P&I amount into the payment field under Setup.
For a one-off cent in the split, use the penny offset on that month.

**How do I know if my loan uses daily interest?**
Your agreement says "simple interest" or describes interest accruing
daily, or your statements' interest changes when you pay early or late.
See [Interest Methods](Interest-Methods#which-one-is-my-loan).

**I pay every two weeks.**
Only monthly schedules are supported. If your lender collects biweekly but
applies it monthly, reconcile the month against one combined transaction
(a split transaction in Actual). A true biweekly schedule isn't modeled.

**My rate changes (an ARM) or I refinanced.**
Rate changes can't be modeled. After a refinance, archive the old loan and
add the new one (use *Already paying on this loan?* if you set it up late).

**I made an extra principal payment as its own transaction.**
Add it under **Extra principal paid on its own** on Reconcile. It applies
on its own date. See [Extra Payments](Extra-Payments).

**My bank splits the payment into principal, interest and escrow categories.**
Keep the whole loan payment in one category in Actual (one transaction, or
a split whose loan lines all use the same category). The tracker only
looks at the category you pick.

**I book loan payments as a deposit into the loan's account in Actual.**
That works. Deposits with the loan's category are listed on Reconcile,
marked *deposit*, after the payments.

**Can the tracker write the principal/interest split into Actual for me?**
No, it's read-only by design. Copying the split is on the
[roadmap](Roadmap); writing it is under discussion.

**Why does my car still show its purchase price?**
Equity uses the latest value you entered. Add one on the Vehicle screen
from a pricing guide now and then, or
[read it from an Actual account](Equity-and-Assets#value-from-an-actual-account).

**Can a home equity loan and a mortgage share the same home?**
Not yet. Each asset belongs to one loan. Track the second loan as a
personal loan without an asset.

**I changed the rate under Setup, but past months didn't change.**
Reconciled months are locked. Use
[Recalculate](Recalculating-Reconciled-Months).

**What's the difference between archive and delete?**
Archive hides a loan and keeps its history; you can unarchive it any time.
Delete removes the loan and everything recorded for it, and can't be
undone.

**My loan has FHA mortgage insurance (MIP) that never ends.**
Pick *Keep PMI until I record it removed*. See [PMI](PMI).

## Setup and networking

**Can I use a port other than 5007?**
Yes. Set `PROXY_PORT` in `.env` and run `docker compose up -d`.

**Actual runs on another machine.**
Set `ACTUAL_SERVER_URL` and `ACTUAL_UPSTREAM` to that machine's address,
e.g. `https://192.0.2.10:5006`, and use setup A.

**Can I put it behind my own reverse proxy or a Cloudflare Tunnel?**
Yes. Point it at port 5007 instead of at Actual. See
[Cloudflare Tunnel and Reverse Proxies](Cloudflare-Tunnel-and-Reverse-Proxies).

**Can I reach it remotely (VPN, Tailscale)?**
Yes, the same way you reach Actual, using the proxy port.

**I see a certificate warning every time.**
That's the self-signed certificate. Accept it once per browser, or
[use a real certificate](Certificates#use-a-real-certificate).

## Updates

**How do I update?**
`git pull` then `docker compose up -d --remove-orphans`. See
[Updating and Uninstalling](Updating-and-Uninstalling).

**Will updating Actual break it?**
Normally not. After a big Actual release, reload the page once and check
Loans is still there. See [Compatibility](Compatibility).

**Does an update ever touch my data?**
Only the tracker's own database, and only when an update changes its
layout. A copy of the old database is always saved first.
