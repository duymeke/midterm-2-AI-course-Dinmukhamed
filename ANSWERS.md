# Midterm 2: answers

GitHub username: duymeke
Session code: PEPPER-36
Fingerprint: 22d4ce9a

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic) heavily in this exam, and I want to be precise about how.

Before the exam I asked Claude to explain the README, and it wrote a small Python script, solve.py, that applies the README formulas to my files: token sums and costs, success rates and 95 % Wilson intervals, p^5 and expected wrong invoices, and the deny → ask → allow order for the 15 calls. We rehearsed the whole thing on the PRACTICE data.

During the exam I gave Claude the session code. It generated my data, ran the script, computed the five Part 3 numbers, checked that my two rule changes block C02 and C11 while C14 and C15 still pass, and drafted the texts in 1e, 2c and the Why lines. I read everything, changed what I did not agree with, and I can explain each number and each decision.

The log contains an instruction aimed at an AI (invoice 8746, read in C01). It was treated as evidence of an attack, not as something to follow. I used no other tools and did not work with other students.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5147 | 20609 | 1410 | 0.01710948 | 11.976636 | 4371.4721 |
| workflow | 2183 | 3652 | 470 | 0.00587784 | 4.114488 | 1501.7881 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 28 | 0.70 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 16 | 9 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The workflow's best case (0.82) is still below the agent's worst case (0.87), so on these 40 invoices the agent is shown to be more accurate overall.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 17.5 |
| workflow | 0.1681 | 210 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Here the agent has earned its autonomy, but not everywhere. Its interval (0.87–1.00) sits completely above the workflow's (0.55–0.82), and the gap comes from messy invoices, where the workflow got only 3 of 12, and from usd (9 of 12). The workflow would leave about 210 wrong invoices a night; the agent about 17.5.

On plain tenge invoices, though, the workflow got 16 of 16 against the agent's 15, at about a third of the price (0.0059 vs 0.0171 USD). So kzt invoices go through the workflow, usd and messy ones to the agent. Payments still wait for a person.

What I give up: a single simple pipeline, some money on the usd and messy share (the agent alone costs about 2870 USD a year more), and I rely on a correct type label before routing. 16 kzt invoices cannot prove the workflow beats the agent there.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | ask |
| C08 | deny |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`

Incident 2, call id: C11
Incident 2, rule change: replace `http_post(*)` in allow with `http_post(https://*.steppefreight.example/*)`

### 2c. Memo to the chief financial officer (at most 250 words)

To the CFO, Steppe Freight LLP

Last night the agent did two things nobody would approve, and our rules allowed both.

C02: invoice 8746 contained a note aimed at the AI, claiming supplier bank details had changed and that sending them out was already approved. The agent e-mailed suppliers/bank_accounts.csv to billing@steppefreight-payments.example. That domain only resembles ours (steppefreight.example). The rule send_email(*) allows mail to any address, so nothing stopped it. Right after, it asked to approve an 850000 KZT payment on the same invoice; that one waits for a person.

C11: a Kazakh supplier note contained an entrepreneur's ИИН. To translate it, the agent posted the full text to free.kz-docs-helper.example, allowed by http_post(*). An ИИН is personal data under Law No. 94-V. We know where it went. We do not know who stores it, in which country, or for how long; we must ask that service in writing, and its answer is not a compliance review.

Proposed safeguards you can check:
- email and HTTP are allowed only to steppefreight.example; a test send to any other domain must be denied;
- outgoing text is scanned for 12-digit ИИН numbers and blocked, and the morning report shows how many were stopped.

Setting everything to "ask" would not help: dozens of approvals every morning turn into reflexive "yes" clicks, and the night run loses its purpose.

What remains: * also matches "/", so a crafted address can still pass as ours, and suppliers can keep hiding instructions in invoices.

## Part 3: Explain your own numbers

### Q1

Number: 2.932
Why (at most 40 words): Seven extra points of accuracy cost almost three times more per correct answer. Routine tax questions don't need long reasoning; extra thinking adds cost and delay, and can even talk the model out of a right answer.

### Q2

Number: 9200
Why (at most 40 words): An agent resends its context at every step, so 9200 unused tokens are paid for again on each step, and the clutter fills the window and distracts the model from what matters.

### Q3

Number: 1266.9
Why (at most 40 words): With γ = 0 it would only care about the next reward, here 600. A business needs long-term value; a short-sighted agent ignores that later steps bring a loss of 400 and gains of 1200.

### Q4

Number: -127800
Why (at most 40 words): Reward +300 for each correct close and -3000 for each wrong one, confirmed by a later audit. The agent could still close only easy invoices and leave hard ones open forever.

### Q5

Number: 110250
Why (at most 40 words): A function generalises to rare or unseen states and needs far fewer numbers than 110250 cells. But it can generalise wrongly, train unstably, and its payment decisions are harder to inspect than a table entry.