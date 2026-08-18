# Phishing Detector & Threat Intelligence Dashboard

**Katy CyberWise Club · Project 3**

This one's the most "put a bunch of pieces together" project of the three. At its core it's a tool that reads an email and tells you how likely it is to be a phishing attempt — but it does that in two different ways at once and blends them together, and it's also wired up to a live feed of real, current security vulnerabilities, a quiz to test yourself, and a (very carefully fenced-off) simulator for running phishing training drills on people who've agreed to it.

Same disclaimer as the other two: I worked on this with two teammates from the club. This writeup describes what the whole project does, but it wasn't a solo build — credit is shared across all three of us.

---

## The one-sentence version

Give it an email, and it tells you "this looks safe" or "this looks like phishing" — and it explains *why*, using both a plain, readable set of red-flag rules and a trained machine learning model, at the same time.

## Why two detectors instead of one?

This is the most important design decision in the project, so let's start there.

**The rules engine** (`detector/rules.py`) is a list of patterns to watch for — things like "does this email say 'urgent' or 'act now'?", "does it ask you to verify your password or bank details?", "does the link look like a lookalike domain (`account-verify.ru` instead of your bank's real site)?" Every pattern that matches adds points to a risk score, and — importantly — the engine tells you exactly *which* red flags it found. This is what's called "explainable": a human can read the output and immediately understand why the email got flagged, the same way a person would explain it to a friend.

**The ML model** (`detector/ml.py`) works completely differently. Instead of someone hand-writing a list of red flags, it was *shown* a bunch of example phishing emails and a bunch of example legitimate emails, and it learned on its own which words and phrases tend to show up in each. Its output is just a single number — a probability, like "78% likely phishing" — with no built-in explanation for *why* it thinks that.

Each one has a real weakness on its own. Hand-written rules can only catch tricks someone thought to write a rule for — a cleverly-worded attack that avoids every known phrase slips right through. A pure ML model has the opposite problem: it can pick up on subtler patterns a human might never think to write a rule for, but it can't tell you *why*, and if you only trust a black-box number, it's harder to catch when it's wrong or to teach a person what to actually look for next time.

So the app runs both, every time, and blends their scores into one final 0–100 number (`app.py`, the `/api/scan` route does `0.5 * rule_score + 50.0 * ml_prob`). You get the ML model's pattern sense *and* a plain-English list of exactly what tripped the rules — best of both.

## How the ML side actually works (explained from scratch)

This part trips people up, so let's slow down.

**Step 1 — turning words into numbers.** A machine learning model can't read English; it only understands numbers. So the first step, called **TF-IDF** (Term Frequency–Inverse Document Frequency), converts each email into a big list of numbers, one per word or short phrase, where the number represents roughly "how much does this word matter in telling this email apart from others?" A word like "the" shows up everywhere and tells you almost nothing, so it gets a low weight. A word like "verify" or "suspended" shows up disproportionately in phishing emails and barely anywhere else, so it gets a high weight when it appears. (This project also looks at pairs of adjacent words, not just single words, so it can notice phrases like "verify your" as a unit, not just the individual words.)

**Step 2 — learning the pattern.** Once every email is a list of weighted word-numbers, the model — a **Naive Bayes classifier** — learns from a set of examples that are already labeled "phishing" or "legitimate" (`detector/dataset.py`). Naive Bayes works off a very intuitive idea, basically doing math on a question like: *"Historically, when I've seen the word 'verify' show up, how often was the email actually phishing versus legitimate?"* It does this for every word it saw during training, and then for a brand new email, it essentially multiplies together the odds contributed by every word in that email to land on one overall probability. It's called "naive" because it assumes each word's contribution is independent of the others (which isn't strictly true in real language — "verify" next to "password" obviously isn't a coincidence — but this simplification still works surprisingly well in practice, and it's fast and easy to train).

**Step 3 — checking its work.** `detector/train_ml.py` doesn't just train the model and call it done — it also runs **cross-validation**, which means it splits the training examples into 5 chunks, trains on 4 of them, tests on the 1 it held back, and repeats that 5 times with a different chunk held out each time. That gives a much more honest sense of how the model performs on emails it *wasn't* trained on, instead of just checking if it memorized its own training data.

**A quick, honest caveat:** the built-in training set (`detector/dataset.py`) is a small, hand-written set of example emails — enough to build and demonstrate the whole pipeline, but not the scale of data a production spam filter would train on. The code is written so you can swap in a bigger, real-world dataset and retrain without changing anything else.

## The live threat intelligence feed

The dashboard also shows a panel of real, current security vulnerabilities — the "Top CVEs" list. A **CVE** (Common Vulnerabilities and Exposures) is basically an ID card for a specific, publicly known security flaw in some piece of software. This project pulls its CVE list from the **CISA Known Exploited Vulnerabilities (KEV) catalog** — a real, public, government-maintained list of vulnerabilities that are known to actually be used by attackers *right now*, not just theoretical bugs (`feeds/fetch.py`).

A few thoughtful details worth calling out here:

- **It caches results for 6 hours** instead of re-fetching every time someone loads the page, so the app isn't hammering CISA's servers on every single page load.
- **It has an offline fallback.** If there's no internet connection (say, you're demoing this in a school lab with no wifi), it quietly falls back to a curated sample file (`feeds/sample_feeds.json`) instead of just breaking. The dashboard is honest about this too — it labels whether you're looking at "live" data or the "sample" fallback.
- The phishing-theme, malware, and most-impersonated-brand panels are curated sample data rather than live feeds, and the code is upfront about that in comments — there isn't currently a single free, no-signup public feed for those, so the README/comments flag exactly where you'd wire in a real one later (PhishTank, abuse.ch, AlienVault OTX, etc.).

