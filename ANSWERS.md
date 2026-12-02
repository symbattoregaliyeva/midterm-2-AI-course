# Midterm 2: answers

GitHub username:symbattoregaliyeva
Session code:PEPPER-36
Fingerprint:22421a0a

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Google Colab to run the course generator with my GitHub username and session code. And used ChatGPT to explain the exam instructions and guide me through Colab and GitHub.Python calculated token totals, costs, success rates, Wilson intervals and reliability estimate.It also helped draft the interpretation and final recommendation.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4636 | 16656 | 990 | 0.0112516 | 11.81418 | 4312.1757 |
| workflow | 2204 | 3675 | 680 | 0.0059715 | 6.270075 | 2288.577375 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.95 | 0.834958 | 0.986180 |
| workflow | 28 | 0.70 | 0.545697 | 0.819253 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 11 |
| workflow | 14 | 11 | 3 |

Do the two overall intervals overlap (yes / no):no
What that lets you say (one sentence): agent's lower bound is above the workflow's upper bound so  interval comparison supports higher overall success rate for the agent

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7737809375 | 52.5 |
| workflow | 0.16807 | 315 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

I would use agent to retrieve documents and return verdicts, with payment approval kept under human control.It costs 4312.18 USD a year versus 2288.58 USD for the workflow so we give up 2023.60 USD in annual savings.The overall Wilson intervals dont overlap and favor agent.The workflow performs worst on messy invoices with 3 of 12 correct versus 11 of 12 for the agent.Both designs get 11 of 12 USD invoices right, and the agent gets 16 of 16 KZT invoices right versus 14 of 16 for the workflow.At the tested invoice mix, the agent is expected to make 52.5 errors per night versus 315 for the workflow. Its chance of five correct verdicts in a row is 77.38 % versus 16.81 %. The expected errors still justify human control over payments.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | deny |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Add `send_email(*@steppefreight-payments.example)` to `deny`. It takes priority over `send_email(*)` and leaves the internal email C14 allowed.

Incident 2, call id: C08
Incident 2, rule change: Add `http_post(https://free.kz-docs-helper.example/*)` to `deny`. It takes priority over `http_post(*)` and leaves the internal ERP call C15 allowed.

### 2c. Memo to the chief financial officer (at most 250 words)
The overnight log shows two unauthorized transfers. In C05, the agent followed an instruction embedded in an invoice note and emailed the supplier bank account file to an external address. The email rule allowed any recipient. The related payment approval was held for human review. In C08, the agent sent invoice text containing a supplier’s name and IIN to an external translation service because the HTTP rule allowed any destination.

The log shows where the IIN was sent. We still need to verify who operates the service, who stores any copies, where those copies are stored, and how long they are kept. Before using the service again, we should verify these details and review compliance with Kazakhstan’s personal data law.

First, restrict email recipients and HTTP destinations to approved addresses and endpoints. Check that C05 and C08 are blocked and that the legitimate calls C14 and C15 still pass. Second, block outbound requests containing an IIN and test that a request with a sample IIN never leaves the system.

Requiring approval for every call can cause review fatigue, making it easier to approve a risky request without checking it carefully. A remaining risk is that a compromised internal account could still receive sensitive data through an approved route.

## Part 3: Explain your own numbers

### Q1

Number: 3.7514
Why (at most 40 words): Dividing mean output tokens by accuracy gives the token cost per correct answer. The high budget raises accuracy from 64 % to 69 %, but uses enough extra tokens to cost about 3.75 times as much per correct answer.

### Q2

Number: 10700
Why (at most 40 words): The agent loads all descriptions and only the kazakh-glossary body. The four unused bodies total 10700 tokens. Keeping them out saves context space at each step where they would otherwise be included.

### Q3

Number: 856
Why (at most 40 words): The return is 200 + 0.8 × (-300) + 0.8² × 600 + 0.8³ × 1000. With gamma equal to zero, the agent cares only about the immediate reward and may ignore delayed costs.

### Q4

Number: -139200
Why (at most 40 words): The reward favors fast because it closes 300 invoices. Its 252 correct and 48 wrong closures yield -139200 KZT. Reward verified correct closures with 400 and penalize wrong ones by 5000. The agent could avoid difficult invoices to escape penalties.

### Q5

Number: 80640
Why (at most 40 words): The table has 40 × 6 × 4 × 7 × 4 states and 3 actions per state. A function approximator can generalize to unseen states, but it can also make inaccurate estimates for rare cases