## The awareness quiz

A simple "spot the phish" quiz built right into the dashboard: it shows you five realistic-looking emails, one at a time, and you guess phishing or legit. After each guess it reveals the answer *and* the specific reasons — lookalike domain, urgency language, requests for sensitive info — so it doubles as a teaching tool, not just a test.

## The lab simulator — and why it's handled so carefully

This is the part of the project that needs the most care, so it's worth explaining plainly: `simulator/send_lab.py` can send a realistic-looking fake phishing email to a set of inboxes, with a unique tracking link in each one. If someone clicks it, the app records the click and — instead of anything embarrassing or gotcha-ish — immediately redirects them straight to the awareness page with a message that plainly says "this was a training exercise" and explains what to watch for next time. No shaming, ever, by design.

This is a genuinely useful thing for a security team to have — real organizations run phishing drills on their own employees all the time to see how prepared people are. But it's also the one piece of this whole project that could be *misused* if someone pointed it at people who never agreed to it, so a few safeguards are built in on purpose:

- It only ever sends through a **local, fake mail server** (MailHog) running on your own machine — nothing goes out over the real internet, and the tracking links only ever point back to your own local dashboard, never anywhere external.
- The script prints a consent reminder every time it runs, and the code comments are explicit: only send this to people who've actually agreed to participate in a training exercise, and only on an isolated lab network — never at real strangers or over the open internet.
- Every click leads straight to teaching, never a "gotcha" page.

If you're reading this and thinking about actually running a phishing drill on real people (like your school's staff), that requires informed consent and usually sign-off from whoever's responsible for IT/security policy — this tool is built for a supervised lab exercise, not for going off and testing people without them knowing.

## How it all fits together

```
Email text  ──►  Rules engine (pattern matching)  ──┐
             │                                        ├──►  Blended score (0-100) + reasons  ──►  Dashboard verdict
             └──►  ML model (TF-IDF + Naive Bayes)  ──┘

CISA KEV feed ──►  cache (6h) / offline fallback  ──►  Threat intel panel

Lab simulator ──►  tracking link ──►  click recorded  ──►  awareness/teaching page (never shaming)
```

## Try it yourself

Once it's running, head to the dashboard and try pasting in an email. There's already a phishing example pre-loaded in the text box to get you started, or try something like:

> "Dear customer, your account has been suspended! Verify your password immediately at http://secure-login.account-verify.ru or your account will be deleted within 24 hours."

versus something mundane like:

> "Reminder: the study group meets tomorrow in room 204."

Watch how the rules engine and the ML score both react differently, and check out the specific reasons it lists for the flagged one.

## Running it

```bash
pip install -r requirements.txt
python -m detector.train_ml    # trains and saves the ML model (phish_model.pkl)
python app.py                   # opens the dashboard at http://127.0.0.1:5003
```

To run the tests (which check the rules engine, the ML model's accuracy, the live feed's offline fallback, and the click-tracking API all actually work):

```bash
python test_phishing.py
```

The lab simulator is separate on purpose and needs a local mail server running first — see the detailed setup instructions and safety notes right at the top of `simulator/send_lab.py`.

## What's in the repo

```
app.py                      Flask app — the scan API, the feeds API, click tracking, and the pages
test_phishing.py            Tests for the rules engine, ML model, feeds, and tracking
detector/
  rules.py                    The explainable, hand-written red-flag pattern matcher
  ml.py                        The TF-IDF + Naive Bayes classifier wrapper
  train_ml.py                  Trains the ML model and reports cross-validated accuracy
  dataset.py                   The built-in labeled example emails used for training
feeds/
  fetch.py                     Pulls live CVE data from CISA KEV, with caching + offline fallback
  sample_feeds.json           Curated sample data used as a fallback and for the non-CVE panels
simulator/
  send_lab.py                  Lab-only, consent-required phishing training email sender
templates/
  dashboard.html                The main page — detector, quiz, and threat intel panels
  awareness.html                 The "this was a training exercise" teaching page
static/style.css            All the page styling
requirements.txt            Flask, scikit-learn, requests
```

## A few honest notes

- The ML model is trained on a small, hand-built example dataset — great for showing how the whole pipeline works end to end, but a real production phishing filter would train on a much larger, more diverse real-world dataset.
- The threat-intel dashboard is genuinely useful and pulls real data for the CVE panel, but the phishing-theme/malware/brand panels are curated sample data, clearly labeled as such, not live feeds — the code leaves clear notes on which real feeds you'd plug in to make them live.
- The simulator is a real, working tool and is built with real safeguards (local-only, consent reminders, teaching-not-shaming), but the responsibility for actually getting informed consent before running a drill on real people is on whoever runs it — the code can't enforce that part, only make misuse harder and unintentional harm less likely.
